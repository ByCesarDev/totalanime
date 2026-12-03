<div align="center">

# TotalAnime

### Tu mundo anime en **Web** y **Android**, sincronizado en tiempo real.

Explora cientos de series, sigue tus estrenos de temporada, personaliza tus subtítulos, descarga episodios para ver sin conexión y recibe avisos al instante cuando salga un nuevo capítulo.

<p>
  <a href="https://totalanime.net">
    <img src="https://img.shields.io/badge/Explorar_en_Web-totalanime.net-4F46E5?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Explorar en Web" />
  </a>
  <a href="https://github.com/ByCesarDev/totalanime/releases/tag/v0.1.0-preview.1">
    <img src="https://img.shields.io/badge/Descargar_APK-v0.1.0--preview.1-7C3AED?style=for-the-badge&logo=android&logoColor=white" alt="Descargar APK Android" />
  </a>
</p>

<p>
  <img src="https://img.shields.io/badge/Plataformas-Web_%26_Android-1E293B?style=flat-square" alt="Plataformas" />
  <img src="https://img.shields.io/badge/Android-7.0%2B_(API_24)-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android 7.0+" />
  <img src="https://img.shields.io/badge/Estado-Web_Activa_%7C_Mobile_Preview-6366F1?style=flat-square" alt="Estado" />
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/Licencia-Propietaria-0F172A?style=flat-square" alt="Licencia" />
  </a>
</p>

