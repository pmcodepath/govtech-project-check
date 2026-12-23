# GovTech project check

A self-assessment for civil society organisations deciding whether to take up a technology project with a government department. Based on "Selecting and Sustaining Technology Projects with Government", a TCF discussion paper (v3).

One static page with no build step. Answers stay in the visitor's browser.

## Run locally

    python3 -m http.server 4321

Then open http://localhost:4321.

## Publish on GitHub Pages

Push to a repository, then in Settings > Pages choose "Deploy from a branch", `main`, `/ (root)`.

## Differences from the Claude artifact

- "Write my advisory" is hidden outside Claude.ai. "Copy prompt for Claude" works everywhere.
- The logo and Inter font files are from the TCF design system, served from this folder.
