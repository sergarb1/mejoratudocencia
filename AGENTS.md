# Mejora tu Docencia

Web estática con Vue 3 + Tailwind CSS + Lucide icons. Sin build step — CDN directo.

## Estructura

- Cada página es un HTML standalone con Vue 3 montado en `#app`
- `js/config.js` — Config global (secciones, redes sociales, colores, autor)
- `js/components.js` — Componentes Vue compartidos: `site-header`, `site-footer`
- `js/tailwind-config.js` — Config de Tailwind (paleta primary, fuentes) compartida por todas las páginas
- `js/app.css` — CSS común: gradient-bg, glass-effect, cards, article-content, transiciones Vue, list-enter/leave/move
- `aplicaciones.json` — Datos de aplicaciones cargados por `aplicaciones.html` e `index.html`
- `recursos.json` — Datos de recursos cargados dinámicamente por `recursos.html` e `index.html`. **88 recursos** en 9 secciones: tutorias (8), conflictos (8), diversidad (9), metodologias (8), evaluacion (7), ia-pedagogica (10), herramientas (6), aplicaciones-externas (23), mates (9)
- `experiencias/` — Artículos de experiencias de aula, cada uno en su subcarpeta `experiencias/<slug>/`
- `mates/` — Subweb de matemáticas con su propio index, libros, proyectos
- `campana.md` — Plan de campaña para Telegram e Instagram (beta, estreno septiembre 2026)
- `favicon.ico` — Favicon del sitio
- `sergi.png` — Foto del autor
- `logo.png` — Logo horizontal del sitio

## Telegram

- **Comunidad:** `t.me/mejoratudocencia` — canal principal, colaboración, dudas, propuestas
- **Novedades:** `t.me/noticias_mejora_tu_docencia` — avisos de nuevos recursos, apps y experiencias

## Páginas

| Archivo | Ruta | Descripción |
|---------|------|-------------|
| `404.html` | `/404.html` | Página de error 404 con estilo web, mensaje divertido y pista sobre GitHub Pages |
| `index.html` | `/` | Portada: hero, "¿Qué creamos?" (4 tipos + CTA petición), últimos recursos, últimas experiencias, apps, Telegram CTA, quién soy |
| `recursos.html` | `/recursos.html` | Biblioteca de recursos con filtros (carga `recursos.json`) |
| `aplicaciones.html` | `/aplicaciones.html` | Apps del proyecto (carga `aplicaciones.json`) |
| `experiencias.html` | `/experiencias.html` | Experiencias de aula con cards que enlazan a artículos en `experiencias/<slug>/` |
| `ia-para-docentes.html` | `/ia-para-docentes.html` | Recursos de IA para docentes |
| `telegram.html` | `/telegram.html` | Página de comunidad Telegram |
| `contacto.html` | `/contacto.html` | Contacto (Telegram, Instagram, email) |
| `quien.html` | `/quien.html` | Sobre el autor y el proyecto de apps libres |

## Header y navegación

- `site-header` recibe prop `active-page` (ej. `"experiencias.html"`) para resaltar el item activo
- Compara con `item.href` de cada entrada del menú
- Logo enlaza a `'/'` (raíz absoluta) funcionando desde cualquier subdirectorio
- Menú con 8 items: Inicio, Recursos, Aplicaciones, IA Docentes, Telegram, Experiencias, Contacto, Quién soy
- Todos los enlaces internos usan el helper `p('/ruta.html')` que antepone `APP_BASE_PATH` automáticamente
- `APP_BASE_PATH` se define en `js/config.js` y se detecta según el dominio:
  - **mejoratudocencia.es** → basePath vacío (`/`)
  - **GitHub Pages** (`sergarb1.github.io/mejoratudocencia`) → basePath `/mejoratudocencia`
- En componentes Vue usar `:href="p('/ruta.html')"`. En HTML plano sin Vue, usar `href="/mejoratudocencia/ruta.html"` o heredar basePath desde JS
- En móvil los items se renderizan más pequeños (`text-[9px]`, `px-1.5`, iconos `w-2.5`) para que quepan en una fila

## Experiencias

