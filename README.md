# Section 301 - Sourcing Strategy Portfolio

Interactive analytics portfolio quantifying the **Section 301 tariff impact** on US sourcing of
electric motors, generators, insulated wire and fiber-optic cable (**HTS 8501 + 8544**).

**Live site:** https://zumaralihassan-collab.github.io/section-301-sourcing-strategy/

**Author:** Mohammed Zumar Ali Hassan - MS Supply Chain Management (STEM), UT Dallas.

---

## Overview

US sourcing for power-distribution components was restructured by the 2018 Section 301 tariffs,
the 2020 USMCA implementation, and the COVID-era supply shock. This portfolio uses ten years of
USITC import data to quantify that restructuring, score the resulting supplier-concentration risk,
and frame forward-looking sourcing strategy through both econometric and game-theoretic lenses.

The headline finding: the US is **past the Section 301 inflection** (China share down from 22.1%
to 10.0%) but **not yet through diversification** - the displaced volume concentrated into a single
new supplier, Mexico (45% share), swapping one concentration risk for another.

---

## Scope

| Dimension | Detail |
|-----------|--------|
| Product scope | HTS 8501 (electric motors & generators) + HTS 8544 (insulated wire, cable, fiber-optic) |
| Trade flow | US Imports for Consumption - Customs Value |
| Geography | All 207 country-of-origin codes |
| Time window | January 2016 - February 2026 (full years 2016-2025 used in regressions) |
| Dataset size | 1,155 valid (HTS x Country x Metric) rows |
| 2025 combined value | $48.9B |
| Data source | USITC DataWeb |

### Analytical methods
- **Ordinary least squares (OLS)** regression on value and share
- **Segmented / piecewise regression** at the 2018 Section 301 breakpoint
- **Difference-in-differences (DiD)** with China treated, {Mexico, Vietnam, India} as control
- **Herfindahl-Hirschman Index (HHI)** for supplier concentration
- **Composite supplier-risk score** (60% 2025 share, 25% peak-to-2025 decline, 15% CAGR volatility)
- **Game theory** - Prisoner's Dilemma (x2) and Chicken Game framings

---

## What's inside the portfolio

- Executive KPI summary and six headline findings
- Pre / post-2018 segmented regression and the China-share decline
- Mexico vs China crossover and the China-alternative cohort (Vietnam, India, Malaysia, etc.)
- **Auto-rotating orthographic risk globe** with animated trade-flow arcs
- Longitude concentration band, HHI trend, and composite supplier-risk table
- Interactive **Kraljic quadrant**
- Three game-theory payoff matrices
- Seven strategy recommendations and a regression-coefficient appendix
- Full analyst profile with embedded, downloadable resume

---

## How this was made (tech stack and tools)

This is a **fully static, single-page site** - there is no server-side backend. Everything runs in
the browser and is hosted free on GitHub Pages.

### Data pipeline (the analytical "backend")
- **Excel** - data wrangling of the USITC DataWeb export and EOQ / concentration calculations
- **Python** - regression models (OLS, segmented, difference-in-differences) and statistical testing
- **Tableau** - original exploratory dashboards from the source study
- Source findings are documented in `Trade-Analysis-Report.pdf` (14-page analysis)

### Front end
- **HTML5 + CSS3** - hand-written, single self-contained file (`index.html`), no build step
- **Vanilla JavaScript (ES6)** - no framework, no bundler
- **Chart.js** (via CDN) - line, bar, and bubble charts
- **Custom SVG globe** - orthographic projection math written from scratch (no mapping library),
  animated with `requestAnimationFrame`; graticule, continent silhouettes, glowing risk nodes,
  pulsing halos, and animated great-circle trade arcs; pause-on-hover interaction
- **CSS custom properties** for the executive dark theme, responsive CSS grid, scroll-reveal via
  `IntersectionObserver`

### Hosting / deployment
- **Git + GitHub** for version control
- **GitHub Pages** (deploy from `main` / root) for hosting, HTTPS enforced

### Design notes
- Annual chart series are reconstructed from the report's reported anchor points and trend
  coefficients for visualization; exact methodology and coefficients are in the report PDF.

---

## Files

| File | Purpose |
|------|---------|
| `index.html` | The interactive portfolio (self-contained, no dependencies to install) |
| `Trade-Analysis-Report.pdf` | Full 14-page analysis report and methodology |
| `Zumar-Ali-Resume.pdf` | Author resume |
| `README.md` | This document |

---

## Run locally

Open `index.html` in any modern browser. No server or build step required.

## Deploy (GitHub Pages)

Push these files to a repository's `main` branch, then enable
**Settings -> Pages -> Deploy from a branch -> main / root**. The site publishes at
`https://<username>.github.io/<repo-name>/`.

---

*Built by Zumar Ali. Dataset: USITC DataWeb - US Imports for Consumption - HTS 8501 + 8544 - 2016-2026.*
