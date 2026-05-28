# Windows 95 Simulator 🪟

A browser-based Windows 95 simulator built with vanilla HTML, CSS, and JavaScript. No frameworks, no build step — just open the file and go.

## Features

- **Desktop** — draggable windows, taskbar, Start menu, clock, desktop icons
- **MS-DOS Prompt** — working command prompt with 15+ commands, command history, directory navigation
- **Notepad** — fully typeable text editor
- **Minesweeper** — complete game with flood fill, flagging, timer, beginner/intermediate modes
- **Snake** — playable with arrow keys, score tracking, high score
- **Dial-Up Networking** — fake modem dialer with the real 56K handshake sound
- **FreeDOS** — real x86 CPU emulator via [v86](https://github.com/copy/v86), boots actual FreeDOS in the browser
- **My Computer** — system info dialog

## Getting Started

### Option 1 — Open directly (limited)

Just open `win95.html` in your browser. Most features work, but the FreeDOS emulator requires HTTPS or a local server due to browser security restrictions on WebAssembly.

### Option 2 — Local server (recommended)

```bash
# Python
python3 -m http.server 8080

# Node
npx serve .
```

Then visit `http://localhost:8080/win95.html`.

### Option 3 — Deploy to GitHub Pages

1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Set source to `main` branch, `/ (root)`
4. Visit `https://yourusername.github.io/yourrepo/win95.html`

FreeDOS will work fully over HTTPS.

## MS-DOS Commands

Type `help` in the MS-DOS Prompt for the full list. Highlights:

| Command | Description |
|---|---|
| `dir` | List directory contents |
| `cd <folder>` | Change directory |
| `cls` | Clear screen |
| `echo <text>` | Print text |
| `ping <host>` | Ping a host |
| `mem` | Show memory status |
| `ver` | Show Windows version |
| `start <app>` | Launch an app (e.g. `start snake`) |
| `type <file>` | Display a file (try `autoexec.bat`) |

## FreeDOS Emulator

The FreeDOS window runs a real x86 CPU in WebAssembly using [v86](https://github.com/copy/v86). It fetches these assets at runtime from `copy.sh`:

- `libv86.js` + `v86.wasm` — the emulator engine
- `seabios.bin` + `vgabios.bin` — BIOS firmware  
- `freedos722.img` — bootable FreeDOS floppy image

Boot takes 5–15 seconds depending on your connection. Click the screen to start typing. It's a real DOS environment — anything that ran on DOS in the 90s can run here.

## Project Structure

```
win95.html      # Everything — single self-contained file
README.md       # This file
```

The modem sound (56K handshake) is embedded as base64 MP3 directly in the HTML, so the file is self-contained with no external dependencies except the v86 FreeDOS emulator.

## How It Was Built

| Layer | Technology |
|---|---|
| Shell UI | Vanilla HTML + CSS (Win95 aesthetic) |
| Window management | Vanilla JS (drag, focus, z-index) |
| MS-DOS Prompt | JS switch/case command interpreter |
| Games | Canvas API (Snake), DOM grid (Minesweeper) |
| Modem sound | Web Audio API + embedded base64 MP3 |
| FreeDOS | v86 WebAssembly x86 emulator |

## Roadmap Ideas

- [ ] More DOS games (Doom, Commander Keen, Prince of Persia via v86)
- [ ] Save/load emulator state
- [ ] SkiFree or Solitaire clone
- [ ] Sound effects for Minesweeper
- [ ] Multiplayer via WebSockets

## Credits

- [v86](https://github.com/copy/v86) by Fabian Hemmer — WebAssembly x86 emulator
- [FreeDOS](https://www.freedos.org/) — open source DOS operating system
- Inspired by the golden era of computing, 1995–2000

## License

MIT — do whatever you want with it.
