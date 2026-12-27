# Cricket tic-tac-toe

Tic-tac-toe on a cricket pitch: Bat against Ball, three in a row wins. This is a
standalone browser game and doesn't use ADK or need an API key.

## Play

Open `index.html` in any modern browser. There is nothing to install or build.

1. Choose an opponent, computer level and series length.
2. Toss the coin to see who goes first. After that, the first turn alternates.
3. Get three in a row to win the match. Tied matches are replayed.

| Computer level | How it plays |
|---|---|
| Club | Random squares |
| County | Takes a win or blocks yours, otherwise random |
| Test | Perfect play: you can tie, but not win |

You can also play a friend on the same device. With a keyboard, use the arrow keys
to move between squares and Enter or Space to play.

The **Dark mode** switch in the header follows your device setting until you use it.
Your theme, score and current match are saved in your browser.

## Code

Everything is in `index.html`. The rules (`winner`, `legalMoves`, `chooseMove`) are
plain functions at the top of the script, separate from the drawing code. Colours are
CSS variables at the top of the stylesheet, with a light and a dark set.
