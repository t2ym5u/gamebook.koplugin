# Changelog

## [1.1.15] - 2026-12-09

### Changed
- Picks up game-common 1.26.0: countdowns and timers measure fractions of a
  second (a round ends on time), and in the board zoom several short drags
  add up.

## [1.1.14] - 2026-12-09

### Changed
- Picks up game-common 1.25.0: board zoom with clue bands on every side,
  board refreshes through the screen.
- "The Tea-Stained Timeline" (English): the brand name "thermos" is now a plain
  "flask" of builder's tea. Saved games keep the item.

## [1.1.13] - 2026-12-09

### Changed
- Picks up game-common 1.24.0: a shared Display setting in the menu (larger
  text, thicker grid lines, landscape controls on the left; one choice for
  every game), and the Records screen and Daily Challenge solves where the
  game reports them.

## [1.1.12] - 2026-12-09

### Changed
- Picks up game-common 1.23.0: timers and play time stop while the reader
  sleeps, and a saved game that can no longer be read offers to start a new
  one instead of keeping the game from opening.

## [1.1.11] - 2026-12-09

### Changed
- Picks up game-common 1.22.1: the category table knows the games released
  on 2026-11-30. No change to this game.

## [1.1.10] - 2026-11-30

### Changed
- Picks up game-common 1.22.0: grid topology and hexagon drawing for the new
  board variants, and the Daily Challenge's board of the day. No change to
  this game.

## [1.1.9] - 2026-11-24

### Changed
- Picks up game-common 1.20.0: a deferred action (timer tick, computer's
  move, card flip) no longer runs once the game is closed or a new game has
  started, and the game is saved a few seconds after a move instead of after
  every one, and at once on close, suspend or power-off.
- The README screenshot shows the game in English.

## [1.1.8] - 2026-11-24

### Changed
- Picks up game-common 1.19.0: with the Dashboard installed, the title bar's
  close icon becomes a house that goes back to it.

## [1.1.7] - 2026-11-24

### Changed
- Picks up game-common 1.18.0: a status line cut off with "…" opens in full
  when tapped, so a long hint can be read.

## [1.1.6] - 2026-11-18

### Changed
- Picks up game-common 1.17.0 (a board redraw fix used by chess, binairo and
  tatami; no change in this game).

## [1.1.5] - 2026-11-12

### Changed
- Picks up game-common 1.16.0: games for two readers (new Two readers
  category) and the shared Start / Join dialog.

## [1.1.4] - 2026-11-09

### Fixed
- A language tried once in the game's Language menu no longer sticks for
  good: the game follows KOReader's language (French when KOReader is in
  French), and a language picked in the game holds until KOReader's language
  changes. A language picked with an earlier version is forgotten once.

## [1.1.3] - 2026-11-04

### Fixed
- A game no longer crashes when an outdated plugin is installed alongside:
  shared modules left behind by an older plugin are replaced by this
  plugin's own copy instead of being used as they are.

## [1.1.2] - 2026-11-04

### Changed
- Uses less memory: the game loads when you open it, not when KOReader
  starts, so it no longer takes memory or startup time while unplayed.

## [1.1.1] - 2026-11-03

### Changed
- Picks up game-common 1.11.0: the shared on-screen keyboard (where used)
  gives every key the same letter size, and the no-repeat history helper.

## [1.1.0] - 2026-11-02

### Added
- Multiplayer mode: also listed as "Gamebooks · multiplayer" under Tools →
  Games → Party & quiz, and switchable in the game (menu → Mode). One player
  reads aloud — "Reader: Alice" heads the page — and the book passes to the
  next player after every section, or every 2, 3 or 5 sections (Reader
  changes); Next reader passes it by hand. At a choice the table votes: the
  reader taps an option once per raised hand, Decide takes the majority, and
  a tie (or no vote) lets the reader decide. Vote can be turned off. Dice
  results say who rolled. The table's adventures are saved apart from the
  solo ones.
- Separate multiplayer rules (Rules opens the rules of the mode played, with
  a button to read the other mode's).

## [1.0.1] - 2026-11-02

### Changed
- Listed under **Tools → Games**, grouped by category, instead of its own
  entry in the Tools menu (game-common 1.9.1).

## [1.0.0] - 2026-10-30

### Added
- First release: a gamebook engine with numbered sections, choices as big
  buttons, an optional character sheet (Skill, Stamina, Luck), gold,
  inventory, flags, conditional choices, two-dice combat, skill and luck
  tests and die rolls.
- Twelve bundled stories, six in French (Le Stagiaire du Temps, Le Fantôme du
  Mont, La Baguette Stellaire, Le Vélo maudit du Tour, Le Sourire volé du
  Louvre, Le Soufflé du Roi-Soleil) and six in English (The Tea-Stained
  Timeline, The Ravens of the Tower, The Jolly Rocket, Cleopatra's Cat,
  Around the World by Balloon, The Dragon Who Can't Sleep).
- Automatic save per story, bookmarks, and a Forgiving mode with Back.
- Stories in a documented Lua format, loaded from the plugin's `stories/`
  folder and from `koreader/data/gamebook/`; broken stories are listed with
  their errors instead of crashing.
- Interface in English, French, Spanish and German.