- Los artículos van en `experiencias/<slug>/index.html` con sus assets en la misma carpeta
- La lista se carga desde `experiencias.html` con datos inline en el setup de Vue
- `index.html` muestra las últimas 3 en una sección entre Recursos y Aplicaciones
- Cada card es un `<a>` completo que enlaza al artículo
- Los datos inline usan: `id`, `titulo`, `autor`, `fecha` (YYYY-MM-DD), `url`, `descripcion`, `etiquetas` (array), `imagen`
- La función `formatFecha()` en el setup convierte fechas ISO a locale español

### Plantilla de artículo (`experiencias/<slug>/index.html`)

Cada artículo debe:
- Cargar `../../js/config.js`, `../../js/components.js`, `../../js/tailwind-config.js`, `../../js/app.css` (desde la subcarpeta)
- Usar `<site-header active-page="experiencias.html">` y `<site-footer>`
- Usar la clase `.article-content` para el contenido del artículo (estilos en `js/app.css`)
- Enlazar volver atrás con `/experiencias.html` (ruta absoluta desde raíz)
- Inicializar Vue con `createApp`, montar en `#app`, llamar `lucide.createIcons()` en mounted

## Layout compartido

Todo el CSS común está centralizado en `js/app.css`. La configuración de Tailwind (paleta primary, fuentes) en `js/tailwind-config.js`. Las páginas que necesiten CSS propio lo mantienen en un `<style>` inline después de los imports compartidos. Para añadir una página nueva, el `head` mínimo es:

```html
<script src="js/config.js"></script>
<script src="js/components.js"></script>
<script src="js/tailwind-config.js"></script>
<link rel="stylesheet" href="js/app.css" />
```

## Estilo visual

- **Filtros**: `glass-effect` (backdrop-blur + bg-white/80) con sticky. En móvil: `p-3` en lugar de `p-4`, inputs más pequeños.
- **Cards**: `rounded-xl md:rounded-2xl p-3 md:p-4`, borde sutil, barra lateral verde en hover
- **Tags**: `text-[6px] md:text-[7px]` uppercase con bg-primary-50
- **Tipografía**: Outfit para headings, Inter para body
- **Colores**: Primary verde (`#16a34a`), fondos gradient `#f0fdf4 → #fff → #f0fdf4`
- **Iconos**: Lucide v0.321.0
- **Móvil**: todos los tamaños con `text-[Npx] md:text-[Npx]`, padding `p-N md:p-N`. Nav con tamaños reducidos en pantallas pequeñas.
- **Header**: barra decorativa superior gradient, fondo `bg-primary-50/30`, bordes redondeados `rounded-b-[3rem]`
- **Footer**: gradient `from-white to-slate-50` con licencia CC BY-SA 4.0, CTA de petición, fecha de última actualización

## Convenciones

- Usar `text-[Npx]` en lugar de clases de tamaño predefinidas para texto muy pequeño
- Prefijo `md:` para estilos de escritorio, mobile-first
- Prefijo `lg:` para transiciones intermedias (nav items, logo)
- `aplicaciones.json` tiene campo `Icono` (nombre de icono Lucide), `Etiquetas` (array), `GitHub` (opcional)
- `recursos.json` tiene un esquema estricto de 6 campos por recurso:
  - `Título` (string): Nombre conciso del recurso con tildes correctas.
  - `URL` (string): Enlace directo y funcional (preferir `https://`; en `mates/` se permiten rutas relativas locales).
  - `Descripción` (string): Resumen pedagógico concreto (1-2 oraciones) indicando utilidad y destinatarios.
  - `Etiquetas` (array de 2 strings): Primer tag `${Seccion}-${tipo}`, segundo tag categoría legible.
  - `FechaPublicacion` (string): Formato `YYYY-MM-DD` (fecha actual al incorporar el recurso).
  - `Seccion` (string): ID exacto coincidente con `APP_CONFIG.sections`.
- No hay npm ni build — todo via CDN (unpkg + cdn.tailwindcss.com)
- La config de Tailwind (`js/tailwind-config.js`) se carga después del CDN de Tailwind
- Footer incluye aviso de licencia CC BY-SA 4.0 y CTA de petición de apps/recursos

## Curación de recursos (`recursos.json`)

El catálogo cuenta actualmente con **88 recursos** distribuidos en 9 secciones:

