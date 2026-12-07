# Guion del video demostrativo (7 a 8 minutos)

La rúbrica pide mostrar: **funcionamiento general, inicio de sesión, operaciones CRUD, consumo de datos y la aplicación desplegada**.

## Antes de grabar (10 minutos antes)

1. Abre `https://squadfinder-api-83hq.onrender.com/api/v1/health` y `https://squadfinder-chat.onrender.com/api/v1/health` para despertar los servidores. Deben decir `"status":"ok"`.
2. Ten **dos navegadores** abiertos y con sesión: el normal con tu cuenta administradora (Yukim_20) y una ventana privada con una segunda cuenta (por ejemplo, la de prueba para la profesora).
3. Cierra las pestañas que no uses (correo, mensajes, Neon con la cadena de conexión).
4. Pon la página al 100 % de zoom, cierra notificaciones y graba la pantalla con la barra de direcciones visible: se debe ver `squadfinder-lfg.netlify.app`.
5. Prueba el micrófono. Habla despacio.

## Guion

| Min | Qué mostrar | Qué decir (idea) |
|---|---|---|
| 0:00 | Portada del PDF o la página de inicio | Tu nombre, el curso (COMP2053), el nombre del proyecto y qué problema resuelve: encontrar compañeros de juego sin toxicidad. |
| 0:30 | La barra de direcciones y `/api/v1/health` de la API | "Está desplegada en internet: frontend en Netlify, backend en Render, base de datos en Neon." Muestra `"database":"ok"`. |
| 1:00 | **Inicio de sesión** (`login.html`): cerrar sesión y entrar con Auth0 | Autenticación con Auth0 y JWT; el backend verifica el token en cada petición. |
| 2:00 | **Crear (C):** crear una sala con la vista previa | Formulario validado; se guarda en PostgreSQL. |
| 2:45 | **Consultar (R):** el feed con filtros, el % de compatibilidad y el detalle | Los datos vienen de la API REST; muestra un filtro por juego. |
| 3:15 | **Modificar (U):** editar la sala o aceptar una solicitud (con la segunda cuenta pidiendo unirse) | Flujo de solicitudes: pedir, aceptar o rechazar. |
| 4:00 | **Chat en vivo** entre las dos cuentas; un insulto oculto por el filtro Estricto | WebSockets en un microservicio aparte; el filtro lo configura cada usuario. |
| 5:00 | **Amigos y mensaje privado** entre las dos cuentas | Solicitud de amistad y chat privado en tiempo real. |
| 5:45 | **Reseña y nivel de honor** en el historial; reportar a alguien | Reputación y moderación. |
| 6:15 | **Panel de moderación** (cuenta administradora): resolver un reporte | Evidencia del chat; reglas automáticas. |
| 6:45 | **Eliminar (D):** cancelar una sala o quitar a un amigo | Completa el CRUD. |
| 7:00 | Cambiar el idioma a inglés y mostrar el teléfono o la vista móvil | Interfaz bilingüe y responsiva. |
| 7:30 | Repositorio en GitHub y los PDF | Código, documentación técnica, manual y plan de pruebas. Cierre. |

## Consejos

- Si el servidor tarda en responder, di "el plan gratuito se duerme" y espera; no cortes. Edita después si hace falta.
- No muestres contraseñas, códigos de recuperación ni la cadena de conexión de Neon.
- Haz un ensayo corto sin grabar. Es mejor un video de 7 minutos limpio que uno de 10 con tropiezos.
- Sube el video a Google Drive, YouTube (no listado) o la plataforma que pida la profesora, y revisa que el enlace abra sin iniciar sesión.
