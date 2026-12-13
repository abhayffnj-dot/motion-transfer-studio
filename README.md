# Motion Transfer Studio

A free static landing page for trying the public [LivePortrait demo](https://huggingface.co/spaces/KlingTeam/LivePortrait), deployed with GitHub Pages. No API key or payment to this project is required.

## Important limitation

LivePortrait animates a portrait from driving motion. It is not a full replacement for Genjutsu's character, location, and style transfer across arbitrary videos. The Hugging Face Space is a community-hosted demo: it may sleep, queue, change, or become unavailable. Media uploaded in the embedded demo is handled by Hugging Face, not this project.

## Run locally

Open `index.html` in a browser. The embedded model demo requires an internet connection and may not allow embedding in every browser; use the **Open demo separately** link if needed.

## Deploy

The included GitHub Actions workflow publishes this static site to GitHub Pages on pushes to `main`. In the repository settings, enable Pages with **GitHub Actions** as the build and deployment source if it is not already enabled.

## Attribution

This independent project is not affiliated with Higgsfield, Hugging Face, or the LivePortrait maintainers. See the [LivePortrait project](https://github.com/KlingAIResearch/LivePortrait) for model details and licensing.
