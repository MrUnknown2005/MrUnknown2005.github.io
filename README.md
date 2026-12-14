# mrunknown2005.github.io

The portfolio at **https://mrunknown2005.github.io/** — hand-written HTML, CSS and
JavaScript. No framework, no build step, no dependencies beyond two webfonts.

## Structure

```
index.html     markup
styles.css     tokens, layout, motion
main.js        custom cursor, magnetic links, scroll reveals
assets/       favicon
```

## Local preview

```bash
python -m http.server 8000
```

Then open `http://localhost:8000/`.

## Editing

Copy, colours and the project list live in `index.html`. Palette and motion live at the
top of `styles.css` as custom properties. Every effect collapses to a static page under
`prefers-reduced-motion: reduce`.
