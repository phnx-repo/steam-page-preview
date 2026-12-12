# steam-page-preview

See how your upcoming game could look as a game library page and store page, before you pay for a Steam app ID.

Load your own banner, logo, capsule art, screenshots, achievements and news posts. The page is interactive: press Play to count play time, click achievements to unlock them and see the pop-up, post to the activity feed, and wishlist or add the game to the cart on the store page.

> This is an unofficial mockup tool. It is not affiliated with, endorsed by or connected to Valve Corporation or Steam. It contains no Valve logos or assets.

## Use it

**Online:** https://phnx-repo.github.io/steam-page-preview/

**Offline:** download `index.html` and open it in a browser (Chrome, Edge or Firefox). No install, server or build step.

Click **Edit** (top right) and fill in your game. Switch between the **Library**, **Store**, **Capsules**, **Capsule maker** and **Press kit** views at the top left.

## Artwork sizes

The editor checks every image you add against these sizes and flags any that Steam would reject.

| Slot | Size | Where it shows |
| --- | --- | --- |
| Library hero | 3840×1240, no text | Top of the library page |
| Library logo | 1280 wide and/or 720 tall, transparent PNG | On top of the hero |
| Game icon | 184×184 | Small icon in the library game list |
| Library capsule | 600×900 | Library grid |
| Header capsule | 920×430 | Top of the store page, wishlists, bundles |
| Main capsule | 1232×706 | Front page feature carousel |
| Small capsule | 462×174 | Search results and small lists |
| Screenshots | at least 1280×720, 16:9 (1920×1080 recommended) | Store gallery |
| Trailer | MP4 (H.264) or WebM, 16:9 (1920×1080 recommended) | First item in the store gallery |
| Achievement icons | square, at least 64×64 (256×256 recommended) | Achievements |

Sizes are from the [Steamworks graphical assets docs](https://partner.steamgames.com/doc/store/assets) as of December 2026. Valve can change them, so check the docs before you upload for real.

Images are scaled down if larger and stored as WebP. The size check always uses the size of the file you picked.

## Your data

Everything stays in your browser (IndexedDB). Nothing is uploaded anywhere.

- **Projects** (the menu at the top right) hold one game each. Use it to switch games, start a new one, duplicate the current one, or delete it.

- **Export** saves the whole project, images and trailer included, as one `.json` file. A long trailer makes this file large.
- **Import** loads an exported file as a new project, for a backup or another PC. It never overwrites an existing project.
- Clearing your browser's site data deletes the project, so export first.

## Features

- Library game list: your game among made-up filler games (rename them in Edit), with your icon, search, Favorites and Uncategorized sections that fold, and a "Running" label while you play.
- Library page: hero banner with a movable logo, Play/Stop with a play time counter, achievement progress, activity feed and news posts.
- Achievements: locked and unlocked icons, unlock pop-up with a chime (can be turned off), full list with unlock dates and a made-up global unlock percentage.
  - Hidden achievements show as "Hidden achievement" with a ? icon until unlocked, and are listed last.
  - Progress achievements show a bar such as 7,400 / 20,000. "+ Progress" in the list simulates playing, shows a progress pop-up, and unlocks the achievement at the goal.
- Controller support: set Not supported, Partial or Full. It shows as a panel on the library page and as a feature on the store page.
- Screenshot: saves the current tab (Library, Store or Capsules) as a full-length PNG. The first screenshot needs an internet connection to load a small helper library.
- Library home: a Recent Games shelf and an All Games grid of library capsules (600×900); click a capsule to open that game.
- Capsules view: your library, main, small and header capsules shown next to placeholder games, at the size they appear.
- Capsule maker: pick one big background and your logo, and it makes the hero, header, main, library and small capsules and the game icon at the exact sizes. Drag each one to frame it, size and move the logo, then download the PNGs or use them in the project. It warns when the art gets stretched and blurry, and leaves the logo off the hero as Steam requires.
- Press kit: a page for journalists and streamers built from your project, with a factsheet, description, trailer, screenshots and artwork to download. Add your contact email, website and social links in Edit > Press kit. "Download press kit" saves a zip with the page as `index.html`, every image as PNG or JPG, and the trailer, ready to upload to GitHub Pages, itch.io or Netlify.
- Store page: trailer and screenshot gallery, header capsule, short description, release date, developer and publisher, tags, features, buy box, or a wishlist box for coming-soon games, and an Early Access banner.
- System requirements: Minimum and Recommended columns; empty lines are hidden.
- Reviews: set a positive % and review count to get Steam's score label (Very Positive, Mixed and so on; under 10 reviews shows no score), plus sample reviews with Recommended or Not Recommended, hours played and "Was this review helpful?" buttons. Turn reviews off to see the pre-launch "No user reviews" look.

## License

[MIT](LICENSE)
