# ResizeHub — Exact-KB Photo & PDF Tools for Government Forms

?? Live demo: https://resize-hub.netlify.app

23 browser-based tools hitting exact file sizes and dimensions for NADRA, FPSC, IBPS, UPSC, and passport uploads (PK/IN/BD/MENA).

## Categories

- **Resize to KB** — Exact target sizing (20KB, 50KB, 100KB, 200KB, 500KB)
- **Passport & Signature** — Country-specific specs (Pakistan, India, US, UK, Bangladesh)
- **Government Form Presets** — NADRA CNIC, FPSC, IBPS, UPSC
- **PDF Tools** — Merge, split, compress, PDF?JPG
- **Format Converters** — HEIC/PNG/WebP to JPG

## Engineering Highlights

**Exact-KB algorithm:** Iterative binary search on JPEG quality (8 steps, range 0.01–0.99) at each of up to 14 scale factors. Each scale step reduces dimensions by 15% (×0.85). The algorithm first tries the highest quality at full resolution; if no quality level produces a blob = target, it downscales and retries. A white background fill ensures transparency doesn't inflate file size. Returns the best blob found or null if target unreachable. Binary search converges on the highest JPEG quality that stays under the byte limit.

## Privacy Architecture

100% client-side processing. Zero file uploads, works offline,  server cost. (Verified: no fetch/XHR/FormData upload calls in JS).

## Tech Stack & Local Run

- HTML5, CSS3, vanilla JavaScript (no frameworks, no build step)
- Libraries: pdf-lib 1.17.1, pdf.js 3.11.174, heic2any 0.0.4 (via jsdelivr CDN)
- Google Analytics (gtag.js)
- Netlify for hosting (static deploy)

Run locally: open index.html in any browser, or:

`ash
npx serve .
`

![Screenshot](docs/screenshot.png)
