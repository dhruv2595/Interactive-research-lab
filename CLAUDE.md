# Interactive Research Lab — Action Lab

## Project overview
A 16-bit pixel-art interactive "meet the team" experience for a Research Lab. Top-down ¾ view room where visitors walk around using keyboard controls, approach colleague NPCs at workstations, and interact to learn about them. Built for GitHub Pages — no server, no framework, no build step.

## Tech stack
* Vanilla JavaScript + HTML5 Canvas (no frameworks, no build tools)
* Single `index.html` — all HTML, CSS, and JS in one file
* Tone.js (CDN) for procedural 8-bit audio (music + footsteps)
* GitHub Pages for deployment
* CMS: Google Spreadsheet — columns: workstation ID, active, name, role, bio, links, greetings, sprite filename. Game fetches on load. **Not yet implemented.**

## Dev server
* Use `npx serve` (Node.js) — macOS system Python is blocked by permissions
* Config saved in `.claude/launch.json`, port 3000

## Design decisions
* Desktop-first, keyboard controls (arrow keys + WASD)
* Pixel art sprites, rendered scaled up with `imageSmoothingEnabled = false`
* Smooth pixel-based movement, not grid-snapping
* ¾ top-down perspective (Pokemon/Stardew Valley style)
* Walk animation: 4-frame cycle per direction (left foot → idle → right foot → idle) at ~6fps
* Sprites exported as individual PNGs with transparent backgrounds
* All UI: black and white, pixel-style sharp square corners (zero border-radius), pixel dividers
* Fonts: Jersey 10 (display/headings) + M PLUS 1p (body text), loaded from Google Fonts, CSS tokens `--font-display` / `--font-body`

## Player character
* Gender-neutral student: short messy hair, oversized glasses, navy tee, khaki shorts, white sneakers, blue backpack
* 12 frames total: 4 idle (down/up/left/right) + 8 walk (2 per direction)
* Files: `/assets/sprites/player/`
* Naming: `idle-{direction}.png`, `walk-{direction}-{foot}.png`
* SPRITE_SIZE = 302 (map-pixel space), renders ~48px on screen via scale factor
* Spawns at x:250, y:2550 (near main door, bottom-left)

## Map
* `/assets/Maps/lab-map.png` — 4096×3072 visual room background
* `/assets/Maps/lab-collision.png` — black/white collision map (white = walkable, black = blocked)
* Collision sampled at player feet (bottom-centre of sprite)
* Wall sliding: each axis tried independently when diagonal movement is blocked
* Scale: `Math.min(availW / MAP_W, availH / MAP_H)`

## NPC system
* 17 workstation slots (WS1–WS17), positions mapped to chair locations on the map
* WS18 and WS19 are always empty (conference room) — no NPC containers
* 3 active NPCs: Dhruv (WS1) with real sprite, Alex (WS5) and Sam (WS15) with red placeholder boxes
* Inactive slots: invisible but retain position data; activate by setting `active: true`
* NPC positions need fine-tuning (deferred)

### NPC data fields
Each NPC entry supports:
* `id`, `name`, `role`, `bio` — basics
* `keywords` — array of strings, rendered as bordered pill tags below bio
* `links` — array of `{label, url}` objects
* `prizes` — array of strings, rendered as pill tags
* `projects` — array of `{title, color, url}`, rendered as cards (colour header block + title + "Open →" link)
* `greetings` — array of random greeting strings for the lower-third prompt
* `active` — boolean, hides NPC when false
* `x`, `y` — map-pixel position (top-left of sprite bounding box)
* `spriteDir` — path to folder containing `idle-{down,up,left,right}.png`. If set, uses real sprites instead of red box
* `facing` — current facing direction (updated at runtime)
* `defaultFacing` — direction NPC returns to after player leaves proximity (e.g. `'right'` = looking at monitor)
* `facingResetTimer` — internal timer ID, initialise to `null`

### Sprite NPC behaviour
* Renders at SPRITE_SIZE (302 map px) — same scale as player
* Faces toward player when player enters proximity (`SPRITE_SIZE * 1.5` range)
* Returns to `defaultFacing` 1.5s after player leaves range
* `npcHalfSize(npc)` helper returns correct centre offset (SPRITE_SIZE/2 for sprite NPCs, NPC_SIZE/2 for placeholders)
* Used for both proximity detection and facing direction calculation

