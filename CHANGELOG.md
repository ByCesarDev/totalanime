# Changelog — TotalAnime

Registro de lanzamientos públicos y hitos principales de **TotalAnime Mobile** y la plataforma **TotalAnime Web**.

---

## [v0.1.5-19.12.26] — 2026-12-19

Actualización de **Zona +18 independiente**, aislamiento integral por perfil y mejoras en reproductor, subtítulos y comentarios para **TotalAnime Mobile** (`v0.1.5-19.12.26`).

### Novedades y correcciones

- **Zona +18 independiente con identidad negro ciruela:** nuevo entorno privado con botón escudo en Inicio, teclado PIN de 4 dígitos, transición animada sincronizada con la hidratación del catálogo y aislamiento total en Inicio, Explorar, Simulcast, Mi lista, Historial, Detalles y Reproducción.
- **Pantalla dedicada en Ajustes (`/settings/adult-zone`):** configuración por perfil para confirmar la autodeclaración de mayoría de edad (`+18`), activar o desactivar la Zona +18 y crear, cambiar o recuperar el PIN de seguridad.
- **Seguridad y aislamiento de datos:** token de desbloqueo efímero solo en memoria vinculado a la sesión JWT y al perfil activo, claves de caché separadas por zona y migración de lecturas sensibles a endpoints autorizados de la API.
- **Reproductor, Subtítulos y Comentarios:** carga fiable de subtítulos externos VTT junto a pistas HLS, modal temático propio para opciones y eliminación de comentarios, spinner centrado adaptado al tema activo, ocultamiento de play/pause durante buffering y traducción completa en `ES / EN / PT`.

### Datos de compilación y verificación

- Versión: `0.1.5-19.12.26` · Build 11.
- Paquete: `com.bycesardev.totalanime`.
- Archivo: `TotalAnime-v0.1.5-19.12.26.apk` (`115,706,632` bytes).
- SHA-256: `80f935af2b18f42105debe44f9975cdf0dc5c4aadb3fb86a7779fff38287f457`.
- Firma digital: Release verificada (`fa0369de2335245cfad2c1dd590498c1a05aabb21fd7fedca0af614258c85797`).
- Verificación ejecutada: TypeScript `0` errores, `check:i18n` `0` errores (3 locales × 18 namespaces), Jest `70/70` suites (`443/443` tests aprobados).

---

## [v0.1.4-12.12.26] — 2026-12-12

Actualización de autenticación social (Google y Discord), 2FA TOTP nativo, Dispositivos de confianza y Centro de Seguridad para **TotalAnime Mobile** (`v0.1.4-12.12.26`).

### Novedades y correcciones

- **Inicio de sesión con Google y Discord (PKCE):** acceso rápido y vinculación o desvinculación segura de cuentas externas desde Configuración.
- **2FA TOTP nativo y Dispositivos de confianza:** configuración guiada con QR local y autenticadores de respaldo, más opción para recordar dispositivos personales (`7`, `30`, `90` días o **Sin vencimiento**) conservando 2FA estricto (`AAL2`) para acciones sensibles.
- **Centro de Seguridad completo y actualizaciones Markdown:** pantallas localizadas (ES / EN / PT) para sesiones activas, actividad de seguridad cronológica y recuperación de cuenta, además de notas de lanzamiento formateadas en Markdown dentro de las actualizaciones OTA.

### Datos de compilación y verificación

- Versión: `0.1.4-12.12.26` · Build 10.
- Paquete: `com.bycesardev.totalanime`.
- Archivo: `TotalAnime-v0.1.4-12.12.26.apk` (`115,463,936` bytes).
- SHA-256: `750a82bdd6535701178266c2bf1aedf6dda64486bffe7a18b002031989909059`.
- Firma digital: Release verificada (`fa0369de2335245cfad2c1dd590498c1a05aabb21fd7fedca0af614258c85797`).
- Verificación ejecutada: TypeScript `0` errores, `check:i18n` `0` errores (3 locales × 18 namespaces), Jest `69/69` suites (`437/437` tests aprobados).

---

## [v0.1.3-10.12.26] — 2026-12-10

Actualización de contabilización por reproducción efectiva (15 s) y cola offline persistente para **TotalAnime Mobile** (`v0.1.3-10.12.26`).

### Novedades y correcciones

