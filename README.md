# SquadFinder LFG

Plataforma web para que jugadores encuentren compañeros de equipo ("Looking For Group") en juegos de PC, consola y móvil.

Proyecto final del curso COMP2053 Integrat Web Dev (Full-Stack).

**Sitio en producción:** <https://squadfinder-lfg.netlify.app>

> La primera visita puede tardar cerca de 1 minuto: el plan gratis de Render apaga el backend tras 15 minutos sin uso y tarda en despertar.

## Funciones principales

- **Salas LFG:** casuales o competitivas (con rango mínimo), una o varias plataformas según el crossplay del juego, e idioma español, inglés o todos.
- **Feed con filtros:** juego, plataforma, región, idioma y tipo de partida, con % de compatibilidad.
- **Chat en tiempo real** en cada sala (WebSocket) con filtro anti-toxicidad que cada usuario ajusta (Estricto, Medio o Apagado).
- **Amigos y mensajes privados:** buscador de jugadores, solicitudes de amistad y chat privado en tiempo real entre amigos, en un panel estilo Discord.
- **Niveles de honor del 1 al 10:** las buenas reseñas dan XP; las sanciones quitan niveles; en el nivel 0 la cuenta es 🐣 *Rookie*.
- **Moderación:** reportes con evidencia del chat; el administrador advierte, personaliza la sanción o elimina la cuenta, con una regla automática configurable (por defecto, 3 advertencias eliminan la cuenta).
- **Lista negra personal:** dejas de ver las salas de quien bloqueas, sin castigarlo.
- **Perfil:** avatar, juegos y géneros favoritos, idiomas (incluye "ambos") y cuentas de Discord, Steam, Twitch y Kick escritas por el usuario (se muestran en el perfil, no se verifican).
- **Catálogo:** 35 juegos y 16 géneros; los usuarios pueden sugerir juegos nuevos y el administrador los aprueba.
- **Inicio de sesión** con correo o Google (Auth0).
- Interfaz en español e inglés.

### Trabajo futuro (no implementado)

Redis para repartir el chat entre varias instancias, vinculación verificada de cuentas con OAuth (Discord, Steam, Twitch), avisos por Discord, insignia "EN VIVO" de Twitch, subida de fotos de perfil (Cloudinary) y borrado de la cuenta también en Auth0.

## Páginas (11)

| Página | Función |
|---|---|
| `index.html` | Feed de salas con filtros |
| `login.html` | Iniciar sesión o crear cuenta |
| `onboarding.html` | Configuración inicial |
| `perfil_config.html` | Editar mi perfil |
| `crear_post.html` | Crear sala con vista previa |
| `detalle_post.html` | Ver y gestionar una sala |
| `chat_sala.html` | Chat de la sala |
| `historial_partidas.html` | Partidas, reseñas, reportes y lista negra |
| `usuario.html` | Perfil público de un jugador |
| `admin_reportes.html` | Moderación y juegos sugeridos (solo administradores) |
| `404.html` | Página no encontrada, con la mascota Squaddy |

## Arquitectura

```
Navegador ──► Netlify (frontend, 11 páginas)
   │
   ├──► Render: api-service       (FastAPI, REST /api/v1)       ─┐
   ├──► Render: realtime-service  (FastAPI, WebSocket y chat)   ─┼──► Neon (PostgreSQL)
   └──► Auth0 (inicio de sesión, tokens JWT) ◄── ambos servicios validan el token
```

## Estructura del repositorio

```
/frontend                  Páginas HTML, css/theme.css y js/
  js/api.js                Direcciones del backend, sesión de Auth0 y peticiones
  js/ui.js                 Componentes compartidos (avisos, menú, niveles, reportes)
  js/mensajes.js           Panel de amigos y mensajes privados
  js/i18n.js, locales.js   Traducciones español / inglés
/backend
  /api-service             API REST (app/routers, tests)
  /realtime-service        Chat de salas y mensajes privados (WebSocket), filtro de toxicidad
  /database                schema.sql, seed.sql, seed_demo.sql, migracion_amigos.sql, crear_bd.py
/docs                      Documentación del proyecto
render.yaml                Configuración de Render (2 servicios)
netlify.toml               Configuración de Netlify
```

## Tecnologías

| Capa | Tecnología |
|---|---|
| Frontend | HTML5, CSS3, JavaScript, Bootstrap 5, Bootstrap Icons, i18next |
| Backend | Python, FastAPI (2 microservicios: `api-service` y `realtime-service`), Pydantic, psycopg 3, NLTK |
| Base de datos | PostgreSQL (Neon) |
| Autenticación | Auth0 (JWT) |
| Despliegue | Netlify (frontend), Render (backend), todo en planes gratuitos |

## Documentación

- [Fase 1: Planificación y diseño](docs/fase1_planificacion.md)
- [Fase 2: Diseño de la base de datos](docs/fase2_base_de_datos.md)
- [Guía de despliegue](docs/despliegue.md)
- [Documentación técnica (API, autenticación, configuración)](docs/documentacion_tecnica.md)
- [Manual de usuario](docs/manual_usuario.md)
- [Plan de pruebas](docs/plan_de_pruebas.md)

## Probar en local

Requisitos: Python 3.13, PostgreSQL y VS Code.

1. Crear la base de datos con datos de prueba (desde la raíz del proyecto):

   ```powershell
   python backend\database\crear_bd.py --demo
   ```

2. En cada servicio (`backend/api-service` y `backend/realtime-service`), crear un archivo `.env` (no se sube a GitHub) con `DATABASE_URL` de tu PostgreSQL local y, para entrar como un usuario de prueba sin Auth0, `AUTH_MODE=dev`. Luego instalar dependencias y encender el servidor:

   ```powershell
   pip install -r requirements.txt
   uvicorn app.main:app --port 8001   # api-service
   uvicorn app.main:app --port 8002   # realtime-service
   ```

3. Servir la carpeta `frontend` (por ejemplo, con la extensión Live Server de VS Code) y abrir <http://localhost:5501/login.html>.

## Pruebas automáticas

```powershell
cd backend\api-service ; pytest
cd ..\realtime-service ; pytest
```

El `api-service` tiene 57 pruebas y el `realtime-service` 38 (chat, mensajes privados y filtro de toxicidad).

## Despliegue

Ver la [guía de despliegue](docs/despliegue.md): Neon (base de datos), Render (API y chat), Netlify (frontend) y Auth0 (direcciones permitidas). Los secretos (`DATABASE_URL`, `CORS_ORIGINS`) se configuran solo en los paneles de Render y nunca se guardan en el repositorio.

## Autor

Juan M. Cardona Montañez
