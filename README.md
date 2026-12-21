# Gambit

3D medieval chess game. Play solo against an AI opponent at three difficulty levels, or challenge a friend in a private match using a room code. No download, no sign-up required — runs entirely in the browser.

**Play it at [daniyalzia.co.uk/gambit](https://daniyalzia.co.uk/gambit/)**

![A game in progress on the 3D board, with the move history on the right](docs/screenshots/game.jpg)

## Features

- 3D board with animated piece combat and a cinematic camera on every capture
- Three AI difficulty levels — from beginner to full-strength
- Private multiplayer rooms with optional passwords
- Timed and untimed matches
- Ranked games with a leaderboard and full replays

## Project structure

```
client/   — Three.js frontend (Vite)
server/   — Node.js backend (Express + Socket.io)
```

## Assets

Character models in `client/public/models/` (Cleric, Monk, Rogue, Warrior, Wizard) are from Quaternius's "RPG Character Pack," [CC0 licensed](https://creativecommons.org/publicdomain/zero/1.0/) — free for personal and commercial use, no attribution required. Source: [quaternius.com](https://quaternius.com/packs/rpgcharacters.html).

The AI opponent runs [Stockfish](https://stockfishchess.org/), free software licensed under [GPL-3.0](client/public/stockfish/COPYING.txt). See [`client/public/stockfish/README.md`](client/public/stockfish/README.md) for the exact version and source link.

## Licence

This project's own code is MIT licensed — see [LICENSE](LICENSE). The Stockfish files under `client/public/stockfish/` are a separate GPL-3.0-licensed component (see above), not covered by the MIT licence; third-party licences are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