### Interaction flow
1. Player approaches NPC (proximity check at player feet centre vs NPC centre)
2. Lower third overlay slides in — name + random greeting + "Press Enter to chat"
3. Press Enter → movement locks, canvas shifts left 65%, NPC info card slides in from right (35%)
4. Press Escape or click "Close chat (Esc)" → card dismisses, movement unlocks

### NPC info card sections (in order)
1. Avatar initials block
2. Name + role
3. Dotted divider
4. About (bio)
5. Keyword tags (if `keywords` set)
6. Dotted divider
7. Links
8. Dotted divider + Prizes section (if `prizes` set)
9. Dotted divider + Projects section (if `projects` set) — cards use `flex-wrap` to go horizontal on wider panels
10. Dotted divider + Close chat button

## Entry flow (two-stage)
1. **Start screen** — black overlay, "Welcome to Action Lab", blinking "Click or press any key to start"
2. **Welcome modal** — instructions panel: controls (WASD/arrows), interactions (Enter/Esc), volume slider with % display
3. Any key / click dismisses start screen → welcome modal opens → "Start Exploring (Enter)" or Enter key starts game and inits audio
* **Important:** welcome modal ignores Enter for 200ms after opening to prevent bleed-through from the start screen keypress (`welcomeReady` flag + `setTimeout`)
* Help "?" button (inside `#audio-controls` container) reopens the welcome modal at any time

## Audio system
* Background music: 8-bit chiptune via Tone.js — square wave melody, triangle bass, noise percussion at 110 BPM
* `MusicEngine` module with `TRACK_CONFIG` object — all notes, BPM, synth types editable at top of module
* Documented for MP3 replacement (swap Tone.js synths for `Tone.Player`)
* Footstep sounds: `FootstepEngine` module, alternating G5/E5 triangle blips synced to walk frame changes, 80% of master volume
* Audio controls: mute/unmute toggle (SVG pixel speaker, red X cross when muted) + volume slider, bottom-right corner
* Default master volume: 30%
* Audio init gated behind first user interaction (browser autoplay policy)

## Visual polish
* Player shadow: pixelated diamond pattern (cluster of small rectangles), 0.15 opacity, at feet level
* Same pixel shadow on active NPCs (sprite or placeholder)
* `.px-key` CSS: 3D pixel key look — thick bottom/right border

## File structure
```
/index.html                       — entire game (HTML + CSS + JS, ~1400+ lines)
/CLAUDE.md                        — this file
/assets/sprites/player/           — 12 player sprite PNGs
/assets/sprites/npcs/dhruv/       — 4 idle sprite PNGs (idle-down/up/left/right.png)
/assets/sprites/npcs/             — future NPC sprite folders go here
/assets/Maps/lab-map.png          — 4096×3072 room background
/assets/Maps/lab-collision.png    — walkability mask
/.claude/launch.json              — dev server config (npx serve, port 3000)
```

## Current phase
Core game loop complete. Player movement, collision, NPC interaction system (17 slots, 3 active), background music, footstep sounds, audio controls, pixel shadows, start screen, and welcome modal all working. Dhruv (WS1) has a real pixel art sprite with directional facing and auto-reset. Info card fully built out with keywords, prizes, and project cards.

**Next steps:**
1. Fine-tune NPC positions on map
2. Replace Alex (WS5) and Sam (WS15) placeholder boxes with real sprites
3. Connect Google Spreadsheet as CMS
4. Push to GitHub Pages
5. Polish UI: lower third transitions, card animations

## Mistakes and learnings
* macOS system Python (`/usr/bin/python3`) is blocked by permissions. Use `npx serve` instead.
* Sprite file naming matters — misnamed sprite (`Left left.png` vs `idle-left.png`) caused character to disappear when facing left.
* Enter keypress on start screen bleeds through to welcome modal — fixed with `welcomeReady` flag + 200ms delay before accepting Enter on the modal.
* NPC centre calculation must use `SPRITE_SIZE/2` (not `NPC_SIZE/2`) for sprite NPCs — affects both proximity detection and facing direction. Use `npcHalfSize(npc)` helper everywhere.
* Sprite NPCs render at SPRITE_SIZE (302 map px). `NPC_SIZE` (32) is only for red placeholder boxes.
