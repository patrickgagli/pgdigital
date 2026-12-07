# PGDigital repository instructions

## Project shape

- This is a static, French-language, single-page portfolio deployed on GitHub Pages. The product direction is a DevOps portfolio, but the current visible content remains mostly a generalist web-development portfolio. Do not present the repositioning, owner experience, or tool mastery as complete unless that evidence is added and validated.
- There is no build step, package manifest, test runner, or application backend.
- `index.html` is the application entry point and contains all page sections and content.
- `css/style.css` owns the base visual design. `css/responsive.css` owns viewport-specific overrides.
- `js/custom.js` owns active page behavior: fullPage navigation, Owl Carousel setup, animation triggers, the mobile menu, and contact-form handling.
- `js/data.js` loads JSON content and form configuration.
- `js/scripts.js` owns the persistent light/dark theme toggle.
- Files such as `bootstrap.min.*`, `fullpage.min.js`, `owl.carousel.min.js`, and `jquery.js` are vendored dependencies. Do not edit minified vendor files.
- Alpine.js provides the hero typing effect.
- Bootstrap Icons are used for interface icons; preserve the existing Bootstrap/jQuery/fullPage/Owl/Alpine patterns.
- `json/site-data.json` supplies facts, services, skills, tools, contact details, and social links. `index.html` supplies the static fallback when JSON cannot be loaded.
- `json/contact-form.json` supplies public client-side Web3Forms configuration. The form posts JSON, saves drafts and retryable failures in `localStorage`, retries queued submissions on page load or when connectivity returns, and falls back to `mailto:` when remote submission is not configured. The access key is public configuration, not a server secret; never copy its value into documentation.
- `js/cookie_consent.js` and `css/cookie_consent.css` are deferred experiments, not active features; do not document them as integrated without adding the required markup and server API.
- Keep approved portfolio content synchronized between `json/site-data.json` and the static fallback in `index.html`.
- The JSON social list is currently empty; generic social links remain in the static fallback and must not be presented as owner profiles.
- For DevOps content, publish only owner-validated experience, skills, projects, results, and permissions. Distinguish professional experience, personal/training projects, and learning. Do not invent case studies or infer mastery from a tool list.

## Editing conventions

- Keep changes framework-free and compatible with direct `index.html` loading. Do not introduce a build tool for a small change.
- Keep each `data-section`, fullPage anchor, navigation `data-menuanchor`, and navigation `href` synchronized. There are currently six anchors: `slide01` through `slide06`.
- Preserve French UI copy and UTF-8 accents. Provide useful `alt`, `aria-label`, and form status semantics when changing visible controls.
- Put responsive fixes in `css/responsive.css`. Mobile uses fullPage responsive mode below 768 px; account for the fixed header and normal-flow mobile footer.
- Use local assets under `img/` where practical. Verify that every new local `src` or `href` target exists.
- Do not load duplicate versions of libraries. Use Bootstrap Icons for interface icons.
- When changing contact behavior, account for draft/queue storage, the honeypot, native validation, `mailto:` fallback, retryable failures, and accessible status messages. The current code treats a request as accepted only when the HTTP response succeeds and its JSON contains `success: true`; provider acceptance does not guarantee email delivery. Keep the [Web3Forms guide](<../docs/Extra/Api Web3Forms.md>) aligned with implementation and avoid treating HTTP 200 alone as success.
- Documentation is grouped under `docs/Analyse Conception/`, `docs/Agile Scrum/`, and `docs/Extra/`. Keep planning links aligned with the files that actually exist.
  - Product planning: `docs/Analyse Conception/PRD.md`, `docs/Analyse Conception/Tasks.md`, and `docs/Analyse Conception/Roadmap.md`.
  - Requirements and design: files under `docs/Analyse Conception/`.
  - Agile planning: files under `docs/Agile Scrum/`.
  - Integration and operational notes: files under `docs/Extra/`.
- Update the relevant documentation and `docs/Analyse Conception/Tasks.md` together when implementation status or public behavior changes.

## Validation

There is no automated test suite. Run the available checks after changes:

```powershell
node --check js/custom.js
node --check js/data.js
node --check js/scripts.js
node --check js/cookie_consent.js
npx --yes html-validate@latest index.html
```

Open `index.html` directly in a browser and smoke-test at desktop and mobile widths. Check:

- no console errors or failed local asset requests;
- all six navigation anchors activate the expected section;
- the mobile menu opens, closes, and updates `aria-expanded`;
- carousels, Bootstrap Icons, and hero typing render;
- Contact form required/email validation works; with remote submission disabled, a valid submission opens a prefilled email, and configured-endpoint tests use simulated responses;
- the 390x844 Contact view has no horizontal overflow, clipped heading, or footer/form overlap.
- the JSON-backed page works through HTTP and the static fallback works from `file://`.
