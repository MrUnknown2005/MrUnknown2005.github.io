# mrunknown2005.github.io

Abir's portfolio — **Desktop Studio v2**, live at **https://mrunknown2005.github.io/**

Static HTML, CSS and a little vanilla JavaScript. No framework, no build step,
no trackers, no third-party requests — fonts and images are local files, and
external links load only when clicked.

## What it is

Concept as frame, proof as body. The orange computer is a restrained frame,
not a mascot; the content is checkable evidence instead of simulated demos.

- **Habitat Studio** is the flagship case study: problem, three decision
  cards (problem → options → trade-off), each linking to the repository or
  pinned code, plus honest limits.
- **Milena, Central Hub, UU-MLC Nexus and Bashai** are proof cards: one
  checkable claim each, with repository + pinned-code links.
- The room images are illustrations and are labelled as illustrations, not
  screenshots. There are no fake demos and no invented numbers anywhere.
- Contact: abir2005.016@gmail.com

## Interaction

- Hovering a card, button or image pops it up (transform/opacity only,
  under ~300 ms, so it stays smooth).
- Clicking a project card — or Habitat's “See how it works” button — opens
  a dialog window walking through how that project works, step by step,
  with its code links. External links open in a new tab.
- Sections fade-and-rise in on scroll (IntersectionObserver, armed by JS
  only, so content is never hidden without JavaScript).
- Everything collapses to a static page under
  `prefers-reduced-motion: reduce`.

## Structure

```
index.html     markup, project dialog data, animation script
studio.css     layout, palette, motion layer
assets/        favicon, DM Sans font (+ OFL license), project illustrations
```

## Local preview

```bash
python -m http.server 8000
```

Then open `http://localhost:8000/`. Opening `index.html` directly from
`file://` also works.

## Editing

- Copy and project claims live in `index.html`; the “how it works” steps for
  the dialog live in the `PROJECTS` object in the inline script.
- Palette lives at the top of `studio.css` as custom properties; the motion
  layer is the commented section at the bottom.
- To upgrade the Habitat illustrations to real screenshots later: save
  captures as `assets/habitat-3d.webp` / `assets/habitat-plan.webp`, point
  the hero and `.views` images at them, and change the captions from
  “Illustration” to “Screenshot”.
- Check the pinned code links still land on the lines described if the
  project repositories change.

## Deploy

GitHub Pages serves the `main` branch root of this repository. Pushing to
`main` publishes; there is nothing to build and nothing to maintain.
