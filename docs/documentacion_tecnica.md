# Documentación técnica

SquadFinder LFG es una aplicación web Full-Stack con un frontend estático, dos servicios de backend (FastAPI) y una base de datos PostgreSQL.

- Sitio: <https://squadfinder-lfg.netlify.app>
- API REST: <https://squadfinder-api-83hq.onrender.com/api/v1>
- Chat (WebSocket): `wss://squadfinder-chat.onrender.com`

## 1. Estructura del proyecto

```
squadfinder-lfg/
├── frontend/                       Sitio estático (Netlify)
│   ├── *.html                      11 páginas
│   ├── css/theme.css               Tema visual
│   ├── js/api.js                   Direcciones del backend, sesión de Auth0 y peticiones
│   ├── js/ui.js                    Componentes compartidos (avisos, menú, niveles, reportes)
│   ├── js/mensajes.js              Panel de amigos y mensajes privados
│   ├── js/i18n.js, locales.js      Traducciones español / inglés (i18next)
│   └── js/catalogo.js              Datos de apoyo del catálogo
├── backend/
│   ├── api-service/                API REST
│   │   ├── app/main.py             Creación de la aplicación, CORS y rutas
│   │   ├── app/config.py           Variables de entorno
│   │   ├── app/database.py         Pool de conexiones (psycopg 3)
│   │   ├── app/security.py         Verificación del JWT y roles
│   │   ├── app/errors.py           Formato uniforme de errores
│   │   ├── app/schemas.py          Validación de datos (Pydantic)
│   │   ├── app/routers/            Un archivo por módulo (users, lfg, friends, ...)
│   │   └── tests/                  57 pruebas automáticas (pytest)
│   ├── realtime-service/           Chat en tiempo real
│   │   ├── app/main.py             WebSockets y rutas REST del chat
│   │   ├── app/chat.py             Mensajes de sala y reparto por receptor
│   │   ├── app/mensajes.py         Mensajes privados entre amigos
│   │   ├── app/toxicidad.py        Filtro anti-toxicidad (NLTK)
│   │   └── tests/                  38 pruebas automáticas
│   └── database/                   schema.sql, seed.sql, seed_demo.sql, migracion_amigos.sql, crear_bd.py
├── docs/                           Documentación
├── render.yaml                     Configuración de Render (2 servicios)
└── netlify.toml                    Configuración de Netlify
```

## 2. Arquitectura

```
Navegador ──► Netlify (frontend)
   ├──► api-service      (Render, REST)        ─┐
   ├──► realtime-service (Render, WebSocket)   ─┼──► PostgreSQL (Neon)
   └──► Auth0 (inicio de sesión, JWT) ◄── ambos servicios validan el token
```

- **Frontend:** HTML5, CSS3 y JavaScript (sin compilación), Bootstrap 5.3, Bootstrap Icons e i18next. Los recursos de CDN llevan verificación de integridad (SRI).
- **api-service:** operaciones REST de corta duración. SQL directo con `psycopg` (sin ORM), aprovechando vistas, funciones y triggers de la base de datos.
- **realtime-service:** conexiones persistentes (WebSocket) y filtro anti-toxicidad. Si el chat falla, el resto de la aplicación sigue funcionando.

## 3. Autenticación y autorización

1. El usuario inicia sesión en Auth0 desde `login.html` (correo o Google), con el flujo **Authorization Code con PKCE** (`auth0-spa-js`). Solo se pide el scope `openid`.
2. Auth0 entrega un **JWT** firmado con RS256. El frontend lo guarda y lo envía en cada petición: `Authorization: Bearer <token>`.
3. Cada servicio verifica la firma con las llaves públicas de Auth0 (JWKS), el *issuer* (`https://<dominio>/`) y el *audience* (`https://api.squadfinder-lfg`).
4. El identificador `sub` del token se busca en la tabla `users` (`auth0_id`). Si no existe, la API responde `403 ONBOARDING_REQUIRED` y el frontend lleva al usuario a `onboarding.html`.
5. Se bloquean las cuentas `BANNED` y las `SUSPENDED` mientras dure la suspensión. Las rutas de administración exigen `role = 'ADMIN'`.

**Protección de rutas en el frontend:** cada página con sesión consulta la API al cargar; ante `NOT_AUTHENTICATED`, `TOKEN_EXPIRED` o `INVALID_TOKEN` redirige a `login.html`.

