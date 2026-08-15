# conorjurewicz.online

Conor's personal website. Static HTML/CSS, no build step, no framework, no dependencies. Hosted on GitHub Pages at `github.com/ConorJurewicz/personal`, custom domain via `CNAME` (`www.conorjurewicz.online`).

## Structure

Each route is a directory with an `index.html` (clean URLs via GitHub Pages):

- `/` — home (`index.html`): "Lessons That Changed My Life", a personal list of principles/quotes with links.
- `/blog/` — post index; each post is `/blog/<slug>/index.html`.
- `/projects/` — list of side projects with tag lines of tech used.
- `/about/` — short bio, links to `/images/`.
- `/images/` — photo/inspiration gallery grid (grayscale, color on hover).
- `styles.css` — single shared stylesheet for the whole site.
- `script.js` — one line: fills `#year` in the footer. This is the *only* JS on the site.
- `public/` — image assets referenced by `/images/`.

Every page repeats the same header/nav/footer markup by hand (no templating). When adding a page, copy an existing page's `<header>`/`<footer>` block rather than inventing new markup.

## Design system (as of the 2026-08 redesign)

Redesigned taking inspiration from `eli.thegreenplace.net` — moved away from the old Courier/ASCII-art terminal look to a clean, minimal, sans-serif blog style.

- Font: system sans-serif stack (`-apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, Arial, sans-serif`), no web fonts.
- Layout: single centered column, `max-width: 700px` (`.wrap`).
- Links: dotted underline, solid on hover. No color links — text inherits color.
- Nav: brand name ("Conor Jurewicz") on the left links home; right side has exactly **Blogs / Projects / About / Images**, in that order. Active page gets `class="active"` set by hand in the HTML (no JS routing).
- Sections/articles within a page are separated by a top border + spacing (`section + section`, `article + article`), not boxes or cards.
- Footer is identical on every page: `© <span id="year"></span> Conor Jurewicz`, filled by `script.js`.
- Image gallery: 3-column grid (2-column on mobile via `@media (max-width: 600px)`), grayscale filter removed on hover.

## Code style

- No JS frameworks, no build tooling, no CSS preprocessors — plain HTML/CSS/vanilla JS only.
- Keep markup and CSS minimal and boring. Don't add abstractions (no templating engine, no component system) for a site this size.
- No comments in HTML/CSS/JS unless something is genuinely non-obvious.
- Don't reintroduce a nav-routing script — page navigation is real multi-page navigation (separate `index.html` files), not a SPA. A previous unused `script.js` did DOM-based section switching that was never actually wired up (no page had more than one `<section>` to switch between); it was deleted for this reason.

## Known loose ends

- `blog/St-augustine/` is an empty directory (no files, not tracked by git). Purpose unclear — likely an abandoned stub for a future post. Safe to ignore or delete if it comes up.
- `/blog/bitter-sweet-endings/` is a real post but content is still just "Coming Soon." — first real post not yet written.
- `.DS_Store` was previously committed at the repo root and in `public/`; both are now untracked and ignored via `.gitignore`. If new `.DS_Store` files show up as untracked in `git status`, that's expected — they're ignored, not a mistake.

## Local testing

No dev server needed — it's static HTML. To preview:

```
python3 -m http.server 8000
```

then visit `http://localhost:8000/`. Verify visually in a browser after CSS/HTML changes; this is a visual, human-facing site, not something typechecking/tests can validate.
