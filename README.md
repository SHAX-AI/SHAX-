# UOR — BY SHAX

[https://img.shields.io/badge/license-MIT-00c3ff]
[https://img.shields.io/badge/python-3.x-ff285a]
[https://img.shields.io/badge/platform-Termux%20%7C%20Debian%20%7C%20Ubuntu-00f5ff]

A lightweight, pure ANSI terminal music player built with Python (zero pip dependencies) for Termux, Debian, and Ubuntu.

Features a glowing neon red and blue splash screen, animated RGB color-cycling border frame, live spectrum equalizer, built-in synthesized demo track (Midnight ANSI), and an internal storage file picker powered by mpv IPC.

## Demo

[demo.gif]

## Features

- Neon UOR — BY SHAX ANSI splash screen (red and blue animated pulse)
- Live RGB color-cycling frame around every screen
- Built-in file picker (press b or click Choose Song) to browse internal storage
- Real-time audio spectrum equalizer with peak caps
- Instant Pause/Resume and live Volume control via mpv IPC socket
- Built-in demo track (Midnight ANSI) — works right away with no music files
- Zero pip dependencies — Python standard library only

## Installation

### Option 1: Debian / Ubuntu (.deb package)

    sudo apt install ./uor-player_1.0.0_all.deb

To remove later:

    sudo apt remove uor-player

### Option 2: Termux / Direct Python

    pkg install python mpv -y
    termux-setup-storage
    python uor_music_player.py

## Commands

| Command | Description |
| --- | --- |
| uor | Launch UOR — BY SHAX |
| uor-stop | Stop running player and restore terminal |

## Controls

| Key | Action |
| --- | --- |
| Enter / Space | Enter player (splash) - Pause / Resume (player) |
| b | Open / close file picker |
| Up / Down or k / j or w / s | Navigate folders and songs |
| Left / h / Backspace | Go to parent folder |
| r | Replay current track |
| l | Toggle loop |
| + / - | Volume up / down |
| q | Quit cleanly (in picker: return to player) |

## Author & Contact

Built by SHAX
Email: elsharawyghjop@gmail.com

## License

MIT License
