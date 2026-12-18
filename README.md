# Restaurant-embaded

**Ember Grill** — a dark, warm restaurant landing page with Apple-style scroll-scrubbed food videos.

- Burger, pasta and chocolate cake sections play frame by frame as you scroll (WebP sequences drawn on a canvas)
- Menu with prices in ৳ and a table-booking form (front-end only, no backend)
- Single `index.html`, no build step. Works on mobile.

## Run locally

Frames load over HTTP, so serve the folder instead of opening the file directly:

```bash
python3 -m http.server 4321
```

Then open http://localhost:4321.

## Frames

`frames/<dish>/lg` (1280px, desktop) and `frames/<dish>/sm` (720px, phones), extracted from the source videos with ffmpeg and compressed with cwebp.
