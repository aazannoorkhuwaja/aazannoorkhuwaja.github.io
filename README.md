# Aazan Noor Khuwaja — Portfolio

Personal engineering portfolio for **Aazan Noor Khuwaja**, a 5th-semester Computer Science undergraduate at **FAST-NUCES Karachi**.

The site highlights selected work across software engineering, databases, AI/ML, and open-source tooling, with longer-form writing for technical project stories.

## Stack

- **Hugo** static site generator
- **Blowfish** theme with project-level overrides
- Custom homepage partial in `layouts/partials/home/custom.html`
- Custom navigation in `layouts/partials/header/basic.html`
- Custom styles in `assets/css/custom.css` plus page-level stylesheets in `static/css/` (see below)
- **GitHub Pages** deployment through GitHub Actions

## Local development

### Prerequisites

- Hugo Extended `0.159.1`
- Git

```bash
git clone https://github.com/aazannoorkhuwaja/aazannoorkhuwaja.github.io.git
cd aazannoorkhuwaja.github.io
hugo server -D
```

Open `http://localhost:1313`.

## Production build

```bash
hugo --minify
```

Generated output is written to `public/`.

## Content structure

```text
content/
├── page/
│   ├── about.md
│   ├── contact.md
│   └── projects.md
└── post/
    ├── _index.md
    ├── adaptive-a-star.md
    ├── agentic-ai.md
    ├── backend-day-01.md
    └── flashyt.md
```

Project screenshots and diagrams shown on the site live in `static/img/projects/` so that changes in the project repositories cannot break them. Writing cover art lives in `static/img/writing/`.

## Portfolio customization

Custom work is kept outside the vendored Blowfish theme wherever possible:

- `layouts/partials/home/custom.html` — homepage composition
- `layouts/partials/header/basic.html` — portfolio navigation
- `layouts/post/`, `layouts/series/`, `layouts/categories/`, `layouts/partials/writing/` — writing list, series, and category pages
- `config/_default/` — navigation, author identity, and theme behavior

Styles currently load in this order:

1. `assets/css/custom.css` — base visual system, loaded automatically by Blowfish
2. `layouts/partials/extend-head.html` — inline header and mobile-menu styles
3. `static/css/portfolio-polish.css` and `static/css/portfolio-final.css` — homepage and page refinements
4. `static/css/writing-taxonomy.css` and `static/css/writing-series.css` — writing pages
5. `layouts/partials/extend-head-uncached.html` — inline cover-image sizing

Later layers override earlier ones, many with `!important`. Merging them into `custom.css` is a worthwhile future clean-up but needs a visual check of every page.

The header intentionally uses normal document flow rather than Blowfish's fixed-header mode so page titles and article content never sit underneath the navigation.

## Deployment

The default production branch is `master`. Pushes to `master` trigger the Hugo build and GitHub Pages deployment workflow in `.github/workflows/hugo.yaml`.

The workflow builds the Hugo site first and deploys only the generated `public/` output.

## Portfolio goals

1. Projects and outcomes before generic skill claims.
2. Clear contribution statements for team projects.
3. Measurable evidence where a project supports it.
4. Simple, readable presentation without unnecessary visual effects.
5. Responsive and keyboard-accessible interactions with reduced-motion support.

## Links

- Website: https://aazannoorkhuwaja.github.io/
- GitHub: https://github.com/aazannoorkhuwaja
- LinkedIn: https://www.linkedin.com/in/aazan-noor-khuwaja-cs/
