# DeVon Rasch — Lumen Hollow

A walkable 3D résumé. Lumen Hollow is a small plaza with ten buildings, and every building is a chapter of the résumé. Walk up to a building, press E, and read its board — or simply step close to the board and the content opens on screen, no camera aiming required.

The whole experience is one self-contained HTML file with Three.js inlined. No frameworks, no build step, no external runtime dependencies.

**Live:** https://zudevon.github.io/resumeSite/

## Controls

- **WASD / arrow keys** — walk
- **Shift** — sprint
- **Space** — jump
- **Drag** — turn the camera
- **E / Enter** — enter a building, or talk to a scooter girl
- **Esc** — leave the building
- **Touch** — stick to move, Enter to interact, Jump to hop

Progress (“Explored X / 10”) is remembered in `localStorage`.

## What's inside

- **Ten buildings** around a fountain courtyard: Résumé Hall, Apple, SciPlay, Saatva, AT&T, Huston-Tillotson, Eastern University, Freelance Studio, Project Workshop, and the Post Office.
- **Themed interiors** — a reception lobby, an ML server room, an arcade, a mattress showroom, a telecom ops room, a math classroom, a library, a design studio, a workshop, and a mail counter.
- **Reading boards** across from every door, with dates, résumé bullets, and tag chips. Approach the board and a parchment panel fades in with the same information, including links.
- **Professors** in both university rooms, standing at the board with a pointer stick.
- **Scooter girls** — DeVon's daughters, Nezuko and the cat girl, riding around the fountain; walk up and press E to chat.
- **Tour guide** — a suited host by the fountain who introduces the neighbourhood, explains that the whole town is the résumé, and points out where each chapter lives.
- **Mail carrier** — beside the guide, with a pigeon that ferries letters to the Post Office. Press E to compose a letter; the form opens your mail app with a message addressed to devonrasch@gmail.com.
- **Pug** — a small fawn pug who trots aimlessly around the fountain courtyard, sniffing and wandering.
- **Neighbourhood backdrop** — cottages with picket fences and porches, a loop road with sidewalks, street lamps, parked cars, and a tree-lined midground, all surrounded by a hazy city skyline in the distance.
- **Exterior detail** for every building: lanterns, awnings, campus banners, rooftop dishes, porches, parcels, and more.

## The previous 2D arcade

The Pokémon-style top-down arcade is preserved at **`arcade-2d.html`**. It still runs on the content in `js/data.js` and the `js/*.js` engine, and links back to the 3D town.

## Editing résumé copy

The 3D page's content lives in the `DATA` array at the top of the inline script in `index.html`. Each entry drives the building's sign, exterior color, interior theme, board texture, and reading panel. The 2D arcade keeps its own copy in `js/data.js`.

## Deploy

GitHub Pages serves from the `master` branch root. Push to `master` and Pages rebuilds automatically — no Actions, no build step.

- Main 3D town: `https://zudevon.github.io/resumeSite/`
- Previous 2D arcade: `https://zudevon.github.io/resumeSite/arcade-2d.html`
- Archived original site: `https://zudevon.github.io/resumeSite/classic/`

## Structure

```
index.html         3D town — single self-contained file (résumé copy in the DATA array)
arcade-2d.html     previous 2D arcade shell
css/style.css      2D palette, console shell, panels, print styles
js/data.js         2D résumé content (single source of truth for the 2D arcade)
js/art.js          original pixel art, drawn procedurally
js/engine.js       2D maps, movement, collision, camera
js/ui.js           2D dialogue, panels, standard résumé, sound, routing
js/main.js         2D boot + wiring
classic/           archived original résumé site
```
