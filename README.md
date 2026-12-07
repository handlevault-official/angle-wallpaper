# HandleVault 33+33+33 Custom Phone Wallpaper Studio

![HandleVault Angle Wallpaper Preview — Left, Center, and Right Angles](./assets/angle-wallpaper.svg)[span_1](start_span)[span_1](end_span)

A 100% static, zero-server, single-file web studio (`index.html`) featuring **33 built-in text-angle sets (`#01`–`#33`)**, **33 procedural HTML5 Canvas geometric artworks (`#01`–`#33`)**—with zero external images and zero `.svg` file downloads—and **33 custom phone wallpaper screen ideas (`#01`–`#33`)**, plus universal **`1080×2400` PNG export**, **Web Share API** sharing, real-time Left/Center/Right angle switching, safe `-6°` to `+6°` tilt response, and automatic `localStorage` persistence[span_2](start_span)[span_2](end_span).

<details>
<summary><strong>Secret Sauce — Bakit kakaiba at malakas ang hook ng HandleVault Angle Wallpaper?</strong> (I-click para buksan/isara)</summary>

- **3-Angle Text & Framing Logic (Left / Center / Right):** Hindi lang iisang flat na caption ang ginagamit—bawat anggulo (`Left`, `Center`, `Right`) ay may sariling mensahe at side framing (`-6°` to `+6°` safe tilt) para sa side-glance privacy, focus cues, at mabilis na pagbasa[span_3](start_span)[span_3](end_span).
- **33 + 33 + 33 Modular Pairing:** Pinagsasama ang `33` text sets, `33` procedural geometric designs, at `33` custom phone-screen ideas (synced o independent) kaya hindi nauubos ang kombinasyon.
- **Universal `1080×2400` PNG + Safe-Zone First:** Gumagamit ng Canvas 2D export para gumana agad sa phone gallery/wallpaper picker nang walang `.svg` compatibility issue, habang may **Top 24% Clock** at **Bottom 15% Dock** safe-zone guide para hindi matakpan ang text.
- **Red & Matcha Calm Architecture + Zero Paywalls:** Pinaghalo ang warm crimson/red at matcha green accents na may **Calm / Low-Glare** mode, `localStorage` persistence, at opsyonal na `$1` Ko-fi tip jar nang walang fake unlock walls[span_4](start_span)[span_4](end_span).

</details>

---

## Why HTML5 Canvas `1080×2400` PNG Export (Instead of `.svg` Downloads)?

Mobile operating systems (iOS Photos, Android Gallery, and native Lock/Home Screen wallpaper pickers) either reject `.svg` files or fail to apply vector files directly as system wallpapers. HandleVault renders every geometric artwork and text composition purely in **HTML5 Canvas 2D**, producing a crisp, self-contained **`1080×2400` PNG** image file with zero external asset requests and zero `.svg` dependencies—ready to save or share directly to your phone's wallpaper picker.

---

## Honest Scope: Browser Studio & OS Permissions

HandleVault 33+33+33 Custom Phone Wallpaper Studio is a **100% static client-side web app**, not a native OS app wrapper or physical micro-louver privacy screen filter. Because a static browser page cannot bypass native operating system security permissions to auto-overwrite your system lock screen without confirmation, HandleVault exports a universal **`1080×2400` PNG** (via direct download or **Share PNG Image**) so you can apply it to your **Lock Screen**, **Home Screen**, or **Both Screens** cleanly through your phone's native Photos/Gallery wallpaper picker.

---

## 33+33+33 Studio Structure

- **33 Text-Angle Sets (`#01`–`#33`):**
  Every set (`tabular-nums` `#01`–`#33`) contains **Front / Center text**, **Left-Side text** (side-glance privacy line), and **Right-Side text** (alternate cue). All three angle fields are editable in real time and saved automatically in `localStorage`.
- **33 Procedural HTML5 Canvas Geometric Artworks (`#01`–`#33`):**
  Crisp geometric compositions generated procedurally with Canvas 2D (`drawGeometricArtwork`), requiring zero external images and zero `.svg` files. Keep Text `#` and Canvas Art `#` **Synced (`# = #`)** or toggle **Independent** to explore any `33 × 33` pairing.
- **33 Custom Phone Wallpaper Ideas (`#01`–`#33`):**
  One-click presets targeting practical phone-screen needs—including **Top 24% Clock Safe-Zone clearance**, **Bottom 15% Dock clearance**, **Compact 4.7" Small-Screen Fit**, **Left-Angle Privacy Text Swap**, and **Calm / Low-Glare** tints.

