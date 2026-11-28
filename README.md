# DreeMux

Phetarc-Cobra & DMmusic dev. If it compiles, it ships. If it doesn't, it gets a new version number.

I write command-line tools, security self-tests, console plugins, and experimental terminal interfaces using **Python**, **C**, **C++**, **JavaScript**, and **HTML**. Outside of desktop software, I spend time tinkering with console modding and homebrew setups across **PS3**, **PS5**, **Nintendo Switch**, **3DS**, and **2DS**.

### Projects
---
[**Phetarc-Cobra**](https://github.com/DreeMux/Phetarc-Cobra) (formerly Jarvis-PowerShell) is my main project: a Windows-PowerShell-style terminal written in pure Python that you can talk to in plain language. It is read-only by default, finds your games, hunts down corrupted files, updates itself through 9 safety gates with rollback, and fuzzes its own commands with over 1,200 hostile payloads (`cobra hack yourself`).

[**DMmusic**](https://github.com/DreeMux/DMmusic-ps3) (*Made by DreeMux — Made for PS3 gamers*) is a background music player for PlayStation 3 (**CFW Evilnat 4.93 + Cobra 8.5**). Instead of touching the bootloader or `coldboot.raf`, it uses a decoupled two-part architecture: a lightweight `.pkg` frontend to scan `/dev_hdd0/MUSIC` and `/dev_usb000/MUSIC` and build playlists, paired with a low-footprint VSH `.sprx` plugin loaded via Cobra (`boot_plugins.txt`) for background playback and controller hotkeys on the XMB and in-game.

**Phetarch-UI** is an Electron-based `.exe` UI concept simulating a low-level ROM flash, an interactive coldboot terminal (`boot`) with a Gemini Flash API reader, and a BlackArch-inspired desktop shell with an eDEX-style easter egg. It is concluded as a standalone visual prototype and kept ready to be wired up to an upcoming project currently in development. And I'm sorry to announce that it will not be released until January 2027 becouse of personal information in the code-base.

### How I build & what I'm exploring
---
I prefer keeping core tools lightweight, modular, and safe by default—relying on the standard library or minimal low-level dependencies whenever possible, verifying every change with self-tests, and avoiding unnecessary background writes or memory bloat.

Right now, alongside expanding Phetarc-Cobra and DMmusic, I am exploring **PS3 VSH/Cobra plugin development**, **Tor network parameters and routing**, and practical **cryptography**.

### Contact
---
Found a bug, have an idea, or want to talk code? Open an issue on any repository or write to `DreeMux.dev@gmail.com`. Italian (native), English (conversational).
