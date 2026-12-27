# mrunknown2005.github.io

Abir's portfolio — **Desktop Studio v3 "The Workshop at 2am"**, live at **https://mrunknown2005.github.io/**

Static HTML, CSS and a little inline JavaScript. No framework, no build step,
no trackers, no third-party requests — fonts and images are local files, and
external links load only when clicked.

## What it is

The night desk is the frame, the proof is the body. The page opens at 02:14
on a desk lit by a glowing monitor; as you scroll past the hero it turns to
05:40 dawn and ends on the sunrise contact line "Still awake, still building."

- **Habitat Studio** is the flagship case study: problem, three decision
  cards (problem → options → trade-off), each linking to the repository or
  pinned code, plus honest limits. A small monitor anchor sits beside the
  heading.
- **Milena, Central Hub, UU-MLC Nexus and Bashai** are proof cards: one
  checkable claim each, with repository + pinned-code links. Each carries a
  desk-object anchor (mic, filing cabinet, notebook, phone) — decorative
  only, never a link or a click target.
- The desk and room images are illustrations and are labelled as
  illustrations, not screenshots. There are no fake demos and no invented
  numbers anywhere.
- Contact: abir2005.016@gmail.com

## Interaction

- Hovering a card, button or image pops it up (transform only, under ~300 ms,
  so it stays smooth).
- Clicking a project card — or Habitat's "See how it works" button — opens
  a dialog window walking through how that project works, step by step,
  with its code links. External links open in a new tab.
- Sections fade-and-rise in on scroll (IntersectionObserver, armed by JS
  only, so content is never hidden without JavaScript).
- The night → dawn light flip is a single-frame colour + clock change
  (`02:14 night` → `05:40 dawn`), driven by one IntersectionObserver on the
  hero; with JavaScript off the page stays in its static night state.
- Everything collapses to a static page under
  `prefers-reduced-motion: reduce`.

## Structure

```
index.html     markup, project dialog data, reveal + clock script
studio.css     layout, palette, night/dawn tokens, motion layer
assets/        favicon, DM Sans font (+ OFL license), desk, room and object illustrations
```

## Local preview

```bash
python -m http.server 8000
```

Then open `http://localhost:8000/`. Opening `index.html` directly from
`file://` also works.

## Editing

- Copy and project claims live in `index.html`; the "how it works" steps for
  the dialog live in the `PROJECTS` object in the inline script.
- Night and dawn colours are custom properties at the top of the v3 block in
  `studio.css`; the light state is the `data-light="dawn"` attribute the
  clock script sets on `<html>`.
- To upgrade the Habitat illustrations to real screenshots later: save
  captures as `assets/habitat-3d.webp` / `assets/habitat-plan.webp`, point
  the hero and `.views` images at them, and change the captions from
  "Illustration" to "Screenshot".
- Check the pinned code links still land on the lines described if the
  project repositories change.

## Deploy

GitHub Pages serves the `main` branch root of this repository. Pushing to
`main` publishes; there is nothing to build and nothing to maintain.