| Sección | ID | Cant. | Tipos habituales | Categorías secundarias |
|---------|----|-------|------------------|------------------------|
| Apps Externas | `aplicaciones-externas` | 23 | simulador, actividades, plantillas, presentaciones, fichas, diseño | Interactivo, Juegos, STEM, Colaborativo, Creación, Evaluación, LMS |
| IA Pedagógica | `ia-pedagogica` | 10 | web, guia, herramienta, lista | Docentes, Formación, IA, Planificación, Prompts, Visual Thinking, Ética |
| Atención a la Diversidad | `diversidad` | 9 | guia, web, material, plantilla | Altas Capacidades, DUA, Dislexia, Inclusión, Orientación, SAAC, TDAH, TEA |
| Tutoría y Emociones | `tutorias` | 8 | web, material, dinamica | Cohesión, Emociones, Prevención, Técnicas de estudio, Tutoría, Orientación |
| Matemáticas | `mates` | 9 | libro, web, guia, problemas, herramienta | 1º ESO, ABR, ESO, Gráficas, PAU, Razonamiento |
| Metodologías Activas | `metodologias` | 8 | guia, web, material | ABP, Cooperativo, Design Thinking, Flipped Classroom, Gamificación |
| Gestión de Conflictos | `conflictos` | 8 | guia, app, web | Acoso escolar, Convivencia, Mediación, Sociometría |
| Evaluación Formativa | `evaluacion` | 7 | herramienta | Cuaderno del profesor, Evaluación online, Rúbricas, Tests |
| Herramientas | `herramientas` | 6 | app | Sociometría, Planificación, Organización, Eventos, Estudio, Ejemplo |

### Cómo buscar nuevos recursos
- Buscar webs/blogs/herramientas educativas en español, gratuitas, sin registro obligatorio, orientadas a docentes de secundaria principalmente
- Priorizar recursos del Ministerio de Educación, CCAA, INTEF, universidades, fundaciones educativas reconocidas
- Herramientas externas → sección `aplicaciones-externas`. Apps propias del proyecto → `herramientas`
- Cada recurso debe tener URL funcional, descripción pedagógica clara y etiquetas normalizadas
- Usar `FechaPublicacion: "YYYY-MM-DD"` con la fecha actual del día en que se añade
- Verificar que la URL sea HTTPS siempre que el servidor lo soporte

### Cómo eliminar recursos rotos
- Si una URL da 404, redirige a sitio no relacionado, o requiere registro/pago obligatorio: **eliminar del JSON**
- Si un recurso deja de ser gratuito pero sigue existiendo: eliminar
- Si el contenido cambió y ya no coincide con la descripción: eliminar o actualizar descripción si sigue siendo útil
- Al eliminar, borrar el bloque completo `{ ... },` asegurando que el JSON siga siendo válido

### Cómo evaluar si un recurso merece estar
- **Añadir** si: es gratuito, en español o con versión española, útil para docentes de secundaria, URL específica (no portal genérico)
- **Descartar** si: URL genérica (ej. `juntaandalucia.es/educacion`), el recurso ya existe con otro nombre, es de pago, está desactualizado, enlaza a página principal de una organización sin contenido educativo concreto
- Verificar siempre que no haya duplicados por título o por URL antes de insertar

### Formato estricto de etiquetas (`Etiquetas`)
Cada recurso contiene exactamente **2 etiquetas**:
1. **Primera etiqueta (`${seccion}-${tipo}`)**:
   - Prefijo idéntico a la `Seccion` del recurso (ej: `tutorias-`, `diversidad-`, `ia-pedagogica-`, `aplicaciones-externas-`).
   - Sufijo de tipo: `web`, `guia`, `material`, `herramienta`, `app`, `curso`, `simulador`, `libro`, `problemas`, `plantilla` (o `plantillas`), `lista`, `dinamica`, `fichas`, `actividades`, `presentaciones`, `diseño`.
2. **Segunda etiqueta (Categoría legible)**:
   - Texto en formato título o mayúscula inicial (ej: `ABP`, `Acoso escolar`, `DUA`, `Gamificación`, `Inclusión`, `Orientación`, `Prompts`, `Rúbricas`, `STEM`, `TEA`).

## Skeletons de carga

En `index.html`, las secciones de últimos recursos y apps muestran skeletons (divs grises animados con `animate-pulse`) mientras se resuelven los fetch a `recursos.json` y `aplicaciones.json`.

## Instagram — Posts visuales (`instagram/`)

### Estructura

