# Studio website

A static website for the studio. Plain **HTML + CSS only**: no JavaScript, no build step, no dependencies.
The only external request is Google Fonts (Sora, Inter, Silkscreen); the site falls back to system fonts if it is blocked.

## Run it

- **Quickest:** double-click `index.html` to open it in a browser. All links work from disk.
- **Like a real server** (needed for `404.html`, which uses root-relative paths): serve the folder with any static server, then open `http://localhost:8080`.
- **Publish:** upload the whole `website` folder to any static host (GitHub Pages, Netlify, Cloudflare Pages, itch.io, a regular web host). Configure the host to use `404.html` as the not-found page.

## File map

```
website/
├─ index.html              Home
├─ games.html              Games portfolio (game cards)
├─ games/wanderer-hero.html  Game detail page (screenshots, features, facts, links)
├─ about.html              About the studio
├─ contact.html            Contact + community channels
├─ 404.html                Not-found page
├─ css/styles.css          All styles; colours and fonts are in :root at the top
├─ assets/
│  ├─ favicon.svg          Logo mark / favicon (pixel lantern)
│  ├─ hero-scene.svg       Pixel-art night scene used in the hero and page headers
│  ├─ icons/*.svg          Pixel icons
│  └─ games/wanderer-hero/ Screenshots (1600×900 + 800×450 "-sm" versions)
├─ robots.txt
└─ sitemap.xml             Replace example.com with the real domain
```

`game-version.json` is not a page: the game reads it to tell players about updates (guide: `E:\ai\UPDATE_CHECK.md`).

## Customise the branding

| What | Where |
|---|---|
| Studio name | Currently **Agnello Studio**. To change it, find & replace `Agnello Studio` in every `.html` file (header, footer, titles, meta tags). |
| Tagline | `index.html` → `.hero__tagline`; footer blurb in every page ("An independent game studio making…"). |
| Colours | `css/styles.css` → `:root` (`--accent`, `--bg`, `--teal`, `--violet`, …). |
| Fonts | The Google Fonts `<link>` in each page head + `--font-display`, `--font-body`, `--font-pixel` in `:root`. |
| Logo | Replace `assets/favicon.svg` (used as favicon and next to the wordmark). |
| Copyright year | Footer of every page (`© 2026`). |
| Email | `contact.html` → the commented `STUDIO EMAIL` block shows the exact line to swap in. |
| Social / platforms | `contact.html` → `CHANNELS` comment: turn a `<div class="channel">` into an `<a class="channel" href="…">`. |
| Domain (SEO) | `sitemap.xml`, `robots.txt`. Use absolute URLs for `og:image` once the domain is known. |

## Add a game

1. Put screenshots in `assets/games/<game-slug>/` at **1600×900** plus an **800×450** `-sm` copy (keeps cards and layouts consistent, no layout shift).
   The script `E:\ai\tools\website-images.ps1` makes both sizes from source images: edit its file list and run it.
2. Copy `games/wanderer-hero.html` to `games/<game-slug>.html` and edit the title, meta tags, chips, text, features, facts, screenshots and lightboxes.
3. In `games.html`, copy the block between `GAME CARD` and `END GAME CARD` and edit it. Status classes: `status--dev`, `status--announced`, `status--released`.
4. When a game is released, move its card into the **Released** section (replacing the empty state the first time).
5. Add the game to the **Games** list in every page footer, and to `sitemap.xml`.
6. **Privacy:** in `privacy.html`, copy the `GAME PRIVACY CARD` block (section 5.4) and fill in what the game collects. Use `privacy.html#<game-slug>` as the privacy-policy URL in its store listing, and link it from the game page's "At a glance" box.
7. To change the featured game on the home page, edit the `FEATURED GAME` section in `index.html`.


## Notes

- Mobile menu uses a native `<details>` element; screenshot lightboxes use CSS `:target`. Both work without JavaScript.
- Scroll-reveal animations use CSS scroll-driven animations where the browser supports them and are off for users who prefer reduced motion.
- Wanderer Hero screenshots come from the game's own map art in `E:\ai\images\maps`. The hero scene, icons and logo were generated for this site by `E:\ai\tools\website-art.ps1`.
