<p align="center">
  <img src="logo/whatsapp-espejo-vista_previa.jpeg" alt="WhatsApp Espejo: 100% gratis, sin anuncios" width="100%">
</p>

# WhatsApp Espejo

Espejo de WhatsApp Web para Android, de uso personal y sin anuncios.
Muestra WhatsApp Web con aspecto de app móvil: lista de chats a ancho completo,
conversación a pantalla completa con botón atrás y barra inferior con las secciones
de WhatsApp (Chats, Llamadas, Estados, Canales, Comunidades, Multimedia y Tu perfil).

- **Sin anuncios ni rastreadores.** No hay SDKs de publicidad ni analítica. La app no
  tiene servidor propio ni envía datos a ningún lado.
- **Varias sesiones.** Cada sesión usa un perfil de WebView aislado (cookies,
  almacenamiento y caché separados). Puedes tener varias cuentas de WhatsApp a la vez.
- **Retrocompatible.** `minSdk 21` (Android 5.0 Lollipop o superior).
- **Modo claro y oscuro.** Sigue el tema del sistema o se fuerza desde Ajustes de la app.
- **Aspecto de app real.** Colores y estilo de WhatsApp, barra inferior, avatar de
  sesión, botón atrás en cada conversación. El avatar de cada sesión usa por defecto
  la foto de perfil de esa cuenta en WhatsApp; en las opciones de la sesión puedes
  cambiarlo por una imagen del teléfono o volver a la foto de la sesión.
- **Teclado y paneles.** El cuadro de mensaje queda encima del teclado. Abrir los
  adjuntos, emojis o stickers no abre el teclado solo. Las ventanas emergentes
  (encuestas, avisos, confirmaciones) se ajustan al ancho de la pantalla. La opción
  **Cámara** de los adjuntos abre la vista de cámara de WhatsApp Web a pantalla
  completa, con vista previa, botón para tomar la foto, botón para cambiar entre la
  cámara delantera y trasera y botón para grabar video (máximo 60 s). Al terminar la
  grabación se abre la vista previa de WhatsApp para añadir un comentario y enviar,
  o descartar y volver al chat.
- **Avisos de mensajes (opcional).** En Ajustes de la app hay un interruptor para
  activar/desactivar avisos locales de mensajes nuevos, con explicación del consumo de
  batería y datos. Requiere Android 13+ permiso de notificaciones. No son notificaciones
  push oficiales de WhatsApp.
- **Canales y notas de voz.** Los canales abren a pantalla completa sin parpadeo y el
  reproductor flotante de notas de voz queda por encima de la barra inferior.
- **Perfil de contactos y grupos.** Al tocar la cabecera de un chat, la información
  del contacto o del grupo se abre a pantalla completa y se cierra con la flecha de
  atrás.
- **Chats restringidos.** La lista de chats restringidos y sus conversaciones abren
  normal; al tocar un chat restringido ya no se cierra la lista ni la app.
- **Márgenes de los chats.** En pantallas de teléfono (hasta 600 px de ancho) los
  mensajes aprovechan todo el ancho con márgenes pequeños, la cabecera deja ver el
  nombre completo y las notas de voz ya no se salen por los lados. Se adapta a
  distintas resoluciones (probado en 320, 360, 384 y 448 dp).
- **Estados.** Crear un estado de texto abre un editor a pantalla completa. En el visor,
  las barritas de progreso quedan dentro del ancho, las respuestas rápidas y la reacción
  no se traslapan y el aviso de empresa se muestra arriba de los botones.
- **Cabecera y cuentas de negocio.** La barra superior muestra el nombre de la sesión
  en lugar de "WhatsApp". En cuentas de negocio, las secciones de anuncios y el perfil
  se ajustan al ancho de la pantalla.

APK listo para instalar: `dist/WhatsAppEspejo-1.13.apk`.

## Uso

1. Copia el APK al teléfono e instálalo (permite "instalar apps desconocidas").
2. Al abrir la app se crea la sesión "Cuenta 1" y se carga WhatsApp Web.
3. Escanea el código QR con WhatsApp en tu teléfono:
   WhatsApp › Ajustes › Dispositivos vinculados › Vincular un dispositivo.
