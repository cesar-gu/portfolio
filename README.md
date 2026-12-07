# Portfolio — César Gutiérrez

Portfolio personal de César Gutiérrez, desarrollador Frontend (Angular y Vue) con sede en León, España.

🌐 **https://cesar-gu.github.io/portfolio** · 📦 [github.com/cesar-gu/portfolio](https://github.com/cesar-gu/portfolio)

Sitio estático de una sola página cuyo contenido (experiencia, estudios, habilidades y proyectos) se alimenta de un único fichero JSON.

## Stack

| Área        | Tecnología                                                                |
| ----------- | ------------------------------------------------------------------------- |
| Framework   | [Astro](https://astro.build) 5 (`output: 'static'`)                       |
| UI          | Vue 3 (`<script setup>` + TypeScript) vía `@astrojs/vue`                  |
| Estilos     | Tailwind CSS 3 (`@astrojs/tailwind`, sin estilos base)                    |
| Animaciones | [AOS](https://michalsnik.github.io/aos/) (instalado como dependencia npm) |
| Fuentes     | Inter y Space Grotesk, autoalojadas en `src/assets/fonts`                 |
| Calidad     | ESLint 8, Prettier 3, `tsc --noEmit`, Lighthouse CI                       |
| Despliegue  | GitHub Actions → GitHub Pages                                             |

## Requisitos

- Node.js **22.14.0** (ver `.nvmrc`)
- npm

```bash
nvm use
npm ci
```

## Comandos

| Comando              | Descripción                                                 |
| -------------------- | ----------------------------------------------------------- |
| `npm run dev`        | Servidor de desarrollo (`http://localhost:4321/portfolio/`) |
| `npm run build`      | Genera el sitio estático en `dist/`                         |
| `npm run preview`    | Sirve `dist/` en local                                      |
| `npm run lint`       | ESLint sobre `src` (`.ts`, `.astro`, `.vue`)                |
| `npm run format`     | Prettier (escribe cambios)                                  |
| `npm run type-check` | Comprobación de tipos con `tsc --noEmit`                    |

> El sitio se publica bajo el subdirectorio `/portfolio` (`base` en `astro.config.mjs`), por lo que todas las URLs locales llevan ese prefijo.

## Estructura

```
src/
├── pages/
│   ├── index.astro          # Página única: SEO, JSON-LD, composición de secciones, init de AOS
│   └── sitemap.xml.ts       # Endpoint estático que genera sitemap.xml
├── components/
│   ├── Navigation.vue       # Navbar fija con anclas y redes sociales
│   ├── HeroSection.vue      # Cabecera: rol, nombre, foto, resumen, tecnologías destacadas
│   ├── ProjectsSection.vue  # Carrusel de proyectos personales
│   ├── ProjectCard.vue
│   ├── SkillsShowcase.vue   # Habilidades por categorías
│   ├── ExperienceSection.vue / ExperienceCard.vue
│   ├── EducationSection.vue # Estudios + formación complementaria
│   ├── Footer.vue
│   ├── SectionHeader.vue, SocialLink.vue, Card.vue   # Piezas reutilizables
│   └── icons/               # Iconos SVG como componentes Vue (Icon*.vue)
├── composables/useProjectCarousel.ts   # Lógica del carrusel (páginas, resize, swipe)
├── models/                  # Interfaces TypeScript (Basics, Experience, Project, …)
├── utils/                   # date, tech, social, carousel, interpolation
├── styles/fonts.css         # @font-face de fuentes locales
└── data/portfolio.json      # ÚNICA fuente de contenido
public/
├── docs/                    # PDFs del TFG y TFM
├── images/                  # profile.webp, social-card.svg
├── favicon.svg
└── robots.txt
```

## Contenido: `src/data/portfolio.json`

Todo el contenido se edita aquí; no hay textos de CV hardcodeados en los componentes.

| Clave        | Contenido                                                                                                      |
| ------------ | -------------------------------------------------------------------------------------------------------------- |
| `basics`     | Nombre, marca, rol, resumen (con placeholder `{year}`), foto, email, perfiles sociales, tecnologías destacadas |
| `work`       | Experiencia laboral (se ordena por `startDate` descendente en `index.astro`)                                   |
| `education`  | Titulaciones, con PDF opcional (`fileUrl`)                                                                     |
| `skills`     | Categorías de habilidades con `keywords`                                                                       |
| `knownTechs` | Lista de tecnologías que se detectan automáticamente en los `highlights` de cada experiencia                   |
| `expertise`  | `startOfExperience` (año de inicio) y contadores; los años de experiencia se calculan en build/runtime         |
| `trainings`  | Cursos y formación complementaria                                                                              |
| `projects`   | Proyectos personales (ver modelo en `src/models/Project.ts`)                                                   |

### Añadir un proyecto

Añade un objeto al array `projects`:

```json
{
  "id": "mi-proyecto",
  "name": "Mi Proyecto",
  "description": "…",
  "shortDescription": "…",
  "url": "https://…",
  "repository": "https://github.com/…",
  "startDate": "2026-01",
  "highlights": ["…"],
  "technologies": ["Astro", "Vue"],
  "featured": true,
  "status": "active"
}
```

`status` admite `active | inactive | archived`; `url`, `repository`, `endDate`, `role` y `team` son opcionales. Los proyectos `featured` aparecen primero en el carrusel.

## SEO y analítica

- Metadatos, Open Graph, Twitter Card y canonical definidos en `src/pages/index.astro`.
- JSON-LD: `Person`, `WebSite` y `ContactPage`.
- `sitemap.xml` generado desde `src/pages/sitemap.xml.ts` (home + PDFs); `robots.txt` en `public/`.
- Google Analytics 4 (gtag) y verificación de Search Console en el `<head>`.

## Accesibilidad

Enlace _skip-to-content_, landmarks (`nav`, `main`, `contentinfo`), `aria-label` en enlaces e iconos, SVG decorativos con `aria-hidden`, anillos de foco visibles y respeto de `prefers-reduced-motion`.

## Calidad y Lighthouse

Los umbrales de `lighthouserc.json` son: rendimiento ≥ 0.85, accesibilidad ≥ 0.9, buenas prácticas ≥ 0.85 y SEO ≥ 0.9. La configuración apunta a `http://localhost:4322/portfolio/`, así que hay que servir el sitio en ese puerto:

```bash
npm run build
npm run preview -- --port 4322 &
npx lhci autorun
```

## Despliegue

`.github/workflows/deploy.yml` se ejecuta en cada push a `main`:

1. `npm ci` (Node 20 en CI)
2. ESLint, Prettier (`--check`) y type-check — con `continue-on-error`, **no bloquean** el despliegue
3. `npm run build`
4. Publicación de `dist/` en GitHub Pages

Requiere en el repositorio: _Settings → Pages → Source: GitHub Actions_.

## Flujo de ramas

`main` es la rama de producción (cada push despliega). El trabajo se hace en ramas `feature/*` o `develop` y se integra en `main` mediante PR.

## Documentación para agentes

Convenciones y advertencias para asistentes de IA en [`AGENTS.md`](./AGENTS.md).
