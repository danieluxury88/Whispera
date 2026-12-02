# Privacy / Privacidad

Last verified: 2026-12-02

## Transcription engine / Motor de transcripción

Whispera has two engines, chosen in setup or in Settings › Transcription.
**Local** runs the model on this computer: audio is never sent anywhere, and it works offline.
**Groq** sends audio and active dictionary hints to Groq over HTTPS with your own key, as described below.
Local models are downloaded once from Hugging Face (pinned revisions, verified with SHA-256) into
`%USERPROFILE%.whisperadesktopmodels`. The 1.2 MB Silero speech detector is downloaded the same way
and runs on this computer for both engines: audio it hears no speech in is not transcribed or sent.
Video speech and imported non-WAV files still use Groq.

Whispera tiene dos motores, elegidos en la guía o en Configuración › Transcripción.
**Local** corre el modelo en esta computadora: el audio no se envía a ningún lado y funciona sin internet.
**Groq** envía audio y vocabulario activo a Groq por HTTPS con tu propia clave, como se detalla abajo.
Los modelos locales se descargan una vez desde Hugging Face (revisiones fijas, verificadas con SHA-256) en
`%USERPROFILE%.whisperadesktopmodels`. El detector de voz Silero (1,2 MB) se descarga igual y corre en
esta computadora con los dos motores: el audio en el que no detecta voz no se transcribe ni se envía.
La voz de los videos y los archivos importados que no son WAV siguen usando Groq.

## English

Whispera captures the default microphone when you start recording. Audio is written to local disk for
recovery. With the Groq engine, when you request transcription, audio and active dictionary hints are sent to Groq over HTTPS.
With incremental transcription enabled, completed portions are sent while recording continues.
Cancellation cannot retract portions already sent. Importing sends the selected audio. No audio is sent during the API key check.
Transcripts are stored locally and may be copied/pasted according to your preferences.
The Windows foreground window/control is remembered for paste; this is not a browser-tab integration.

Your Groq key is in Windows Credential Manager (`Whispera.Desktop.Preview`, account `groq`). The application
does not include a shared key. Provider billing, retention and terms are controlled by your Groq account.
Read https://console.groq.com/docs/your-data before using sensitive audio.

Local data: `%APPDATA%\app.whispera.desktop.preview`. Completed/cancelled audio and eligible history older than
48 hours are cleaned hourly when dictation is idle. Pending recordings, settings and dictionary are preserved.
Capture references imported from the other installation continue pointing to its original files.
Uninstalling should not be treated as erasing personal data.
To erase all local data, quit from the tray, back up anything needed, remove that app-data directory and
remove the matching Windows credential. Disable startup in setup before uninstalling.
No automatic update service or Whispera analytics is enabled.

## Español

Whispera captura el micrófono predeterminado al iniciar una grabación y guarda audio en disco para
recuperarlo. Con el motor Groq, al transcribir envía audio y vocabulario activo a Groq por HTTPS. Importar envía el archivo
elegido. Con transcripción anticipada activa, se envían fragmentos mientras seguís grabando;
cancelar no puede retirar fragmentos ya enviados. La comprobación de clave no envía audio.
Historial y texto permanecen localmente.

La clave es personal y se guarda en Windows Credential Manager (`Whispera.Desktop.Preview`, usuario `groq`).
No se distribuye una clave compartida. Revisá las condiciones y retención de Groq antes de usar audio sensible.

Los datos están en `%APPDATA%\app.whispera.desktop.preview`. Cada hora, sin dictado activo, se limpian
audios completados/cancelados e historial elegible de más de 48 horas; se conservan grabaciones pendientes,
configuración y diccionario. Las capturas importadas siguen en sus rutas originales.
Desinstalar no garantiza borrarlos. Para borrar todo, salí desde la
bandeja, respaldá lo necesario, eliminá esa carpeta y la credencial correspondiente de Windows.
Desactivá el inicio automático desde la guía antes de desinstalar. Sin analíticas ni actualizador automático.

## Clipboard Library / Biblioteca

