# KELIR — the dalang is gone and his shadow hunts you: hide in the side rooms, kill your flashlight to break its gaze, escape through the white door · 8,640 nights · 3 layouts · 12 lakon · 8 shadow forms · 6 night phases · 5 flashlight loadouts

[![make.fun competition](https://make.fun/badge/best-horror-game-20261220-1600.svg)](https://make.fun/c/best-horror-game-20261220-1600)
[![rank](https://make.fun/badge/best-horror-game-20261220-1600/AkmalJ/kelir/rank.svg)](https://make.fun/c/best-horror-game-20261220-1600)
[![reward](https://make.fun/badge/best-horror-game-20261220-1600/AkmalJ/kelir/reward.svg)](https://make.fun/c/best-horror-game-20261220-1600)

The dalang vanished mid-performance. His shadow stepped off the
kelir screen and now hunts you through the dark padepokan with
only a flashlight in your hand.

Every night is built from five axes that interact, not labels:
**3 layouts** (Tirta Pendopo with its open central hall and four
corner rooms, Wengi Alun-Alun, Pusaka Gua), **12 lakon** story
missions, **8 shadow forms** with different speed, senses and
behaviour, **6 night phases** that change darkness and drain, and
**5 flashlight loadouts** that change battery, sanity and speed.
3 x 12 x 8 x 6 x 5 = **8,640 nights**, enumerated distinct from
the system itself.

- The pendopo hall stands open in the middle, unpartitioned;
  side rooms with real doors ring it through black corridors.
  Hide in wardrobes and behind the screen curtains — the shadow
  loses your line of sight through walls and hunts your last
  seen spot.
- One room starts locked; its key hides somewhere random, waits
  inside a drawer, and lives in your icon inventory until you
  slide it into the door handle. A locked door rattles and
  tells you TERKUNCI.
- Mission list: gather the pusaka, lay the sesaji, strike the
  sealing gong, repair two padepokan tools, set lanterns on the
  altar to break the white door's seal, then escape through it.
- Your flashlight is the main light: a warm pool in real
  darkness, candles only supporting. Kill it and the room goes
  dark but the shadow's gaze weakens while your sanity drains.
- When it closes in, the camera shakes, the screen pulses red,
  and the warning screams KABUR. Chase audio, heartbeat,
  footsteps, doors, keys and repairs all sound; the theme
  starts on the title screen.

## Source outline

- `game/index.html` — the whole game in one file: WebGL
  volumetric renderer (pendopo, corner rooms, corridors,
  candles, kelir screen, shadow entity, flashlight viewmodel
  with hand), per-fragment flashlight cone and candle light,
  HUD with mission list and icon inventory, night board with
  the 8,640 depth equation, death and escape scenes.
- Systems implemented there: seeded night generation from the
  five axes (3 layouts x 12 lakon x 8 forms x 6 phases x 5
  loadouts = 8,640 distinct nights), BFS pathfinding through
  doors and corridors, line-of-sight blocked by walls, hide
  spots, locked room with random hidden key and drawer,
  inventory, lantern altar seal, tool repairs, stamina run,
  flashlight on/off with battery and sanity trade-off,
  proximity camera shake and red warning, full procedural
  audio with mute gain exactly 0.
- `main.ts` — dossier builder: copies `screenshots/` and writes
  `dossier.json` for the judge.
- `screenshots/` — the exact four: pendopo chase with warning,
  taking the key from the drawer, night board depth, caught
  by the shadow.