- **Visualizaciones por reproducción efectiva:** entrar a la ficha de una serie ya no suma vistas artificiales; solo se contabiliza tras reproducir al menos **15 segundos efectivos** reales, con deduplicación compartida cada 24 horas entre Web y Mobile.
- **Cola offline resistente y sin límite de 200:** los episodios reproducidos sin internet se guardan en almacenamiento seguro con control de concurrencia (mutex) y se sincronizan automáticamente por lotes hasta vaciar la cola al recuperar conexión, cambiar de red o volver a abrir la app.
- **Integridad de sesión y origen:** si cambias de cuenta o perfil se detienen envíos pendientes de la identidad anterior y cada evento conserva su modalidad (`online`/`offline`) y fecha real (`occurredAt`).

### Datos de compilación y verificación

- Versión: `0.1.3-10.12.26` · Build 9.
- Paquete: `com.bycesardev.totalanime`.
- Archivo: `TotalAnime-v0.1.3-10.12.26.apk` (`115,216,184` bytes).
- SHA-256: `06838ba6029c694195a326cd5250a7b649aed902135e929e9cb50a08d5801f35`.
- Firma digital: Release verificada (`fa0369de2335245cfad2c1dd590498c1a05aabb21fd7fedca0af614258c85797`).
- Verificación ejecutada: TypeScript `0` errores, `check:i18n` `0` errores (3 locales × 18 namespaces), Jest `67/67` suites (`424/424` tests aprobados).

---

## [v0.1.3.1-9.12.26] — 2026-12-09

Actualización de paridad entre plataformas, ventana de 24h para «Nuevo episodio» y sincronización automática de Inicio para **TotalAnime Mobile** (`v0.1.3.1-9.12.26`).

### Novedades y correcciones

- **Continuidad entre temporadas en Seguir viendo:** corregida la lectura de temporadas (`series_seasons`) y unificado el consumo con el endpoint centralizado de la Web para mostrar el siguiente episodio disponible al terminar una temporada.
- **Ventana real de 24 horas para «Nuevo episodio»:** la etiqueta **«Nuevo episodio»** ahora se calcula estrictamente con la primera fecha de publicación (`published_at`) y expira automáticamente tras 24 horas aunque Inicio permanezca abierto, conservando la tarjeta del siguiente episodio pendiente.
- **Sincronización en vivo de Inicio:** **Últimos episodios**, **Seguir viendo**, el carrusel destacado y **Simulcast** se actualizan automáticamente mediante eventos en tiempo real al publicarse episodios nuevos, al recuperar la conexión o al regresar a primer plano.

### Datos de compilación y verificación

- Versión: `0.1.3.1-9.12.26` · Build 8.
- Paquete: `com.bycesardev.totalanime`.
- Archivo: `TotalAnime-v0.1.3.1-9.12.26.apk` (`115,196,180` bytes).
- SHA-256: `42d6290c21788077ce2f0181d238b3e679a04c3a3b5ff5905620fddf8f7a9bbf`.
- Firma digital: Release verificada (`fa0369de2335245cfad2c1dd590498c1a05aabb21fd7fedca0af614258c85797`).
- Verificación ejecutada: TypeScript `0` errores, `check:i18n` `0` errores (3 locales x 18 namespaces), Jest `66/66` suites (`418/418` tests aprobados).

---

## [v0.1.3-9.12.26] — 2026-12-09

Actualización de estabilidad de autenticación y soporte multidispositivo para **TotalAnime Mobile** (`v0.1.3-9.12.26`).

### Novedades y correcciones

- **Persistencia segura fragmentada:** almacenamiento dividido de la sesión para evitar pérdidas al cerrar la aplicación o reiniciar el teléfono dentro del límite de SecureStore.
- **Renovación automática por ciclo de vida (`AppState`):** reanuda automáticamente la actualización de acceso al regresar a TotalAnime Mobile desde segundo plano.
- **Coordinación de refresco (`refreshSessionSingleFlight`):** evita condiciones de carrera entre peticiones concurrentes y conserva la sesión ante caídas temporales de red sin cerrar la cuenta por error.
- **Cierre de sesión independiente (`scope: 'local'`):** cerrar sesión en TotalAnime Mobile desconecta únicamente ese dispositivo sin afectar tu sesión en TotalAnime Web u otros equipos.

### Datos de compilación y verificación

