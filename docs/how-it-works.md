# How it works

This page holds what the extension does step by step. The [README](../README.md) says what it gives a reader.

## From scan to result

1. You open the dressing room from the popup. It opens in a new tab and remembers the tab you came from.
2. You click **Scan Page**. The content script on that tab detects product images that show a person wearing clothing, among the images in view.
3. The dressing room lists each image as a queued card.
4. You click **Generate**. The dressing room fetches each product image and sends it to OpenAI gpt-image-1 along with your photo. The result swaps the model with you while keeping the clothing, pose, lighting, and background the same.
5. Each result shows on the dressing room page, tagged with the site's domain. Hover a result to see the original.

## What the scan keeps

The content script keeps an image when it is at least 300 pixels on both sides and one of these holds:

| Shape | Rule |
|---|---|
| Portrait | Height is at least 1.1 times the width |
| Square | Both sides are at least 500 pixels, the ratio sits between 0.8 and 1.25, and the image comes from `myntassets.com`, `media-amazon.com`, `images-amazon.com` or `ssl-images-amazon.com` |

Images that have not loaded yet are collected when they load, and the next scan includes them. Scan again after you scroll to find more.

## Generation

- Each click runs up to three queued images, one after the other.
- The dressing room uses your first photo, and your second photo when you added one.
- A failed image shows Failed with the error message, and the other images go on.
- You need the API key and your first photo set in the popup before the first click.

## Storage and calls

Your photos and API key stay in the browser. The only external call is to the OpenAI API, plus the fetch of each product image from its own site. The extension does not modify any page content, it only reads image URLs.

## Cost

Each image costs roughly $0.04-0.08 with gpt-image-1 at 1024x1024.
