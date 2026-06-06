# Straight Wharf — Static Site Archive

Static, self-hosted copies of two live Nantucket websites, captured for reference and hosted via GitHub Pages.

| Site | Original | Platform | Folder |
|------|----------|----------|--------|
| Straight Wharf Restaurant | http://straightwharfrestaurant.com | WordPress | [`restaurant/`](restaurant/straightwharfrestaurant.com/) |
| Straight Wharf Fish | https://www.straightwharffish.com | Squarespace | [`fish/`](fish/www.straightwharffish.com/) |

The root [`index.html`](index.html) is a landing page linking to both.

## What works / what doesn't

These are **static snapshots** of the rendered pages. Pages, images, styling, and internal navigation work. Anything that depends on a live backend does **not**:

- Online reservations / OpenTable widgets
- Online ordering, cart, and checkout (Squarespace Commerce)
- Contact / inquiry form submissions
- Any server-side search or dynamic content

## How it was built

Each site was mirrored with `wget` (recursive, page-requisites, link conversion). Host folders are preserved so relative asset paths keep resolving. A `.nojekyll` file disables GitHub Pages' Jekyll processing so all files are served as-is.

## Local preview

```bash
python3 -m http.server 8080
# then open http://localhost:8080/
```

---

*Archived copies for reference only. All content and trademarks belong to their respective owners.*
