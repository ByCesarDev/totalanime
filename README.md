# TotalAnime

Ecosistema multiplataforma independiente de descubrimiento, organización y seguimiento de anime para **Web** y **Android** (`TotalAnime Mobile v0.1.0-preview.1`), respaldado por una arquitectura centralizada de API, workers de ingesta y base de datos PostgreSQL con Row Level Security.

> Este repositorio es únicamente de presentación pública, documentación de arquitectura, historial técnico y referencias legales. **No contiene código fuente**, claves privadas ni binarios distribuibles.

---

## Resumen del ecosistema (428 commits totales)

| Componente | Repositorio privado | Commits | Periodo de desarrollo | Estado actual |
| --- | --- | --- | --- | --- |
| **Plataforma Central (Supabase + API/Workers + Web + Staff)** | `ByCesarDev/ta-project` | `305` | `2026-09-05` – `2026-12-03` | Producción (`totalanime.net` & Render API) |
| **Aplicación Móvil (Expo SDK 58 / React Native / Android)** | `ByCesarDev/ta-mobile` | `123` | `2026-11-29` – `2026-12-03` | `v0.1.0-preview.1` (`versionCode: 2`, APK Release firmado) |

---

## Arquitectura general

- **Base de datos y Auth (Supabase / PostgreSQL):** autenticación GoTrue, aislamiento estricto mediante Row Level Security (RLS), perfiles múltiples por cuenta (`viewer_profiles`), series/temporadas/entregas (`series`, `series_seasons`, `series_entries`), historial, favoritos, comentarios, reacciones, agenda de emisión y tokens/preferencias push.
- **Backend API & Workers (Node.js / TypeScript / Express):** endpoints REST autenticados por JWT y `x-viewer-profile-id`, extracción y validación de streams HLS/MP4, protección SSRF a nivel de socket, control de concurrencia optimista (OCC), generación automática de miniaturas, monitor de emisiones (`airingMonitor`), worker de scraping con *heartbeat fencing* y despacho de notificaciones push (Web Push VAPID para staff y FCM HTTP v1 / Expo Push para usuarios).
- **Cliente Web (`totalanime.net`):** React 19, Vite, Tailwind CSS y TanStack Query con carrusel Hero (Ken Burns + crossfade), catálogo, simulcast, reproductor personalizado con ABR, subtítulos personalizables y sincronización aislada por perfil.
- **Cliente Móvil (`TotalAnime Mobile`):** Expo SDK 58, React Native (New Architecture + Hermes), Expo Router, `expo-video`, Reanimated, `FlashList v2`, servicio nativo Android en Kotlin para descargas en segundo plano (`ForegroundService`) y Firebase Cloud Messaging (FCM HTTP v1).

---

## Evolución técnica por plataforma

### 1. Plataforma Central (`ta-project` — 305 commits: `fe7e529` → `37b7b0a`)

1. **Base de datos, RLS, Storage y ETL (`2026-09-05`):**
   - Esquema inicial, políticas RLS, permisos explícitos de `service_role`, pruebas automáticas con `pgTAP` y migración ETL idempotente desde datos legacy (484 episodios iniciales, mapeo de usuarios y flujo de recuperación de contraseña).
2. **Backend API, Workers y Seguridad (`2026-09-05` – `2026-11-29`):**
   - Integración con AniList, recuperación de *zombie jobs* con *fencing*, protección SSRF, proxy anti-hotlink, motor modular multi-proveedor, inspección de manifiestos HLS y endurecimiento con bloqueos OCC en PostgreSQL.
3. **Panel Staff / Admin (`2026-09-05` – `2026-12-02`):**
   - Dashboard en React 19 con RBAC de Supabase, modal *master-detail* de fuentes multimedia, consola interactiva de logs, gestor de Cloudflare clearance, scraper CLI local con importación JSON y alertas Web Push (VAPID) de emisión.
4. **Cliente Web y Reproductor (`2026-09-05` – `2026-12-03`):**
   - Reproductor `TotalAnimePlayer` con unificación de niveles HLS y fuentes de base de datos, subtítulos personalizables, reacciones, comentarios, modos cuadrícula/lista en detalle de serie, vista `Seguir viendo` aislada por perfil y endpoints de notificaciones push para espectadores (`b6a32a6`, `37b7b0a`).

---

