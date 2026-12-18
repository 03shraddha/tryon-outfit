# Agent notes for Pose

Pose is a Chrome extension (Manifest V3, TypeScript, Vite with CRXJS). It swaps the model in a clothing photo for the user, using OpenAI gpt-image-1.

- Setup, commands and file roles: `.github/CONTRIBUTING.md`
- Behaviour and limits: `docs/how-it-works.md`
- Popup settings: `docs/settings.md`
- Changes by version: `docs/changelog.md`

## Rules

- Install with `npm install`, test with `npm test`, build with `npm run build`.
- Do not commit `dist` or `node_modules`. `.gitignore` lists them.
- Never log, commit or send the OpenAI API key anywhere but the OpenAI API.
- Keep the only external call the OpenAI API, plus the fetch of the product image the user scanned.
- Do not modify page content from the content script. It only reads image URLs.
- Keep README sentences plain and short. Commands go in CONTRIBUTING.