**Modo desarrollo:** con `AUTH_MODE=dev` el usuario llega en el encabezado `X-Dev-User`, sin Auth0. En producción la aplicación no arranca con ese modo (`ENVIRONMENT=production` exige `AUTH_MODE=auth0`).

**Chat por WebSocket:** como el navegador no permite encabezados personalizados en un WebSocket, el primer mensaje del cliente es `{"type":"auth","token":"..."}` y el servidor lo verifica antes de aceptar nada más. El servidor también rechaza orígenes que no estén en `CORS_ORIGINS`.

## 4. Formato de las respuestas

- Códigos HTTP: `200` OK, `201` creado, `204` sin contenido, `401` sin sesión, `403` sin permiso, `404` no existe, `409` ya existe, `422` datos inválidos.
- Todos los errores tienen la misma forma. El `code` es estable (lo usa el frontend) y el `message` es para el usuario:

```json
{"error": {"code": "USERNAME_TAKEN", "message": "Ese nombre de usuario ya existe.", "details": null}}
```

- Los datos se validan con Pydantic (`422 VALIDATION_ERROR` con la lista de campos) y, como última defensa, con las restricciones de la base de datos (`UNIQUE`, `FOREIGN KEY` y `CHECK` se traducen a `409` y `422`).

## 5. Endpoints del api-service

Prefijo: `/api/v1`. Salvo `/health` y el catálogo, todas las rutas requieren sesión.

### Sistema y catálogo

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/health` | Estado del servicio y de la base de datos (público) |
| GET | `/catalog/genres` | Lista de géneros (público) |
| GET | `/catalog/games` | Lista de juegos con sus plataformas (público) |
| POST | `/catalog/game-requests` | Sugerir un juego que no está en la lista |

### Usuarios

| Método | Ruta | Descripción |
|---|---|---|
| POST | `/users/onboarding` | Crear el perfil después del primer inicio de sesión |
| GET | `/users/me` | Mi perfil completo |
| PUT | `/users/me` | Actualizar mi perfil (solo los campos enviados) |
| DELETE | `/users/me` | Eliminar mi cuenta y mis datos |
| PUT | `/users/social/{provider}` | Vincular o cambiar una cuenta externa (texto, sin verificar) |
| DELETE | `/users/social/{provider}` | Desvincular una cuenta externa |
| GET | `/users/me/blocks` | Mi lista negra |
| POST | `/users/me/blocks` | Agregar a alguien a mi lista negra |
| DELETE | `/users/me/blocks/{user_id}` | Quitar a alguien de mi lista negra |
| GET | `/users/search` | Buscar jugadores por nombre de usuario |
| GET | `/users/{user_id}` | Perfil público de un jugador |

### Salas LFG y solicitudes

| Método | Ruta | Descripción |
|---|---|---|
| POST | `/lfg/posts` | Crear una sala |
| GET | `/lfg/posts` | Salas abiertas (feed) con filtros |
| GET | `/lfg/posts/{post_id}` | Detalle de una sala con sus integrantes |
| PUT | `/lfg/posts/{post_id}` | Editar mi sala, empezar la partida o terminarla |
| DELETE | `/lfg/posts/{post_id}` | Cancelar una sala (anfitrión o administrador) |
| GET | `/lfg/mine` | Mis salas activas |
| GET | `/lfg/history` | Mi historial de partidas terminadas |
| POST | `/lfg/posts/{post_id}/applications` | Pedir unirme a una sala |
| GET | `/lfg/posts/{post_id}/applications` | Solicitudes de mi sala (anfitrión) |
| PUT | `/lfg/posts/{post_id}/applications/{application_id}` | Aceptar o rechazar una solicitud |
| DELETE | `/lfg/posts/{post_id}/applications/me` | Retirar mi solicitud o salir de la sala |

### Reputación y reportes

| Método | Ruta | Descripción |
|---|---|---|
| POST | `/reputation/reviews` | Calificar a un compañero después de una partida |
| PUT | `/reputation/reviews/{review_id}` | Editar mi reseña |
| DELETE | `/reputation/reviews/{review_id}` | Borrar mi reseña |
| GET | `/reputation/users/{user_id}` | Nivel de honor, XP, reseñas y etiquetas de un jugador |
| POST | `/reports` | Reportar a un compañero de partida |
| GET | `/reports/mine` | Mis reportes y en qué quedaron |

### Amigos

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/friends` | Mis amigos, con mensajes sin leer |
| GET | `/friends/requests` | Solicitudes recibidas y enviadas |
| GET | `/friends/summary` | Contadores de mensajes sin leer y solicitudes pendientes |
| GET | `/friends/status/{user_id}` | Relación con otra persona |
| POST | `/friends/requests` | Enviar una solicitud de amistad |
| PUT | `/friends/requests/{request_id}` | Aceptar o rechazar una solicitud recibida |
| DELETE | `/friends/{user_id}` | Eliminar a un amigo o cancelar una solicitud |

