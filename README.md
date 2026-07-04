# Sam & Andre — Wedding Website 🍀

A scroll-driven, storybook-style wedding website with a classy St. Patrick's
theme (white, green & gold). As you scroll down, an animated scene plays out —
the couple walks in and meets under a golden arch, Luna June bounces in, the
kitties stroll up, and shamrock-and-gold confetti falls for the finale. Scroll
back up and the whole scene rewinds, because the animation is driven directly
by scroll position.

Everything lives in a single `index.html` — no build step, no dependencies.
Open the file in a browser (or host it anywhere, e.g. GitHub Pages) and it
just works.

## Customizing

All content is plain HTML — search `index.html` for the placeholder text:

| What | Where |
|---|---|
| Names ("Sam & Andre") | `<title>`, the nav monogram, `#cap-title`, footer |
| Date & venue | `#cap-title`, `#cap-finale`, the "When"/"Where" cards |
| Schedule | the `#schedule` list |
| Hotel / travel / registry links | `#travel` and `#registry` (`href="#"` placeholders) |
| RSVP button | `#rsvp` — currently a `mailto:`; point it at a Google Form, Zola, etc. |
| FAQ | the `<details>` blocks in `#faq` |

### Cartoon characters

The couple, Luna June, and both cats are hand-drawn inline SVGs inside
`#stage` — colors are plain hex fills, so you can tweak hair, outfits, and fur
colors right in the markup (e.g. the dog's coat is `#d9a86c`, the tabby is
`#e8963f`).

### Animation timing

The story is scrubbed by scroll progress `p` (0 → 1 across the `700vh` tall
`#story` container). All the beats live in the `update()` function at the
bottom of `index.html` — each `seg(p, start, end)` pair defines when a beat
begins and ends, so nudging those numbers re-times the scenes.

## Deploying on GitHub Pages

Repo → Settings → Pages → deploy from branch, root folder. Done.