- Cada post en su carpeta `instagram/<slug>/index.html`
- Usa `instagram/layout.png` (1254×1254) como fondo de todos los slides
- html2canvas (CDN) para exportar slides a PNG de 1080×1080
- Fuente Architects Daughter para títulos, Inter para cuerpo
- Sin build step, todo CDN

### layout.png — Área blanca analizada (1254×1254)

- **Área blanca utilizable:** x=40 a 1216, y=37 a 1223 (~1176×1186px)
- **Zona segura para texto (sin decoraciones):** x=80 a 1180 (1100px), y=60 a 960 (900px)
- **Decoraciones mayores desde y=983+**
- **Decoraciones:**
  - Izquierda: línea azul fina x=30-35 rgb(10,140,219)
  - Derecha: línea verde fina x=1220-1225 rgb(93,196,46)
  - Arriba: barra degradada sutil y=0-36
  - Abajo: estrella amarilla y=1040-1080, hoja/bola verde y=1140, elementos oscuros y=1090 y 1170
- html2canvas con `scale: 1080/1254` produce PNG de 1080×1080
- html2canvas NO funciona desde `file://` (CORS); requiere servidor local (`python3 -m http.server`)

### Post 01 — Pomodoro en el aula (`instagram/01-pomodoro/`)

3 slides en carrusel:
1. **Cover** — Emoji 🍅, título, hook ("compañero compartió su experiencia"), swipe indicator, bottom-brand
2. **Tiempos** — 4 ciclos (15+3, 25+5, 35+7★, 45+10) con iconos por nivel, tip, bottom-brand
3. **Reglas + Resultados** — 6 reglas de descanso en grid 3×2 + 4 resultados (concentración, agotamiento, ambiente, autonomía), CTA artículo, bottom-brand

Debajo: textos listos para copiar (Instagram y Telegram) con hashtags y enlaces Instagram/Telegram resaltados (.url, .hash).

### Convenciones de slides

- Transición con `opacity` + `visibility` (no `display: none` — necesario para html2canvas)
- Carrusel con dots de navegación
- Botones de descarga individual y "descargar todo"
- Cada slide: `<img class="bg" src="/instagram/layout.png">` + `.content` con padding de 60/90/300px

### Alineación vertical de contenido

- **Slide 1 (Cover):** `justify-content: space-between` — el contenido se centra verticalmente (tiene poco texto, queda bien centrado) con un `.top-inner` y `.swipe` dentro de `.top` + `.bottom-brand` fuera
- **Slides 2+ (contenido):** `justify-content: space-between` + `padding: 60px 90px 300px` — el contenido principal va en un `.top` y la marca/CTA en `.bottom-brand`; así se aprovecha todo el alto del slide
- Cada slide usa `.top` (wrapper flex column centrado) para el contenido y `.bottom-brand` al final
- **NO** mezclar `center` y `flex-start` entre slides de contenido — el salto visual es muy notorio (~300px de diferencia en un slide de 1254px)
- Padding-bottom 300px mantiene el contenido en zona segura (y<960)

### Formato Post standalone (1:1)

- **Proporciones:** 1:1 (cuadrado, como post de Instagram)
- **Dimensiones:** 1080×1080px
- **html2canvas:** `width: 1080, height: 1080, scale: 1, useCORS: true`
- **Fondo:** usa `layout.png` (mismo que los slides del carrusel)
- **Contenido:** mismo padding que los slides (`60px 90px 300px`), `.top` + `.bottom-brand`
- `story.html` es un post cuadrado independiente (no carrusel)
- **Story card preview en index.html:** 338×338px (escala 1:3.2)

### Post 02 — Vacaciones (`instagram/02-vacaciones/`)

3 slides en carrusel + post standalone:
1. **Cover** — 🌊 "Disfrutando del verano", hook sobre preparar septiembre
2. **Qué preparamos** — 4 items: recursos, apps, experiencias, IA
3. **Colabora** — 3 formas de participar + 3 pasos + CTA Telegram
4. **Post card** — Preview cuadrada exportable (338×338px, 1:1) entre carrusel y textos, con enlace a `story.html` y botón de descarga propia. La card es un mini-resumen visual del post real con emoji, título, hook y mini-items.

Debajo: textos listos para copiar (Instagram, Telegram y Story) con hashtags y enlaces resaltados (.url, .hash).

