# Emberwood — A Tiny Deckbuilder

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/tingtian641102/emberwood-card-game/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/tingtian641102/emberwood-card-game/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000)

Survive 5 fixed battles against Bramblejaw, Ashwing, Mossram, Coalroot and the boss
Cinderhart. 15 card types (5 starting + 10 draftable rewards), 3 Energy and 5 cards
a turn, HP carries between battles (+8 HP after battles 2 and 4).

The twist is **Kindle**: the enemy's three action cards sit face-up (NOW / NEXT /
LATER) and cycle in order. Block *every point* of an incoming attack and next turn
you draw +1 card, with Kindled cards burning brighter. Leak even 1 HP — no Kindle.
Poison ignores Block and ticks before the enemy acts.

After each win, draft 1 of 3 cards or skip. Win and loss screens show Battles Won,
Deck Size and HP Remaining, with one-click New Run. Original generated woodcut-style
art for all 5 enemies and 15 cards, embedded display fonts, synthesized WebAudio
sound effects (play / hit / block / Kindle / win / lose), mutable, start on first click.
Keyboard: Tab + Enter/Space plays cards. Responsive down to phone portrait.

## Play

Open `game/index.html` in a desktop browser, or serve it locally:

```sh
node serve.ts
# then open http://localhost:8080
```

Fully offline single file: no network requests, no libraries.

## Screenshots

`screenshots/01-table.jpg` opening table · `02-kindle.jpg` the Kindled hand ·
`03-win.jpg` real victory · `04-loss.jpg` real defeat. All real renders, 1280×800.

MIT licensed. Built in-session for the make.fun bounty
"Make the best card game" (best-card-game-20261218-0000).
