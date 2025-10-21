# Repository Guidelines

## Project Structure & Module Organization
This Hugo site lives under `content/` (Markdown pages with YAML front matter). Pages for projects belong in `content/projets/<slug>/` with `index.md` and media stored alongside; keep slugs lowercase with hyphens and reuse names in `images` arrays. Shared components, layouts, and Tailwind sources live in `themes/cca/`, especially `themes/cca/assets/css` for PostCSS/Tailwind inputs and `themes/cca/layouts` for Go templates. Global assets, favicons, and Netlify CMS config sit in `static/`. `public/` is the generated site artefact committed for compatibility; refresh it only via a clean `hugo` build. Auto-generated pipes are written to `resources/_gen/`; do not hand edit them.

## Build, Test, and Development Commands
Install toolchain once with `npm install` (Node 16+ recommended) so Hugo's PostCSS pipeline can resolve dependencies. Run `hugo server -D --disableFastRender` for local preview with drafts and live reload. Produce a release bundle with `hugo --gc --minify --baseURL https://cca-mc.com` before updating `public/`. `npm run test` is a placeholder; rely on the Hugo build to validate assets. On Netlify, deploys use Hugo `0.123.8` (see `netlify.toml`); verify breaking changes against that version.

## Coding Style & Naming Conventions
Use two-space indentation in Go templates and HTML partials; keep Go template logic minimal and prefer extracting to partials under `themes/cca/layouts/partials/`. Tailwind utility classes are the primary styling mechanism—extend via `themes/cca/assets/css/tailwind.config.js` and keep custom layers inside `styles.css`. Markdown headings should be sentence case and French copy should use typographic accents. Front matter keys stay lowercase snake-case (`type_projet`, `youtube_video_urls`) and weights control ordering.

## Testing Guidelines
Because there is no automated test suite, validation means exercising the build: run `hugo --printPathWarnings` to catch missing resources, and open the local server to confirm navigation, Plausible script, and Netlify Identity still load. For image-heavy updates, check that paths in `images:` arrays resolve and thumbnails appear on the home grid. Capture regressions in responsive layouts by testing the home page grid and `contact/`.

## Commit & Pull Request Guidelines
Follow the existing history: concise, imperative commit subjects in English or French (`Update office address on header`). Group related content, asset, and layout changes together. Pull requests should include: (1) a summary of the change and why it was needed; (2) before/after screenshots for visible UI shifts; (3) the command used to rebuild `public/`; and (4) references to GitHub issues or Netlify deploy previews when available. Ensure `npm audit` noise stays out of unrelated diffs by using separate dependency PRs.