- Versión: `0.1.3-9.12.26` · Build 7.
- Paquete: `com.bycesardev.totalanime`.
- Archivo: `TotalAnime-v0.1.3-9.12.26.apk` (`115,166,568` bytes).
- SHA-256: `a781891367235874414446b15517b703f01ba9e142f88969dbe6baf7dd65c9bb`.
- Firma digital: Release verificada (`fa0369de2335245cfad2c1dd590498c1a05aabb21fd7fedca0af614258c85797`).
- Verificación ejecutada: TypeScript `0` errores, `check:i18n` `0` errores (3 locales × 18 namespaces), Jest `64/64` suites (`402/402` tests aprobados).

---

## [v0.1.2-6.12.26] — 2026-12-06

Actualización de internacionalización, recuperación de reproducción y actualizaciones OTA integradas en **TotalAnime Mobile** (`v0.1.2-6.12.26`).

### Novedades y correcciones

- **Internacionalización completa:** soporte en **Español**, **English** y **Português** desde una compilación universal con detección del sistema y selector manual en Configuración.
- **Recuperación automática al reproducir:** renovación automática autenticada cuando una fuente o enlace de video expira durante la reproducción, conservando progreso, audio y subtítulos.
- **Actualizaciones integradas (OTA):** detección automática, descarga interna con progreso en tiempo real y verificación criptográfica previa (SHA-256, firma digital, `versionCode` y espacio) antes del instalador de Android.

### Datos de compilación

- Versión: `0.1.2-6.12.26` · Build 6.
- Paquete: `com.bycesardev.totalanime`.
- Archivo: `TotalAnime-v0.1.2-6.12.26.apk` (`115,160,972` bytes).
- SHA-256: `67685ad01d7d9ce2d4d6eb448ad4e1a804e8d2d37744de2c608407fd8a63a41e`.

---

## [v0.1.1-4.12.26] — 2026-12-04

Actualización de continuidad de series en TotalAnime Mobile para Android (Preview).

### Novedades y correcciones

- **Seguir viendo:** al completar un episodio, aparece el siguiente episodio disponible, incluso si todavía no se ha iniciado.
- **Continuidad entre temporadas:** la selección respeta el orden de temporadas y entregas; no duplica tarjetas de una misma serie.
- **Disponibilidad real:** los episodios pendientes o programados no se ofrecen como reproducibles. Las series completadas desaparecen de Seguir viendo.
- **Progreso e historial:** se conserva la reanudación desde 1 segundo y la visibilidad de episodios parciales desde 5 segundos; las sugerencias del siguiente episodio no crean historial ficticio.
- **Inicio y perfiles:** el botón Continuar viendo del Hero mantiene coherencia con la biblioteca; se respeta el aislamiento por perfil y la eliminación de historial.
- **Rendimiento:** resolución agrupada del historial y catálogo, sin consultas individuales por cada tarjeta.

### Datos de compilación

- Versión: `0.1.1-4.12.26` · Build 4.
- Paquete: `com.bycesardev.totalanime`.
- Archivo: `TotalAnime-0.1.1-4.12.26-release.apk` (114.681.532 bytes).
- SHA-256: `a41a81fe561c64161985665b0539801c0fe59d111a6b362a7fff6461fff8061e`.
- Compilación Release correcta; firma compatible con el Build 3 según el registro de verificación.
- Verificación reportada: TypeScript sin errores, Jest 55/55 suites (359/359 pruebas), Expo Doctor 20/20.
- Publicación del APK y validación física de actualización pendientes.

---

## [v0.1.0-3.12.26] — 2026-12-03

Actualización de estabilidad, arranque sin conexión y permisos iniciales para **TotalAnime Mobile** (`v0.1.0-3.12.26`).

### TotalAnime Mobile (Android)

#### Novedades principales

- **Entrada directa a Descargas sin Internet:** al abrir la aplicación en modo avión o sin Wi-Fi/datos con una sesión verificada previamente, entras directamente a tu biblioteca de **Descargas** para reproducir tus episodios guardados sin quedar bloqueado cargando perfiles.
- **Cambio de perfil sin conexión:** conservación local segura de los perfiles de tu cuenta para alternar entre ellos y consultar las descargas de cada uno incluso sin Internet.
- **Estado offline y reconexión fluida:** aviso discreto cuando estás sin conexión, acceso directo para volver a Inicio al recuperar la red y reproducción local continua sin cortes si vuelve Internet durante un episodio.
- **Mensajes claros sin conexión:** pantalla informativa dedicada cuando no hay una sesión o caché local válida al abrir sin Internet.
- **Inicio de sesión más estable en Android:** corrección del cierre intermitente tras iniciar sesión durante la transición entre autenticación, perfiles e Inicio.
- **Permisos desde el primer arranque:** solicitud automática del permiso de notificaciones al iniciar por primera vez para avisos de descargas y estrenos.