---

## Phone Setup, Angle Switching & Safe `±6°` Tilt

- **Target Screen Selector (`Lock Screen` / `Home Screen` / `Both`):** Tailors setup instructions and framing advice for your intended phone surface, alongside an optional **Phone Safe-Zone Guide** marking the top 24% lock clock band and bottom 15% home dock band.
- **Real-Time Angle Switching & Safe `±6°` Tilt:** Switch between **Left Angle**, **Center Angle**, and **Right Angle**, scrub the tilt slider (`-6°` to `+6°`), hover across the phone frame, or enable **Motion Sensor Tilt (`±6°`)** on mobile browsers (respecting `prefers-reduced-motion: reduce`).
- **Universal PNG Export & Web Share:** Click **Download High-Res PNG (1080×2400)** or **Share PNG Image** (using `navigator.share` with automatic PNG download fallback). `Export Clock Stamp` defaults to **Off** so your phone's native lock clock never overlaps a baked-in clock.
- **Clean Wallpaper View:** Expand into distraction-free preview mode while keeping quick angle switching and PNG export accessible.

---

## Planned Next Additions (Open Live View & Inline SVG Layer)

- **Open Live View:** Dedicated real-time interactive angle/tilt preview mode (`-6°` to `+6°` with pointer and motion-sensor support, respecting `prefers-reduced-motion`) for testing angle shifts up close.
- **Inline SVG Preview Layer & Visual Asset (`angle-wallpaper.svg`):** Uses `./angle-wallpaper.svg` as a clean visual showcase/preview asset while keeping `.svg` file downloads out of wallpaper exports so mobile wallpaper pickers never hit unsupported vector files[span_5](start_span)[span_5](end_span).

---

## Red & Matcha Default Theme, Calm / Low-Glare & Optional $1 Ko-fi Support

- **Red & Matcha Theme + Light / Dark + Calm / Low-Glare:** Built around warm cream/charcoal surfaces with crimson and matcha accents[span_6](start_span)[span_6](end_span), **DM Serif Display** + **DM Sans** typography (`tabular-nums` on `#01`–`#33`, counts, tilt degrees, and `$1`), and a **Calm / Low-Glare** toggle to ease glare at night.
- **1-Click Setup Note & Zero Paywalls:** All 33 text sets, 33 Canvas artworks, 33 custom ideas, `1080×2400` PNG exports, and Web Share remain 100% free with zero paywalls or locked tiers. Includes a 1-click **Copy Wallpaper Setup Note** button and an optional **$1 Ko-fi Tip Jar**:
  - Tip Jar: [`https://ko-fi.com/handlevaultofficial`](https://ko-fi.com/handlevaultofficial)
  - Ko-fi Shop: [`https://ko-fi.com/handlevaultofficial/shop`](https://ko-fi.com/handlevaultofficial/shop)

---

## Repository Files

- `index.html` — Complete standalone single-file static web app (HTML + CSS + JS, zero service workers, zero external widgets or image files, zero `.svg` downloads).
- `angle-wallpaper.svg` — Visual preview/showcase illustration of Left, Center, and Right angle framing in Red & Matcha tones[span_7](start_span)[span_7](end_span).
- `README.md` — Documentation and GitHub Pages deployment guide.
- `LICENSE` — MIT License.
- `.nojekyll` — Empty file ensuring GitHub Pages serves static files cleanly without Jekyll processing.
- `.gitignore` — Excludes OS, editor, and local build artifact files (`.DS_Store`, `Thumbs.db`, `*.log`, `.vscode/`, `.idea/`, `node_modules/`, `dist/`).

---

## Deploying to GitHub Pages (`main` Branch Root)

Designed to deploy cleanly to **`handlevault-official/angle-wallpaper`** (or any GitHub repository) with zero build steps:

1. Push the repository files (`index.html`, `angle-wallpaper.svg`, `README.md`, `LICENSE`, `.nojekyll`, `.gitignore`) to `main`[span_8](start_span)[span_8](end_span):
   ```bash
   git add index.html angle-wallpaper.svg README.md LICENSE .nojekyll .gitignore
   git commit -m "Deploy HandleVault 33+33+33 Custom Phone Wallpaper Studio"
   git push -u origin main
2. Open your repository on GitHub (handlevault-official/angle-wallpaper) and go to Settings → Pages.
3. Under Build and deployment, select Deploy from a branch.
4. Choose branch main and folder / (root), then click Save.
5. GitHub Pages will publish the live static site at https://handlevault-official.github.io/angle-wallpaper/.
