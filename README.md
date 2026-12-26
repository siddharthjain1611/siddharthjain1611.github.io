# Siddharth Jain — AI Product Portfolio

![Siddharth Jain — Bounded authority, real measurement](assets/og-card.png)

Source for [siddharthjain1611.github.io](https://siddharthjain1611.github.io/), a static product management portfolio focused on **bounded-authority AI systems**, **applied AI evaluation**, and **marketplace scale**.

No build step, framework, or backend required—just HTML, CSS, ES modules, and a Node test suite for the interactive policy prototype.

## Pages

| File | Description |
| --- | --- |
| [`index.html`](index.html) | Homepage with hero summary, interactive CLI terminal (`help`, `stats`, `cases`, `mcp`, `philosophy`, `contact`), selected work, agent boundary model, proof standard, and experience. |
| [`case-mcp-server.html`](case-mcp-server.html) | End-to-end design, implementation, and deployment of a production remote MCP server (tool surface, policy gate, and evaluator ordering fix). |
| [`case-growth-kam.html`](case-growth-kam.html) | Launch of an AI voice account manager for Delhivery Local's SME shippers (`1,000+` reached daily) and the LLM-as-judge evaluation framework behind it. |
| [`growth-kam-lab.html`](growth-kam-lab.html) | Interactive browser prototype executing a deterministic reactivation policy against synthetic accounts, with live decision traces and reproducible checks. |
| [`case-hyperlocal.html`](case-hyperlocal.html) | Market-sizing to hyperlocal MVP retrospective (6 months to launch, `200+` research sessions, `15-min` P80 pickup, `99.9%` uptime; later reached `60,000` daily orders). |
| [`resume.html`](resume.html) | Interactive expandable experience record with print styles and PDF download ([`Siddharth_Jain_SPM_Resume.pdf`](Siddharth_Jain_SPM_Resume.pdf)). |

## Repository Structure

```text
.
├── index.html                        # Homepage + interactive terminal
├── case-mcp-server.html              # Case 01: Production MCP server
├── case-growth-kam.html              # Case 02: AI Growth KAM voice agent
├── case-hyperlocal.html              # Case 03: Hyperlocal MVP retrospective
├── growth-kam-lab.html               # Interactive deterministic policy lab
├── resume.html                       # Interactive resume + print/PDF export
├── portfolio.css                     # Shared editorial styles, responsive & print rules
├── assets/
│   ├── kam-engine.mjs                # Deterministic reactivation policy engine
│   ├── kam-fixtures.mjs              # 28 fixed synthetic evaluation scenarios
│   ├── kam-lab.mjs                   # Browser UI binding for the policy lab
│   ├── kam-evaluation-report.json    # Generated scenario report
│   ├── og-card.png                   # 1200×630 Open Graph / Twitter preview image
│   └── favicon.svg                   # Site favicon
├── tests/
│   └── kam-policy.test.mjs           # 34 Node tests (28 scenarios + 6 invariants)
├── Siddharth_Jain_SPM_Resume.pdf     # Current compiled PDF resume
└── Siddharth_Jain_ATS_Resume*.tex    # LaTeX resume sources (v3 is current) & cover letter
```

## Prototype Scope

The [Growth KAM Decision Lab](growth-kam-lab.html) runs deterministic policy rules in the browser against **synthetic inputs**. It does not call an LLM, place calls, connect to internal systems, or mutate account state. The separate voice agent launch and transcript evaluation results are documented in [`case-growth-kam.html`](case-growth-kam.html).

## Local Preview & Tests

ES modules require an HTTP server rather than `file://`:

```sh
python3 -m http.server 4173 --bind 127.0.0.1
```

Then open [http://127.0.0.1:4173/](http://127.0.0.1:4173/).

Run the policy test suite (Node built-in test runner, zero dependencies):

```sh
node --test tests/kam-policy.test.mjs
```

Currently: **34 passing checks** (28 fixed synthetic scenarios + 6 invariant/behavior tests).

## Design Notes

- **Typography:** `Instrument Serif`, `DM Sans`, and `JetBrains Mono` (loaded via Google Fonts with `preconnect` + `display=swap`).
- **Accessibility:** WCAG AA contrast ratios across light/navy palettes, skip links, visible `:focus-visible` states, keyboard-accessible terminal buttons and links, `44px` mobile touch targets, and `prefers-reduced-motion` support in both CSS and JS.
- **Analytics:** GA4 `gtag.js` (`G-GBDFFX2MFE`) across all HTML pages.
- **Deployment:** Served directly from GitHub Pages.

## Contact

- **Email:** [siddharthjain1611@gmail.com](mailto:siddharthjain1611@gmail.com)
- **LinkedIn:** [linkedin.com/in/siddharthjain1611](https://www.linkedin.com/in/siddharthjain1611/)
- **Portfolio:** [siddharthjain1611.github.io](https://siddharthjain1611.github.io/)
