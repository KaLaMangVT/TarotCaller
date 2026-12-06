# TarotCaller user guide

ภาษาไทย: [guide.th.md](guide.th.md) · Back to [README](../README.md)

## Windows

| Window | What it is for |
|---|---|
| **Launcher** | Opens / closes the other windows, server and network settings, folders |
| **TarotCaller Viewers** | Names of everyone who writes in the live chat (newest first, search, NEW mark, real-time or frozen list, time limit). Click a name to put the viewer's picture and name on the table — drag, turn, resize, remove. Chat connection settings. |
| **TarotCaller Controller** (A) | Catalog of the 78 cards (search, compact or full view, full-screen catalog), deal options, reveal / hide all, discard, clear, virtual deck, positions, effects, background, sounds, card themes, good / bad list. Also works in a phone browser. |
| **TarotCaller Table** (B) | The table you click on: drag cards, drop them on the trash, double-click to flip, Shift + mouse wheel to turn (Shift + double-click = straight again), right-click to zoom (wheel / + − to zoom, drag / arrow keys to move, Esc to close), click the virtual deck |
| **TarotCaller Display** (C) | Output only, for OBS Window Capture — transparent when there is no background. The same page works as an OBS **Browser Source** |

## Features

- Built-in Rider–Waite deck. Plus your own **card themes**: upload pictures one by one, drop many files, or upload a whole folder — files are matched by name (`13 death.png`, `Cups/02 two of cups.png`, `king of wands.jpg`, `card back.png`). Missing cards fall back to the built-in pictures.
- Deal animations: **Gentle, Exciting, Fierce, Fantasy, Random**, or **By card fortune** — good cards land in golden light, bad cards come with a dark omen (smoke, darkened screen), neutral cards land normally. Face-down cards can play the good / bad effect when they are revealed.
- Good / bad / neutral for each card follows the common tarot Yes / No / Maybe list (46 / 17 / 15) and can be changed per card.
- Click a card to deal it to the next position of the spread, or drag it onto the table to place it yourself. Cards beyond the spread go to the "extra" positions.
- Used cards are dimmed in the catalog and can not be picked again (until the table is cleared, or turn on "allow discarded cards").
- Deal face up or face down. Reveal / hide all: all at once, 1 → last, last → 1, random order, or a pattern like `2 4 | 1 3 5`; flip styles: sideways, up/down, spin, pop, magic.
- Discard only the main cards or only the extras. Removing a main card moves the next card up (card 6 becomes card 5).
- Arrange button: cards glide back into place and show their order numbers.
- "Last clicked card on top" switch.
- Trail effects (glow, sparkles, ghost images, smoke), mouse graphic on the Display (wand, orb, hand, arrow, feather or your picture), click wave.
- Background picture or video with its own area (does not limit where cards can go).
- Spread presets (1, 3, 5 in a row, 5 cross, 7 horseshoe, Celtic Cross) and **Edit positions** mode: drag every position, the extras, the trash, the deck and the background area on the table.
- Clear animations: gather, sweep, fade, burn, vortex, random.
- **Card meanings** (English / Thai, upright and reversed) in the zoom viewer of the Table window — a button, always shown, or off. Never shown on the Display. Write your own meanings with **✎ Write your own meaning** in the meaning panel or **Edit card meanings…** in the Controller — one language at a time, an empty box keeps the built-in text (saved in `data/meanings.json`).
- **Live chat viewers**: chat from Social Stream Ninja and/or straight from YouTube, Twitch, Kick and TikTok (same system as GameShow). Names are saved in `data/viewers.json`; "Start a new live" begins a new list while returning viewers are remembered (only first-timers get NEW). Optional: remove names silent for N minutes. Viewer tags (picture, name or both; gold / glass / plain; any size) appear on the Table and the Display so viewers can screenshot their reading with their name on it.
- **Fonts**: any font installed on the computer, for the program and for the stream separately, plus a text size. Text is kept at a similar size with any font (font-size-adjust), long text wraps or is cut with …, and texts on the table shrink to fit, so a new font does not break the layout.
- English by default; Thai in General → Language.
- Sounds for every action (generated, no files needed) — turn each on/off or use your own file.
- **Virtual deck**: a real shuffled 78-card deck. The screen tells the person holding the cards how many times to shuffle (random or fixed number). Shuffle by clicking the deck or automatically — overhand, riffle, cut, wash. Then draw from the top or spread a fan and pick any card; drawn face up or face down; optional reversed cards. Fan cards can show numbers (above every card, or only the one under the mouse) so viewers can call "card 23"; a taken number is gone, or turn on renumbering. The Controller can also draw a card by its number.

## OBS

- **Window Capture**: capture "TarotCaller Display". If the transparent window shows black, turn off "Transparent" in the Launcher and use a green background + Chroma Key.
- **Browser Source**: `http://127.0.0.1:8790/display.html` (transparent by itself). Turn on "Control audio via OBS" if the sounds play on the Display.

## Network control

In the Launcher tick "Allow other devices on the network" and set a password. Open
`http://<this-computer>:8790/controller.html?token=<password>` on a phone or another computer.
Without a password other devices can watch but not change anything.

HTTP commands (for Stream Deck, scripts…): `POST /api/cmd` with the header `X-TarotCaller: 1` and a JSON body:

```json
{ "action": "deal", "id": "major-19" }
{ "action": "flipAll", "faceUp": true, "order": "pattern", "pattern": "2 4 | 1 3 5" }
{ "action": "discardGroup", "which": "main" }      // main | extra | all
{ "action": "arrange" }
{ "action": "clear", "style": "burn" }
{ "action": "simReset" }  { "action": "simShuffle" }  { "action": "simAuto" }  { "action": "simDraw" }  { "action": "simDraw", "number": 23 }  { "action": "simFan" }
```

Card ids: `major-00` … `major-21`, `wands-01` … `wands-14`, `cups-…`, `swords-…`, `pentacles-…` (11 page, 12 knight, 13 queen, 14 king).

## Where your files are

| Version | Settings, table, chat names (`data/`), card themes (`decks/`), uploads (`user/`) | Default card pictures |
|---|---|---|
| Portable (`TarotCaller.exe`) | Next to the program | Copied to `Assets/` next to the program on first start; replace them with files of the same name and press "Reload card pictures" |
| Microsoft Store | `Documents\TarotCaller` | Inside the app |

To move to another computer, copy those folders.
