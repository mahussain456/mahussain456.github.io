# Ahmed Hussain — Portfolio

A personal portfolio for Ahmed Hussain: GlobalSync AI, Gem Business Tycoon, Gem System Repair, Gem Content Engine and Gem Agency, plus a live AI news feed.

It's a static site with no build step and no dependencies. Open `index.html` in a browser and it works.

## Files

| File | What it is |
|---|---|
| `index.html` | All the page content: text, links, projects, contact |
| `projects/` | Five dedicated project case studies, linked from the homepage and sitemap |
| `styles.css` | The look: colors, fonts, liquid-glass panels, layout |
| `script.js` | The live AI news feed, and the glass highlight that follows the mouse |
| `globe.js` | The 3D globe behind the page (WebGL, no libraries): continents as light dots, city arcs, one satellite per product. It moves between sections as you scroll |
| `motion.js` | Page motion: project screenshots that open like laptop lids, heading reveals, the tilting portrait card, the nav highlight and progress line |
| `privacy.html` | Privacy policy. Update it if you ever add analytics, cookies or a contact form |
| `terms.html` | Terms of use |
| `404.html` | The page visitors see for a broken link. Uses root paths (`/styles.css`) because GitHub Pages serves it at any address |
| `site.webmanifest` | Name, colors and icon used when someone adds the site to their phone's home screen |
| `sitemap.xml`, `robots.txt` | Help search engines find and index the pages |
| `assets/` | Your photo, product logos, product screenshots, favicon and social preview image |
| `design-history/` | The two earlier directions (A · Operator, B · Editorial), kept for reference |

## Common updates

**Change text or links:** edit `index.html`. Each section is labelled with an `id`: `#work`, `#news`, `#skills`, `#contact`.

**Change colors:** the palette is at the top of `styles.css` under `:root`. Gold is `--gold`, teal is `--teal`, the background is `--bg`.

**Change fonts:** headings use Bodoni Moda (`--display`) and body text uses Hanken Grotesk (`--sans`). Both load from Google Fonts in the `<head>` of `index.html`.

**Replace a product screenshot:** save a 1440×900 image over the matching file in `assets/` (`shot-globalsync.webp`, `shot-engine.webp`, `shot-agency.webp`, `shot-repair.webp`; `shot-tycoon.webp` is 1440×810). WebP keeps the page fast. To convert an image:

```bash
ffmpeg -i screenshot.png -c:v libwebp -quality 82 assets/shot-globalsync.webp
```

**Add a project:** copy one `<article class="glass proj ...">` block in `index.html`, then change the logo, name, screenshot and bullets. The accent color comes from the class: `c1` gold, `c2` coral, `c3` violet, `c4` teal, `c5` lime, `c6` sky.

**Replace a project film:** save an MP4 over `assets/video-tycoon.mp4` or `assets/video-repair.mp4` (1280 px wide, under about 12 MB). It downloads only when a visitor presses play. If the length changes, update the "Watch…" label in `index.html`.

**Keep the StellarHub credit:** Gem System Repair is built on StellarHub (GPLv3), so its card must keep that line.

**Add TikTok:** the TikTok icon is still defined in the page (`#tt`) but isn't shown. Add this line to the social row:

```html
<a href="https://www.tiktok.com/@yourhandle" target="_blank" rel="noopener" aria-label="TikTok"><svg class="b"><use href="#tt"/></svg></a>
```

## Motion and the 3D globe

- **Where the globe sits** for each section is the `WIDE` (desktop) and `NARROW` (phone) lists in `globe.js`. Each line is: centre x, centre y, radius, tint color, brightness.
- **Cities and arcs** are the `CITY` and `LINK` lists (latitude, longitude). City 0 is home, the Bay Area.
- **Fallbacks:** with "reduce motion" turned on, visitors get one still frame and no scroll effects. Without WebGL, the older flat SVG globe shows instead.
- **Map data:** the continent dots come from Natural Earth 1:110m land (public domain), baked into `globe.js` as a small bitmask. The site loads nothing extra at runtime. The script that builds the mask is kept locally in `design-history/tools/land-mask.mjs`.
- **Preview locally:** `node .claude/serve.mjs`, then open http://127.0.0.1:5178.

## Live AI news

`script.js` pulls the 6 top-voted AI stories from the last 3 days from the public Hacker News search API (`hn.algolia.com`). There's no API key and no server. It refreshes every 10 minutes and has a Refresh button. If the feed is down, visitors see a short message and a link to Hacker News.

To change which stories count as AI news, edit `TERMS` (the search words) and `isAI` (the title filter) in `script.js`.

## Going live

Any static host works. The fastest options:

1. **Netlify Drop:** go to app.netlify.com/drop and drag this whole folder onto the page.
2. **Vercel:** run `npx vercel` in this folder, or import it from GitHub.
3. **GitHub Pages:** push this folder to a repo, then turn on Pages in the repo settings.

**Live at https://mahussain456.github.io** (GitHub Pages, repo `mahussain456/mahussain456.github.io`). To update the live site, commit and push:

```bash
git add -A && git commit -m "Update portfolio" && git push
```

If you move to a custom domain, update these in `index.html`:

- `og:image`, `og:url` and the `canonical` link
- The address in `sitemap.xml`
- The `Sitemap` line in `robots.txt`

## Notes

- Email (`m.ahmedhussain9@gmail.com`) is visible in the page, so spam bots can find it. If that becomes a problem, swap the email link for a contact form.
- Instagram uses `@decodedaisimplified` (check it opens the right profile). YouTube is `@aidecodedoffice`.
- The Gem Agency screenshot is the real dashboard with invented demo data, so its label says "demo data". To retake it, run `node design-history/tools/agency-demo.mjs` (kept on this computer only) and open http://127.0.0.1:5190. It never touches the real agency database.
