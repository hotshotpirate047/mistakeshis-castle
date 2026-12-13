# Mistakeshi's Castle: The Honeycomb Maze

An original, fan-made 3D honeycomb maze game for the browser, built with Three.js.

Cross a hive of hexagonal rooms to the one Golden Gate on the north side. Other gates open onto crocodile ponds, and guards try to drag you through them.

## Play

Open `index.html` in a browser, or play the GitHub Pages build.

- W A S D: move. Mouse or arrow keys: turn.
- Shift: sprint (louder, so guards hear you).
- E or Space: mash to break free when grabbed.
- M: toggle the minimap.

On phones and tablets: drag with your left thumb to move, drag with your right thumb to look, hold Sprint to run, and tap Break free fast when grabbed. Landscape works best.

## Status

Prototype: seeded maze generation, guards (patrol, alert, chase, grab and drag, stunned, search), crocodile pond gates with a slow-motion escape, warm and cold hints, and synthesized sound. Touch controls for phones and tablets are included.

## Audio and licensing

No audio files are used. All sound is generated in the browser with the Web Audio API, by code in `index.html` written for this project:

- Footsteps: wood-floor heel and toe strikes, synthesised from noise and resonant modes (light steps for the player, heavier boots for guards).
- Music: an original piece in the Japanese miyako-bushi (in) scale for koto (Karplus-Strong plucked strings), taiko and shime-daiko drums, and a shakuhachi-style flute. It gets faster and adds drums during a chase.

Because nothing is sampled or copied, there is no third-party audio license to track. The music and sound code is covered by this repository's license.

Three.js (MIT) is loaded from the jsDelivr CDN.

This is an original, fan-made game. Art, characters, music and gameplay are its own.
