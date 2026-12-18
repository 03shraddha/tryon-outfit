<h1 align="center">🧍 Pose</h1>

<p align="center"><b>Swaps the model in clothing photos for you, so you see each outfit on yourself.</b></p>

<p align="center"><img src="assets/readme/hero.png" width="900" alt="The Pose dressing room after Scan Page on a fashion shop: eleven model photos queued, with Generate 3 and Skip and load more buttons"></p>

<p align="center"><a href="https://github.com/03shraddha/tryon-outfit"><img alt="GitHub stars" src="https://img.shields.io/github/stars/03shraddha/tryon-outfit?logo=github&label=stars"></a> <a href="https://www.google.com/chrome/"><img alt="runs on Chrome" src="https://img.shields.io/badge/runs_on-Chrome-1e1b4b?logo=googlechrome&logoColor=white"></a> <a href="https://platform.openai.com"><img alt="works with OpenAI" src="https://img.shields.io/badge/works_with-OpenAI-1e1b4b"></a></p>

## Features

Pose is a Chrome extension that swaps the clothing model's face with yours as you browse. Browse any fashion site and a dressing room fills up with looks of you wearing the clothes.

<p align="center">🧍<br><b>See it on you</b><br>The clothing, pose, lighting and background stay the same, and the model becomes you.</p>

<p align="center">🛍️<br><b>Works on any shop</b><br>Scan the page you are on and the dressing room lists the model photos in view.</p>

<p align="center">🔒<br><b>Private stays private</b><br>Your photos and API key stay in your browser.</p>

<p align="center">💸<br><b>You set the pace</b><br>Each click generates up to three images, so you choose what to spend.</p>

## How Pose works

1. You click Scan Page. The extension detects product images that show a person wearing clothing.
2. It sends each one to OpenAI gpt-image-1 along with your photo, which swaps the model with you while keeping the clothing, pose, lighting, and background the same.
3. Results show on the dressing room page, tagged with the site's domain. [The full steps](docs/how-it-works.md) are in docs.

## Settings

- **Active toggle** - stored as `enabled`, and no code reads it yet
- **API key** - your OpenAI key, stored locally in the browser

[More settings](docs/settings.md) are in docs.

## Fit

- Use it when: you shop on fashion sites and want to see the clothes on yourself before you buy.
- Look elsewhere when: you have no OpenAI API key with access to gpt-image-1.
- Look elsewhere when: you need results kept after you close the dressing room page.

You pay OpenAI for every look you generate: each image costs roughly $0.04-0.08 with gpt-image-1 at 1024x1024.

Build the extension and load it in Chrome, the steps are in [CONTRIBUTING](.github/CONTRIBUTING.md).

## How it compares

| | [03shraddha/tryon-outfit](https://github.com/03shraddha/tryon-outfit) | [skhander/try-it-on-browser-extension](https://github.com/skhander/try-it-on-browser-extension) | [NamaniNikhil/local-fitting-room](https://github.com/NamaniNikhil/local-fitting-room) |
|---|---|---|---|
| Own server | ❌ | ✅ | ✅ |
| Model | gpt-image-1 | gpt-image-1 | CatVTON or OpenRouter |
| Key | OpenAI | OpenAI | Optional |

## Security and limits

You need one credential: your OpenAI API key, stored locally in the browser and sent to the OpenAI API in a request header only. The only external call is to the OpenAI API.

- ❌ sends your photo or any image to a server other than the OpenAI API
- ❌ modifies any page content, it only reads image URLs
- ❌ updates itself
- ❌ sends telemetry
