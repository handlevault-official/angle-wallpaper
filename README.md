<div align="center">

<img src="./assets/angle-wallpaper.svg" alt="HandleVault Red & Matcha Angle Wallpaper Banner" width="100%" />

# HandleVault 33+33 Angle Wallpaper — 33 Texts & 33 Simple Images Studio

**Live App View:** [`https://handlevault-official.github.io/angle-wallpaper/`](https://handlevault-official.github.io/angle-wallpaper/)

</div>

A 100% static, zero-server, single-file web studio (`index.html`) featuring **33 built-in text-angle sets (`#01`–`#33`)** AND **33 simple inline SVG images (`#01`–`#33`)** with zero external image files—lightweight for GitHub Pages and ready for offline-friendly local use.

<details>
<summary><strong>Core Sections (Click to Expand / Collapse)</strong></summary>

## Core Sections

### Live App View
- **Live URL:** [`https://handlevault-official.github.io/angle-wallpaper/`](https://handlevault-official.github.io/angle-wallpaper/)
- Runs directly in the browser as a static GitHub Pages site with `localStorage` persistence and zero backend dependencies.

### Honest Scope: Static Web Preview & Screenshot Tool
HandleVault 33+33 Angle Wallpaper is a **purely client-side static web preview and customization studio**, not physical micro-louver privacy glass and not a native iOS/Android lock-screen installer. On real hardware, physical off-axis blocking requires an optical privacy screen protector; inside this web app, you can preview how **Left Angle**, **Center Angle**, and **Right Angle** shift readable text and visual framing to help protect against side glances, customize your own lines, and switch into **Clean Wallpaper View** to capture clean phone-sized screenshots.

### Key Features
- **33 Texts (`#01`–`#33`) + 33 Simple Inline SVG Images (`#01`–`#33`):**
  - **33 Text-Angle Sets:** Every text set (`tabular-nums` `#01`–`#33`) provides **Front / Center text**, **Left-Side text** (such as a side-glance privacy guard), and **Right-Side text** (an alternate reminder or focus cue).
  - **33 Simple Inline SVG Images:** Lightweight vector emblems (`#01`–`#33`) rendered directly inside the HTML with zero external network requests.
  - **Synced or Independent Pairing:** Keep Text `#` and Simple Image `#` linked together (`Synced`), or toggle to `Independent` to mix any of the 33 texts with any of the 33 inline SVG images (`33 × 33` combinations). All text edits and selections persist automatically in browser `localStorage`.
- **Left / Center / Right Angle Shifting & Safe Pointer Tilt (`-6°` to `+6°`):**
  Switch between **Left Angle**, **Center Angle**, and **Right Angle**, scrub the tilt slider, or move your pointer across the phone preview (`-6°` to `+6°` clamped rotation). Off-axis angles attenuate the front line, reveal the corresponding Left or Right text, and subtly shift the inline SVG framing and micro-louver slats. Respects `prefers-reduced-motion: reduce`.
- **Clean Wallpaper View:**
  Hides side panels, editors, and chrome in one tap so you can inspect the phone frame cleanly or take unobstructed screenshots (tap the screen or bottom bar in Clean View to switch angles).
- **Eye-Comfort & Low-Glare Settings (Red & Matcha Theme):**
  - **Calm / Low-Glare Mode:** Softens stark white highlights, warms background luminance, and dims preview glare to reduce eye strain.
  - **Light / Dark Mode:** Built around the default **Red & Matcha** palette with full **Light** and **Dark** theme switching, paired with **DM Serif Display** and **DM Sans** (`tabular-nums` on `#01`–`#33`, counts, tilt degrees, and `$1`).
- **1-Click Wallpaper Note Copy & Optional $1 Ko-fi Tip Jar (Zero Paywalls):**
  All 33 texts, 33 simple SVG images, and angle customization features are 100% free with zero locked tiers or fake unlock pricing. Includes a 1-click **Copy Wallpaper Note** button (referencing the active Text `#XX`, Simple Image `#XX`, and viewing angle) plus optional **$1 Ko-fi** support:
  - Tip Jar: [`https://ko-fi.com/handlevaultofficial`](https://ko-fi.com/handlevaultofficial)
  - Ko-fi Shop: [`https://ko-fi.com/handlevaultofficial/shop`](https://ko-fi.com/handlevaultofficial/shop)

### Repository Files
- `index.html` — Complete standalone single-file static web app (HTML + CSS + JS, zero service workers, zero external widgets or image files).
- `assets/angle-wallpaper.svg` — Vector wallpaper artwork displayed in the README header and used in the project.
- `README.md` — Project documentation and GitHub Pages deployment guide.
- `LICENSE` — MIT License.
- `.nojekyll` — Empty file ensuring GitHub Pages serves static files cleanly without Jekyll processing.
- `.gitignore` — Ignores OS, editor, and local artifact files (`.DS_Store`, `Thumbs.db`, `*.log`, `.vscode/`, `.idea/`).

### Deploying to GitHub Pages (`main` Branch Root)
Designed to deploy cleanly to **`handlevault-official/angle-wallpaper`** (or any GitHub repository) with zero build steps:

1. Push the repository files (`index.html`, `assets/angle-wallpaper.svg`, `README.md`, `LICENSE`, `.nojekyll`, `.gitignore`) to `main`:
   ```bash
   git add index.html assets/angle-wallpaper.svg README.md LICENSE .nojekyll .gitignore
   git commit -m "Deploy HandleVault 33+33 Angle Wallpaper Studio"
   git push -u origin main
2. Open your repository on GitHub (handlevault-official/angle-wallpaper) and go to Settings → Pages.
3. Under Build and deployment, select Deploy from a branch.
4. Choose branch main and folder / (root), then click Save.
5. GitHub Pages will publish the live static site at https://handlevault-official.github.io/angle-wallpaper/.
</details>
