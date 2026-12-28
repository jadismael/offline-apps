# Offline HTML Apps

How much storage should a Sudoku game need? And why should anyone else know how often you play?

Many apps take up a lot of space and collect usage data just to do simple things. This project uses AI to help build small apps that run on your device, work offline, and keep your activity private.

**One app, one HTML file.** Download it and open it in your browser. No installation, build step, or internet connection required.

## [Suduko](suduko/index.html)

**[▶ Play Suduko Online](https://jadismael.github.io/offline-apps/suduko/index.html)**

Play Sudoku with five difficulty levels, automatic notes, and two-step hints that explain the next move.

- **Zen** — No timer, no mistake counter, no pressure.
- **Classic** — Traditional Sudoku gameplay.
- **Learn** — Discover the techniques used to solve your puzzle.

### Play Offline

Download the HTML file or extract the ZIP archive and open `suduko/index.html` in your browser.

### Keyboard Shortcuts

| Key | Action |
|-----|--------|
| 1–9 | Enter a digit |
| Arrow keys | Navigate the board |
| N | Switch between pen and pencil |
| H | Hint |
| U | Undo |
| P | Pause |

### Privacy and Saved Games

**We don't collect or store your game data on our servers.**

Your progress, preferences, and statistics are saved locally in your browser when local storage is available.

- No accounts.
- No advertisements.
- No analytics.
- No tracking.
- No external dependencies.

When playing online, [GitHub Pages logs your IP address for security purposes](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages#data-collection).

For complete offline use, simply download the HTML file.

### Backup and Restore

Before switching browsers, moving between online and offline versions, or clearing browser data, use **Offline → Export JSON Backup**.

Your backup contains your progress and puzzle solution in plain text.