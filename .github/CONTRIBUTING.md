# Contributing to Pose

Pose is a Chrome extension built with Vite and the CRXJS plugin. This page holds the setup, the commands and the order of work. The README says what the extension does for a reader.

## Setup

You need Node.js 18+ and an OpenAI API key with access to gpt-image-1.

```bash
git clone https://github.com/03shraddha/tryon-outfit.git
cd tryon-outfit
npm install
npm run build
```

Load the extension in Chrome:

1. Open `chrome://extensions`
2. Turn on **Developer mode** (top right)
3. Click **Load unpacked** and select the `dist` folder
4. Click the Pose icon in the toolbar
5. Upload a clear photo of your face
6. Paste your OpenAI API key
7. Click **Open Dressing Room**, then **Scan Page** on a clothing site

## Commands

These are the scripts in `package.json`.

| Command | What it does |
|---|---|
| `npm run dev` | Starts the Vite dev server |
| `npm run build` | Type-checks with `tsc`, then builds the extension into `dist` |
| `npm run preview` | Serves the built output with Vite |
| `npm test` | Runs the Vitest suite once |
| `npm run test:watch` | Runs Vitest in watch mode |

Reload the extension on `chrome://extensions` after every build.

Two test files fail at this commit. `src/__tests__/db.test.ts` imports `src/lib/db.ts`, which the repository does not hold. One test in `src/__tests__/openai.test.ts` expects `swapModel` to return a Blob, and it returns a data URL string.

## How the pieces fit

The popup stores your settings. The dressing room page reads them, asks the content script on the active tab for model images, and calls OpenAI for each image you generate. The service worker only clears the toolbar badge text when the extension installs.

| Path | Role |
|---|---|
| `manifest.json` | Manifest V3: permissions, popup, service worker and content script |
| `src/popup/` | Popup UI: photos, API key, Active toggle, Open Dressing Room button |
| `src/dressing-room/` | Gallery page: scans the tab, runs generation in batches of three, shows results |
| `src/content/index.ts` | Detects model images in the viewport when the dressing room sends `START_SCAN` |
| `src/lib/openai.ts` | The gpt-image-1 call to the OpenAI images edit endpoint |
| `src/lib/imageUrl.ts` | URL normalization and filtering |
| `src/background/background.ts` | Service worker: clears the badge text on install |
| `src/types.ts` | Message and scan result types |
| `src/__tests__/` | Vitest tests with a `happy-dom` environment |

## Order of work

1. Change the code in `src/`.
2. Run `npm test`.
3. Run `npm run build`, then reload the extension in Chrome.
4. Try the change in the dressing room on a clothing site.

## Docs

- [How it works](../docs/how-it-works.md)
- [Settings](../docs/settings.md)
- [Changelog](../docs/changelog.md)
