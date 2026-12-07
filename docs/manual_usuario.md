# Manual de usuario

SquadFinder LFG te ayuda a encontrar compañeros para jugar. Entra en <https://squadfinder-lfg.netlify.app>.

> La primera visita puede tardar cerca de 1 minuto, porque el servidor gratuito se "duerme" cuando nadie lo usa. Si aparece un aviso rojo de conexión, espera un momento y recarga la página.

## 1. Crear tu cuenta

1. En `login.html` elige **Crear cuenta** y regístrate con tu correo o con Google (el inicio de sesión lo maneja Auth0).
2. Vuelves al sitio y se abre el **onboarding**: elige tu región, los juegos que juegas, tus géneros favoritos, el idioma en que hablas y escribes (español, inglés o ambos) y un nombre de usuario.
3. Si tu juego no está en la lista, usa **Sugerir un juego**: un administrador lo revisa y, si lo aprueba, aparece para todos.

Para volver a entrar, usa **Iniciar sesión**. Para salir, el menú de tu usuario (arriba a la derecha) → **Cerrar sesión**.

## 2. Encontrar una sala

En la página principal (`index.html`) ves las **salas abiertas**. Filtra por juego, plataforma, región, idioma y tipo de partida (casual o competitiva). Cada sala muestra un **% de compatibilidad** contigo.

1. Abre una sala para ver sus detalles y a sus integrantes.
2. Pulsa **Pedir unirme** (puedes escribir un mensaje al anfitrión).
3. Cuando el anfitrión te acepte, ya eres parte de la sala y puedes entrar a su chat. Si cambias de idea, puedes retirar tu solicitud.

## 3. Crear una sala

1. Pulsa **Crear búsqueda**.
2. Escribe un título y una descripción, elige el juego (de los que tienes en tu perfil), el número de jugadores, el tipo de partida (en competitiva, el rango mínimo), las plataformas (varias solo si el juego tiene crossplay), el idioma y si exiges micrófono.
3. Revisa la **vista previa** y publica.

Como anfitrión, en el detalle de tu sala puedes **aceptar o rechazar solicitudes**, **empezar** la partida, **terminarla** o **cancelar** la sala.

## 4. Chat de la sala

Los integrantes de una sala hablan en tiempo real en `chat_sala.html`. Verás quién está conectado y su nivel.

**Filtro anti-toxicidad:** cada persona elige cuánto quiere ver en su perfil.

| Nivel | Qué ocurre |
|---|---|
| Estricto | Se ocultan los mensajes ofensivos leves y graves |
| Medio | Se ocultan solo los graves |
| Apagado | Se ve todo |

El mensaje se guarda una vez y cada receptor lo ve según su propio filtro.

## 5. Amigos y mensajes privados

El botón 💬 abre el panel de amigos, al estilo Discord.

- **Buscar jugadores** por nombre de usuario y enviar una **solicitud de amistad**.
- Aceptar o rechazar las solicitudes que recibes. Puedes eliminar a un amigo en cualquier momento.
- **Mensajes privados** en tiempo real, solo entre amigos. Un contador te avisa de los mensajes sin leer.

## 6. Reseñas y nivel de honor

Al terminar una partida, en `historial_partidas.html` puedes **calificar** a tus compañeros (de 1 a 5 estrellas, con una etiqueta y un comentario). Las buenas reseñas dan experiencia (XP) y suben el **nivel de honor del 1 al 10**. Las sanciones quitan niveles; en el nivel 0 la cuenta es 🐣 *Rookie*. Puedes editar o borrar tus reseñas.

## 7. Reportar y bloquear

En el historial, junto a cada compañero:

- **Reportar:** elige el motivo (chat tóxico, acoso, abandono o sabotaje, trampas u otro) y explica lo que pasó (mínimo 10 caracteres). Si fue por el chat, el reporte incluye automáticamente cuántos mensajes marcó el filtro. Un administrador lo revisa y puede descartarlo, advertir, suspender o eliminar la cuenta. En **Mis reportes** ves en qué quedaron.
- **Lista negra:** dejas de ver las salas de esa persona. No es una sanción y solo tú sabes que la bloqueaste.

## 8. Tu perfil

En **Configurar perfil** cambias tu región, juegos, géneros, idiomas, avatar y el nivel de tu filtro de toxicidad. También puedes escribir tus cuentas de Discord, Steam, Twitch y Kick para que otros las vean (no se verifican). Los demás ven tu perfil público en `usuario.html`.

Puedes cambiar el idioma de la interfaz entre **español** e **inglés** desde el menú de tu usuario.

**Eliminar mi cuenta** borra tu perfil y tus datos de la base de datos de la aplicación.

## 9. Para administradores

Los administradores ven **🛡️ Moderación** en el menú (`admin_reportes.html`):

- **Pendientes y Resueltos:** reportes con la evidencia del chat. Se puede descartar, advertir, personalizar la sanción (días de suspensión y niveles a quitar) o eliminar la cuenta, y levantar una sanción después.
- **Reglas automáticas:** por defecto, 3 advertencias eliminan la cuenta; el administrador puede cambiar el límite y las sanciones.
- **Juegos sugeridos:** aprobar (se agrega al catálogo) o rechazar.

## Problemas comunes

| Síntoma | Qué hacer |
|---|---|
| Aviso rojo "No se pudo conectar con el servidor" | Espera 1 minuto (el servidor está despertando) y recarga con `Ctrl+Shift+R` |
| Veo una versión vieja de la página | `Ctrl+Shift+R` |
| Mi cuenta está suspendida | La pantalla de inicio indica hasta cuándo |
| El chat no conecta | Recarga la página; si persiste, espera a que el servidor despierte |
