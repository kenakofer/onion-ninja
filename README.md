# Onion Ninja

A chaotic survival arcade game: dodge falling crates, collect cloves, and
outlive your own ghosts. Built with [Phaser 3](https://phaser.io/).

Play it at **<https://kenan.schaefkofer.com/onion-ninja/>**

## Ghosts

Every run records your inputs frame by frame. Your best run for each
seed/difficulty replays alongside you as a ghost, so you are always racing
your past self. Recordings are stored in your browser's `localStorage` and
survive across sessions.

## History

Extracted from [kenakofer/online-games](https://github.com/kenakofer/online-games)
(formerly `games.gc.my`), where this ran as one page of a Flask site with
server-side accounts and a shared leaderboard. This version is fully static —
no backend, no accounts — so ghosts are your own rather than other players'.

The recording format is unchanged from the server version, so a shared
leaderboard could be reintroduced without a migration.

## Developing

No build step. Serve the directory:

    python3 -m http.server 8000

then open <http://localhost:8000/>.
