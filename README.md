# Vesper

A study chessboard for serious games: full rules, clocks, and Stockfish.

**Play it:** [https://dougmiranda1216-debug.github.io/vesper/](https://dougmiranda1216-debug.github.io/vesper/)

Built by Doug Miranda (Doug the Computer Guy). You can also add it to your phone’s home screen from Chrome.

## About this repo

This is a full backup of the live Vesper build, **including the Stockfish 19 Lite engine** (JavaScript + WebAssembly), so the computer opponent, hints, and eval bar work offline from GitHub Pages.

The original source lives in a Grok App Builder project. This repository mirrors the public static site that was served at [https://beam-spring-wave-civic.grok.me](https://beam-spring-wave-civic.grok.me). Paths were rewritten so the game runs under the GitHub Pages subpath `/vesper/`. Grok platform files (`/__grok/` manifest and icons, the App Builder extensions script) were replaced with a Vesper-named web app manifest and icons. The grok.me site itself was not changed.

## How to play

- Pick a seat (White or Black) and an opponent strength: Club, Expert, Master, or Engine.
- Choose a clock (3+2, 5+0, 10+0, 15+10, or unlimited).
- Use the analysis board and the study positions (Back rank, Mate in one, Opera, Morphy’s finish, Saavedra, Lucena, En passant, Stalemate).
- Arrow keys step through the game. **F** flips the board. **Z** takes back a move. FEN and PGN can be saved and loaded.

## Credits and licenses

Please keep these notices if you copy or redistribute this project.

- **Stockfish 19** (the chess engine, including `engine/stockfish-19-lite-single.js` and `engine/stockfish-19-lite-single.wasm`) is licensed under the [GNU General Public License v3.0](https://www.gnu.org/licenses/gpl-3.0.html). The full license text is in [`COPYING-STOCKFISH`](./COPYING-STOCKFISH).
  - Stockfish is © Tord Romstad, Marco Costalba, Joona Kiiski, Gary Linscott, and other contributors: [official-stockfish/Stockfish](https://github.com/official-stockfish/Stockfish).
  - The browser build is Stockfish.js 19 © Chess.com, LLC, based on [nmrugg/stockfish.js](https://github.com/nmrugg/stockfish.js).
  - Neural network by Chris Bao (sscg13): [nn-61e7af4bb97d](https://tests.stockfishchess.org/nns?network_name=nn-61e7af4bb97d).
- **chess.js** (game rules) is licensed under the [BSD license](https://github.com/jhlywa/chess.js).
- **Piece artwork** is by [Cburnett](https://commons.wikimedia.org/wiki/Category:SVG_chess_pieces), licensed under [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/).

The original grok.me build already displayed these credits in the app.

## Local preview

Asset paths assume the app is served under `/vesper/`. From a parent of this folder:

```bash
mkdir -p /tmp/vesper-preview
ln -sfn "$(pwd)" /tmp/vesper-preview/vesper
python3 -m http.server 8080 --directory /tmp/vesper-preview
```

Then open [http://127.0.0.1:8080/vesper/](http://127.0.0.1:8080/vesper/).