#### Datos de compilación y verificación

- **Paquete:** `com.bycesardev.totalanime` (`versionCode: 3`)
- **Versión:** `0.1.0-3.12.26`
- **Archivo:** `TotalAnime-v0.1.0-3.12.26.apk` (`114,669,060` bytes)
- **SHA-256:** `199F0136462150D5097C50EBC41D24E23AFC07A398CD738FEA76DFE38092FF90`
- **Verificación automática:** TypeScript `0` errores, Jest `54/54` suites (`352/352` tests), `expo-doctor` `20/20`.

---

## [v0.1.0-preview.1] — 2026-12-03

Primera distribución privada independiente (Release firmado) de **TotalAnime Mobile** para Android, sincronizada con **TotalAnime Web**.

### TotalAnime Mobile (Android)

#### Novedades principales

- **Autenticación y multi-perfil:** inicio de sesión, registro, recuperación de contraseña, verificación de correo y selector/editor de perfiles con galería de avatares y aislamiento estricto de datos por perfil.
- **Inicio cinematográfico:** carrusel Hero con portadas verticales, efecto *Ken Burns*, transición por fundido cruzado, CTA inteligente (*Continuar viendo* / *Ver ahora*), episodios recientes, recomendaciones personalizadas y rankings.
- **Explorar y Simulcast:** directorio en cuadrícula de 3 columnas con búsqueda en tiempo real, filtros combinados y agenda semanal de emisiones.
- **Ficha de serie:** selector de temporadas, estados de emisión (*Disponible*, *Próximo*, *Esperando proveedor*), sinopsis, Relacionados y botón de descarga por episodio.
- **Reproductor nativo (`expo-video`):** modo vertical y pantalla completa horizontal, Picture-in-Picture, controles táctiles con bloqueo y doble toque (±10 s), selector de calidad, audio, velocidad y ajuste de imagen, reacciones, comentarios por perfil y tarjeta de siguiente episodio.
- **Personalización de subtítulos:** tipografía `Outfit-Bold`, tamaño (*Chico*, *Normal*, *Grande*), color (*Blanco*, *Amarillo*, *Celeste*) y estilo (*Sombra Negra* con contorno nítido o *Caja Oscura*), con vista previa en vivo desde el reproductor y desde **Perfil → Preferencias → Reproducción**.
- **Descargas offline V2 en segundo plano:** soporte MP4 y HLS con subtítulos locales, servicio nativo Android en segundo plano (`ForegroundService`), notificación persistente con logo `TA`, velocidad en `MB/s` y controles *Pausar* / *Cancelar*, política Wi-Fi, organización por **Serie → Temporada → Episodios** y apertura directa en Descargas cuando no hay conexión.
- **Notificaciones Push (FCM HTTP v1):** recepción de avisos por nuevos episodios de series en *Mi lista*, centro de actividad unificado y pantalla de preferencias en **Perfil → Preferencias → Notificaciones**.

#### Datos de compilación y verificación

- **Paquete:** `com.bycesardev.totalanime` (`versionCode: 2`)
- **Archivo:** `TotalAnime-v0.1.0-preview.1.apk` (`114,615,212` bytes)
- **SHA-256:** `6AC288ACAB6F43022CE526954F5142284663354A037C9376C01B87D2D5903047`
- **Verificación automática:** TypeScript `0` errores, Jest `51/51` suites (`339/339` tests), `expo-doctor` `20/20`.

---

### Plataforma Web (`totalanime.net`) — Hitos recientes (hasta 2026-12-03)

- **Aislamiento de historial en `Seguir viendo`:** espera de carga del perfil activo antes de consultar el historial para evitar cruces entre perfiles de una misma cuenta.
- **Soporte de notificaciones push de espectadores:** registro de dispositivos, sincronización de preferencias por perfil y despacho idempotente al publicar nuevos episodios.
- **Reproductor Web y ficha de series:** unificación de niveles HLS y fuentes en selector de calidad, personalización de subtítulos en vivo, modos cuadrícula/lista en episodios y agenda Simulcast integrada.
