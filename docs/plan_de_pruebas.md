# Plan de pruebas

Este plan combina **pruebas automáticas** (backend) y **pruebas manuales** en el sitio publicado: <https://squadfinder-lfg.netlify.app>.

## 1. Pruebas automáticas

Se ejecutan con `pytest` contra una base de datos PostgreSQL local, en cada servicio:

```powershell
cd backend\api-service ; pytest
cd ..\realtime-service ; pytest
```

| Servicio | Archivo | Qué comprueba |
|---|---|---|
| api-service | `test_base.py` | Salud del servicio y la base de datos, catálogo, formato de errores, autenticación |
| api-service | `test_users.py` | Onboarding, perfil, cuentas vinculadas, lista negra, buscador de jugadores, eliminar cuenta |
| api-service | `test_lfg.py` | Crear, listar, filtrar, editar y cancelar salas; solicitudes de unión (pedir, aceptar, rechazar, retirar) |
| api-service | `test_reputacion.py` | Reseñas, XP y niveles de honor |
| api-service | `test_admin.py` | Reportes, advertencias, suspensiones, regla automática y juegos sugeridos |
| api-service | `test_amigos.py` | Solicitudes de amistad, aceptar, rechazar, eliminar y contadores |
| realtime-service | `test_chat.py` | WebSocket de la sala: token, miembros autorizados, mensajes, historial y filtro por receptor |
| realtime-service | `test_mensajes_privados.py` | Mensajes privados solo entre amigos, bloqueos, no leídos e historial |
| realtime-service | `test_toxicidad.py` | Clasificación de mensajes en `NONE`, `MILD` y `SEVERE` en español e inglés |

**Resultado:** api-service **57 pruebas aprobadas**; realtime-service **38 pruebas aprobadas**.

## 2. Pruebas manuales en producción

Se hicieron en diciembre de 2026 con **dos cuentas distintas** (dos navegadores o una ventana privada), sobre el sitio público.

| N.º | Caso | Pasos | Resultado esperado | Resultado |
|---|---|---|---|---|
| M1 | Registro e inicio de sesión | Crear cuenta con correo o Google desde `login.html` | Auth0 autentica y vuelve al sitio con la sesión iniciada | Aprobada |
| M2 | Onboarding | Completar región, juegos, géneros, idiomas y usuario | El perfil queda creado y se abre el feed | Aprobada |
| M3 | Crear sala | Cuenta A crea una sala con vista previa | La sala aparece en el feed de la cuenta B | Aprobada |
| M4 | Unirse a una sala | Cuenta B pide unirse; cuenta A acepta | B queda como integrante | Aprobada |
| M5 | Chat de la sala | A y B se escriben en `chat_sala.html` | Los mensajes llegan en vivo a ambos | Aprobada |
| M6 | Filtro anti-toxicidad | A envía un insulto y B tiene el filtro en *Estricto* | B ve el mensaje oculto | Aprobada |
| M7 | Amigos | A envía solicitud a B; B acepta | Aparecen como amigos | Aprobada |
| M8 | Mensajes privados | A y B se escriben desde el panel 💬 | Llegan en vivo y el contador de no leídos cambia | Aprobada |
| M9 | Idioma | Cambiar la interfaz a inglés y recargar | El idioma se conserva | Aprobada |
| M10 | Administrador | Entrar con una cuenta con rol `ADMIN` | Aparece 🛡️ Moderación y abre el panel | Aprobada |
| M11 | Seguridad básica | Abrir una página con sesión sin tener cuenta, o sin sesión | Redirige a `login.html` | Pendiente de registrar |

## 3. Pruebas de integración y despliegue

| Comprobación | Cómo | Resultado |
|---|---|---|
| API en línea y conectada a Neon | `GET /api/v1/health` → `"status":"ok"`, `"database":"ok"`, `"environment":"production"`, `"auth_mode":"auth0"` | Aprobada |
| Chat en línea y conectado a Neon | `GET /api/v1/health` del servicio de chat → `"status":"ok"`, `"database":"ok"` | Aprobada |
| Frontend público | Abrir el sitio sin sesión de Netlify → HTTP 200 | Aprobada |
| CORS | El sitio de Netlify llama a la API y al chat sin errores en la consola | Aprobada |
| Producción exige Auth0 | La API no arranca en producción con `AUTH_MODE=dev` | Verificada por configuración |

## 4. Limitaciones conocidas

- El plan gratuito de Render apaga los servicios tras 15 minutos sin uso; la primera petición tarda cerca de 1 minuto.
- Con una sola instancia, el estado de "quién está conectado" vive en memoria del chat; los mensajes siempre quedan en la base de datos.
- Las cuentas de Discord, Steam, Twitch y Kick se escriben a mano y no se verifican.
- Netlify muestra una insignia "Powered by Netlify" en el plan gratuito.
