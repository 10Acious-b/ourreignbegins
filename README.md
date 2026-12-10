# ourreignbegins

Wedding website for Brandi & Tenay, April 1, 2027, The Ruins, Seattle. #ourreignbegins

A single static page, with no build step:

- `index.html` is the whole site
- `data/site.json` holds every piece of text and the photo mapping
- `img/` holds the photos, frames and banners

To edit wording, change `data/site.json`. To change photos, replace the file in `img/` (keep the same name) or point the entry under `images` in `site.json` at a new file.

The "Edit this site" drawer only works when the page is opened inside Claude. On GitHub Pages it stays hidden, so changes are made through pull requests.