### Administración (solo rol `ADMIN`)

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/admin/reports` | Reportes, pendientes primero |
| GET | `/admin/reports/{report_id}` | Detalle de un reporte con la evidencia |
| PUT | `/admin/reports/{report_id}` | Descartar, advertir, suspender o eliminar la cuenta |
| POST | `/admin/users/{user_id}/reactivate` | Levantar una suspensión o eliminación |
| GET | `/admin/settings` | Reglas de moderación |
| PUT | `/admin/settings` | Cambiar las reglas de moderación |
| GET | `/admin/game-requests` | Juegos sugeridos |
| PUT | `/admin/game-requests/{request_id}` | Aprobar o rechazar un juego sugerido |

## 6. Endpoints del realtime-service

### REST (`/api/v1`)

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/health` | Estado del servicio y de la base de datos |
| GET | `/chat/posts/{post_id}/history` | Mensajes anteriores de la sala, filtrados según mi nivel de filtro (`limit`, `before_id`) |
| GET | `/dm/{user_id}/history` | Conversación con un amigo (`limit`, `before_id`) |
| POST | `/dm/{user_id}/read` | Marcar como leídos los mensajes de un amigo |

### WebSocket

**Chat de sala:** `wss://.../ws/chat/{post_id}`

| Dirección | Mensaje |
|---|---|
| Cliente → servidor | `{"type":"auth","token":"<JWT>"}` (obligatorio, en los primeros 10 segundos) |
| Servidor → cliente | `{"type":"ready","post_id":1,"user":{...},"read_only":false,"history":[...]}` |
| Cliente → servidor | `{"type":"message","message":"texto"}` (de 1 a 500 caracteres) |
| Servidor → todos | `{"type":"message", ...}` (cada receptor lo recibe según su filtro de toxicidad) |
| Cliente → servidor | `{"type":"ping"}` → servidor responde `{"type":"pong"}` |
| Servidor → cliente | `{"type":"error","code":"RATE_LIMITED","message":"..."}` |

Solo los integrantes de la sala pueden entrar. Hay un límite anti-spam (por defecto, 5 mensajes cada 5 segundos por persona).

**Mensajes privados:** `wss://.../ws/dm`

| Dirección | Mensaje |
|---|---|
| Cliente → servidor | `{"type":"auth","token":"<JWT>"}` |
| Servidor → cliente | `{"type":"ready","online":[ids de amigos conectados]}` |
| Cliente → servidor | `{"type":"message","to":<id del amigo>,"message":"texto"}` |
| Servidor → ambos | `{"type":"message", ...}` (el eco confirma que se guardó) |
| Cliente → servidor | `{"type":"read","with":<id del amigo>}` |
| Servidor → cliente | `{"type":"presence","user_id":2,"online":true}` |

Solo se pueden escribir entre sí las personas con una amistad aceptada y sin bloqueos.

**Filtro anti-toxicidad:** el mensaje se guarda una sola vez, con su `toxicity_level` (`NONE`, `MILD` o `SEVERE`). Al repartirlo, cada receptor lo ve según su propio nivel: *Estricto* oculta `MILD` y `SEVERE`; *Medio* oculta `SEVERE`; *Apagado* muestra todo.

## 7. Base de datos

PostgreSQL (Neon en producción). El diseño completo (MER, esquema relacional, diccionario de datos, índices y triggers) está en [fase2_base_de_datos.md](fase2_base_de_datos.md). Los scripts están en `backend/database/`:

