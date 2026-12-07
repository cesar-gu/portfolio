# AGENTS.md

Guía para agentes de IA (y personas) que trabajen en este repositorio. Describe cómo está montado el proyecto, las convenciones a seguir y las trampas conocidas. Para la visión general, ver [`README.md`](./README.md).

## Resumen

Portfolio personal de César Gutiérrez: sitio **estático de una sola página** en **Astro 5 + Vue 3 + Tailwind 3 + TypeScript**, desplegado en GitHub Pages bajo `https://cesar-gu.github.io/portfolio`. Contenido en español.

## Antes de ejecutar nada

```bash
nvm use          # Node 22.14.0 según .nvmrc
npm ci
```

Verificación habitual tras un cambio:

```bash
npm run type-check && npm run lint && npm run build
npx prettier --check <ficheros tocados>
```

No hay tests unitarios ni e2e. La validación es type-check, lint, build y revisión visual con `npm run dev`.

## Arquitectura

- **`src/data/portfolio.json` es la única fuente de contenido.** Cambios de CV, proyectos, habilidades o textos del hero se hacen ahí, no en los componentes.
- `src/pages/index.astro` lee el JSON, ordena `work` y `education` por fecha descendente, compone las secciones, define SEO/JSON-LD/GA e inicializa AOS.
- Cada sección es un componente Vue en `src/components/`, hidratado con `client:load` desde `index.astro`. (El sitio **no** es "zero JS": todo se hidrata.)
- Tipos en `src/models/` (re-exportados por `index.ts`). Si cambias la forma del JSON, actualiza el modelo correspondiente.
- Lógica compartida en `src/utils/` (`date`, `tech`, `social`, `carousel`, `interpolation`) y `src/composables/useProjectCarousel.ts`.
- Iconos SVG: un componente por icono en `src/components/icons/` (`Icon*.vue`). No pegues SVG inline en componentes; crea o reutiliza un `Icon*`.
- Piezas reutilizables: `SectionHeader`, `SocialLink`, `Card`. Úsalas antes de duplicar marcado.

### Secciones y anclas

`Navigation` enlaza a `#projects`, `#skills`, `#experience`, `#education` y `#main-content` (skip link). Orden en la página: Hero → Proyectos → Habilidades → Experiencia → Educación → Footer. Si añades una sección, dale `id` y actualiza ambos menús (escritorio y móvil) en `Navigation.vue`.

## Convenciones

- **Idioma**: textos de UI, contenido y mensajes en español. Código, nombres de variables y commits en inglés.
- **Commits**: estilo convencional corto (`feat:`, `impr:`, `fix:`…), como en el historial.
- **Prettier** (`.prettierrc.json`): comillas simples, `;`, `printWidth` 100, `trailingComma: es5`, plugin de Astro.
- **Vue**: `<script setup lang="ts">`, props tipadas con los modelos de `src/models`.
- **Tailwind**: clases utilitarias; paleta propia en `tailwind.config.js` (`primary` 50–900 con `primary-400 = #0066cc`, `accent.orange`, `accent.green`) y animación `animate-morph-pulse`. `applyBaseStyles: false`: los `@import 'tailwindcss/*'` están en el `<style is:global>` de `index.astro`.
- **Fuentes**: Inter (cuerpo) y Space Grotesk (títulos), locales vía `src/styles/fonts.css`. No añadas fuentes por CDN.
- **Animaciones**: atributos `data-aos`; AOS se importa desde npm en el `<script>` de `index.astro`. Respeta `prefers-reduced-motion`.
- **Accesibilidad (objetivo WCAG 2.1 AA)**: landmarks y roles correctos, `aria-label` en enlaces/botones con solo icono, `aria-hidden="true"` en SVG decorativos, foco visible (`focus:ring-*`), un solo `h1`, jerarquía de headings coherente, `alt` descriptivo.

## Trampas conocidas

1. **Prefijo `/portfolio`**: `astro.config.mjs` define `base: '/portfolio'`. Las rutas a assets en el JSON (`basics.image`, `fileUrl`) y en `index.astro` (favicon) llevan el prefijo escrito a mano. Una ruta sin prefijo funciona mal en producción.
2. **URL del sitio duplicada**: `https://cesar-gu.github.io/portfolio` aparece en `astro.config.mjs` (`site`), `index.astro` (canonical, OG, JSON-LD), `sitemap.xml.ts` (vía `basics.url`) y `public/robots.txt`. Cambia todas a la vez si hay dominio nuevo.
3. **Años de experiencia**: `basics.summary` usa el placeholder `{year}`, que `interpolateYears` sustituye por `añoActual - expertise.startOfExperience`. No escribas el número a mano.
4. **Detección de tecnologías**: `ExperienceCard` extrae badges buscando los términos de `knownTechs` en los `highlights`. Para que aparezca una tecnología nueva, añádela a `knownTechs`.
5. **Fechas**: `work[].startDate/endDate` y `projects[].startDate` son `YYYY-MM`; `endDate` vacío significa "Actualidad". En `education` las fechas son solo año (`YYYY`).
6. **SEO hardcodeado en `index.astro`**: título, descripción y keywords (con "10+ años") están como cadenas literales, no derivadas del JSON. Mantenlos coherentes con el contenido.
7. **Versión de Node**: `.nvmrc` pide 22.14.0 pero el workflow de CI usa Node 20. Ambas funcionan hoy; si usas APIs de Node recientes, alinea la CI.
8. **CI laxa**: en `deploy.yml`, lint, format y type-check tienen `continue-on-error: true`. Solo el build bloquea el despliegue, así que valida en local.
9. **Lighthouse CI**: `lighthouserc.json` apunta al puerto **4322**, no al 4321 por defecto de Astro. Sirve el preview con `--port 4322`.
10. **Docs históricos inexistentes**: versiones anteriores de la documentación mencionaban ficheros como `REFACTORING_SUMMARY.md` o `ACCESSIBILITY_*.md` y "Astro 6"; no existen en el repo y el proyecto usa Astro 5.
11. **Directorio `.agents/skills/`**: contiene skills de terceros (`frontend-design`, `seo-audit`) para asistentes de IA. No forma parte del sitio; no lo modifiques sin motivo.

## Despliegue

Push a `main` → GitHub Actions (`.github/workflows/deploy.yml`) → build → GitHub Pages. Los commits en `main` publican en producción, así que trabaja en ramas `feature/*` y abre PR. No hagas push a `main` ni fuerces historial sin que se pida.

## Tareas habituales

- **Actualizar CV / añadir experiencia**: editar `work` en `portfolio.json`; si menciona tecnologías nuevas, actualizar `knownTechs`.
- **Añadir proyecto**: nuevo objeto en `projects` (campos en `src/models/Project.ts`); los `featured` salen primero en el carrusel.
- **Nueva habilidad**: añadir a una categoría de `skills`, o crear categoría nueva.
- **Nuevo icono**: crear `src/components/icons/IconXxx.vue` siguiendo el patrón de los existentes.
- **Cambiar paleta o fuentes**: `tailwind.config.js` / `src/styles/fonts.css`, y revisar el contraste.

## Pendientes conocidos

- Mejorar contraste en algunos badges (objetivo 4.5:1).
- Revisión manual con lector de pantalla y validación WAVE.
- Imagen social en SVG (`social-card.svg`): algunas redes no renderizan SVG en previews; valorar PNG/JPG.
- Sin tests automatizados.
