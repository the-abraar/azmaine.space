# azmaine.space

Static portfolio for Sayad Azmaine, built by GitHub Pages for https://azmaine.space, which does not resolve yet; the preview is at https://www.blankframe.tech/people/azmaine/.

- `/` — music persona (`index.html`)
- `/professional/` — research / content / marketing persona
- `assets/style.css` — shared; `body.music` / `body.pro` swap the colour tokens
- `_client/content-intake.txt` — blank form to send the client, covers every `TODO` in the HTML. GitHub Pages skips folders that start with `_`, so it is not on the site; never commit a filled-in copy here (public repo)

No build step. Open `index.html` locally or run `python3 -m http.server`. Missing content is marked `TODO` in the HTML. Until it arrives the page says "Coming soon" instead of showing placeholder videos or tracks, and no number goes on either page (the stats row of videos, views and shows, follower counts) until it has a source.
