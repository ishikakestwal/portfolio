# Ishika Kestwal — Portfolio

A static, framework-free personal portfolio built with HTML, CSS, and JavaScript. Designed in a retro-desktop / neo-brutalist style using a custom Blue (`#05256D`), Yellow (`#FFDE4E`), Light Blue (`#81C4FB`), and Burgundy (`#6D1E21`) palette.

## Structure

- `index.html` — All page content and inline SVG icon sprite.
- `assets/css/styles.css` — Layout, responsive breakpoints, theme tokens, and `prefers-reduced-motion` rules.
- `assets/js/main.js` — Mobile menu toggle, scroll reveal animations, and active section navigation state.
- `assets/img/` — WebP avatar (`ishika-avatar.webp`) and favicon (`favicon.png`).
- `.nojekyll` — Ensures GitHub Pages serves static files directly without Jekyll processing.

## Editing Content

1. Open `index.html` in any code editor.
2. Search for `TODO` comments to see optional items ready to be filled in:
   - Direct GitHub repository / live demo links for each of the 4 projects.
   - Credential verification URLs and issue dates for certifications and workshops.
   - Start date for the Vice President role and dates for freelance gigs.
   - Optional passing years for Class X and Class XII.
   - Optional personal summary line in the **About** section.
   - Canonical / Open Graph URL once deployed.
3. Update text directly inside the HTML elements. Keep the `TODO` comments removed once filled.

## Local Preview

Run any static file server from the project root, for example:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

## Deploying to GitHub Pages

1. Push this repository to GitHub (e.g., `github.com/ishikakestwal/portfolio`).
   - Note: If you don't want your source PDF or inspiration images published publicly, remove `Ishika_Kestwal_Resume.pdf`, `insp for the portfolio/`, `prefered colour combo/`, and `Gemini_Generated_Image_e35ce76070da70da.png` before pushing (or add them to `.gitignore`).
2. In the GitHub repository, go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Select your branch (`main`) and folder (`/ (root)`), then click **Save**.
5. Your site will be live at `https://ishikakestwal.github.io/<repo-name>/` (or `https://ishikakestwal.github.io/` if the repo is named `ishikakestwal.github.io`).