[Ir a la Web](https://totalanime.net) · [Descargar Android Preview](https://github.com/ByCesarDev/totalanime/releases/tag/v0.1.0-preview.1) · [Changelog](./CHANGELOG.md) · [Preguntas frecuentes](https://totalanime.net/faq) · [Soporte](https://totalanime.net/contact)

</div>

---

## ¿Qué es TotalAnime?

**TotalAnime** es una plataforma diseñada para descubrir, organizar y disfrutar anime sin fricciones desde cualquier pantalla. Cuenta con una experiencia completa en navegador (**[totalanime.net](https://totalanime.net)**) y una aplicación nativa para Android (**TotalAnime Mobile**), compartiendo cuenta, perfiles independientes, Mi lista e historial de reproducción.

> Este repositorio funciona como punto oficial de presentación, documentación pública y distribución de versiones Preview de **TotalAnime**. No incluye código fuente privado.

---

## Experiencia Web — [totalanime.net](https://totalanime.net)

Diseñada para pantalla grande y escritorio con navegación instantánea y reproducción adaptativa:

- **Inicio cinematográfico:** carrusel destacado con efecto *Ken Burns* y transición por fundido cruzado, fila inteligente de **Seguir viendo** aislada por perfil, recomendaciones personalizadas, estrenos recientes y tendencias.
- **Catálogo y búsqueda avanzada:** explora el directorio completo con filtros por género, estado, año y ordenamiento, además de vista detallada en cuadrícula o lista por temporadas.
- **Reproductor Web avanzado (`TotalAnimePlayer`):**
  - Selección unificada de calidades y adaptación automática (ABR), cambio de idioma de audio (SUB / DUB) y control de velocidad.
  - **Personalización de subtítulos en vivo:** tamaño (*Chico*, *Normal*, *Grande*), color (*Blanco*, *Amarillo*, *Celeste*) y estilo (*Sombra Negra* con contorno nítido o *Caja Oscura*).
  - Barra de reacciones, comentarios por perfil y tarjeta directa de **Siguiente episodio**.
- **Agenda Simulcast:** calendario semanal de emisiones con cuenta regresiva para próximos estrenos.
- **Multi-perfil real:** cada persona en la cuenta tiene su propio historial, progreso exacto, Mi lista y avatar personalizado sin mezclarse con otros perfiles.

> **[Abrir TotalAnime Web ahora →](https://totalanime.net)**

---

## TotalAnime Mobile (Android) — `v0.1.0-preview.1`

Construida nativamente para ofrecer fluidez de 60 fps, gestos cómodos y consumo real sin conexión:

- **Onboarding e identidad 2.0:** bienvenida animada, autenticación segura y selector/editor de perfiles con galería de avatares.
- **Inicio y Directorio móvil:**
  - Carrusel Hero con portadas verticales optimizadas, *Ken Burns* y fundido cruzado suave.
  - Botón inteligente **Continuar viendo** / **Ver ahora** que abre directamente el episodio en el segundo exacto donde lo dejaste.
  - Cuadrícula adaptable de 3 columnas, búsqueda instantánea y acceso directo a la agenda **Simulcast**.
- **Reproductor nativo vertical y horizontal:**
  - Controles táctiles con bloqueo de pantalla, doble toque para adelantar/retroceder 10 s, modo **Picture-in-Picture** y ajuste de imagen (*Original* / *Rellenar*).
  - Misma **personalización de subtítulos** que en Web (`Outfit-Bold`, tamaño, color y Sombra Negra / Caja Oscura) con vista previa en vivo, tanto en streaming como en episodios descargados.
  - Comentarios y reacciones integrados en *BottomSheet* sin salir del episodio.
- **Descargas Offline reales en segundo plano:**
  - Descarga episodios eligiendo calidad, audio y subtítulos, o aplica tus preferencias por defecto.
  - **Servicio nativo Android en segundo plano:** las descargas continúan aunque minimices la app o apagues la pantalla, con una **notificación persistente** que muestra progreso, velocidad (`MB/s`) y botones **Pausar** / **Cancelar**.
  - Biblioteca organizada por **Serie → Temporada → Episodios** y apertura automática en **Descargas** si abres la app sin internet.
- **Notificaciones Push nativas (FCM):**
  - Avisos en tiempo real cuando sale un nuevo episodio de una serie en tu **Mi lista**, además de alertas de descargas completadas o con error.
  - Centro de actividad unificado y pantalla dedicada en **Perfil → Preferencias → Notificaciones** para elegir exactamente qué avisos recibir.

---

## Descargar TotalAnime Mobile (`v0.1.0-preview.1`)

| Detalle de la Preview | Valor |
| --- | --- |
| **Versión** | `0.1.0-preview.1` (`versionCode: 2`) |
| **Plataforma** | Android `7.0+` (API 24+) |
| **Paquete** | `com.bycesardev.totalanime` |
| **Tamaño del APK** | `109.3 MB` (`114,615,212` bytes) |
| **SHA-256** | `6AC288ACAB6F43022CE526954F5142284663354A037C9376C01B87D2D5903047` |

### Cómo instalar la Preview en Android

1. Descarga **`TotalAnime-v0.1.0-preview.1.apk`** desde la sección **[Releases](https://github.com/ByCesarDev/totalanime/releases/tag/v0.1.0-preview.1)**.
2. Abre el archivo en tu teléfono y permite la instalación desde orígenes desconocidos si Android lo solicita.
3. Si instalaste previamente una *Development Build* (Debug), desinstálala antes de instalar esta versión Release firmada. Tus datos sincronizados (cuenta, perfiles, Mi lista e historial) se conservan en el servidor.

> **[Ir a la Release v0.1.0-preview.1 y descargar el APK →](https://github.com/ByCesarDev/totalanime/releases/tag/v0.1.0-preview.1)**

Consulta el historial completo de novedades en **[CHANGELOG.md](./CHANGELOG.md)**.

---

## Documentación legal y soporte

TotalAnime es un proyecto independiente y no está afiliado, patrocinado ni respaldado oficialmente por estudios de animación o distribuidores.

| Recurso | Enlace oficial |
| --- | --- |
| Acerca de TotalAnime | https://totalanime.net/about |
| Términos de servicio | https://totalanime.net/terms |
| Política de privacidad | https://totalanime.net/privacy |
| Política de derechos de autor | https://totalanime.net/copyright |
| Reclamaciones y retirada de contenido (DMCA) | https://totalanime.net/dmca |
| Preguntas frecuentes (FAQ) | https://totalanime.net/faq |
| Contacto y soporte | https://totalanime.net/contact |

### Canales de contacto

- **Consultas generales:** `contacto@totalanime.net`
- **Soporte técnico y reportes de errores:** `soporte@totalanime.net`
- **Derechos de autor y DMCA:** `dmca@totalanime.net`
- **Privacidad y datos personales (ARCO / GDPR):** `privacidad@totalanime.net`
- **Legal y términos:** `legal@totalanime.net`

---

<div align="center">

[LICENSE](./LICENSE) · [SECURITY](./SECURITY.md) · [CONTRIBUTING](./CONTRIBUTING.md) · [CODE OF CONDUCT](./CODE_OF_CONDUCT.md)

</div>