4. La barra inferior abre las secciones de WhatsApp Web. En una conversación, la
   flecha de arriba a la izquierda (o la tecla atrás del sistema) vuelve a la lista.
5. Toca el círculo con iniciales arriba a la derecha para ver **Sesiones**: abrir otra
   cuenta, crear una nueva, renombrar o cerrar sesión.
6. El menú ⋮ de arriba tiene **Ajustes de la app**: recargar, borrar datos de la sesión,
   abrir en el navegador, tema (Sistema / Claro / Oscuro), permisos de micrófono y
   cámara, interruptor de avisos de mensajes nuevos y Acerca de.
7. En **Sesiones**, el menú de cada sesión permite elegir entre la foto de perfil de
   WhatsApp de esa cuenta (opción por defecto) o una imagen del teléfono.

## Cómo funciona

- `MainActivity.kt`: una `WebView` por sesión, viva mientras la app está abierta. Solo la
  sesión activa se muestra.
- **Sesiones aisladas**: se usa la API de perfiles de AndroidX WebKit
  (`ProfileStore.getOrCreateProfile` + `WebViewCompat.setProfile`), disponible cuando
  Android System WebView soporta `MULTI_PROFILE` (WebView 108 o más reciente). En
  equipos con un WebView que no lo soporta, la app funciona con una sola sesión y lo avisa.
- **Aspecto móvil**: en cada carga de `web.whatsapp.com` se inyectan
  `assets/whatsapp_mobile.css` y `assets/whatsapp_mobile.js`. El script convierte la
  raíz de dos columnas de WhatsApp Web en dos pantallas (lista | conversación), pasa
  el riel lateral a barra inferior, oculta el botón de Meta AI y añade el botón atrás.
  Los cajones de WhatsApp (Llamadas, Estados, Canales, Comunidades, Nuevo chat, perfil)
  se muestran a pantalla completa. La página de login (QR) se ajusta con zoom para que
  quepa completa en el ancho del teléfono.
- **User-Agent de escritorio** armado con la versión real de Chrome del WebView, para
  que WhatsApp Web cargue la versión completa.
- **Permisos**: INTERNET, ACCESS_NETWORK_STATE, RECORD_AUDIO (notas de voz), CAMERA
  (fotos y videos desde el chat), MODIFY_AUDIO_SETTINGS (audio de WebView),
  POST_NOTIFICATIONS (avisos de mensajes nuevos, Android 13+), FOREGROUND_SERVICE y
  FOREGROUND_SERVICE_SPECIAL_USE (servicio de vigilancia en segundo plano) y
  WRITE_EXTERNAL_STORAGE solo hasta Android 9 (para descargar archivos a Descargas).
  Micrófono y cámara se piden al usarlos y también se pueden activar desde Ajustes de
  la app. Nada más.
- **Enlaces externos** se abren en el navegador (o en la app que corresponda).
- **Adjuntos**: usa el selector de archivos de Android. **Descargas**: las descargas
  HTTP/HTTPS se guardan con DownloadManager; los archivos que WhatsApp Web entrega como
  `blob:` no se pueden descargar desde el espejo.
- **Tema**: los colores de la interfaz propia están en `values` (claro) y
  `values-night` (oscuro). El contenido de WhatsApp Web sigue el tema de la app
  (prefers-color-scheme) cuando WhatsApp Web está en "Sistema".

## Notificaciones y segundo plano

La app puede avisar de mensajes nuevos con **notificaciones locales**. No son
notificaciones push oficiales de WhatsApp: se generan dentro de la app a partir de la
sesión de WhatsApp Web que sigue abierta en segundo plano.

- **Interruptor en Ajustes de la app** (sección NOTIFICACIONES): *Avisos de mensajes
  nuevos*. Empieza desactivado. Al activarlo se muestra una confirmación con la
  explicación de consumo de batería y datos.
