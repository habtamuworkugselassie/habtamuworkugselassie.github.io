# habtamuworkugselassie.github.io

Personal portfolio of **Habtamu Worku Gebreselassie** — Lead Software Engineer (software architecture & fintech).

Live at <https://habtamuworkugselassie.github.io/>

## Structure

| File | Purpose |
| --- | --- |
| `index.html` | The whole site: markup, styles, and vanilla JS in one file (no build step) |
| `profile-portrait.jpg` | Hero portrait (cropped from `profile.jpg`) |
| `favicon.png` | Browser tab icon |
| `assets/fontawesome/` | Self-hosted Font Awesome Free 6.5.1 icons (solid and brands) |
| `Habtamu-Worku-CV.pdf` | CV linked from the hero, the CV section, and the command palette |

## Features

- Light theme by default with a dark charcoal / sand / electric-blue alternative (toggle in the nav bar; the choice is remembered)
- Floating pill navigation bar
- Typed-role hero, career-highlight tiles, and a tech marquee
- "IDE" profile card with tabs and a small interactive terminal
- Architecture playground: an animated, clickable simulation of an event-driven payments platform
- Experience timeline, project cards, education and certifications
- Command palette (`Ctrl`/`⌘` + `K`), scroll progress bar, and active-section highlighting
- Responsive down to small phones; respects `prefers-reduced-motion`

## Editing

Open `index.html` and edit the relevant `<section>`. To preview locally, open the file in a browser or run `python3 -m http.server`.

Pushing to `main` deploys via GitHub Pages.
