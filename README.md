# OKFLens — OKF Bundle Viewer & Validator

**OKFLens** is a 100% client-side, single-file web application (`okf.html`) for inspecting, validating, and repairing **OKF (Open Knowledge Format)** Markdown bundles directly in the browser—with zero backend servers or file uploads.

## Features

- **Interactive Knowledge Graph (`D3.js v7.9`):** Force-directed graph visualization with zoom/pan, node dragging, type-based color filtering, **Issues-only** filtering, and directional edge highlighting (cyan for outgoing links, violet for incoming links).
- **4-Stage Modular Validation Pipeline:**
  1. **Frontmatter (`validateFrontmatter`):** Checks YAML syntax, required keys (`type`, `title`, `description`, `timestamp`), ISO 8601 date format, `tags` array type, and special rules for `log.md` and nested `index.md` files.
  2. **Links & Anchors (`validateLinks`):** Resolves relative Markdown paths (`../`, `./`) and verifies `#anchor` links against actual Markdown headings.
  3. **Embedded Syntax (`validateSyntax`):** Validates `json` code fences with `JSON.parse()` and flags invalid tab characters in `yaml`/`yml` code fences.
  4. **Graph Structure (`validateGraphStructure`):** Detects orphaned nodes (zero incoming links) and runs a **Breadth-First Search (BFS)** from the root `index.md` to flag unreachable subgraphs.
- **Issues Inspector & One-Click Auto-Fix:** Filter issues by individual file using the Issues dropdown, dismiss/restore issues, or click **Auto-Fix** to insert missing frontmatter, wrap tags, or clean up broken links.
- **In-Browser Markdown Editor & Explorer:** Create/delete files and folders, trigger `[[` for live file-link autocomplete, catch broken links in real time, auto-stamp `timestamp` on save (`Ctrl/Cmd + S`), and click empty canvas space to close panels.
- **Instant Bundle Export (`JSZip`):** Packages all edited and newly created `.md` files and folders into a downloadable `.zip` archive.

## Tech Stack

- **UI & Layout:** HTML5, CSS3 (glassmorphic dark theme, `Inter` & `JetBrains Mono`), Vanilla JavaScript
- **Graph Engine:** [D3.js v7.9.0](https://www.google.com/search?q=https%3A%2F%2Fd3js.org%2F)
- **YAML Parser:** [js-yaml v4.1.0](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fnodeca%2Fjs-yaml)
- **Archive Export:** [JSZip v3.10.1](https://www.google.com/search?q=https%3A%2F%2Fstuk.github.io%2Fjszip%2F)
- **File Access:** File System Access API (`showDirectoryPicker`), `<input webkitdirectory>`, and drag-and-drop

## Getting Started

1. Download or clone this repository.
2. Open `okf.html` in any modern browser (Chrome, Edge, or Firefox).
   > **Note:** An active internet connection is required to load D3.js, js-yaml, JSZip, and Google Fonts from CDN.
3. Click **Choose folder** (or drag and drop an OKF folder onto the drop zone) to load your `.md` bundle.
4. Inspect the graph, resolve any issues in the **Issues** or **Files** tab, and click **Download fixed bundle (.zip)** to export.

## Project Structure

```text
.
├── okf.html      # Complete single-file application (UI, graph, validator, editor)
└── README.md     # Project documentation
```
