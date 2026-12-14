# Daily Puzzle Lab — handoff notes

Single-file daily puzzle site (NYT / LinkedIn Games style). Owner: Michael. Hosted on GitHub Pages and shared with friends. No build step: everything lives in `index.html` (`<script type="module">`, ES6, inline CSS/SVG/canvas). Progress is kept in `localStorage` (`puzzlelab-v3`) only; no backend.

## Standards
- ES6, accessible: keyboard play, aria labels, visible focus, `prefers-reduced-motion`, AA contrast. Mobile (360px, no sideways scroll) and desktop, light and dark mode.
- Cartoon, kid-friendly look: Fredoka + Nunito, thick ink outlines `--outline`, hard shadows `--pop`, sunflower `--sun` buttons, sky background.
- QA the owner likes: dedicated tester / level-design agents, Playwright with `page.clock`, bots that prove every puzzle can be solved.
- Never share the owner's email with external services.
- Free Games are gameplay homages with **original names, characters and art** (no trademarked names or characters).

## Structure
- **Tabs:** Today / Unlimited / Free Games / Stats. `show(v)` switches views; `arcOnShow(v)` wakes/pauses arcade games.
- **Daily:** `DAY` = days since Nov 1 2026, `LVL = (getDay()+6)%7` (Mon 0 easiest … Sun 6 hardest). Seeded RNG.
- **Mounting:** `mountX(id, L, pick)` wrapped by `safeMount`; `recFor` resets saved state when `GAME_VER[base]` changes. **Bump `GAME_VER` when a game's puzzles change.** Currently `{ ls:1, cs:1, rb:2, mm:3, oo:2, bg:20 }`.
- **Fault Lines** shows its goal under the title ("Split the grid into N regions of N squares"). **Chain Reaction** hints reveal one letter; the active word scrolls into the space above the phone keyboard: once the keyboard has settled (350 ms with no size change), one instant scroll, only if the word is hidden; size changes caused by that scroll are ignored for 800 ms (iPhone fires visualViewport resize on scroll, which used to make the page bounce). **Dr. Biotic** deals capsules from a shuffled set of the 9 color pairs and never gives more than 2 in a row without a remaining germ color.
- **Daily list (all count):** Fault Lines, Chain Reaction, Pathfinder, Pathfinder 2.0, Light Switch, Balance, Mirror Maze, Odd One Out, Road Block, Color Sort, Baggage Maze. `daily()` = non-unlimited, non-arcade, non-broken games; each day saves its list in `store.days[k]._req` for streaks. "Next puzzle" goes to the next unfinished game after the current one in list order, wrapping.

## Hints and results (no points)
- Hints are **unlimited** (`useHint` only refuses once a puzzle is done). The hint button shows how many you've used.
- `finish(g, ok)` records `r.clean = ok && hints === 0`. No score is kept. `r.stars` is kept for old data only: 3 = solved with no hints, 1 = with hints, 0 = out of tries.
- Results, cards and share text show 🏅 *Solved with no hints*, 💡 *Solved with N hints* or ❌ *Out of tries*, plus time and the game's colored strip. Daily share line: `Solved x/11 · 🏅 y with no hints · 🔥 streak`.
- Stats: current/best streak and **No-hint days** (every daily game solved without hints); per game Played / Solved / No hints. Unlimited cards: levels played and how many with no hints.
- Mistakes, restarts and pauses are still counted (they color the share strips) but cost nothing.

## Pathfinder 2.0 (cube)
- Draw on the cube; drag off the cube to turn it, or use the two rounded **thumbwheels** (`.cwheel`): the right one tips the cube up/down (pitch, clamped ±90°), the bottom one spins it (yaw). Wheels take drag, mouse wheel and arrow keys (15° steps), are `role="slider"`, and their ridges roll with the cube (`--roll`). ⟲ Reset view.

