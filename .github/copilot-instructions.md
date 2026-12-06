# Copilot Instructions — CPS Proyectos Portal (`domoprac/cpsproyectos`)

Follow these repository rules on every task and Pull Request:

## 1. Architecture & Hosting Split
- This repository contains static HTML/CSS/JS showcase and landing pages for **CPS Proyectos** (`https://cpsproyectos.com`).
- **Production (`cpsproyectos.com`):** Hosted manually on **Webempresa** (`public_html/`).
- **Preview:** Served via GitHub Pages (`https://domoprac.github.io/cpsproyectos/`).
- **Interactive Apps:** Hosted separately on **Railway** and linked from these landing pages.

## 2. Visual Identity & Subproject Differentiation
- Master landing (`index.html`) strictly follows root `DESIGN.md` (**Mineral & Surveying Pine**).
- Dedicated subproject landings MUST maintain their own distinct visual identity defined in their subproject `DESIGN.md` (e.g., `simulador-rehabilitacion/DESIGN.md` uses **Piedra Caliza, Pizarra Arquitectónica y Terracota**) so they do not look identical to the master landing.
- **NEVER** reintroduce legacy references to Santacara, Casa del Médico, or `AgenteNavarra` in `simulador-rehabilitacion/index.html` or `index.html`; explain the CPS (Complex Problem Solving) methodology fundamentals instead.

## 3. Git Workflow & Untracked Files Hygiene
- Always work in a **feature branch and Pull Request** (never push directly to `main`).
- Keep relative links working both at `https://cpsproyectos.com/` and `https://domoprac.github.io/cpsproyectos/`.
- **NEVER** stage, commit, modify, or delete local untracked artifacts (`agro/index_downloaded.html`, `domo-free/`).
