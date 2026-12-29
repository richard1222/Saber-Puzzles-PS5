# Saber Puzzles

Six playable puzzle games in a PS5 tile web page.

- PS5 homebrew tile (ps5link), made 2026-12-29.
- PPSA99390, web UI port 8736. Mines, Sudoku, Fifteen, Mastermind, Lights Out and Same Game. Registration was pending a rescan when this repo was made.
- No game files are included in this repo. Use your own copies.

## Use

Launch the tile on a jailbroken PS5. It shows a notification with a
web address like `http://<your-ps5-ip>:<port>`. Open that address in a
browser on the same network.

Close the app fully before opening another homebrew tile.

## Build

ps5link title serving the page in src/page.html. prospero-clang + ps5link link_real, signed eboot.

Built by Richard (Saber) with Saber (Muse) as contributor.

## License and credits

- Richard (Saber) - author
- Saber (Muse) - contributor, build and code help
- Inspired by Simon Tatham's Portable Puzzle Collection (MIT, Simon Tatham and contributors), reimplemented as original JavaScript.

This is independent homebrew and is not affiliated with Sony.

## Community

- Discord server: https://discord.gg/kxjXMva2NG
- Discord: unosdoppleganger
- GitHub: https://github.com/richard1222