- **Cómo funciona:** al activarlo, la app inicia un servicio en primer plano con un
  aviso fijo («Vigilando mensajes nuevos») y mantiene el WebView de la sesión activa.
  Un script revisa la lista de chats cada 1,5 s; cuando un chat pasa a tener mensajes sin
  leer, envía el remitente y la vista previa a Android y se muestra una notificación
  (canal «Mensajes nuevos», con sonido y vibración del sistema).
- **Consumo:** mantiene la conexión y el WebView despiertos, así que gasta más batería
  y datos móviles que con los avisos desactivados, sobre todo con la pantalla apagada.
- **Límites:** deja de vigilar si se cierra la app desde Recientes, si Android detiene
  el servicio o si se desactiva el interruptor. Algunos fabricantes suspenden el WebView
  en segundo plano; no hay garantía de entrega como en la app oficial.
- **Android 13 o superior:** pide el permiso de notificaciones (`POST_NOTIFICATIONS`).
  Si se deniega o bloquea, los avisos no se muestran y se puede abrir los ajustes de
  Android desde el aviso.
- **Tocar la notificación** abre la app. Al desactivar el interruptor se detiene el
  servicio y se borran los avisos de mensajes mostrados.

## Limitaciones conocidas

- Requiere conexión a internet y que WhatsApp Web cargue. Equipos muy antiguos con un
  WebView viejo pueden no soportar WhatsApp Web actual o los perfiles múltiples.
- La adaptación a una columna depende de la estructura actual de WhatsApp Web
  (`#side`, `#main`, `data-testid`). Si WhatsApp cambia esa estructura, puede volver a
  verse el diseño de escritorio; en ese caso hay que actualizar
  `assets/whatsapp_mobile.js/.css`.
- Los avisos de mensajes son locales y solo funcionan mientras el servicio de
  vigilancia sigue activo; no hay notificaciones push con la app cerrada.
- No es una app oficial de WhatsApp. No está afiliada a WhatsApp LLC ni a Meta.
  WhatsApp es una marca de sus respectivos dueños. Uso personal.

## Actualizaciones

La app comprueba al abrir si hay una versión nueva en GitHub Releases:
<https://github.com/awsv-dev/whatsapp-espejo/releases>

- Cada release debe tener una etiqueta con la versión (por ejemplo `v1.1`) y el APK
  adjunto como archivo `.apk`.
- Si la versión publicada es mayor que la instalada, la app ofrece **Descargar** y abre
  el APK en el navegador. Se instala encima del actual sin perder las sesiones.
- En Ajustes de la app hay una fila **Buscar actualización** para comprobarlo a mano.
- Para publicar una versión nueva: sube `versionCode` y `versionName` en
  `app/build.gradle.kts`, compila la release, crea la release en GitHub con la etiqueta
  `v<versionName>` y adjunta el APK. Debe firmarse con la misma clave para que la
  actualización se instale encima.

## Compilar

Requisitos: JDK 17+, Android SDK con plataforma 35 y build-tools 35 (Gradle 8.10.2).

```bash
gradle :app:assembleRelease
```

El APK queda en `app/build/outputs/apk/release/app-release.apk`.
La build de release se firma con la clave de debug local (`~/.android/debug.keystore`)
para poder actualizar la app instalada sin desinstalar. Para distribuirla o publicarla
habría que crear una clave propia y no versionar `local.properties`.

## Estructura

```
app/src/main/java/com/personal/espejowa/
  EspejoApp.kt        Tema guardado (sistema/claro/oscuro) al iniciar
  MainActivity.kt     Sesiones, WebViews, perfiles, ajustes, inyección, atrás
  MessageNotifications.kt  Canales, avisos de mensajes y servicio en segundo plano
  SessionStore.kt     Lista de sesiones en SharedPreferences (JSON)
app/src/main/assets/
  whatsapp_mobile.css Aspecto de app móvil (una columna, barra inferior, cajones)
  whatsapp_mobile.js  Lógica del adaptador y botón atrás
app/src/main/res/     Layouts, colores día/noche, temas, iconos, mipmaps
logo/                 Logo original (JPEG) y versiones vectoriales SVG
scripts/              Utilidades de desarrollo (logo, iconos, pruebas por DevTools)
```
