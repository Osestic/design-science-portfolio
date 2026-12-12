# Team 1 — Design Portfolio

DESCI 501/ME 455 Analytical Product Design · University of Michigan
Gate Review 1: Product Definition and Market Analysis · Gate Review 2: Product Concept · Gate Review 3: Detailed Design and Validation

Live site: https://osestic.github.io/design-science-portfolio/

## Working on it

Static HTML — no build step, no dependencies. Clone, open `index.html`, edit the
files directly.

```bash
git clone https://github.com/Osestic/design-science-portfolio.git
cd design-science-portfolio
python -m http.server 8000     # then open http://localhost:8000
```

Commit and push as normal; GitHub Pages redeploys from `main` within a minute.

## Pages

Navigation follows the course template: **Home** (the introduction), one dropdown per
gate review, and **Team**. Gate Review 1 sits under *Customer & Market Research*, Gate
Review 2 under *Concept & Prototyping* and Gate Review 3 under *Development & Validation*; the Business Plan is a greyed
placeholder until its pages exist. `archive/` holds the GR1 and GR2 portfolios as they stood before
instructor feedback, and the GR3 portfolio as it stood before the final design portfolio (`archive/gr3-before-final-portfolio`, Nov. 15); all three are linked from the Appendix.

| File | Section |
|---|---|
| `index.html` | Home: introduction, product goal, links to every section |
| `customers.html` | GR1 · Customers & benefits, journey map, contextual considerations |
| `research.html` | GR1 · Market research: survey, interviews, synthesis |
| `product-definition.html` | GR1 · Product definition, House of Quality (`#qfd`), characteristics & targets (`#targets`) |
| `competition.html` | GR1 · Competition analysis, design gap, positioning chart |
| `value-proposition.html` | GR1 · Value proposition, risks, problem statement, recommendation |
| `concept.html` | GR2 · Proposed Concept Description (main Gate Review 2 page) |
| `conceptualization.html` | GR2 · Conceptualization methods |
| `functional-decomposition.html` | GR2 · Functional decomposition |
| `concept-tree.html` | GR2 · Concept tree |
| `top-concepts.html` | GR2 · Top concepts A–E |
| `downselection.html` | GR2 · Pugh screening, weighted scoring, sensitivity |
| `alpha-prototype.html` | GR2 · Proposed concept, architecture and operation drawings, alpha prototype |
| `social-impact.html` | GR2 · Social impact statement |
| `detailed-design.html` | GR3 · Detailed Design Overview (main Gate Review 3 page) |
| `technical-development.html` | GR3 · Design drivers and technical development methods |
| `fmea.html` | GR3 · FMEA with GR3 actions and revised ratings |
| `parameter-analysis.html` | GR3 · Parameter analysis and material/component selection |
| `mvp.html` | GR3 · MVP: architecture, operation, CAD, manufacturing, assembly, BOM |
| `poc.html` | GR3 · Proof of concept: scope, drawings, fabrication, assembly, wiring, BOM |
| `validation.html` | GR3 · Validation matrix, compression study plots, test plans |
| `impact.html` | GR3 · Social impact evaluation, eco-audit, Design for X |
| `appendix.html` | Supporting files (PDF/XLSX in `assets/docs/`) |
| `team.html` | Team members and roles |

`qfd.html` and `characteristics.html` only redirect to the matching anchors on
`product-definition.html`, so old links keep working.

To add a phase: create its pages, then in every page's `<header class="nav">` replace that
phase's `<span class="nav-soon">` with a `has-menu` dropdown like the Gate Review 1 one.

`assets/css/site.css` holds all styling.

## Editing patterns

Classes available in the stylesheet:

- `.card`, `.grid grid-2`, `.grid grid-3` — content blocks
- `.stat` with `.stat-value` / `.stat-label` / `.stat-source` — headline numbers
- `.badge badge-survey | badge-interview | badge-benchmark | badge-qfd | badge-assumption`
- `.callout callout-limit` — stated limitation
- `.table-wrap` around every table; add class `qfd` for the rotated-header matrix
- `figure` + `figcaption`, captioned `<b>Figure n.</b>`
- Citations: give each reference `<li id="ref-N">[N] …</li>` and cite it in the text as
  `<a class="cite" href="#ref-N">[N]</a>`

Charts are inline SVG. Series colours are `--series-1` … `--series-5`.

## Source documents

Survey responses, interview write-ups, the journey map and the QFD workbook are kept
in a local `Resources/` folder that is **not tracked by git** — the survey involves
human participants and this repository is public. Keep it that way.

## Submitting

Paste the live URL into the Canvas box. Check the site on a phone first; the QFD
table scrolls horizontally.
