# AGENTS.md

## Project overview
This repository contains a small static web app for tracking exchange rates, the CNN Fear & Greed Index, and basic market status information.

## Current live site
- https://fasten90.github.io/FastenFinance/

## Repository guidance
- Keep the project simple and static.
- The site is served as a GitHub Pages site from the repository root.
- Prefer plain HTML, CSS, and JavaScript changes over introducing frameworks or build tooling.
- Preserve the existing structure of the page and avoid breaking the external API calls.
- If changes affect the public UI, verify that the page still works as a static site.

## Strict Development & AI Rules (Workflow Guidelines)
1. **NO COMMENT DELETION:** Never delete existing comments without explicit permission. You may only update or add to them if necessary.
2. **MINIMAL CHANGES (Small Changes):** Focus exclusively on the requested feature or bug fix. Do not refactor, reformat, or alter unrelated parts of the code.
3. **NO RENAMING:** IDs, function names, class names, and element identifiers are strictly immutable.
4. **NO UNSOLICITED OPTIMIZATIONS:** Avoid arbitrary refactoring or "smart" iterations unless explicitly discussed and agreed upon beforehand.
5. **CLARIFICATION & DOCUMENTATION:** Ask questions when uncertain. If an API fails (e.g., due to CORS, Cloudflare 403/500 errors, or empty responses), document the technical reasons cleanly in the code comments/integration log.

## Notes
- The page uses Chart.js from a CDN.
- No local build step is required for normal edits.

