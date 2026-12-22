<div align="center">

# shre-skills

Official source and install links: [shre-skills distribution tracker](https://shreyam1008.com.np/projects/#distribution-shre-skills). GitHub and the Skills CLI are the supported channels; OS app stores are not applicable.

Public catalog and release state are recorded in [`product.json`](product.json) and [`docs/distribution-log.md`](docs/distribution-log.md).

**Focused agent skills for building fast, correct web apps.**

HTML/CSS/JS · React + TanStack · performance · caching · security · HTML-in-Canvas · GPU/WASM rendering

[![skills](https://img.shields.io/badge/skills-24-6C5CE7?style=for-the-badge)](#-skills)
[![license](https://img.shields.io/badge/license-MIT-00B894?style=for-the-badge)](LICENSE)
[![sources](https://img.shields.io/badge/sources-pinned_primary-0984E3?style=for-the-badge)](docs/source-baselines.json)
[![by](https://img.shields.io/badge/by-buggythegret-FD79A8?style=for-the-badge)](https://shreyam1008.com.np)

[**Quick start**](#-quick-start) · [**Skills**](#-skills) · [**Install options**](#-install-options) · [**Credits**](CREDITS.md)

</div>

---

One place to pull consistent, opinionated guidance instead of re-searching every time. Portable Markdown installed to the paths supported by your coding agent through the Skills CLI. Each skill has a focused Markdown entry point and optional task-specific references. Maintained by [Shreyam Adhikari](https://shreyam1008.com.np) ("buggythegret"); moving web-platform sources are pinned in [`docs/source-baselines.json`](docs/source-baselines.json) and reviewed before refreshes.

Product site: [skills.shreyam1008.com.np](https://skills.shreyam1008.com.np/) — live on Cloudflare Pages, HTTPS verified 9 September 2026. Browse and search the catalog, read the source, or copy an install command.

For one-off work, use **Copy prompt** on any catalog card, replace the task
placeholder, and paste into your coding agent. The prompt links the public skill
guidance; no skill installation is needed. Your agent needs URL access and the
browser, project, or platform tools required by the task. Prompts are also included
in [skills.json](https://skills.shreyam1008.com.np/skills.json) and
[llms.txt](https://skills.shreyam1008.com.np/llms.txt).

Google Chrome's [Modern Web Guidance](https://developer.chrome.com/docs/modern-web-guidance)
is tracked as an upstream companion, not duplicated as another broad shre-skills
entry. It provides targeted, current browser guidance across CSS, HTML, JavaScript,
performance, forms, accessibility, and security. Its pinned source and the
existing skills it informs are recorded in [`docs/source-baselines.json`](docs/source-baselines.json).
For a feature-specific guide, use `npx modern-web-guidance@latest search "<task>"`.

### HTML-in-Canvas

Use `html-in-canvas` to draw live HTML into
Canvas 2D, WebGL, or WebGPU: interactive scene panels, rich labels, and shader
effects that preserve native controls. Read the [HTML-in-Canvas usage guide](https://skills.shreyam1008.com.np/html-in-canvas/)
for support requirements, the workflow, and a one-off prompt.

```bash
bunx skills add shreyam1008/shre-skills --skill html-in-canvas
```

Example request: “Use $html-in-canvas to add an interactive HTML settings panel
to this canvas scene. Check the target browser, synchronize paint and input
geometry, and keep the form usable as ordinary HTML when unsupported.”

Use `low-level-web-rendering` when choosing the renderer; use `html-in-canvas`
once live HTML inside a canvas is the task. The existing `html`, `webgl`, and
`webgpu` skills retain their roles. This skill is independent of Google's
Modern Web Guidance and does not install an engine or enable browser features.

## ⚡ Quick start

Run from your target project with Bun and Node.js installed. Select all skills, then choose your agent in the CLI. Prefer npm? Replace `bunx` with `npx` in any command:

```bash
bunx skills add shreyam1008/shre-skills --skill '*'
```

Want just one? Use `--skill <name>` from the table below:

```bash
bunx skills add shreyam1008/shre-skills --skill webgl
```

For live Chrome and React debugging, install `browser-devtools` and try:
“Use $browser-devtools to inspect this app at &lt;URL&gt; and diagnose the slow &lt;interaction&gt;.”
It reproduces the issue, collects focused request/component/profile evidence, and
verifies the cause. The workflow uses native [agent-browser](https://github.com/vercel-labs/agent-browser) with installed Chrome;
installing the skill alone does not install the controller or connect MCP.
See the [short usage guide](https://skills.shreyam1008.com.np/browser-devtools/).

<details open>
<summary><b>📋 Copy all 24 one-liners</b></summary>

```bash
bunx skills add shreyam1008/shre-skills --skill code-quality
bunx skills add shreyam1008/shre-skills --skill ask-dont-assume
bunx skills add shreyam1008/shre-skills --skill html
bunx skills add shreyam1008/shre-skills --skill html-in-canvas
bunx skills add shreyam1008/shre-skills --skill css
bunx skills add shreyam1008/shre-skills --skill database-guardrails
bunx skills add shreyam1008/shre-skills --skill javascript
bunx skills add shreyam1008/shre-skills --skill git
bunx skills add shreyam1008/shre-skills --skill project-storage
bunx skills add shreyam1008/shre-skills --skill react-best-practices
bunx skills add shreyam1008/shre-skills --skill tanstack
bunx skills add shreyam1008/shre-skills --skill web-performance
bunx skills add shreyam1008/shre-skills --skill browser-devtools
bunx skills add shreyam1008/shre-skills --skill caching
bunx skills add shreyam1008/shre-skills --skill service-worker
bunx skills add shreyam1008/shre-skills --skill security
bunx skills add shreyam1008/shre-skills --skill react-three-fiber
bunx skills add shreyam1008/shre-skills --skill webgl
bunx skills add shreyam1008/shre-skills --skill webgpu
bunx skills add shreyam1008/shre-skills --skill vgpu
bunx skills add shreyam1008/shre-skills --skill wasm-rust
bunx skills add shreyam1008/shre-skills --skill low-level-web-rendering
bunx skills add shreyam1008/shre-skills --skill web-design-guidelines
bunx skills add shreyam1008/shre-skills --skill webview2-winui
```
</details>

## 🧩 Skills

> Agent-specific discovery and invocation depend on your client. Each skill provides a `name` and `description` so compatible agents can select it for matching tasks.

| Skill | For |
|---|---|
| [`ask-dont-assume`](skills/ask-dont-assume/SKILL.md) | Clarify unclear choices with materially different outcomes; proceed with routine details. |
| [`code-quality`](skills/code-quality/SKILL.md) | Focused code review, correctness, and simplification. |
| [`database-guardrails`](skills/database-guardrails/SKILL.md) | Ask-first database work with minimal schemas, programmatic migrations, and evidence-based indexes. |
| [`html`](skills/html/SKILL.md) | Semantic markup, forms, a11y, metadata. |
| [`html-in-canvas`](skills/html-in-canvas/SKILL.md) | Live HTML in Canvas 2D/WebGL/WebGPU: paint lifecycle, textures, interaction geometry, and DOM fallback. |
| [`css`](skills/css/SKILL.md) | Grid/flex, container queries, `:has()`/`@scope`, tokens. |
| [`javascript`](skills/javascript/SKILL.md) | Modern JS/TS: async, immutability, footguns. |
| [`git`](skills/git/SKILL.md) | Commits, branching, rebase/merge, recovery. |
| [`project-storage`](skills/project-storage/SKILL.md) | Place build outputs and artifacts on secondary drives while preserving project paths. [Usage guide](https://skills.shreyam1008.com.np/project-storage/). |
| [`react-best-practices`](skills/react-best-practices/SKILL.md) | React components, effects, data loading, and rendering-performance diagnosis. |
| [`tanstack`](skills/tanstack/SKILL.md) | Query/Router/Table/Form/Start; cache keys, mutations, and route data. |
| [`web-performance`](skills/web-performance/SKILL.md) | Core Web Vitals, adaptive frame budgets, scheduling, load speed. |
| [`browser-devtools`](skills/browser-devtools/SKILL.md) | Native Rust CLI + Chrome for requests, storage, runtime, traces, and React inspection; advanced DevTools when needed. |
| [`caching`](skills/caching/SKILL.md) | Cache-Control/CDN/browser/SW/query, invalidation. |
| [`service-worker`](skills/service-worker/SKILL.md) | PWA, offline, caching strategies, updates. |
| [`security`](skills/security/SKILL.md) | Validation, encoding, auth, secrets, XSS/CSRF/injection. |
| [`react-three-fiber`](skills/react-three-fiber/SKILL.md) | 3D with `@react-three/fiber` + `drei`. |
| [`webgl`](skills/webgl/SKILL.md) | Raw WebGL/GPU, shaders, draw-call budgets. |
| [`webgpu`](skills/webgpu/SKILL.md) | Browser WebGPU/WGSL, compute, device loss, measured fallbacks. |
| [`vgpu`](skills/vgpu/SKILL.md) | Vercel vgpu: shader effects, procedural materials, 3D, visual UI, and version-aware docs. |
| [`wasm-rust`](skills/wasm-rust/SKILL.md) | Hot paths to Rust + WebAssembly. |
| [`low-level-web-rendering`](skills/low-level-web-rendering/SKILL.md) | Choose DOM, SVG, Canvas, GPU, WASM, or capability-gated HTML-in-Canvas. |
| [`web-design-guidelines`](skills/web-design-guidelines/SKILL.md) | Visual systems, themes, hierarchy, accessibility, and UI state reviews. |
| [`webview2-winui`](skills/webview2-winui/SKILL.md) | WebView2 in WinUI 3: virtual host mapping, SPA integration, messaging. |

## 🛠️ Install options

Skills are Markdown files with no build step. The CLI selects the supported directory for your agent; the bundled Bash script copies into `.agents/skills/`.

```bash
# 1 · Skills CLI (recommended) — installs straight from GitHub
bunx skills add shreyam1008/shre-skills --skill '*' # all skills; choose agent
bunx skills add shreyam1008/shre-skills --skill webgl      # one

# 2 · Bundled script (clone this repo first)
./install.sh                      # all → ./.agents/skills
./install.sh webgl ~/code/my-app  # one → target project

# 3 · By hand
mkdir -p my-app/.agents/skills
cp -R skills/webgl my-app/.agents/skills/
```

To inspect the catalog before installing:

```bash
bunx skills add shreyam1008/shre-skills --list
```

To target one agent without affecting other clients, add `--agent <agent-name>`.
Add `--global` for a user-level install. Review the destination before confirming.
To refresh skills installed through the CLI, run `bunx skills update` and choose the scope.
The bundled script replaces the selected skill folder, including any local edits; back up customizations before rerunning it.
On Windows, run `install.sh` from Git Bash or WSL.

For reproducible installs, use a detached checkout at a full commit SHA with the
bundled installer. The [first CalVer release proposal](docs/release-readiness-2026-09-14.md)
includes pinned-install commands and a rollback checklist; its proposed tag is
not yet published.

See the [Skills CLI documentation](https://github.com/vercel-labs/skills) for agent names and supported options.

### Merged skills

The library now has 24 focused skills. Use these replacement names for new Skills CLI installs:

| Previous name | Replacement |
|---|---|
| `minimalism` | `code-quality` |
| `react-rendering-performance` | `react-best-practices` |
| `design-language` | `web-design-guidelines` |

The bundled `install.sh` translates the previous names to their replacements. The external Skills CLI discovers only the active names. Existing installed copies are not automatically removed: review any local edits, install the replacement in the same scope, then remove or disable the retired copy in your agent's skills directory. Old website Markdown URLs redirect to their replacements, and old catalog anchors still resolve.

## 📎 Notes

- **Structure:** `skills/<name>/SKILL.md` — frontmatter (`name` + `description`) then guidance. Agents can discover the metadata before loading the body. Copy the whole skill folder, including optional `references/` files; load those references only for matching tasks.
- **Source baselines:** [`docs/source-baselines.json`](docs/source-baselines.json) records the primary-source revision used for fast-moving platform guidance; validation rejects unknown skills, duplicate sources, insecure URLs, and missing rendering coverage.
- **Credits:** see [CREDITS.md](CREDITS.md). Vercel-inspired skills and the ponytail simplification guidance now in `code-quality` retain attribution; the rest are original syntheses from primary docs.
- **Latest review:** [9 September 2026 findings and verification](docs/review-2026-09-09.md).
- **Rendering update:** [vgpu and current GPU/rendering reference checks](docs/rendering-review-2026-09-09.md).
- **Consolidation:** [overlap audit, migration details, and routing review](docs/skill-consolidation-2026-09-09.md).
- **Release contract:** see [docs/domain-release.md](docs/domain-release.md) before changing Pages or DNS status.
- **Roadmap:** `shaders-glsl`, `web-animations`, `accessibility-audit`, `testing`.

MIT — see [LICENSE](LICENSE).
