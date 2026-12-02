# Chess Legends

A mobile-first chess web app with a 10-minute clock, legal move handling through chess.js, move history, sound effects, themes, undo, and a Stockfish Web Worker integration.

## Run
Open `index.html` while connected to the internet. The chess rules library and Stockfish worker are loaded from public CDNs.

For deployment, upload the `index.html` file or the project folder to Netlify Drop: https://app.netlify.com/drop

## Notes
- Stockfish is loaded from a CDN. If that CDN build is unavailable or blocked, the app falls back to a basic legal-move opponent and displays that the engine is unavailable.
- The app is a first working build; online multiplayer and full Stockfish-based post-game analysis are not implemented yet.
