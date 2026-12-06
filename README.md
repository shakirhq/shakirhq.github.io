# Shakir M · Portfolio

My personal portfolio: a single-page site that shows my work as a software developer across Flutter mobile apps, web apps and business systems on Zoho.

**Live site:** https://shakirhq.github.io

## Features

- Black-and-white design, light by default, with a dark mode that remembers the visitor's choice
- Splash screen with an animated logo in the visitor's chosen theme (skipped for reduced motion)
- Rotating headline and an orbit of tool logos that link to their official docs
- Project case studies (challenge, what I built, outcome)
- Auto-playing toolbox carousel grouped by category
- Command menu: press `Ctrl + K` (or `⌘ + K` on Mac)
- Contact form that opens the visitor's email app with the message ready
- Resume download, link preview image and SEO tags
- Fully responsive, keyboard accessible, no frameworks or build step

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole site: HTML, CSS, JavaScript and fonts in one file |
| `resume.pdf` | My resume, linked from the Resume buttons |
| `preview.png` | The image shown when the link is shared |

## Run it locally

Open `index.html` in a browser, or serve the folder so the resume link works the same way it does online:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Hosting

The site is published with GitHub Pages from this repository (`shakirhq.github.io`), so every change pushed to `main` goes live at https://shakirhq.github.io within a minute or two.

To use a custom domain later, add it in **Settings → Pages → Custom domain**, then add the DNS records GitHub shows at your domain registrar and tick **Enforce HTTPS**. Update the `og:image`, `og:url` and `canonical` addresses in `index.html` to the new domain.

## Updating

- Replace `resume.pdf` whenever the resume changes.
- Refresh the **Now** section every few months.

## Credits

- Brand logos from [Simple Icons](https://simpleicons.org), [Devicon](https://devicon.dev) and [LobeHub Icons](https://github.com/lobehub/lobe-icons); Zoho app logos supplied by me
- Fonts: [Inter](https://rsms.me/inter/) and [Space Grotesk](https://floriankarsten.github.io/space-grotesk/), via Fontsource, embedded in the page

© 2026 Shakir M
