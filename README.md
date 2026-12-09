# Year-End Invitation Website

A responsive invitation website for the December 30, 2026 year-end gathering at La Valle, Sogod, Cebu.

## Add your media files

Place these files inside the `assets` folder (keep the filenames exactly as shown):

- `christmas.m4a` — background music
- `lavalle1.jpg` — La Valle entrance
- `lavalle2.jpg` — pool view
- `lavalle3.jpg` — campfire

The HTML already references these exact paths. The browser starts the music after a visitor taps the mailbox, because mobile browsers generally block autoplay before a user interaction. The Music button can also pause or resume it.

## Run locally

Open `index.html` in a browser, or open the folder in Visual Studio Code and use the Live Server extension.

## Publish with GitHub Pages

1. Create a GitHub repository and upload all files and the `assets` folder.
2. In the repository, open **Settings → Pages**.
3. Under Build and deployment, choose **Deploy from a branch**.
4. Select the `main` branch and `/ (root)`, then save.
5. Wait for GitHub Pages to publish the site.

Keep the `assets` folder beside `index.html`; do not rename the media files.