The library monitors supported Windows clipboard changes and stores history locally in SQLite.
It also records Whispera screenshots and finished screen videos. Nothing in this history is
uploaded to Groq by the library. History is not encrypted. Incognito pauses collection; default
retention is 48 hours and 250 unpinned items. Pins bypass automatic history expiration.
External files are referenced, not deleted by Clear. Owned clipboard PNGs are cleaned hourly.
Known exclusion formats and recognizable API keys are skipped, but not all secrets can be detected.

La biblioteca vigila cambios del portapapeles y guarda texto, links, imágenes y referencias a archivos
localmente. También recibe capturas y videos de Whispera. No envía ese historial a Groq.
No está cifrado: usá incógnito para contenido sensible. Borrar elementos no borra archivos externos.
La detección de secretos es limitada y no reemplaza el cuidado al copiar contraseñas.
Ver detalles y límites en LIBRARY-INTEGRATION.md.

## Local reading / Lectura local

The experimental fork's Windows reader speaks pasted or edited text with an installed desktop voice. It does not send text or audio to a provider; only voice and speed preferences are saved locally. See [fork behavior and limits](fork/READ-ALOUD.md).

El lector de Windows del fork experimental lee texto pegado o editado con una voz instalada. No envía texto ni audio a proveedores; solo guarda localmente las preferencias de voz y velocidad. Consultá [diferencias y límites del fork](fork/READ-ALOUD.md).

## AI usage / Uso de IA

The experimental Windows fork can read ChatGPT/Codex rate limits through the installed Codex app-server. It sends only the local `account/rateLimits/read` request, creates no conversation or inference request, copies no credentials, and keeps the returned quota data in memory.

Claude Code reporting is opt-in. When you connect it, Whispera adds a `statusLine` to Claude Code settings and saves a backup. Claude Code sends the status-line input to a local helper, which retains only quota percentages, reset times, optional gateway spend values, and receive time under `%APPDATA%\app.whispera.desktop.preview\ai-usage`. It discards transcripts, prompts, model details, session identifiers and paths. The helper makes no network requests. The optional WSL connector also writes the Claude settings in that WSL distribution and stores permission-restricted backups. Disconnecting restores the prior status line when it has not been changed outside Whispera; unrelated settings remain. No quota history is uploaded to Whispera. See [AI usage details](fork/AI-USAGE.md) and [WSL connector instructions](../scripts/README-connect-claude-wsl.md).

La versión experimental para Windows puede leer las cuotas de ChatGPT/Codex mediante el app-server de Codex instalado. Envía solo la solicitud local `account/rateLimits/read`: no crea conversaciones ni solicitudes de inferencia, no copia credenciales y mantiene las cuotas en memoria.

La conexión con Claude Code es opcional. Al conectarla, Whispera agrega `statusLine` a la configuración de Claude Code y guarda una copia de respaldo. Claude Code pasa los datos de esa barra a un ayudante local, que conserva solo porcentajes de cuotas, reinicios, gasto opcional de un gateway y hora de recepción en `%APPDATA%\app.whispera.desktop.preview\ai-usage`. Descarta transcripciones, indicaciones, modelos, identificadores de sesión y rutas. El ayudante no hace solicitudes de red. El conector opcional de WSL también cambia la configuración de Claude en esa distribución y guarda respaldos con permisos restringidos. Al desconectar, restaura la barra anterior si no se modificó fuera de Whispera; conserva los otros ajustes. Whispera no sube un historial de cuotas. Consultá [detalles del uso de IA](fork/AI-USAGE.md) y [la guía del conector WSL](../scripts/README-connect-claude-wsl.md).

## Video speech / Voz en videos

With video transcription enabled and microphone audio selected, recorded microphone
audio is sent to Groq after stopping. The video images are not sent. Transcription
uses your key, language, model and dictionary; completed segments are checkpointed
for retry. A local `.transcript.txt` can accompany the MP4 in copy/drag operations.
Disable this feature in Clipboard settings before recording sensitive material.

Con transcripción de videos activa y micrófono seleccionado, la voz se envía a Groq
al terminar. No se envían las imágenes del video. Se usa tu clave, idioma, modelo y
diccionario; los fragmentos completados se conservan para reintentar sin repetirlos.
Un `.transcript.txt` local puede acompañar al MP4 al copiar/arrastrar. Desactivá la
opción en Portapapeles antes de grabar contenido sensible.