### 2. Aplicación Móvil (`ta-mobile` — 123 commits: `9f9aab7` → `218c53c`)

1. **Fundación, Auth 2.0 y Perfiles (`9f9aab7` → `98bd388`):**
   - Auditoría y configuración de Expo SDK 58, sistema de diseño 2.0 (`Outfit` + `Inter`, paleta índigo/violeta oscura), onboarding cinemático con Reanimated (`v2`), flujos de Login/Registro/Recuperación/Verificación con `RouteGuard` aislado y gestión multiperfil con galería de avatares virtualizada en `FlashList v2`.
2. **Plan Maestro UI/UX 2.0 — Inicio, Explorar, Ficha y Simulcast (`93c6f16` → `afad03a`):**
   - Barra de navegación `MainTabBar`, telemetría `[PerfHome]`, carrusel Hero con portadas verticales, zoom Ken Burns y crossfade sin parpadeo de sombras, Directorio en cuadrícula adaptable de 3 columnas con búsqueda debounced y filtros, Ficha de anime con estados de emisión y agenda semanal Simulcast.
3. **Reproductor Nativo, Biblioteca y Subtítulos (`3fd782e` → `86a9d19`):**
   - Reproductor `expo-video` vertical y pantalla completa horizontal, Picture-in-Picture, controles táctiles, selector de calidad/audio/velocidad/ajuste de imagen, siguiente episodio, reacciones, comentarios por perfil y **personalización de subtítulos en tiempo real** (`Outfit-Bold`, tamaño Chico/Normal/Grande, color Blanco/Amarillo/Celeste, Sombra Negra con contorno nítido o Caja Oscura, con vista previa en vivo).
4. **Descargas Offline V2 y Servicio Nativo Android (`858f9b4` → `0a02326`):**
   - `DownloadManagerV2` persistente con máquina de estados, soporte MP4 (resume por `Range`) y HLS (master/media playlists, `.ts`, renovación de tokens 403 y subtítulos no fatales), política estricta Wi-Fi, agrupación por serie y temporada con orden numérico natural, arranque directo en `/downloads` sin conexión y `TotalAnimeDownloadService` nativo en Kotlin (`ForegroundService` `dataSync` con notificación persistente, logo `TA`, velocidad en `MB/s` y acciones *Pausar* / *Cancelar*).
5. **Notificaciones Push FCM y Release `v0.1.0-preview.1` (`a97c15e` → `218c53c`):**
   - Integración de `expo-notifications` con FCM HTTP v1 directo (`getDevicePushTokenAsync`), canales Android dedicados, pantalla de preferencias en **Perfil → Preferencias → Notificaciones**, firma Release con keystore propia, R8 + Hermes habilitados y tag `v0.1.0-preview.1` (`tsc`: 0 errores, Jest: `51/51` suites / `339/339` tests, `expo-doctor`: `20/20`).

---

## Información legal y enlaces oficiales

TotalAnime es un proyecto de software independiente que organiza metadatos y fichas de anime; no está afiliado, patrocinado ni respaldado oficialmente por estudios de animación o distribuidores, y no aloja ni reclama propiedad sobre obras audiovisuales de terceros.

| Sección | Enlace oficial |
| --- | --- |
| Acerca de TotalAnime | https://totalanime.net/about |
| Términos de servicio | https://totalanime.net/terms |
| Política de privacidad | https://totalanime.net/privacy |
| Política de derechos de autor | https://totalanime.net/copyright |
| Procedimiento de reclamaciones y retirada de contenido (DMCA) | https://totalanime.net/dmca |
| Preguntas frecuentes (FAQ) | https://totalanime.net/faq |
| Contacto y soporte | https://totalanime.net/contact |

---

## Canales oficiales de contacto

- **Consultas generales:** `contacto@totalanime.net`
- **Soporte técnico y reportes de fallos:** `soporte@totalanime.net`
- **Derechos de autor y DMCA:** `dmca@totalanime.net`
- **Privacidad y datos personales (ARCO / GDPR):** `privacidad@totalanime.net`
- **Legal y términos:** `legal@totalanime.net`

---

## Documentos del repositorio

- [LICENSE](./LICENSE)
- [SECURITY.md](./SECURITY.md)
- [CONTRIBUTING.md](./CONTRIBUTING.md)
- [CODE_OF_CONDUCT.md](./CODE_OF_CONDUCT.md)
