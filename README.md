# clearpine.app

Static website for Clearpine LLC, served by GitHub Pages at https://clearpine.app.
Plain HTML/CSS plus one small script (js/reveal.js, optional), no build step, no cookies or trackers.

- `index.html`: studio home page. One `.app-card` per app.
- `pressurelog/`: HomeCuff's own page (the address keeps the app's old name), plus its support, privacy, consumer health data and terms pages.
- `css/site.css`: home and app pages. `css/page.css`: legal and support pages.
- To add an app: copy `pressurelog/index.html` to `<app>/index.html`, swap the text and screens in `img/<app>/`, and add an `.app-card` on the home page.

Legal pages are drafts pending review.
