# Changelog — TotalAnime

Registro de lanzamientos públicos y hitos principales de **TotalAnime Mobile** y la plataforma **TotalAnime Web**.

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
