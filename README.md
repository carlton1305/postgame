# Postgame

Free, in-browser chess game review. Paste a Chess.com or Lichess link (or a PGN) and Stockfish analyses the game on your own device.

- Game graph, accuracy, estimated game rating and move counts for both players
- Labels from Brilliant to Blunder, based on expected points lost
- Coach walkthrough with Next, Show, Best and Retry
- Move the pieces from any position and have each move judged
- Opening name and past results with it

## Running it

It is one static file with no build step: open `index.html` in a current browser, or host it anywhere. An internet connection is needed.

Chess.com only shares games through a player's archive, so Chess.com links also need the username of either player.

## How the numbers work

- **Accuracy** is Chess.com's own score when the game has been reviewed there. Otherwise it is an estimate fitted to published Chess.com scores.
- **Game rating** is a rough estimate. Chess.com does not publish its formula.
- **Move labels** follow Chess.com's published expected-points thresholds, but the special labels are an interpretation and will not always match.

## Credits

Loaded at runtime, not included in this repository:

- [Stockfish.js](https://github.com/nmrugg/stockfish.js) (GPL-3.0)
- [chessground](https://github.com/lichess-org/chessground) (GPL-3.0)
- [chess.js](https://github.com/jhlywa/chess.js) (BSD-2-Clause)
- [Lichess chess-openings](https://github.com/lichess-org/chess-openings) (CC0)
- Staunty pieces by sadsnake1 (CC BY-NC-SA 4.0, non-commercial use only)

Not affiliated with Chess.com or Lichess.
