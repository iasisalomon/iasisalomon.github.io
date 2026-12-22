# iasisalomon.pages.dev

Personal portfolio and blog of **Iasi Salomon** — Technical Delivery Manager. Live at [iasisalomon.pages.dev](https://iasisalomon.pages.dev).

Built with [Astro 5](https://astro.build), deployed on Cloudflare Pages.

## Commands

The project uses **pnpm** (`pnpm-lock.yaml` is the only lockfile). Don't add a `package-lock.json` or `yarn.lock`.

Versions are pinned so Cloudflare Pages builds the same way as your machine. Without the pins, it falls back to Node 18 and pnpm 8, which can't read the lockfile.

- **Node:** 22, set in `.nvmrc`.
- **pnpm:** the `packageManager` field in `package.json` (Corepack installs that exact version). Change it with `pnpm self-update`, then run `pnpm install` so the lockfile records the new version.
- **Build scripts:** `pnpm-workspace.yaml` (`allowBuilds`) approves the install scripts for esbuild and sharp. A new dependency with an install script needs an entry there, or the install stops.

| Command        | Action                                   |
| -------------- | ---------------------------------------- |
| `pnpm install` | Install dependencies                     |
| `pnpm dev`     | Start the dev server at `localhost:4321` |
| `pnpm build`   | Build the production site to `./dist/`   |
| `pnpm preview` | Preview the production build locally     |
| `pnpm thumbs`  | Generate gallery thumbnails (see Images) |

## Structure

```
src/
├── components/       # Homepage sections (Hero, About, Experience, SelectedWork,
│                     # Engineering, Writing, Skills, Organizations,
│                     # Testimonials, Contact)
│                     # plus shared Navbar, SEO, CustomFooter and ProjectCard
├── layouts/
│   ├── MainLayout.astro     # Root HTML shell for every page
│   └── LongformLayout.astro # Shared reading layout for case studies and posts
├── styles/
│   └── global.css         # Design tokens and the few truly global rules
├── i18n/
│   ├── index.ts           # Languages, t(), localePath(), pick(), dates
│   ├── en.json            # Interface text in English
│   └── es.json            # Interface text in Spanish (same keys)
├── views/                 # Page bodies shared by both languages
│   ├── HomePage.astro, BlogIndexPage.astro, BlogPostPage.astro,
│   ├── ProjectsIndexPage.astro, CaseStudyPage.astro, NotFoundPage.astro
│   └── paths.ts           # getStaticPaths for posts and case studies
├── pages/                 # Thin route files that only pick the language
│   ├── index.astro, 404.astro, rss.xml.ts, blog/, projects/   # English
│   └── es/                # The same routes in Spanish
├── data/
│   ├── projects.json      # Projects (Selected work, Engineering, /projects/, case studies)
│   ├── experience.json    # Roles shown in Experience
│   ├── testimonials.json  # Testimonials
│   ├── organizations.json # "Teams and organizations" logos
│   ├── queries.ts         # Read access to the collections above
│   ├── areas.ts           # Project categories and their colors/gradients
│   ├── blog/{en,es}/      # Blog posts (Markdown), one folder per language
│   └── caseStudies/{en,es}/ # Long-form case studies (Markdown)
├── content.config.ts      # Collection schemas (Markdown and JSON data)
└── consts.ts              # LINKS, NAV_LINKS, BLOG_CATEGORIES, FACTS
```

## Content

### Languages

The site is in English at `/` and Spanish at `/es/` (Astro's `i18n` routing in `astro.config.mjs`). Every page has the same path after the prefix in both languages, so the language switcher in the navbar only adds or removes `/es`.

- **Interface text** (headings, buttons, labels) lives in `src/i18n/en.json` and `es.json`. Both files must have the same keys; the build fails otherwise. Components use `t('section.key')`.
- **Markdown** lives in one folder per language: `src/data/blog/en/<slug>.md` and `src/data/blog/es/<slug>.md`. A translation is the file with the same name in the other folder. Each file is a complete document.
- **JSON text** is written `{ "en": "…", "es": "…" }` where it differs by language, or as a plain string where it doesn't (names, stack items). Testimonial quotes and job titles stay in their original English.
- **A post in only one language** (a file in just one folder) has a page only in that language. The other language's archive still lists it, with a language badge, and its switcher goes to the other language's blog.
- **SEO:** each page lists its versions as `hreflang` alternates (`x-default` is English), the sitemap does the same, and each language has its own feed (`/rss.xml`, `/es/rss.xml`).
- **404:** Cloudflare Pages serves the nearest `404.html`, so a build hook in `astro.config.mjs` writes the Spanish one to `dist/es/404.html`.

### Blog posts

Markdown files in `src/data/blog/<lang>/`, validated by the `blog` collection schema. Required frontmatter: `title`, `description`, `pubDate`. Optional: `updatedDate`, `heroImage`, `heroImageAlt`, `category` (`tech` | `business` | `other`), and `award`. The folder sets the language.

Blog categories are defined in `src/consts.ts` (`BLOG_CATEGORIES`) and the `category` enum in `src/content.config.ts` is built from that list.

### Case studies

Markdown files in `src/data/caseStudies/<lang>/`. Each file's name must match a project slug in `src/data/projects.json` — the catalog entry supplies shared metadata (date, skills, links), while the Markdown body holds the narrative. Optional frontmatter: `role`, `timeframe`, `outcome`, `metaDescription` (up to 160 characters, for search engines), `heroImage`, `gallery`.

### Data files (JSON)

The JSON files in `src/data/` work as the site's database. Each one is a content collection (schemas in `src/content.config.ts`, validated at build time), and components read them only through `src/data/queries.ts`.

| File | What it holds |
| ---- | ------------- |
| `projects.json` | Every project; all of them are listed in the `/projects/` archive, filtered by area. Featured projects with a `status` lead Engineering; other featured projects are the Selected work cards and describe the card in `card`. |
| `experience.json` | One entry per role. Titles, employers and dates must match the CV and LinkedIn. Consecutive roles at the same organization are grouped. |
| `testimonials.json` | Testimonials. |
| `organizations.json` | "Teams and organizations" logos. |

Rules shared by every file:

- Each entry has a unique kebab-case `slug`.
- `featured: true` puts an entry on the homepage; the rest show only in full listings.
- The order of entries in the file is the order on the site (except experience, which is sorted by date).
- Text can use `{fact}` placeholders (e.g. `{teamSize}`) for the headline numbers in `FACTS` (`src/consts.ts`). An unknown name fails the build.
- Text that differs by language is `{ "en": "…", "es": "…" }` (see Languages).

### Images

`public/` holds the optimized images the site serves (WebP, max 1600px wide). Full-size source photos live in `originals/`, which mirrors the `public/` paths (e.g. `originals/images/gallery/axiecon/`). It is ignored by git and not deployed, so it exists only on your machine: back it up separately. Keep the originals there when adding or re-optimizing photos. Never delete one: when a file in `public/` is replaced by an optimized version, move the old file into `originals/`.

- **Gallery photos:** after adding photos to `public/images/gallery/<folder>/`, run `pnpm thumbs`. It writes WebP thumbnails sized for the 3:2 grid tiles into a `thumbs/` folder next to them (`--force` regenerates them). Project pages show the thumbnail and the lightbox opens the full-size photo. A photo without a thumbnail falls back to the full-size file.
- **Logos** (`public/images/brands/`): WebP or SVG at about 2× the displayed size, so at most 400×144 for the "Teams and organizations" tiles.
- **Portrait:** `cara.webp` (520px) is what pages display. `cara.jpg` stays only as the SEO/social image.
- **Favicons:** `public/assets/favicon.ico` (16/32/48px) and `public/apple-touch-icon.png` (180px). The original 128px source is `originals/assets/favicon-128.png`.

### Links and navigation

Contact links (email, LinkedIn, GitHub, Calendly) live in `LINKS`, and the homepage section links in `NAV_LINKS` (both in `src/consts.ts`). The navbar and footer render from `NAV_LINKS`, so its order must match the section order in `src/views/HomePage.astro`.

## Key patterns

- **Context-aware Navbar** — the same section links everywhere; on the blog, the projects archive and case studies, the current section's link points to its archive. On the homepage the active section is tracked on scroll, client-side.
- **MainLayout** — root HTML shell for all pages: SEO tags, the pre-paint theme script, Bootstrap's stylesheet and the global stylesheet.
- **SEO** — dedicated `SEO.astro` component, sitemap via `@astrojs/sitemap`, RSS via `@astrojs/rss`, and `public/robots.txt`.

## Front-end standard

Everything the site loads is served from its own domain. **No CDN links**: add libraries with `pnpm add` and bundle them.

### CSS

- **Bootstrap** comes from npm. `MainLayout.astro` links its stylesheet by URL (`bootstrap/dist/css/bootstrap.min.css?url`) at the top of `<head>`, so all of our CSS loads after it and overrides it. Don't change it to a plain `import`: Astro would then decide the order and can place page styles before Bootstrap.
- **`src/styles/global.css`** holds the design tokens (`:root` and `[data-theme="dark"]`), dark-mode shims for Bootstrap utilities, and rules that really are site-wide (base elements, badges, `.py-6`, `.section-divider`, the 76px navbar height and the offsets that depend on it). It is imported in `MainLayout.astro`, so Astro minifies and hashes it.
- **Component styles stay in the component's `<style>` block**, not in `global.css`. Don't style a component's classes or IDs globally (for example `.nav-link` or `#about p`), and avoid `!important` overrides that fight a component's own rules.
- Use colors, spacing and radii from the tokens (`var(--color-…)`, `var(--space-…)`) so both themes keep working.
- Don't reuse Bootstrap's component class names (`.card`, `.card-title`, …) for custom markup. Prefix them instead (for example `.blog-card-title`).
- Give `@keyframes` unique names. Keyframe names are global even in scoped styles.

### Icons

Icons are inline SVGs from [astro-icon](https://www.astroicon.dev) with the Iconify Font Awesome 6 sets (`@iconify-json/fa6-solid`, `fa6-regular`, `fa6-brands`). No icon fonts.

```astro
---
import { Icon } from 'astro-icon/components';
---
<Icon name="fa6-solid:arrow-right" class="ms-1" aria-hidden="true" />
```

- Names are `set:icon`, e.g. `fa6-brands:github`. Browse names at [icones.js.org](https://icones.js.org).
- Data files use the same format: the `icon` field in `src/data/projects.json` is validated by `src/content.config.ts` and fails the build on anything else.
- Decorative icons get `aria-hidden="true"`. An icon-only button needs an `aria-label`.
- To style icons, target `svg` (e.g. `.read-cta svg`), not `i`.

### JavaScript

- Use Astro `<script>` tags (bundled modules) and import only the Bootstrap plugins you need, e.g. `import Collapse from 'bootstrap/js/dist/collapse'`. There is no global `window.bootstrap`.
- Importing a plugin also enables its `data-bs-*` attributes (the navbar toggler relies on this).
- Load page-specific libraries lazily. Tooltip and Popper are only imported on pages that contain `[data-bs-toggle="tooltip"]`.
- `is:inline` is only for code that must run before first paint (the theme script in `MainLayout.astro`).

### Old URLs and 404

`src/pages/404.astro` is a normal site page (navbar, footer, links to home, projects and blog) marked `noindex`. When a URL changes or a page is removed, add a 301 to `public/_redirects` so existing links and search results keep working.

### Response headers

`public/_headers` (Cloudflare Pages) sets cache and security headers:

- `/_astro/*` is cached for a year as immutable, which is safe because those file names are content-hashed.
- `/images/*` is cached for a week.
- Every page gets `nosniff`, `Referrer-Policy`, `X-Frame-Options: DENY` and a `Permissions-Policy`.
- The Content-Security-Policy is **enforced**. It allows `'self'`, the theme script by its `sha256-` hash, and Cloudflare Web Analytics (which Pages injects). If you add an external service (embed, analytics, font), add its host to the CSP or the browser will block it.
- Astro is configured never to inline scripts or styles (`astro.config.mjs`), and `pnpm build` runs `scripts/check-csp.mjs`, which fails if a page has inline code the CSP would block. After editing the theme script, copy the new hash it prints into `public/_headers`.

## Line endings

All text files use **LF** (`\n`), both in the repository and in working copies, on every OS.

- `.gitattributes` (`* text=auto eol=lf`) enforces it in Git and overrides each machine's `core.autocrlf`, so Windows checkouts stay LF and Git no longer warns about LF/CRLF conversion. Images, fonts and other binaries are marked `binary` and never converted.
- `.editorconfig` tells editors to save new files with LF, UTF-8 and a final newline.

If a file ever shows up with CRLF, re-normalize it:

```bash
git add --renormalize .
```
