# steam-page-preview

See how your upcoming game could look as a game library page and store page, before you pay for a Steam app ID.

Load your own banner, logo, capsule art, screenshots, achievements and news posts. The page is interactive: press Play to count play time, click achievements to unlock them and see the pop-up, post to the activity feed, and wishlist or add the game to the cart on the store page.

> This is an unofficial mockup tool. It is not affiliated with, endorsed by or connected to Valve Corporation or Steam. It contains no Valve logos or assets.

## Use it

1. Download `index.html` (or clone the repo).
2. Open it in a browser (Chrome, Edge or Firefox). No install, server or build step.
3. Click **Edit** (top right) and fill in your game.

Switch between the **Library** and **Store** views at the top left.

## Artwork sizes

| Slot | Size |
| --- | --- |
| Library hero | 3840×1240, no text |
| Library logo | 1280×720 PNG, transparent background |
| Header capsule (store) | 920×430 |
| Screenshots | 1920×1080 |
| Achievement icons | square, 256×256 |

Images are scaled down if larger and stored as WebP.

## Your data

Everything stays in your browser (IndexedDB). Nothing is uploaded anywhere.

- **Export** saves the whole project, images included, as one `.json` file.
- **Import** loads an exported file, for a backup or another PC.
- Clearing your browser's site data deletes the project, so export first.

## Features

- Library page: hero banner with a movable logo, Play/Stop with a play time counter, achievement progress, activity feed and news posts.
- Achievements: locked and unlocked icons, unlock pop-up, full list with unlock dates and a made-up global unlock percentage.
- Store page: screenshot gallery, header capsule, short description, release date, developer and publisher, tags, features, buy box, or a wishlist box for coming-soon games, and an Early Access banner.