| Archivo | Para qué sirve |
|---|---|
| `schema.sql` | Tablas, restricciones, índices, triggers, vistas y funciones |
| `seed.sql` | Géneros, juegos y plataformas (obligatorio) |
| `seed_demo.sql` | Usuarios, salas y reportes de prueba (solo desarrollo) |
| `migracion_amigos.sql` | Agrega las tablas de amigos a una base ya creada |
| `crear_bd.py` | Ejecuta los scripts. Opciones: `--demo`, `--reset`, `--migrar-amigos` |

## 8. Configuración del entorno

### Variables de entorno (ambos servicios)

| Variable | Descripción | Producción |
|---|---|---|
| `ENVIRONMENT` | `development`, `test` o `production` | `production` |
| `DATABASE_URL` | Cadena de conexión de PostgreSQL. **Es un secreto** | Cadena *pooled* de Neon con `sslmode=require` |
| `AUTH_MODE` | `auth0` o `dev` | `auth0` (obligatorio) |
| `AUTH0_DOMAIN` | Dominio del tenant de Auth0 | `squadfinder-lfg.us.auth0.com` |
| `AUTH0_AUDIENCE` | Identificador de la API en Auth0 | `https://api.squadfinder-lfg` |
| `CORS_ORIGINS` | Páginas autorizadas, como lista JSON | `["https://squadfinder-lfg.netlify.app"]` |
| `PYTHON_VERSION` | Versión de Python en Render | `3.13.5` |

Solo el chat: `MAX_MENSAJES` y `VENTANA_SEGUNDOS` (anti-spam). Hay una plantilla en `backend/api-service/.env.example`. El archivo `.env` está en `.gitignore` y nunca se sube al repositorio; en producción los secretos se escriben solo en el panel de Render.

### Ejecutar en local

```powershell
python backend\database\crear_bd.py --demo        # base de datos con datos de prueba
cd backend\api-service
pip install -r requirements.txt
uvicorn app.main:app --port 8001                  # API en http://localhost:8001/docs
cd ..\realtime-service
pip install -r requirements.txt
uvicorn app.main:app --port 8002                  # chat
```

Luego se sirve la carpeta `frontend` (por ejemplo, con Live Server en el puerto 5501). En local, `frontend/js/api.js` apunta solo a `localhost:8001` y `localhost:8002`.

### Despliegue

Ver [despliegue.md](despliegue.md). `render.yaml` define los dos servicios (comando de arranque `uvicorn app.main:app --host 0.0.0.0 --port $PORT`, chequeo de salud en `/api/v1/health`) y `netlify.toml` publica la carpeta `frontend` con encabezados de seguridad.

## 9. Dependencias

| Paquete | Versión | Uso |
|---|---|---|
| fastapi | 0.143.0 | Framework web y WebSockets |
| uvicorn[standard] | 0.54.0 | Servidor ASGI |
| psycopg[binary] | 3.3.6 | Conexión a PostgreSQL |
| psycopg-pool | 3.3.3 | Pool de conexiones |
| pydantic-settings | 2.15.0 | Configuración y validación de variables de entorno |
| pyjwt[crypto] | 2.15.1 | Verificación del JWT (RS256) |
| nltk | 3.9.2 | Filtro anti-toxicidad (solo realtime-service) |
| pytest, httpx | 9.1.1, 0.28.1 | Pruebas automáticas |

**Frontend (CDN con verificación de integridad):** Bootstrap 5.3.3, Bootstrap Icons 1.11.3, i18next 23.16.8 y auth0-spa-js 2.1.3.

## 10. Pruebas

Ver [plan_de_pruebas.md](plan_de_pruebas.md). Resumen: 57 pruebas del api-service y 38 del realtime-service, más pruebas manuales en producción.

## 11. Seguridad aplicada

- Secretos solo en variables de entorno; `.env` fuera de Git.
- JWT verificado en cada petición (firma, *issuer* y *audience*); el modo de desarrollo se rechaza en producción.
- CORS restringido a las páginas autorizadas; los WebSockets rechazan orígenes no autorizados.
- Los valores que envía el usuario siempre viajan como parámetros de la consulta SQL; en las actualizaciones parciales solo se arma dinámicamente el nombre de las columnas, que salen de los campos definidos en el esquema de validación.
- Validación de entrada con Pydantic y restricciones en la base de datos.
- Límite de mensajes por persona en el chat; documentación interactiva (`/docs`) desactivada en producción.
- Datos mínimos: el inicio de sesión pide solo `openid`; recursos de CDN con SRI; encabezados de seguridad en Netlify.
