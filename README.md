# Devilal Portfolio

A single-page personal portfolio for Devilal Suthar, built with semantic HTML, a custom CSS theme, and a lightweight vanilla JavaScript animation layer powered by Locomotive Scroll and GSAP.

## Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) 18 or later (only needed if you prefer to use the optional local development server listed below)
- A modern browser for previewing the site locally

### Installation
1. Clone the repository:
   ```bash
   git clone <repo-url>
   cd <repo-directory>
   ```
2. Duplicate `.env.example` to `.env` and fill in any provider keys you intend to use:
   ```bash
   cp .env.example .env
   ```
   > The project does not require environment variables for basic development, but the file is provided so you can opt into analytics and email integrations without exposing secrets.

## Local Development & Content Editing

- **Structure (`index.html`)** — update copy, contact links, and portfolio sections here.
- **Styling (`stylestyle.css`)** — manage typography, layout, responsive tweaks, and visual effects.
- **Interactions (`script.js`)** — adjust smooth scrolling, cursor blobs, and GSAP/ScrollTrigger animations.
- **Assets (`icons/`, background image)** — add or replace static assets referenced by the page.

To preview the site locally while you edit, launch any static file server from the project root. Two popular options:

```bash
npx serve .
```

or, using Python's built-in HTTP server:

```bash
python3 -m http.server 5173
```

Then visit the printed URL (e.g. http://localhost:5173) to verify your changes in the browser.

## Quality Checks & Testing

There are no automated tests configured for this repository yet. Before opening a pull request or deploying:

1. Run the site locally as described above.
2. Use browser dev tools to confirm there are no console errors or missing assets.
3. Manually verify interactive effects (smooth scrolling, cursor blob, animations) across at least one Chromium-based browser and Firefox.

## Deployment

This project is configured for deployment on [Vercel](https://vercel.com/):

1. Push your changes to the default branch.
2. Import the repository into Vercel or trigger a new deployment (Vercel Git integration will detect updates automatically).
3. Vercel reads `vercel.json`, treats the repository root as a static export, and publishes the contents without running a build step.
4. Environment variables defined in the Vercel dashboard will be injected during deployment.

## Environment Variables & Third-Party Services

Copy `.env.example` to `.env` and provide values for any integrations you enable:

| Variable | Description |
| --- | --- |
| `PUBLIC_ANALYTICS_ID` | Identifier for your analytics provider (e.g. Google Analytics Measurement ID, Plausible domain). Leave blank to disable analytics. |
| `CONTACT_FORM_ENDPOINT` | API endpoint that receives contact form submissions (Formspree, Resend, etc.). |
| `CONTACT_FORM_API_KEY` | Secret token required by your email or contact form provider. |

> **Tip:** For production, add these variables through the Vercel dashboard so secrets remain outside of version control.

If you integrate additional providers, append new keys to `.env.example` and document them here for future contributors.

## Deployment Configuration Notes

- `vercel.json` pins the deployment to Vercel's static site mode, disables heavyweight frameworks, and ensures URLs are served without the `.html` suffix.
- No build command is required—the published artefact is the repository itself. Ensure `index.html`, `stylestyle.css`, `script.js`, and all assets remain in the project root so Vercel can serve them directly.

## Contributing

1. Fork the repository and create a feature branch.
2. Follow the content editing workflow above.
3. Validate the site manually.
4. Open a pull request describing your changes and any new environment variables or assets that need to be configured.

Happy building!
