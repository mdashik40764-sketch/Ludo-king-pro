# King Pro: Ludo game, full specification for Google AI Studio

## 0. How to use this
1. In Google AI Studio, attach **king-pro-game.html** (the complete working game, one file) and paste this whole document as the prompt.
2. Say exactly this first: *"The attached HTML file is the reference and source of truth. Do not simplify, remove, rename or redesign anything. Reproduce or extend it exactly as it is, and only change what I ask afterwards."*
3. If AI Studio cuts long output, ask it to continue **section by section**, never to summarize code.

The file has all images embedded (4 token pictures, the background pattern, the ring pictures, the admin photo) as base64. All sounds are generated in code (WebAudio). Do not replace them with external files unless asked.

## 1. Product
- Name: **King Pro**. A 2 to 4 player Ludo game for a phone in portrait. Single HTML/CSS/JS file, no libraries, canvas for the board.
- Language of messages inside the game: Bengali. Menus: English.
- Font: Google font **Lilita One** (fallback Arial Rounded MT Bold, system-ui).
- Page background everywhere: the pattern picture (blue Ludo-board pattern), `center/cover`, fixed.
- Colors: Blue `#29aaff`, Red `#e8191f`, Green `#05a24b`, Yellow `#ffdd16`. Gold UI `#ffb800/#ffd21e`, dark blue UI `#0a3aa8 / #0a2f80`.

## 2. Screen flow
`Studio splash (animation 1)` → `King Pro logo splash (animation 2)` → `Home` → `Select Game` → `Choose Color and Name` → `Game`.
Back buttons (↩ gold square bottom-left) go one step back. In the game, a ☰ Menu button returns to Home and a 🔊 button mutes sound.

### 2.1 Splash 1
Studio name in colored paper-cut letter tiles on a blue radial background. Default text "Your Studio" (admin can change). Animation styles: fade, zoom, drop (letters fall one by one). Default 1800 ms.
### 2.2 Splash 2
Crown (SVG), LUDO letters in 4 colored circles, gold "KING PRO", a dice emoji. Styles: rise, spin, bounce. Default 2400 ms.
### 2.3 Home (full-screen flex layout, no zoom, fits any phone)
- Top bar (blue gradient, gold bottom line): avatar frame with ★1 level badge, gear icon, mail with red dot, diamond pill "50 +", coin pill "3,150 +", cart. **Tapping the avatar 5 times quickly opens Admin login.**
- Left column: red ribbon "STARTER PACK", gold-ringed round "K" crown badge, red "▶ LIVE" badge.
- Right column: treasure chest with "FREE", target icon, yellow smiling cube, "?" box.
- Center logo (floats up and down slowly): crown SVG, LUDO circles, big gold "KING PRO" with dark outline, row of 4 token pictures with a 5-pip die between them.
- Row 1 (3 small cards, gold border, blue top, gold bottom with label): ONLINE (globe between two gold phones), TEAM UP (sword), FRIENDS (heart between phones). Tapping shows toast "Coming soon". Under each: green "● Soon".
- Row 2 (2 small cards): COMPUTER (phone with VS) and PASS N PLAY (two gold people with a diamond). These two start the game flow. Cards must never overlap (CSS grid, equal columns).
- Row 3: round-square buttons left (dice cup with 7) and right (snake and ladder), center banner "TOURNAMENT" with crown on top.
- "CLAIM" gold button with shine sweep animation and purple shield "SEASON 27".
- Bottom: "FREE 🎬 x5 · 🪙 1000" blue panel left, spinning color wheel "SPIN" right.
- Bottom nav: HOME (selected, bright blue), EVENT, ADDA, INVENTORY, SOCIAL, each with drawn SVG icon.
- Sizes are small and clean, with even spacing like the Ludo-style reference.
### 2.4 Select Game
Dark overlay over the pattern. "SELECT THEME" gold pill on top. Panel "SELECT TOKEN" (gold lines, arrows ◀ ▶, the 4 pictured tokens, first has a ✔ badge). Panel "SELECT GAME" with "?" button and 3 rows: icon box (drawn people-VS icons) + pill button with circle radio: **Classic** (✔ default), **Classic Team Up** (selectable), **QUICK** (disabled, "soon"). Gold glowing "Next" button. Selecting Team Up forces 4 players.
### 2.2 Choose Color and Name
Gold-lined blue band: title, robot counter chip "🤖 n/(players-1)". One row per player: token picture, name field (white, red dashed border), white die icon with 4 pips, round 🤖 toggle (makes that seat a computer). 2P/3P/4P buttons (selected one looks dark/pressed, 5P/6P disabled), "Load Saved Games" (toast), "Play", big "Play - One Token Out". Computer mode: seats 2 to 4 are computers by default. Pass N Play: all humans. In Team Up the note "Team A: Blue + Green | Team B: Red + Yellow" shows.
### 2.3 Game screen
Canvas centered on the phone, full width. Device-name tag top-left in small faint text. No title text.

