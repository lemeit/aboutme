# profe.lemeit.ar — Sitio personal de Luciano Lamaita

[![sitio: profe.lemeit.ar](https://img.shields.io/badge/sitio-profe.lemeit.ar-009688?style=flat-square&labelColor=555555)](https://profe.lemeit.ar/)
[![docs: wiki.lemeit.ar](https://img.shields.io/badge/docs-wiki.lemeit.ar-009688?style=flat-square&labelColor=555555)](https://wiki.lemeit.ar/profe-lemeit/)
[![diseño: lemeit-design](https://img.shields.io/badge/dise%C3%B1o-lemeit--design-009688?style=flat-square&labelColor=555555)](https://github.com/lemeit/lemeit-design/blob/main/docs/badges.md)

Sitio personal de **Prof. Ing. Luciano Lamaita** — profesor de física en Saladillo, Buenos Aires.
Reúne la traducción y adaptación al español de las notas de Jeff Bigler, apuntes de clase y proyectos técnicos.

🌐 **[profe.lemeit.ar](https://profe.lemeit.ar)**
🔬 **[profe.lemeit.ar/conceptos](https://profe.lemeit.ar/conceptos)** — Mapa de conceptos Quartz/Obsidian

---

## Stack

| Componente | Tecnología |
|-----------|------------|
| Generador estático (portal) | [Hugo](https://gohugo.io/) +extended con tema [PaperMod](https://github.com/adityatelange/hugo-PaperMod) |
| Mapa de conceptos | [Quartz v5](https://quartz.jzhao.xyz/) (Obsidian) en `quartz/` |
| Deploy | [Cloudflare Pages](https://pages.cloudflare.com/) — auto-deploy en push a `main` |
| Repositorio | GitHub — `lemeit/aboutme` |
| Dominio | `profe.lemeit.ar` vía Cloudflare DNS |

---

## Estructura del proyecto

Las experiencias interactivas se reúnen en `/projects/simus/`. El primer recorrido es
`/projects/simus/bestiario/` (Bestiario · Seres Térmicos); sus capítulos cuelgan
directamente de esa ruta, sin el nivel `/libro/`. Hugo conserva las direcciones
anteriores mediante `aliases`. Los HTML autónomos mantienen sus rutas técnicas en
`/simus/seres-termicos/` para no romper enlaces y descargas existentes.

Los paneles de lectura observan los valores de los modelos. Las cuatro escenas de
la Parte II usan `calculo-campo.js` para reconstruir un subpaso. Las otras escenas
dinámicas usan `calculo-escena.js`: el avance manual ejecuta un cuadro original,
que puede incluir varios subpasos. Las pruebas estáticas no inventan evolución.
Los bloques `ledger` de cada HTML exponen lecturas sin cambiar sus fórmulas.
El integrador nativo añade una versión derivada del contenido a las URLs de sus
scripts para evitar mezclar controles antiguos con páginas nuevas.

```
aboutme/
├── content/                            ← Contenido Hugo
│   ├── notes/
│   │   ├── notas-fisica/               ← Traducción de Bigler (Physics 1)
│   │   │   ├── cap01-laboratorio/      8 notas ampliadas + complemento propio
│   │   │   ├── cap02-matematicas/      10 notas ampliadas y cotejadas
│   │   │   ├── cap03-cinematica-1d/    9 notas ampliadas; revisión editorial abierta
│   │   │   ├── cap04-cinematica-2d/    5 notas; revisión pendiente
│   │   │   ├── cap05-fuerzas-1d/       10 notas; revisión pendiente
│   │   │   ├── cap06-fuerzas-2d/       2 notas ampliadas; revisión pendiente
│   │   │   ├── cap07-rotacion/          4 notas ampliadas
│   │   │   ├── cap08-gravitacion/       3 notas ampliadas
│   │   │   ├── cap09-energia/           8 notas ampliadas
│   │   │   ├── cap10-momento/           4 notas ampliadas
│   │   │   ├── cap11-mhs/               3 notas ampliadas
│   │   │   ├── cap12-fluidos/           7 notas ampliadas
│   │   │   └── cap13-relatividad/       3 notas ampliadas
│   │   ├── herramientas/               ← Herramientas digitales (Tracker, etc.) [weight=2]
│   │   ├── fisica-4to/                 ← Introducción a la Física 4° año [weight=3]
│   │   ├── fisica-5to/                 ← Física 5° año — INJ [weight=4]
│   │   ├── fisica-6to/                 ← Física Clásica y Moderna 6° año — INJ [weight=5]
│   │   └── lab-industrias-7mo/         ← Laboratorio de Industrias 7° TQ — EEST N°1 [weight=6]
│   ├── projects/                       ← Proyectos técnicos (EMA, EUREKA, DVBA GIS)
│   ├── propuestas/                     ← Proyectos pedagógicos institucionales
│   └── about.md                        ← Página "Sobre mí"
├── quartz/                             ← Mapa de conceptos Quartz/Obsidian
│   ├── content/
│   │   ├── index.md                    ← Home — links a las 7 áreas (para el grafo)
│   │   ├── mecanica/                   ← Cinemática, dinámica, estática, energía
│   │   ├── gravitacion/
│   │   ├── materia/
│   │   ├── termodinamica/
│   │   ├── ondas/
│   │   ├── electricidad-y-magnetismo/
│   │   └── fisica-moderna/
│   ├── quartz.config.yaml              ← Configuración del sitio Quartz
│   └── quartz.ts                       ← Ordenamiento del Explorer por área temática
├── assets/css/extended/custom.css      ← Paleta X-Wing + dark mode
├── layouts/notes/list.html             ← Listado de secciones con logos y orden por weight
├── layouts/partials/home_info.html     ← Home con últimas notas (orden por lastmod)
├── assets/js/home-monogram.js          ← Dinámica de la firma caligráfica
├── content/identidad-visual.md         ← Diseño, animación y modelo físico
└── hugo.toml                           ← Configuración Hugo (locale es-AR, fechas DD/MM/YYYY)
```

---

## Diseño y paleta

Los badges de este README siguen [lemeit-design: tags y badges](https://github.com/lemeit/lemeit-design/blob/main/docs/badges.md): `flat-square`, etiqueta `#555555` y valor `#009688`; el naranja `#FF5722` se reserva para datos destacados. En GitHub se usan imágenes de Shields.io, no el CSS del portal. Se conserva la identidad propia de Hugo y Quartz.

La firma personal es una **L caligráfica**; su animación sigue una trayectoria diseñada mediante un modelo de masa, resorte y amortiguamiento. El encabezado es compacto y persistente. La explicación, demostración y ecuaciones están en [Identidad visual](https://profe.lemeit.ar/identidad-visual/) y el registro técnico en [identidad Lemeit](docs/identidad-lemeit.md).

### Paleta X-Wing Poe Dameron (modo claro)

| Variable CSS | Valor | Uso |
|---|---|---|
| `--primary` | `#9B3D00` | Links, headings |
| `--secondary` | `#5C2200` | Texto secundario, hover |
| `--theme` / `--entry` | `#FAF7F2` | Fondo crema cálido |
| `--code-bg` | `#F0EBE2` | Listas, bloques de código |

### Dark mode (sincronizado con Quartz)

| Variable CSS | Valor | Uso |
|---|---|---|
| `--theme` | `#1A1612` | Fondo |
| `--entry` | `#221E18` | Tarjetas |
| `--primary` | `#F2ECE4` | Texto principal — crema cálido |
| `--content` | `#E8DFD6` | Cuerpo de texto |
| Links en dark | `#B84800` general; `#F3A66A` en perfiles y navegación | Ajustes por componente |

Selector crítico: `:root[data-theme="dark"]` (no `.dark`) — coincide con la especificidad de PaperMod v8+.

---

## Quartz — Mapa de conceptos (`/conceptos/`)

El subdirectorio `quartz/` es un sitio Quartz v5 independiente, basado en notas Obsidian.

Conceptos conserva el encabezado persistente del portal con «Prof. Luciano Lamaita», idiomas y enlaces a Proyectos, Apuntes y Sobre mí. El componente `quartz/quartz/components/PortalHeader.tsx` se monta fuera de la raíz de navegación SPA; los enlaces al portal usan navegación normal. Su hoja `quartz/quartz/static/portal-header.css` ajusta los paneles laterales al espacio del encabezado sin modificar las notas ni sus rutas.
Se compila de forma independiente y se sirve en `profe.lemeit.ar/conceptos/`. En producción se publica **junto con Hugo en el mismo proyecto Cloudflare Pages**: la salida de Quartz se copia dentro de `public/conceptos/`.

### Configuración relevante (`quartz/quartz.config.yaml`)

- **Paleta**: sincronizada con Hugo — fondo `#1A1612`, links naranjas `#B84800`
- **Locale**: `es-ES`
- **Explorer**: orden temático por área (Mecánica → Gravitación → … → Física Moderna) definido en `quartz.ts`
- **Grafo local**: `depth: 2` — desde la home muestra áreas + sus conceptos directos
- **Grafo global**: disponible con el toggle del widget (ícono de red en el panel derecho)

### Favicon compartido con el portal

`/conceptos/` usa el mismo favicon que el resto de `profe.lemeit.ar`, para que cualquier pestaña abierta en una subcarpeta muestre el símbolo actual:

- `quartz/quartz/static/favicon.svg` — copia exacta de `static/favicon.svg`. `quartz/quartz/components/Head.tsx` lo emite como `rel="icon" type="image/svg+xml"`.
- `quartz/quartz/static/icon.png` (512 px) e `icon_2.png` (200 px) — rasterizados desde ese SVG. Se mantienen porque el plugin `favicon` de Quartz arma el `.ico` a partir de `icon.png` y porque son el respaldo para navegadores sin soporte de SVG.

Si cambia el símbolo: actualizar `static/favicon.svg`, copiarlo a `quartz/quartz/static/favicon.svg` y regenerar los dos PNG desde ese SVG.

### Ordenamiento del Explorer (`quartz/quartz.ts`)

El Explorer usa `slugSegment` (nombre de carpeta, ya limpio: `mecanica`, `gravitacion`, etc.)
para ordenar sin problemas de normalización de acentos:

```typescript
ExternalPlugin.Explorer({
  sortFn: (a, b) => {
    // areaOrder: ["mecanica", "gravitacion", "materia", ...]
    const pa = priorityOf(a.slugSegment)
    const pb = priorityOf(b.slugSegment)
    if (pa !== pb) return pa - pb
    return a.displayName.localeCompare(b.displayName, "es", ...)
  }
})
```

### Salud del vault (`scripts/`)

Los índices de área prometen conceptos que todavía no tienen nota. Mientras falten, el enlace devuelve 404 y el nodo no aparece en el grafo. Para medirlo antes de publicar:

```powershell
python scripts/check-vault-conceptos.py                      # informe + detalle
python scripts/check-vault-conceptos.py --json informe.json  # para el mapa
python scripts/mapa-cobertura.py informe.json docs/mapa-cobertura-conceptos.md
```

`check-vault-conceptos.py` sale con código 1 si hay enlaces roto, así que sirve como paso de CI. `mapa-cobertura.py` cruza lo que declara cada índice con los capítulos de Serway & Vuille y reescribe el [mapa de cobertura](docs/mapa-cobertura-conceptos.md).

### Plantilla de concepto

`quartz/content/templates/concepto.md` fija la estructura de una nota: en una frase, definición, fórmula, cuándo vale y cuándo no, error típico, ejemplo y relaciones. La carpeta `templates` está en `ignorePatterns`, así que Quartz no la publica.

Las relaciones se escriben con el nombre del archivo y sin carpeta (`[[velocidad]]`): Quartz resuelve por nombre, así que mover una nota de carpeta no rompe los enlaces.

### Grafo — conexiones

El `index.md` raíz tiene wikilinks a las 7 áreas con ruta explícita:
```markdown
- [[mecanica/index|Mecánica]]
- [[gravitacion/index|Gravitación]]
...
```
Esto garantiza que el grafo local muestre la red de conexiones desde la home.

---

## Sobre las Notas de Física

Las notas son una **traducción y adaptación al español** de:

> Bigler, J. — *Physics 1: Mechanics in Plain English*
> Lynn English High School, Lynn MA · [mrbigler.com](https://www.mrbigler.com)
> Licencia [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

Adaptación al español con autorización del autor.
Traducción y adaptación al español: **Prof. Lamaita**, Saladillo, Buenos Aires, 2026.

### Revisión editorial y figuras

La revisión iniciada el 13/10/2026 usa el PDF de octubre de 2025. El índice público incluye el enlace al original; cada capítulo muestra un estado sencillo de traducción/adaptación. El detalle técnico permanece en `docs/bigler-avance.md`, fuera del contenido Hugo. Regenerarlo con `python scripts/bigler-progress.py`. Las notas existentes no se consideran traducciones completas hasta cotejarlas. Los estados `traduccion_estado`, `cotejo_estado`, `figuras_estado` y `visual_estado` se guardan en el front matter y quedan pendientes si no están definidos.

Los 13 capítulos cuentan con notas desarrolladas de sus temas principales y figuras extraídas del PDF cuando corresponden. Esto no equivale a una traducción íntegra de todos los recuadros y ejercicios ni al cierre de la revisión editorial. Continúan la revisión transversal, el banco de ejercicios y la inspección visual exhaustiva. El registro de correspondencias está en [revisión de Bigler](docs/bigler-revision.md); el estado por nota, en [avance](docs/bigler-avance.md), y los pendientes, en [continuidad editorial](docs/contenido-pendientes.md). Las guías propias para alumnos permanecen en las materias, separadas de la adaptación de Bigler.

`scripts/extract-bigler-figures.py` automatiza la extracción de figuras registradas del PDF: usa Poppler para regiones con texto y trazos, o pypdf/Pillow para imágenes bitmap completas sin texto adyacente. Las regiones e identificadores adicionales están en `scripts/bigler-figure-regions.json`. Se inspecciona cada resultado; los PNG y su procedencia, página, coordenadas o identificador y hash de la fuente quedan en `static/images/diagramas/`.

```powershell
python scripts/extract-bigler-figures.py "C:\ruta\Notes-Physics-1.pdf"
```

El mapa Quartz contiene apuntes propios organizados según Serway y Vuille; es un recorrido separado de la traducción de Bigler.

### Herramientas complementarias

La sección **Herramientas Digitales** (`/notes/herramientas/`) incluye guías de uso:

- **Tracker** — análisis de video para física (MRU, MRUV, tiro oblicuo, etc.)
  - Cubre Tracker Online y Desktop, calibración, marcado de puntos, lectura de gráficos, exportación
  - Desarrollado por Douglas Brown (Cabrillo College) — [Open Source Physics](https://www.compadre.org/osp/)

---

## Instituciones

| Materia | Institución |
|---------|-------------|
| Introducción a la Física — 4° año | Colegio Madre Teresa + Instituto Niño Jesús (INJ) |
| Física — 5° año | Instituto Niño Jesús (INJ) |
| Física Clásica y Moderna — 6° año | Instituto Niño Jesús (INJ) |
| Laboratorio de Industrias — 7° TQ | EEST N°1 "Gral. Savio" |

---

## Customizaciones sobre PaperMod

| Archivo | Propósito |
|---------|-----------|
| `assets/css/extended/custom.css` | Paleta X-Wing + dark mode sincronizado con Quartz |
| `layouts/notes/list.html` | Listado de secciones con logos, weight, bloque Conceptos solo en `/notes/` |
| `layouts/partials/home_info.html` | Home con últimas 4 notas ordenadas por `lastmod` |
| `hugo.toml` | Locale `es-AR`, fechas `DD/MM/YYYY`, lastmod desde git |
| `static/favicon.svg` | Favicon — L caligráfica naranja; [identidad y variantes](docs/identidad-lemeit.md) |
| `static/images/logos/` | Logos institucionales |
| `static/images/diagramas/` | Capturas del libro de Bigler |

### Notas de implementación críticas

- **Dark mode**: usar `:root[data-theme="dark"]` (especificidad 0,2,0) para igualar a PaperMod; `.dark` no funciona
- **Links en dark mode**: revisar las reglas específicas de `custom.css`, `profile.css` y `site-header.css`; el perfil y la navegación tienen ajustes propios.
- **Secciones de notas**: cada `_index.md` tiene un `weight` único (1–6) para evitar orden indeterminado
- **Bloque "Conceptos de Física"**: solo aparece en `/notes/` gracias a `{{ if .Parent.IsHome }}`

---

## Desarrollo local

### Hugo (portal)

```powershell
cd C:\GitHub\aboutme
hugo server --buildDrafts
# → http://localhost:1313
```

Si durante la edición aparecen fragmentos de shortcodes (por ejemplo `>}}`), títulos cortados o soluciones desplegables sin título, detener el servidor y reconstruir desde cero. Se observó este fallo en la reconstrucción incremental de Hugo 0.163.2, incluso con `--disableFastRender`. Para una revisión estable del contenido, usar una vista sin reconstrucción incremental:

```powershell
hugo server --bind 127.0.0.1 --port 1313 --watch=false --disableLiveReload --noHTTPCache --destination work/hugo-cap03-preview
```

Con `--watch=false`, reiniciar el servidor después de editar y recargar las pestañas abiertas. Comprobar el HTML generado con `python scripts/check-hugo-content.py work/hugo-cap03-preview`. Este control detecta shortcodes sin resolver, figuras dentro de títulos y desplegables vacíos; no sustituye la inspección visual ni la validación matemática.

### Quartz (mapa de conceptos)

```powershell
cd C:\GitHub\aboutme\quartz
npm ci
npx quartz plugin install
npx quartz build --serve
# → http://localhost:8080
```

> La carpeta `public/` es generada automáticamente. **No forma parte del repo** (está en `.gitignore`).

---

## PDFs imprimibles

Las notas publicadas generan su versión A4 de dos columnas mediante GitHub Actions y muestran un botón de descarga cuando el archivo está disponible. Se edita únicamente el Markdown; la Action actualiza los PDFs afectados por cambios de texto, imágenes o diseño. Ver [flujo y opciones de PDF](docs/pdfs-imprimibles.md).

---

## Deploy

Los cambios en `main` activan la publicación automática de Cloudflare Pages. La cola y la compilación pueden demorar; confirmar el despliegue antes de afirmar que un cambio está online. Trabajar en una rama por tarea y revisar mediante PR. El workflow `generate-pdf.yml` actualiza los PDFs cuando cambian sus fuentes; un cambio exclusivo del README no activa ese workflow.

El build de producción combina ambos generadores. Está en [`build.sh`](build.sh) y el panel de Cloudflare sólo ejecuta:

```sh
bash build.sh
```

> [!warning] El campo del panel no acepta multilínea
> Si se pega el bloque completo con saltos de línea, Cloudflare lo colapsa en una sola y termina corriendo `hugo cd quartz ...`, que falla con `unknown command "cd" for "hugo"`. Por eso el build vive en el script y el panel tiene una sola instrucción.

El script hace, en orden:

```sh
hugo
cd quartz
npm ci
npx quartz plugin install --from-config
npx quartz build
cd ..
node scripts/fix-graph-slugs.mjs quartz/public/static/contentIndex.json
mkdir -p public/conceptos
cp -r quartz/public/* public/conceptos/
```

Si hiciera falta configurarlo sin el script, tiene que ser **una sola línea** unida con `&&`.

### El paso `fix-graph-slugs.mjs`

Es un arreglo del grafo, no del contenido. Las páginas de carpeta se indexan como `mecanica/index`, pero el plugin del grafo deduce la página actual desde la URL y la deja como `mecanica` (sin barra). Al no coincidir, el grafo local de un área mostraba **un solo punto** en lugar de sus subtemas; en el home y en las notas no se notaba.

El script lleva claves y enlaces del índice a la misma forma (verificado: de 1 nodo a 119 en la página de Mecánica). Si el archivo no existe, avisa y sigue: es cosmético y no debe tumbar un deploy.

**Una publicación manual debe subir el resultado combinado.** Subir solo la salida de Hugo elimina el mapa de conceptos del despliegue. Antes de publicar, comprobar que existen `index.html`, `en/about/index.html`, `conceptos/index.html`, los recursos de Quartz y ambos PDF de `cv/`. Después, verificar `/conceptos/`, una página interna del mapa y sus recursos, además del portal. No confundir que Hugo compile correctamente con la validación del sitio completo.

Ejecutar `python scripts/check-publication.py <directorio-combinado>` antes de subirlo. Este control falla si falta Quartz, una página esencial, un PDF o un recurso CSS/JS de las páginas revisadas.

Antes de enviar cambios, revisar `git status` y el diff, seleccionar solamente los archivos de la tarea y abrir un PR hacia `main`. No incluir salidas generadas manualmente ni cambios ajenos. Si Windows mantiene un PDF abierto, cerrar el visor y reintentar la sincronización; no descartar cambios locales para resolverlo.

---

## Contacto

«Sobre mí» (`/about/`) reúne la biografía, trayectoria, formación y descargas de resúmenes profesionales. `/cv/` conserva un acceso de redirección a la trayectoria. La presentación utiliza `layouts/profile.html` y estilos acotados en `assets/css/extended/profile.css`. Ver [fuentes y mantenimiento del perfil](docs/perfil-profesional.md). La explicación del logotipo está separada en `/identidad-visual/`, con enlace en el pie del sitio.

- 🌐 [profe.lemeit.ar](https://profe.lemeit.ar)
- 💼 [linkedin.com/in/llamaita](https://www.linkedin.com/in/llamaita/)
- 🐙 [github.com/lemeit](https://github.com/lemeit)

## Idiomas del portal

Inicio, Sobre mí y las fichas de proyectos tienen versiones ES, EN y chino simplificado. El español conserva sus rutas; el inglés usa `/en/` y el chino `/zh/`. Las traducciones se emparejan por nombre de archivo (`about.md` / `about.en.md`). El selector conserva la página cuando existe una traducción y vuelve al inicio del otro idioma si no existe.

Los apuntes y el mapa Quartz siguen en español. Las fichas inglesas de proyectos son presentaciones adaptadas, con enlaces a la documentación técnica completa en español; las aplicaciones y simulaciones mantienen sus interfaces originales. Cada perfil enlaza los resúmenes públicos disponibles para su idioma. No publicar documentos con datos personales.

El chino simplificado tiene el mismo alcance que el inglés, bajo `/zh/`, con selector **中文** y resumen público PDF en chino. Los nombres oficiales de instituciones y títulos académicos se conservan en su idioma original. La fuente Noto Sans SC se aloja localmente, con subconjuntos de caracteres para limitar la descarga; su licencia y procedencia están en `static/fonts/noto-sans-sc/`. Al ampliar el contenido chino, regenerar los subconjuntos para cubrir los caracteres nuevos.

Los títulos de pantalla heredan la tipografía del sitio. El formato de impresión de los apuntes conserva sus estilos propios. Las filas de apuntes centran verticalmente el número, los iconos y los enlaces.

## Relación con la portada Lemeit — 28/10/2026

[lemeit.ar](https://lemeit.ar/) es el portal común de proyectos y se publica desde `landing/` del repositorio `lemeit/eureka`, en el proyecto Pages `lemeit-landing`. No se genera con Hugo ni Quartz de este repositorio. Enlaza a Aire Escolar, a los materiales de `/notes/` y a [la presentación de Eureka AI](https://tutor.lemeit.ar/presentacion/), que ofrece acceso al tutor actual.

La L caligráfica de este portal identifica personalmente a Luciano Lamaita y no se utiliza en la portada de marca Lemeit. El favicon de esa marca es **Encuentro**, con crema, naranja óxido y verde azulado. El respaldo **Interacción** se conserva en el repositorio Eureka. Los estilos de Hugo/Quartz y sus rutas no cambiaron en esta tarea. Ver [portadas e identidad en la wiki](https://wiki.lemeit.ar/portal-lemeit/).


## Proyectos Lemeit y documentación — 12/11/2026

El [portal Lemeit](https://lemeit.ar/) presenta los proyectos; sus fichas docentes están en [Proyectos](https://profe.lemeit.ar/projects/) y la documentación común en [la wiki](https://wiki.lemeit.ar/).

| Proyecto | Aplicación o contenido | Documentación |
|---|---|---|
| Aire Escolar · AQ | https://app.lemeit.ar/aq/ | https://wiki.lemeit.ar/red-ambiental/01-aire-saladillo/ |
| EMAS | https://app.lemeit.ar/emas/ | https://wiki.lemeit.ar/red-ambiental/02-ema-saladillo/ |
| Calidad del Agua · WQ | https://app.lemeit.ar/wq/ | https://wiki.lemeit.ar/red-ambiental/03-agua-saladillo/ |
| Eureka AI | https://tutor.lemeit.ar/presentacion/ | https://wiki.lemeit.ar/eureka-tutor/ |
| TeX | https://tex.lemeit.ar/ | https://wiki.lemeit.ar/tex/ |
| SimProX · Simulación de procesos | https://sim.lemeit.ar/ | https://wiki.lemeit.ar/sim/ |
| Bestiario · Seres Térmicos | https://profe.lemeit.ar/projects/simus/bestiario/ | https://github.com/lemeit/simus |

TeX y SimProX son aplicaciones independientes con repositorios propios (`lemeit/lemeit-tex`, privado, y `lemeit/lemeit-sim`, público). No se editan ni se publican desde la antigua copia `apps/tex/` ni desde los HTML de Bestiario. TeX compila documentos en el navegador; SimProX calcula mediante un motor DWSIM externo. Bestiario es otro recorrido de simulaciones físicas y relato. Las identidades de las aplicaciones se conservan; las fichas y la portada comparten su propio estilo.
