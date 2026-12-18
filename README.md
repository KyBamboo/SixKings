# Six Kings

Chess for two to six players. Every seat can be a person or an AI, and with four or six players you can play in teams.

**Play it:** https://kybamboo.github.io/SixKings/

![A six-player game in progress](screenshot.png)

## Features

- 2 to 6 players on one board, any mix of people and AI
- Three AI levels: Easy, Medium and Hard
- Teams: 2 v 2 with four players, 3 v 3 or 2 v 2 v 2 with six
- You choose what happens to an army when its king falls: it turns to stone, it joins whoever gave mate, or it leaves the board
- Undo, pause, and an "AI plays" button that takes over your seat and hands it back
- The game saves itself in your browser, so you can close the tab and resume later
- Works with mouse, touch or keyboard, on desktop and phones
- One file with no install, no server and no network requests, so it also works offline

## How the board works

With two players it is ordinary chess on an 8×8 board.

With more players, each brings a standard half-board, 8 files wide and 4 ranks deep, and all the halves meet at one point in the centre.

- **Files carry on.** A rook that walks off the front of your half comes out in the half next door, heading for its back rank.
- **Diagonals fan out.** A bishop or queen that crosses the exact centre can carry on along the matching diagonal of any other half.
- **Pawns** walk up your half and down someone else's, and promote on any other player's back rank.
- Castling and en passant work as usual.

Every half is identical, so every seat starts in exactly the same position. Nobody is stuck in the middle with enemies on more sides.

## Turns, mate and draws

- Turns run clockwise.
- Mate is judged when the player's own turn comes round, so other players may break it up first.
- A king left under attack when an attacker's turn arrives can simply be taken.
- A player with no legal move who is not in check misses that turn.
- Draws: the same position three times, or fifty rounds with no capture or pawn move. With two players left, also stalemate or not enough material to mate.
- Last king standing wins.

## Teams

- Partners sit across the board from each other, so no side moves twice in a row.
- You can't capture a partner's pieces, and they never check or pin your king.
- Your team wins once every king on the other sides has fallen, even if your own king fell along the way.

## The AI

The AI runs in a background worker, so the page stays responsive while it thinks.

- **Easy** looks one move deep and now and then plays a random move.
- **Medium** searches two to three plies with a little randomness.
- **Hard** searches as deep as it can in about one to two seconds a move.

It uses alpha-beta search with a transposition table, null-move pruning, late-move reductions and a capture search. With three or more players it uses best-reply search: all opponents share one turn, and only their most dangerous reply is considered. In 2 v 2 and 3 v 3, while everyone is still in, the two sides strictly alternate, so there the search follows the real seating order instead.

Two-player move generation matches the published perft counts for six standard test positions.

## Controls

- Click or tap a piece to see where it can go, then click where it should go, or drag it there.
- Tap any piece, yours or not, to see its moves.
- Zoom with the scroll wheel or a pinch. On phones there is also a Zoom in button. Drag to pan while zoomed.
- Keyboard: arrow keys move a cursor, Enter picks up and puts down, Escape cancels.
- Click a seat in the side panel to switch it between a person and an AI level mid-game, or to resign for it.

## Running it

Open `index.html` in any modern browser. To host it, put it on any static host. This repo is set up for GitHub Pages.

## License

Code, piece artwork and board design: MIT License, see [LICENSE](LICENSE). Copyright (c) 2026 Kyle Timothy Tucker.

Font: [Gabarito](https://github.com/naipefoundry/gabarito) by The Gabarito Project Authors, embedded under the SIL Open Font License 1.1, see [OFL.txt](OFL.txt).