## 3. Board geometry (canvas, 15×15 cells, plus panels)
- Canvas logical height 20.6 cells: panels at top (y 0.25 to 2.55), board offset y = 2.8 (board 15×15), panels at bottom (y 18.05 to 20.35). Square corners, no rounding.
- Seats (index): 0 Blue bottom-left (human), 1 Red top-left, 2 Green top-right, 3 Yellow bottom-right. Turn order 0→1→2→3 (clockwise). 2P uses seats 0 and 2.
- Yards: 6×6 corners, white 4×4 box inside, 4 solid color circles at (2,2),(4,2),(2,4),(4,4) offsets. Yard origins: Blue (0,9), Red (0,0), Green (9,0), Yellow (9,9).
- Track: 52 cells. Cell list (col,row), index 0 to 51:
`(1,6)(2,6)(3,6)(4,6)(5,6)(6,5)(6,4)(6,3)(6,2)(6,1)(6,0)(7,0)(8,0)(8,1)(8,2)(8,3)(8,4)(8,5)(9,6)(10,6)(11,6)(12,6)(13,6)(14,6)(14,7)(14,8)(13,8)(12,8)(11,8)(10,8)(9,8)(8,9)(8,10)(8,11)(8,12)(8,13)(8,14)(7,14)(6,14)(6,13)(6,12)(6,11)(6,10)(6,9)(5,8)(4,8)(3,8)(2,8)(1,8)(0,8)(0,7)(0,6)`
- Start index per seat: S = [39, 0, 13, 26]. Start cells are filled with the seat color.
- Safe cells (stars drawn on 8, 21, 34, 47; plus the 4 start cells): [0,13,26,39,8,21,34,47].
- Home columns (5 cells each, colored): Blue (7,13→9), Red (1→5,7), Green (7,1→5), Yellow (13→9,7). Center: 4 colored triangles: left Red, top Green, right Yellow, bottom Blue.
- Entry arrows (colored, in cells): Blue (7,14) up, Red (0,7) right, Green (7,0) down, Yellow (14,7) left.
- Thin grey cell borders, white cells.

## 4. Rules
- Token progress `r`: -1 in yard, 0 to 50 on track (relative to the seat start), 51 to 55 home column, 56 finished. Absolute track index = (S[seat] + r) % 52.
- A 6 brings a token out to r=0. Move needs r + dice ≤ 56 (exact finish).
- Extra turn after: rolling 6, capturing, or reaching 56.
- Capture: landing on an opponent token on a non-safe track cell sends it back to the yard.
- **Three sixes in a row never happen** (after two 6s the next roll is 1 to 5). Applies to every mode.
- A player with no legal move passes (message in Bengali).
- Win: Classic = first seat with all 4 tokens at 56. Team Up = both partners (0&2 or 1&3) have all tokens at 56; team mode players cannot capture teammates; a player who finished moves the partner's tokens with their own dice.
- "One Token Out": every active seat starts with token 0 already at r=0.
- Computer AI: score captures 100, finish 80, exit yard 50, otherwise progress (+10 safe).

## 5. Tokens
- Token = the **4 embedded pin pictures** (white/silver map-pin with a colored ball inside a dark ring; blue, red, green, yellow). The pictures have their base disc removed and the bottom is cut to a **sharp pointed tip** (straight taper from 62% of the height to one point, not rounded). Same width and height as the original pictures, about 1.1 cells tall (drawn at 1.15 × panel scale), tip on the cell center + 0.12.
- Under every token a **thick dark-maroon ring** (`#8c1c24`, radius 0.3, line 0.12, flattened to 80% height).
- Movable token: a **spinning black-and-white dashed ring** (picture) around the base ring, rotating fast.
- Yard circles stay colored under tokens; empty slots show only the circle.
- Movable tokens get a **black-and-white dashed ring spinning fast** (170 ms per radian) around the base.
- Overlapping tokens on one cell shrink to 75% and spread slightly.
- Optional: admin can upload custom token pictures per color (then the pictures are used).

