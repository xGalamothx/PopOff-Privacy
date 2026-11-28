# PopOff — Privacy Policy / Política de privacidad

**Last updated / Última actualización:** 28 November 2026 / 28 de noviembre de 2026  
**Product / Producto:** PopOff browser extension, version 1.3.14  
**Developer / Desarrollador:** Carlos Arredondo

---

## English

### 1. What PopOff does

PopOff helps protect browsing by blocking unwanted pop-up windows, forced redirects, script-opened tabs, unwanted network requests, and overlays that interfere with clicks.

To provide these features, the extension processes website addresses, navigation events, and page/frame context locally in the browser. This processing is necessary to decide what should be blocked. Browsing activity is not sent to the developer.

### 2. Information processed and stored

Depending on the features enabled, PopOff processes:

- Website URLs and navigation signals needed to identify pop-ups, redirects, frames, and requests.
- Extension settings and personal allowlists/blocklists.
- Public list packages downloaded by the list updater.
- The local blocking log, if the user enables that feature.
- Temporary tab and navigation state used while protection is operating.

Settings, personal lists, downloaded packages, and the blocking log are stored in the browser's local extension storage. Temporary navigation state is kept in session storage.

By default, query parameters (the part after ?) and URL fragments (the part after #) are removed before a URL is saved in the log. If the user explicitly enables **Save the full URL in the log**, the full URL may be stored locally, subject to the extension's internal length limit. Full URLs can contain sensitive information, such as search terms, session identifiers, or other values placed in a URL by a website. The user should enable this option only if they understand that risk.

The user can disable or clear the local blocking log. PopOff applies internal limits to the log; it is not uploaded to a PopOff server.

### 3. Permissions and website access

PopOff uses the following browser permissions for its user-facing features:

- **storage** — saves settings, personal lists, downloaded list packages, and the local blocking log.
- **activeTab** — provides temporary access to the current tab after the user invokes the extension.
- **webNavigation** — observes navigation events needed to identify unwanted redirects and script-opened tabs.
- **declarativeNetRequest** — applies network-blocking rules.
- **alarms** — schedules checks for public list updates.
- **Optional scripting and optional HTTP/HTTPS site access** — requested only when the user chooses to activate website protection. They allow PopOff to register content scripts that are already included in the extension package. The user can revoke this access in the browser's extension settings.
- **Optional contentSettings** — requested only if the user enables the optional native popup/notification blocking feature on a compatible browser.

PopOff does not register its website content scripts before the user grants the optional website access. The scripts are packaged with the extension. PopOff does not download or execute remote JavaScript.

### 4. Data sharing and network requests

PopOff does not send browsing history, page URLs, personal lists, extension settings, or the blocking log to the developer. It does not include analytics, advertising, or telemetry, and it does not sell user data.

The list updater makes HTTPS GET requests to the public GitHub repository at raw.githubusercontent.com/xGalamothx/popoff-lists to retrieve a public index and list packages. GitHub may receive ordinary connection information needed to serve those requests, such as the user's IP address, request time, and standard HTTP metadata.

These update requests do not include browsing history, visited page URLs, personal lists, extension settings, or blocking-log contents. Downloaded packages are checked for format, size, SHA-256 integrity, and publisher signature before they are applied.

The extension also contains links to project resources and Ko-fi. Those third-party websites are opened only when the user clicks the relevant link. Their own privacy policies then apply.

### 5. User controls and retention

The user can turn protection off, revoke optional website access in the browser's extension settings, disable or clear the local blocking log, and enable or disable full-URL logging.

Settings, personal lists, downloaded list packages, and the blocking log remain in local browser extension storage and are not synchronized to a PopOff server. The user can clear the log or remove the extension and its locally stored data. Temporary navigation state is kept in session storage and is used only for protection decisions.

### 6. Changes and contact

This policy may be updated if PopOff's features or data practices change. The latest version will be published on this page.

For privacy questions or requests, contact the PopOff project through the [PopOff Community issue tracker](https://github.com/xGalamothx/PopOff-Community/issues).

---

## Español

### 1. Qué hace PopOff

PopOff ayuda a proteger la navegación bloqueando ventanas emergentes no deseadas, redirecciones forzadas, pestañas abiertas mediante scripts, solicitudes de red no deseadas y capas que interfieren con los clics.

Para ofrecer estas funciones, la extensión procesa localmente en el navegador direcciones web, eventos de navegación y el contexto de páginas y marcos. Este procesamiento es necesario para decidir qué debe bloquearse. La actividad de navegación no se envía al desarrollador.

### 2. Información procesada y almacenada

Según las funciones activadas, PopOff procesa:

- Direcciones URL y señales de navegación necesarias para identificar ventanas emergentes, redirecciones, marcos y solicitudes.
- Ajustes de la extensión y listas blancas/negras personales.
- Paquetes de listas públicas descargados por el actualizador.
- El registro local de bloqueos, si el usuario activa esa función.
- Estado temporal de pestañas y navegación utilizado mientras funciona la protección.

Los ajustes, las listas personales, los paquetes descargados y el registro de bloqueos se guardan en el almacenamiento local de la extensión del navegador. El estado temporal de navegación se conserva en el almacenamiento de sesión.

De forma predeterminada, se eliminan los parámetros de consulta (la parte posterior a ?) y los fragmentos de URL (la parte posterior a #) antes de guardar una dirección en el registro. Si el usuario activa expresamente **Guardar la URL completa en el registro**, la dirección completa puede almacenarse localmente, sujeta al límite interno de longitud de la extensión. Las URL completas pueden contener información sensible, como términos de búsqueda, identificadores de sesión u otros valores incluidos en una dirección por un sitio web. El usuario solo debería activar esta opción si comprende ese riesgo.

El usuario puede desactivar o vaciar el registro local de bloqueos. PopOff aplica límites internos al registro; este no se carga a un servidor de PopOff.

### 3. Permisos y acceso a sitios web

PopOff utiliza los siguientes permisos del navegador para ofrecer sus funciones:

- **storage** — guarda ajustes, listas personales, paquetes de listas descargados y el registro local de bloqueos.
- **activeTab** — proporciona acceso temporal a la pestaña actual después de que el usuario abre la extensión.
- **webNavigation** — observa los eventos de navegación necesarios para identificar redirecciones no deseadas y pestañas abiertas mediante scripts.
- **declarativeNetRequest** — aplica reglas de bloqueo de solicitudes de red.
- **alarms** — programa comprobaciones de actualizaciones de listas públicas.
- **scripting y acceso HTTP/HTTPS opcionales** — solo se solicitan cuando el usuario decide activar la protección en sitios web. Permiten registrar scripts de contenido que ya están incluidos en el paquete de la extensión. El usuario puede revocar este acceso desde la configuración de extensiones del navegador.
- **contentSettings opcional** — solo se solicita si el usuario activa la función opcional de bloqueo nativo de ventanas emergentes/notificaciones en un navegador compatible.

PopOff no registra sus scripts de protección en sitios web antes de que el usuario conceda el acceso opcional. Los scripts vienen incluidos en la extensión. PopOff no descarga ni ejecuta JavaScript remoto.

### 4. Compartición de datos y solicitudes de red

PopOff no envía el historial de navegación, las direcciones de las páginas, las listas personales, los ajustes de la extensión ni el registro de bloqueos al desarrollador. No incluye analítica, publicidad ni telemetría, y no vende datos de los usuarios.

El actualizador de listas realiza solicitudes HTTPS GET al repositorio público de GitHub en raw.githubusercontent.com/xGalamothx/popoff-lists para obtener un índice público y paquetes de listas. GitHub puede recibir información normal de conexión necesaria para atender esas solicitudes, como la dirección IP del usuario, la hora de la solicitud y metadatos HTTP estándar.

Estas solicitudes de actualización no incluyen el historial de navegación, las direcciones visitadas, las listas personales, los ajustes de la extensión ni el contenido del registro de bloqueos. Antes de aplicarlos, los paquetes descargados se comprueban en cuanto a formato, tamaño, integridad SHA-256 y firma del publicador.

La extensión también contiene enlaces a recursos del proyecto y a Ko-fi. Esos sitios de terceros solo se abren cuando el usuario pulsa el enlace correspondiente. A partir de ese momento se aplican sus propias políticas de privacidad.

### 5. Controles del usuario y conservación

El usuario puede desactivar la protección, revocar el acceso opcional a sitios web desde la configuración de extensiones del navegador, desactivar o vaciar el registro local y activar o desactivar el registro de URL completas.

Los ajustes, las listas personales, los paquetes descargados y el registro de bloqueos permanecen en el almacenamiento local de la extensión del navegador y no se sincronizan con un servidor de PopOff. El usuario puede vaciar el registro o eliminar la extensión y sus datos almacenados localmente. El estado temporal de navegación se conserva en el almacenamiento de sesión y se utiliza únicamente para tomar decisiones de protección.

### 6. Cambios y contacto

Esta política puede actualizarse si cambian las funciones o las prácticas de datos de PopOff. La versión más reciente se publicará en esta página.

Para preguntas o solicitudes relacionadas con la privacidad, contacta al proyecto PopOff mediante el [sistema de incidencias de PopOff Community](https://github.com/xGalamothx/PopOff-Community/issues).
