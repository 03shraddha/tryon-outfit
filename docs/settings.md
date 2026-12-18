# Settings

The popup holds every setting. The [README](../README.md) names what you need before the first use.

| Setting | What it does |
|---|---|
| Active toggle | Stored as `enabled` in the extension storage. The current code does not read it elsewhere |
| Your photos | Two slots. Photo 1 is required to generate. Photo 2 adds a second angle for better results. Each photo shrinks to at most 768 pixels on its longer side and saves as JPEG |
| OpenAI API Key | Your OpenAI key, stored locally in the browser |
| Test API Key | Calls the OpenAI models list to check the key, and shows Key valid or the error |
| Open Dressing Room | Opens the gallery page for the active tab |

The dressing room has no settings of its own. It processes three images per click.