## 6. Dice panels
- One panel per active seat, outside the board: top-left (Red), top-right (Green), bottom-left (Blue), bottom-right (Yellow). Gold rounded border, blue gradient, token icon on the outer side, a **pink-white square dice box (2.1 cells)** on the inner side.
- The active seat's panel glows gold.
- **Dice hidden until tapped**: at the start of a turn the active box is empty. A seat that has already rolled keeps its last value visible in its box (like the reference); the box of the seat whose turn it is stays empty until it rolls.
- Tap the active human box to roll. Roll animation (650 ms): the white die (1.45 cells, black pips) **drops from slightly above** (about 2.4 cells), spinning, with a shadow, then a very small bounce (barely visible), faces change randomly while spinning, then it settles on the result. Dice rattle sound while rolling.
- Computers roll by themselves after 700 ms.

## 7. Animations
- Token move: one cell at a time with a small hop (170 ms per cell), pop sound per step. Leaving the yard: 260 ms.
- Captured token walks back along the same cells **fast** (45 ms per cell) to its yard, capture sound first.
- Active seat's yard pulses fast between dark and bright (period about 0.7 s) with a pulsing gold border.
- Win: confetti falls from the top (about 6.5 s) plus winning tune and applause.

## 8. Sounds (all WebAudio, no files)
pop (step), out (leave yard), roll (dice rattle), cap (capture), home (enter home column), fin (reach home), win (fanfare + applause bursts). Master mute (🔊) and admin volume. Admin can mute each or upload own audio per event.

## 9. Admin (hidden, password protected)
- Open: tap the home avatar 5 times quickly → login. Password check uses SHA-256 of `"kp|" + password`; the hash is inside the file. **Do not put the password in plain text anywhere.** (A real server is needed for true security.)
- Admin panel (scrollable, dark blue): header with the admin photo (round, gold ring), Close, Logout. Cards:
  - **Device**: device name field, checkbox to show the name in game.
  - **Secret controls**: toggle hidden dice dots; toggle "hold a start cell to favour that color"; strength slider 0 to 100; buttons to favour Blue/Red/Green/Yellow or Off.
  - **Sounds**: volume, mute per event, upload per event, play button.
  - **Look**: game title, studio name, animation 1 and 2 style + duration, background image upload, token image upload per color.
  - **Sub-admin requests**: list with Approve/Deny (stored locally only; real cross-phone requests need Firebase).
- Settings (text values) persist in localStorage key `kp_cfg`. Uploaded files last until the page closes.
- Hidden dice dots (admin logged in, setting on): six nearly invisible dots (opacity 0.07, 12 px, 46 px hit area, far apart) at the very top edge and at the very bottom edge of the game screen. Tapping dot n makes the **next roll** equal n, with a short vibration.
- Long press (650 ms) on a board **bottom corner** hides/shows the top dots; on a **top corner** hides/shows the bottom dots. Long press on a **start cell** favours that color (long press again to turn off), with vibration pattern [45,35,45].
- Favour algorithm (strength slider): if the favoured team is behind it gets the best-scoring roll with high probability, if level medium, if ahead low; opponents only get bad rolls late (when an opponent is close to winning), so the favoured side seems to lose and then come back. Randomness stays so it is not obvious. Three-sixes rule still applies.
- Meant only as a prank among friends who are told afterwards; never for money games.

## 10. Needs a backend (not in the HTML)
Firebase for: real sub-admin requests and notifications, remote control of another phone's game, and two phones playing together with device names. In the HTML these are only placeholders.

## 11. Acceptance checklist (compare with the attached file)
- [ ] Every screen above exists, same order, same texts.
- [ ] Home cards never overlap on a 360×740 phone and on 412×915.
- [ ] Board: square corners, correct path, safe stars, arrows, yard dots, triangles.
- [ ] Tokens like section 5, ring under tokens, spinning dashed ring on movable tokens.
- [ ] Dice panels like section 6 including hidden dice and drop animation.
- [ ] Step-by-step moves, fast return after capture, yard pulse.
- [ ] All sounds, confetti, win message.
- [ ] No three sixes in a row.
- [ ] Team Up works; teammates cannot capture each other.
- [ ] Admin login, panel, hidden dots, long-press gestures, favour algorithm, persistence.

## 12. If converting to a real Android app
Prefer Flutter (CustomPainter for the board) or a Capacitor/WebView wrapper around this exact HTML. Use `HapticFeedback` for vibration, a real audio engine for sounds, Firebase Auth + Firestore for admin, sub-admin approval and remote control. Keep the same constants (section 3) and the same rules (section 4).
