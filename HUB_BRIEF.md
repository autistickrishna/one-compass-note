# One Compass Note (`one-compass-note`)

## 1. What This Project Is
A standalone, single-page visual note hosted on GitHub Pages for a casual conversation about **how students discover and understand academic subjects before picking a career path**.

- **Core thesis:** *"Most career discovery is backwards. Before choosing a career, most students never see what a subject actually is."*
- **Audience:** Builders, educators, and anyone thinking about career discovery or education design.
- **Why it matters:** Shows the skipped middle layer between exam memorization and role/job simulations using real, grounded subject knowledge graphs instead of analogies or marketing copy.

## 2. How Antigravity Hub Should Present It
- **Recommended group:** `website` (Standalone Public Note / Essay)
- **Visual vibe & accent:** Warm paper editorial (`#faf9f5` background, `#ffffff` cards), teal primary (`#0d9488` / `#0f766e`), warm amber accent (`#d97706`), Instrument Serif + Inter typography.
- **What matters most on its card:** Direct link to the live GitHub Pages URL, a crisp 1-line thesis summary, and note that it is a zero-dependency single-file static site.

## 3. Websites, Apps & Entry Points
- **Live URL:** `https://autistickrishna.github.io/one-compass-note/`
- **GitHub Repo:** `https://github.com/autistickrishna/one-compass-note` (public, `main` branch, GitHub Pages legacy build from `/`)
- **Main HTML entry:** `index.html` (self-contained HTML, CSS, and inline SVGs; Google Fonts CDN for Instrument Serif & Inter)
- **Local preview command:**
  ```bash
  python3 -m http.server 8424
  ```
  Then open `http://localhost:8424/`.

## 4. Structure & Key Files
- `index.html` — Complete single-page visual note containing:
  1. Stacked header (*"Most career discovery is backwards."* / *"Before choosing a career, most students never see what a subject actually is."*)
  2. **Visual 1:** Side-by-side SVG comparing *Usual Path (Label / Task First)* vs. *Missing Layer (Knowledge First)*
  3. **Thinking Models Strip:** 4 custom mini-SVG cards (*First Principles · Systems & Incentives · How It Verifies · Trade-Offs*)
  4. **Visual 2:** Inline SVG knowledge graph — *Economics & Finance* (`Core Question → Foundational Concepts → Connected Subjects → Real Domains`)
  5. **Visual 3:** Inline SVG knowledge graph — *Biology & Medicine* (`Core Question → Foundational Concepts → Connected Subjects → Real Domains`)
  6. **Visual 4:** Radial SVG zoom-out map showing those two subjects as just 2 nodes inside *Human Knowledge*
  7. Closing open question (no sales CTA)
- `HUB_BRIEF.md` — This handoff blueprint
- `.antigravity/hub.json` — Structured metadata for Antigravity Hub
- `.antigravity/context.md` — Quick refresher for reopening after time away

## 5. Connections
- Deployed directly via **GitHub Pages** from `autistickrishna/one-compass-note` (`main` branch, HTTPS enforced).
- Zero external runtime dependencies, backends, or databases (only Google Fonts stylesheet links).
- Exportable as a clean PDF directly via browser print / headless Chrome when a file attachment is preferred.

## 6. Current Status & Real Next Steps
- **Status:** `active` — complete, crisp (opacity fade removed so all SVGs render at full contrast immediately), and live.
- **Realistic next improvements:**
  1. Add Open Graph / social meta tags (`og:title`, `og:description`, `og:image`) so link previews look even sharper across chat apps.
  2. Add a subtle `@media print` stylesheet if exporting fresh PDF snapshots directly from the live URL.
  3. Optionally add a third grounded subject SVG (e.g., *Computer Science* or *Physics*) only if a future audience calls for it.

## 7. Local-Only / Sensitive Files
- None inside this repository. This is a strictly public single-file static site containing no secrets, API keys, tokens, or private notes.
