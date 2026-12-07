# Match the Pairs

A lightweight, browser-based memory card game built with **HTML5, CSS3, and vanilla JavaScript**. Flip cards, find all eight matching emoji pairs, and see how few moves you need.

## Play

Open **[index.html](./index.html)** in any modern web browser. No installation, build step, package manager, server, or internet connection is required.

If GitHub Pages is enabled for this repository, the game can also be played as a hosted static website.

## Features

- **Six themed decks:** Classic, Space, Food, Wildlife, Tech & Gaming, and Sports.
- **Fresh rounds:** Each round randomly chooses a theme different from the immediately previous round.
- **Randomized cards:** Eight unique emoji are selected from the active theme, duplicated into pairs, and shuffled with the Fisher–Yates algorithm.
- **Memory gameplay:** Flip two cards at a time and find all eight pairs.
- **Move counter:** One move is counted for each two-card comparison.
- **Match feedback:** Correct pairs stay revealed; unmatched cards turn back over after 700 milliseconds.
- **Automatic next round:** Win the game to see your move count, then a new deck is dealt after 1.8 seconds.
- **Manual reset:** Use **New random deck** to start another round whenever you want.
- **Responsive layout:** The sidebar moves above the board on narrow screens.
- **Accessible controls:** Cards are real buttons with accessible labels and live status announcements.
- **Reduced-motion support:** Respects the operating system's reduced-motion preference.

## How to play

1. Open the game.
2. Select any face-down card to reveal its emoji.
3. Select a second card.
4. If the two cards match, they remain face-up.
5. If they do not match, they turn face-down again after a short pause.
6. Continue until all eight pairs are matched.
7. Try to complete each round in as few moves as possible!

## Project structure

```text
Match-the-Pairs/
├── index.html   # Complete game: markup, styles, and JavaScript
└── README.md    # Project documentation
```

The game is intentionally self-contained. It uses no external libraries, frameworks, fonts, images, APIs, or asset links. All styling and game logic live in `index.html`.

## Built with

- HTML5
- CSS3 (including responsive layout and 3D card transforms)
- Vanilla JavaScript (ES6+)

---

## Author

Developed by Mickoryn

© 2026 Mickoryn. All rights reserved.
