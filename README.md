<p align="center">
  <img src="logo/whatsapp-espejo-vista_previa.jpeg" alt="WhatsApp Espejo: 100% gratis, sin anuncios" width="100%">
</p>

<h1 align="center">WhatsApp Espejo</h1>

<p align="center">
  <b>WhatsApp Web con aspecto de app móvil en Android.</b><br>
  Gratis, sin anuncios, sin rastreadores y de uso personal.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Android-5.0%2B-25D366?style=for-the-badge&logo=android&logoColor=white" alt="Android 5.0 o superior">
  <img src="https://img.shields.io/badge/Versi%C3%B3n-1.8-008069?style=for-the-badge" alt="Versión 1.8">
  <img src="https://img.shields.io/badge/Anuncios-0-25D366?style=for-the-badge" alt="Sin anuncios">
</p>

<p align="center">
  <a href="https://github.com/awsv-dev/whatsapp-espejo/releases/latest">
    <img src="https://img.shields.io/badge/Descargar%20APK-Releases-25D366?style=for-the-badge&logo=github&logoColor=white" alt="Descargar APK">
  </a>
</p>

---

## ✨ Qué es

WhatsApp Espejo abre WhatsApp Web en una app Android con diseño de teléfono:
lista de chats a pantalla completa, conversaciones con botón atrás y barra inferior
con Chats, Llamadas, Estados, Canales, Comunidades, Multimedia y tu perfil.

- **100% gratis y sin anuncios.** No hay SDKs de publicidad ni analítica.
- **Sin rastreadores ni servidor propio.** Tus datos quedan solo en tu teléfono.
- **Varias sesiones.** Cada cuenta usa un perfil aislado de WebView.
- **Tema claro, oscuro o automático.**
- **Actualizaciones dentro de la app.**

## 📦 Descargar e instalar

1. Descarga el APK más reciente desde **[Releases](https://github.com/awsv-dev/whatsapp-espejo/releases/latest)**.
2. Ábrelo y permite **"instalar apps desconocidas"** cuando Android lo pida.
   Si Play Protect avisa, toca **"Instalar de todos modos"**.
3. Abre la app y escanea el **código QR** con WhatsApp:
   WhatsApp › Ajustes › Dispositivos vinculados › Vincular un dispositivo.
4. Para tener otra cuenta, toca el avatar de arriba a la derecha › **Nueva sesión**.

> Requiere Android 5.0 (Lollipop) o superior.

## 🚀 Novedades de la versión 1.8

- **Avisos de mensajes nuevos:** interruptor en **Ajustes de la app › Notificaciones**.
  Muestra una notificación local con el remitente y la vista previa cuando llega un
  mensaje. Incluye una explicación del consumo de batería y datos antes de activarlo.
- **Servicio en segundo plano:** mientras los avisos están activados, la app mantiene
  la sesión abierta con un aviso fijo para vigilar mensajes nuevos.
- **Canales arreglados:** al entrar a un canal ya se abre a pantalla completa y sin
  parpadeo.
- **Notas de voz:** el reproductor flotante de una nota de voz queda por encima de la
  barra inferior y ya no se esconde detrás.

> Los avisos son locales: no son notificaciones push oficiales de WhatsApp. Funcionan
> mientras el servicio de vigilancia sigue activo y consumen más batería y datos,
> sobre todo con la pantalla apagada. Dejan de llegar si cierras la app desde Recientes
> o si Android detiene el servicio.

## 🔐 Permisos

| Permiso | Para qué se usa |
|---|---|
| Internet y estado de red | Cargar WhatsApp Web y avisar de actualizaciones. |
| Micrófono | Grabar notas de voz. Se pide al usarlo. |
| Cámara | Tomar fotos y videos desde el chat. Se pide al usarlo. |
| Audio (MODIFY_AUDIO_SETTINGS) | Audio de WebView para notas de voz. |
| Notificaciones (Android 13+) | Mostrar avisos de mensajes nuevos. Solo se pide al activarlos. |
| Servicio en primer plano | Mantener la vigilancia de mensajes en segundo plano mientras los avisos están activados. |
| Almacenamiento (Android 9 o menos) | Guardar archivos descargados en Descargas. |

Micrófono y cámara se pueden activar o revisar en **Ajustes de la app › Permisos**.

## ❤️ Apoyar el proyecto

WhatsApp Espejo es gratuito y sin anuncios. Si te resulta útil, puedes apoyarlo con
una donación voluntaria:

[![Donar con PayPal](https://img.shields.io/badge/Donar-PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/donate/?hosted_button_id=8A7HCU8H5ZXYE)

## 📝 Notas

- Los avisos de mensajes son locales y opcionales (Ajustes › Notificaciones). No son
  notificaciones push oficiales de WhatsApp y no hay avisos con la app cerrada.
- Para actualizar, instala el APK nuevo encima del actual: **no se pierden las sesiones**.
- La app avisa al abrir si hay una versión nueva. También puedes revisar en
  **Ajustes de la app › Buscar actualización**.
- **No es una app oficial de WhatsApp.** No está afiliada a WhatsApp LLC ni a Meta.
  WhatsApp es una marca de sus respectivos dueños. Uso personal.
- En este repositorio solo se publican el APK y esta página de descarga; el código
  fuente no se distribuye.
