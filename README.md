# Chess Tactics Trainer

A browser-based chess tactics practice prototype built with HTML, CSS and JavaScript.

## Features
- Interactive chessboard with legal-move validation using chess.js
- Puzzle prompts, hints, reset and next-puzzle controls
- Session counters for solved puzzles, accuracy and streak
- Easy and Medium filters

## Run locally
Open index.html in a modern browser, or run:
```bash
python3 -m http.server 8000
```
Then visit http://localhost:8000. An internet connection is needed for the chess.js and font CDNs.

## Deploy on Render
Create a Static Site connected to this repository. Leave Build Command blank and set Publish Directory to `.`. The included render.yaml can also be used as a Render Blueprint.

## Limitations
This is a frontend-only learning prototype. It has no backend, accounts, database, or persistent progress. Puzzle positions and solutions are illustrative and should be independently validated before use as a verified curriculum. Automated tests, accessibility review and production security review have not been completed.