Además incluye `story.html` (1080×1080) para Instagram (post cuadrado) con fondo `layout.png`.

### Crear video del post + audio

`instagram/scripts/crear-story-video.ps1` combina el PNG exportado de `story.html` con un MP3 local para generar un MP4 (1080×1080). Uso:

```powershell
# Básico: el PNG en el directorio actual, el MP3 en cualquier ruta
pwsh instagram/scripts/crear-story-video.ps1 -Mp3Path "ruta/al/audio.mp3"

# Especificando PNG y nombre de salida
pwsh instagram/scripts/crear-story-video.ps1 -Mp3Path "audio.mp3" -StoryPng "02-vacaciones-story.png" -OutputName "mi-video"
```

**Requisitos:** ffmpeg instalado y accesible en PATH. Requiere haber exportado la story a PNG desde `story.html`.

**⚠️ Los MP3 y MP4 en `instagram/` están en `.gitignore` — nunca se suben a la web ni al repositorio.**

## Servidor local

No hay servidor de desarrollo. Abrir los HTML directamente o servir con cualquier http server:
```
python3 -m http.server 8080
```

## Automatización (opencode)

El pipeline idea → contenido está en `automatizacion/README.md` y en los comandos de `.opencode/commands/`:

| Comando | Qué hace |
|---------|----------|
| `/post "idea"` | Post de Instagram completo (carrusel + story + textos) + PNGs 1080×1080 exportados |
| `/recurso "idea"` | Añade/actualiza recurso en `recursos.json` (verifica URL) |
| `/experiencia "idea"` | Artículo en `experiencias/<slug>/` + listas actualizadas |
| `/app "idea"` | Miniapp nueva (o enlaza existente) + `aplicaciones.json` |
| `/publicar` | Exporta PNGs y hace commit + push |
| `/sugerir` | Recomienda qué generar (banco de ideas + calendario + contenido existente) |
| `/propone-ideas` | La IA propone ideas nuevas al banco para que las apruebes |
| `/idea "descripción"` | Añade una idea tuya al banco como aprobada |

- **Banco de ideas** (fuente de conocimiento): `ideas/banco.md` — ideas aprobadas, propuestas por la IA, hechas y descartadas. El pipeline (`/sugerir`, `/post`, etc.) lo usa para no repetir y para recomendar contenido.
- **Editor jefe** (revisión de calidad): `.opencode/agent/editor.md`
- **OpenSpec**: flujo `/opsx-propose` → `/opsx-apply` para apps nuevas (spec antes de construir)
- **Export de PNGs**: chrome-devtools MCP + `automatizacion/decodificar-png.ps1` (ver `automatizacion/README.md`)
- **Publicación**: `git push origin main` → GitHub Pages despliega solo. La subida a Instagram/Telegram la hace el usuario (no hay API pública gratuita).


<!-- headroom:rtk-instructions -->
# RTK (Rust Token Killer) - Token-Optimized Commands

When running shell commands, **always prefix with `rtk`**. This reduces context
usage by 60-90% with zero behavior change. If rtk has no filter for a command,
it passes through unchanged — so it is always safe to use.

## Key Commands
```bash
# Git (59-80% savings)
rtk git status          rtk git diff            rtk git log

# Files & Search (60-75% savings)
rtk ls <path>           rtk read <file>         rtk grep <pattern>
rtk find <pattern>      rtk diff <file>

# Test (90-99% savings) — shows failures only
rtk pytest tests/       rtk cargo test          rtk test <cmd>

# Build & Lint (80-90% savings) — shows errors only
rtk tsc                 rtk lint                rtk cargo build
rtk prettier --check    rtk mypy                rtk ruff check

# Analysis (70-90% savings)
rtk err <cmd>           rtk log <file>          rtk json <file>
rtk summary <cmd>       rtk deps                rtk env

# GitHub (26-87% savings)
rtk gh pr view <n>      rtk gh run list         rtk gh issue list

# Infrastructure (85% savings)
rtk docker ps           rtk kubectl get         rtk docker logs <c>

# Package managers (70-90% savings)
rtk pip list            rtk pnpm install        rtk npm run <script>
```

## Rules
- In command chains, prefix each segment: `rtk git add . && rtk git commit -m "msg"`
- For debugging, use raw command without rtk prefix
- `rtk proxy <cmd>` runs command without filtering but tracks usage
