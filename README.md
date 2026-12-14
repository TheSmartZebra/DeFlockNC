# DeFlock NC

Static website for DeFlock NC, a volunteer campaign against automated license plate reader (ALPR) surveillance in North Carolina. It is served by GitHub Pages at https://thesmartzebra.github.io/DeFlockNC/.

## Updating the site

- **Deployment tracker:** edit `deployments.json`. The Cameras page table (`deployments.js`), the Near You tool (`near-you.js`) and the homepage tracker counts all read from it. `status` is `active`, `fight` (being decided) or `dropped`. Also refresh the static fallback rows inside `<tbody id="deploy-rows">` in `cameras.html` so the table still works without JavaScript and stays searchable.
- **News:** add a `card newsrow` entry near the top of the "In the news" section of `news.html`. Thumbnails live in `assets/news/` (420×260 SVGs).
- **Petition count:** `.github/workflows/petition-count.yml` refreshes `signatures.json` every hour. Don't edit it by hand.
- **Search:** add any new page to the `PAGES` list in `search.js` and to `sitemap.xml`.

There is no build step. Open `index.html` in a browser or run `python3 -m http.server` to preview locally. The JSON fetches need a server; they don't work from `file://`.

Note: `cameras.html` uses CRLF line endings. Keep them when you edit it.

## News page

`news.html` is a single feed, newest first, grouped under month headings (`<h3 class="month" id="m-YYYY-MM">`). Add a new story at the top of its month. If it starts a new month, add a heading and a link in the "Jump to" bar. Our own articles get `class="card newsrow own" data-kind="own"`; outside coverage uses `data-kind="press"`. The homepage "Latest news" box automatically shows the first four stories in the feed.
