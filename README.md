# Adwitiya Sinha — Personal Portfolio

![Portfolio Preview](./og-image.png)

Source code for my personal developer portfolio website, hosted on **GitHub Pages** at **[adwitiyasinha2236.github.io](https://adwitiyasinha2236.github.io/)**.

Built as a single, self-contained HTML file with no build step, bundler, or framework dependencies—the hero portrait, pixel-art avatar, inline SVG favicon, and downloadable CV are all embedded directly inside `index.html`.

---

## Features

- **Interactive Hero & Terminal (`mindset.sh`)** — Transparent portrait cutout with pointer parallax, animated grid and canvas particles, typing role headline, count-up stat cards, and an interactive terminal supporting `help`, `about`, `skills`, `projects`, `contact`, and `clear`.
- **About & Perspective Tabs** — Pixel-art coding desk avatar, bio, and keyboard-accessible perspective tabs (*The thinker*, *The builder*, *The explorer*).
- **Skills & Certifications** — Covers 5 areas (Programming, Web development, Computer science, AI & emerging tech, Developer tools) plus credentials in *Programming in C* (Infosys Springboard, Dec 2026) and *IIT Bombay Summer of Core: MS Excel* (Aug 2026, Credential ID `CEA26-MS0008`).
- **Live GitHub Projects Feed** — Fetches up to 6 public, non-fork, non-archived repositories via the GitHub REST API, with an optional `PROJECTS` array to pin custom entries.
- **Journey & Mindset** — Scroll-animated timeline, active focus tags, and core engineering principles (*Consistency*, *Curiosity*, *Execution*).
- **Embedded CV Download** — One-click **Download CV** buttons (Hero, Contact, and Command Palette) serve `Adwitiya_Sinha_CV.pdf` from a base64 copy embedded inside `index.html`.
- **Contact & Phone-Request Forms** — Client-side validated forms that open the visitor's email app or Gmail compose window by default, with optional direct inbox delivery via Formspree. Keeps the phone number private unless requested.
- **Navigation, Shortcuts & Accessibility**
  - Floating pill navbar with scroll-spy highlight and responsive mobile menu
  - **`Ctrl + K`** / **`Cmd + K`** command palette for quick navigation and links
  - **Motion on / off** toggle (also respects `prefers-reduced-motion`)
  - Skip-to-content link, back-to-top button, and a hidden inline preview editor (**`Ctrl + Shift + E`**)

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Structure & Logic** | HTML5, Vanilla JavaScript (ES6+), Canvas API |
| **Styling** | CSS3 (custom properties, grid, backdrop blur, scroll & hover animations) |
| **Typography** | [Inter](https://fonts.google.com/specimen/Inter), [Space Grotesk](https://fonts.google.com/specimen/Space+Grotesk), [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono), [Instrument Serif](https://fonts.google.com/specimen/Instrument+Serif) |
| **Data & Integrations** | GitHub REST API (public repos), optional Formspree endpoint |
| **Hosting** | GitHub Pages (`main` branch, `/ (root)`) |

**Palette:** Background `#0D1117` · Cards `#161B22` · Accent green `#3FB950` · Accent blue `#58A6FF`

---

## Repository Structure

```text
adwitiyasinha2236.github.io/
├── index.html              # Single-file portfolio (HTML, CSS, JS, embedded images & CV)
├── og-image.png            # 1200×630 Open Graph social preview banner
├── Adwitiya_Sinha_CV.pdf   # Standalone copy of the downloadable CV
└── README.md               # Repository documentation
```

---

## Run Locally

No installation or build command is needed:

1. Clone this repository:
   ```bash
   git clone https://github.com/adwitiyasinha2236/adwitiyasinha2236.github.io.git
   cd adwitiyasinha2236.github.io
   ```
2. Open `index.html` directly in a browser, or run a local static server:
   ```bash
   python -m http.server 8000
   ```
   Then visit `http://localhost:8000`.

---

## Configuration & Updates

Core profile settings live near the top of the `<script>` block inside `index.html`:

```js
const CFG = {
  formEndpoint: "", // Paste a Formspree URL (https://formspree.io/f/xxxx) for direct inbox delivery
  repoUser: "adwitiyasinha2236",
  name: "Adwitiya",
  email: "mail.adwitiyasinha2236@gmail.com",
  gh: "https://github.com/adwitiyasinha2236",
  li: "https://www.linkedin.com/in/adwitiyasinha",
  ig: "https://www.instagram.com/adwitiya2236"
};
```

- **Social preview meta tags:** Open Graph (`og:url`, `og:image`), Twitter card (`twitter:image`), and `<link rel="canonical">` in `<head>` are pre-configured for `https://adwitiyasinha2236.github.io/og-image.png`.
- **Pin custom projects:** Add entries (`{ name, desc, tags, url, live }`) to the `PROJECTS` array near the bottom of `index.html` to override the automatic GitHub API feed.
- **Updating the CV:** Replace `Adwitiya_Sinha_CV.pdf` at the repository root **and** update the base64 `CV_B64` string inside `index.html` so the **Download CV** buttons serve the newest file.

---

## Deployment

This repository publishes directly with **GitHub Pages**:

1. Keep the repository **Public** and named `adwitiyasinha2236.github.io`.
2. Open **Settings → Pages → Build and deployment**.
3. Set **Source** to **Deploy from a branch**, pick **`main`** and **`/ (root)`**, and click **Save**.
4. Enable **Enforce HTTPS** once the SSL certificate finishes provisioning.

Every commit uploaded or pushed to `main` automatically triggers a rebuild and updates the live site.

---

## Connect

- **GitHub:** [github.com/adwitiyasinha2236](https://github.com/adwitiyasinha2236)
- **LinkedIn:** [linkedin.com/in/adwitiyasinha](https://www.linkedin.com/in/adwitiyasinha)
- **Instagram:** [@adwitiya2236](https://www.instagram.com/adwitiya2236)
- **Email:** [mail.adwitiyasinha2236@gmail.com](mailto:mail.adwitiyasinha2236@gmail.com)