## Baggage Maze (`mountBG`, ids `bg` / `ubg`)
Remake of the conveyor puzzle from *Let's Explore the Airport*. Blue pieces change, red are fixed, gray slides are 2-way at 3× speed and bounce at closed ends. Rotators (4 ways), blue long belts (reverse), directors at T-junctions (45° swing, two-way), manual pushers (stay on until toggled) and automatic pushers, chutes linked by symbol, barriers. Bags start on the field; the run starts on Play or the first move.
- **Bank (GAME_VER.bg 20):** all 130 levels are classic-style: original layouts built from design lessons of the airport game's baggage puzzles (none of its layouts are copied). Tiers L0–L3 have 10 levels (daily), L4–L6 have 30 (daily uses the first 10, Unlimited all). The 12 hand-made classic levels are folded into L4–L6; the separate Classic button is gone.
- **Templates** (generator scripts `gen.js` / `make.js` / `select.js`, kept outside the page): ladder (two-way rungs with bins at both ends), pusher lane (one two-way belt, pushers to side bins), chute row (belts ending in chutes whose partners drop into a row of bins), slide tree (swing-arm branches), zig-zag (up/down belts joined by turntables), turntable lattice joined by slides, chute islands, mirror chutes (crossing to far corners), holding loop with pushers, ring road. Each template is rotated/mirrored, recolored and filled with bags; per-day settings set board size, bag count and piece count.
- **Monday/Tuesday** keep the set-it-once rule: bags are already placed on the board, every piece needs one setting for the whole run, and at least 2 (Mon) / 3 (Tue) pieces start wrong. Wednesday–Sunday use a stream of bags from an entry chute and need pieces switched mid-run (at least 1–5 switches by day).
- Validation: every level compiles strictly, a hint-driven bot wins it in the real page, and doing nothing fails it.

## Celebrations
`celebrate(text)` shows a confetti burst (canvas, three cannons) and a bouncy yellow badge near the top for ~2 s, pointer-events off so play continues; reduced motion shows only the badge. Called when a puzzle is solved ("Solved!" / "Solved! 🏅" with no hints), on Block Drop level-ups, Dr. Biotic level clears and Bubble Bounce round clears.

## Free Games (arcade tab)
Shell: `registerArcade(def)`, `arcView`, `renderFree`, `arcTutor`; canvas via `makeCanvas`, fixed 60 Hz steps, auto-pause on leaving or hiding the tab, best score and plays in `store.arc[id]`. `api.padBtn` (hold-to-repeat buttons), `api.swipe(el, cols, {step, tap, soft})` (each drag commits to one direction: sideways moves one column per column-width; dropping faster needs a firm, mostly straight pull of about two squares; tap turns clockwise only), `api.padHint(text)`.
- **Layout (Block Drop, Dr. Biotic and Bubble Bounce, `focus: true`; Bubble Bounce's score bar becomes the strip, `.fxbar`):** normal view puts the stats in a strip above the board (board up to 640 px tall, sized to the screen) with the rules below. **⛶ Focus mode** (button by Pause/New game) makes the game fill the screen (`.arcview.focus`, `body.arcfocusing`), with ✕ (exit focus) and ❚❚ (pause) as round buttons at the ends of the stats strip, so there's no extra row; the choice is saved in `store.arcFocus` and applies to both games.
- **Block Drop** (`blocks`): classic falling blocks (10×20, classic rotation, no ghost/hold/hard drop, NES-style speeds and scoring). Touch: drag to move, tap to turn, drag down to drop faster. Keys: ← → ↓, ↑/X, Z, P.
- **Dr. Biotic** (`pills`, formerly Pill Pop; id kept so best scores carry over): capsule-and-germ matching (8×16 jar, 4+ in a line clears, loose halves fall and chain). Glossy two-tone capsules with a seam; loose halves are round tablets. Original capsule-doctor mascot on the title card. Same touch controls as Block Drop.
- **Bubble Bounce** (`bubbles`): aim-and-shoot marble puzzler. Glass-marble look with a shape per color, a cannon on a wheeled carriage, a vertical aiming thumbwheel on the right (roll up = swing right) and a round red ★ fire button. Mouse: point to aim, click to fire. Lottie the axolotl (original character) changes color every 2 rounds cleared and gains spots, a bandana, a cap, shades and a crown (`store.arc.bubbles.cleared`, kept between games). Colors come from a shuffled bag (never 3 in a row). 20 hand-made rounds (diamonds, V shapes, towers on shelves, side pillars with bridges, rings, stairs, full walls), recolored and flipped left-to-right at random each game; made-up rounds start at 21. The rounds are ordered by difficulty measured with a simulator of the game (`bbsim.js`: same physics, dealer and ceiling) and a test player that aims within ±2°: its win rate slides from ~100% at round 1 to ~20% at round 20. The ceiling drops every 8 shots in rounds 1–3, then 7, 6, 5 and 4 every three rounds; the aiming guide is full to round 4, shorter to round 8, short after. A perfect-aim test player clears all 20 in the real page.

## Testing tips
- Google Fonts are blocked in some sandboxes; block them in Playwright to avoid noise.
- To reach game internals, test a copy with `window.ARC = ARC` after `ARC.forEach(arcView)`; controllers have `_debug()`.
- Baggage Maze bot: copy the page, load a level with a forced tier/pick, press Play, and click Hint every step under `page.clock` (hints set the next needed control). The compiler can be run in Node by extracting the `// <bg-compiler>` block.