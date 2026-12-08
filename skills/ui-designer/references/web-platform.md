# Web Platform: Native Before Library

Coding agents still write the web of ~2019: a custom dropdown in 60 lines of JS, a
tooltip library, a hand-rolled focus trap. The browser now ships most of these as
primitives that are lighter, keyboard-ready and screen-reader-ready by default.
In a standalone HTML prototype this matters twice: there is no build step to hide
the weight, and the prototype is often what the developer copies.

| File | Answers |
|------|---------|
| `interface-checklist.md` | What detail is measurably missing? |
| **this file** | **Native or library -- and in which browsers does it work?** |

## Who owns what

- **How to use a feature:** [Modern Web Guidance](https://github.com/GoogleChrome/modern-web-guidance)
  (Chrome, Edge, Firefox and MDN teams, Nov 2026, 277 features) and MDN. Read
  there; do not rebuild the guidance here.
- **Whether it is supported today:** MDN compatibility tables or caniuse. The
  status below is a **snapshot from December 2026**. Before relying on an item
  for a client deliverable, re-check it.
- **This file:** only the decision -- reach for the native primitive first, and
  know which ones still need a fallback.

## Reach for native (all three engines, Dec 2026)

| Instead of | Use | What you get for free |
|---|---|---|
| Modal library, hand-rolled focus trap | `<dialog>` + `showModal()` | Focus trap, Escape to close, inert background, `::backdrop` |
| Dropdown/tooltip positioning library | `popover` attribute + CSS anchor positioning | Top layer, light dismiss, position tied to the trigger. Anchor positioning was an Interop 2026 focus area; fallback behavior (`position-try`) still differs between engines, so test the edge cases |
| JS scroll listener for reveal/progress effects | Scroll-driven animations (`animation-timeline: scroll()` / `view()`) | Runs off the main thread. Interop 2026 area. Wrap in `prefers-reduced-motion` |
| JS to style a parent from its child | `:has()` | Pure CSS state |
| Media queries for a component's own width | Container queries | Component adapts to its slot, not the viewport |
| JS to animate an element in from `display: none` | `@starting-style` + `transition-behavior: allow-discrete` | Entry animation for dialogs and popovers |
| Manual line-break tuning on headings | `text-wrap: balance` (headings), `pretty` (body) | Already an item in `interface-checklist.md` |
| Two hand-written color sets for themes | `light-dark()` with `color-scheme` | One declaration per token |

## Progressive enhancement only (not in every engine, Dec 2026)

Use these when they improve the experience, never when the layout depends on them.
Gate with `@supports` and make sure the fallback is acceptable on its own.

| Feature | Status (Dec 2026) | Fallback |
|---|---|---|
| Customizable `<select>` (`appearance: base-select`) | Chrome 135+, Safari 27 (Sep 2026). Firefox not by default | `@supports (appearance: base-select)`; outside it, the native select. Never swap in a JS select just to style it |
| `corner-shape` (squircle, bevel, notch) | Chrome/Edge only | Plain `border-radius` |
| `interpolate-size` / `calc-size()` (animate to `height: auto`) | Chrome/Edge only | `grid-template-rows: 0fr -> 1fr`, or no animation |
| CSS functions (`@function`) | Chrome/Edge only, still a proposal | Custom properties and `calc()` |
| Scroll-state container queries (`stuck`, `scrollable`) | Chrome/Edge only | Static styling |
| Gap decorations (`column-rule` / `row-rule` in grid and flex) | Chrome/Edge only | Borders on the items |
| `reading-flow` / `reading-order` | Chrome/Edge only | Keep DOM order equal to visual order |

## The prototype rule

A prototype opened by a client on an iPhone runs on WebKit. Anything in the second
table must degrade to something that still looks finished there. When the
deliverable will be viewed on mobile, check it in WebKit (Playwright ships a
WebKit build) or at least read the `@supports` fallback before calling it done.

## Sources

- [Modern Web Guidance](https://github.com/GoogleChrome/modern-web-guidance) -- Chrome, Edge, Firefox, MDN
- [Interop 2026](https://webkit.org/blog/17818/announcing-interop-2026/) -- WebKit announcement
- [The Future of CSS](https://www.joshwcomeau.com/css/interop-2027/) -- Josh W. Comeau, updated Nov 2026 (status of the Chrome-only items)
- [Safari 27 release notes](https://developer.apple.com/documentation/safari-release-notes/safari-27-release-notes) -- customizable select
- [Branded select styling](https://developer.chrome.com/docs/modern-web-guidance/guides/forms/branded-select-styling) -- Chrome for Developers
