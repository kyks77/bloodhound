# Bloodhound // KR Inc. — Windows Terminal OS

**Author:** Rakhymzhan Kuanysh  
**University:** Kazakh-British Technical University (KBTU) — B.Sc. in Information Systems (3rd Year)  
**Course:** Software Engineering — Teacher-Supervised Individual Study #01 (TSIS #01)  

## Overview
**Bloodhound // KR Inc. — Windows Terminal OS** is an interactive, trilingual (**Kazakh, Russian, English**) personal portfolio designed as a retro-tactical desktop operating system. Built through a documented, traceable AI-assisted ("vibe-coding") engineering workflow, the application runs as a self-contained static web application hosted over HTTPS on InfinityFree.

## Key Features
- **Complete Trilingual Localization (`EN` / `RU` / `KZ`):** Instant language switching from the bottom system tray without page reload or loss of window state, with full UTF-8 support for Kazakh and Cyrillic scripts.
- **Interactive Desktop & Window Manager:** Draggable, minimizable, maximizable, and resizable application windows with taskbar synchronization, Start Menu, right-click desktop context menu, and CRT screensaver mode.
- **7 Built-In Desktop Modules:**
  - `Projects` — File Explorer showcasing 6 academic and personal projects (*Megadom, Preparator v1, DocGen, Neomark, University System Simulation, Room Booking System Refactoring*).
  - `Education.exe` — Academic record covering KBTU, previous high school, completed subjects, and academic goals.
  - `Resume.pdf` — Complete Curriculum Vitae with plain-text clipboard export and print view.
  - `Personal_Info.sys` — Bio, future roadmap, technical stack, extracurricular activities, safe contact links, and Privacy Statement.
  - `cmd.exe` — Interactive command-line shell supporting `help`, `whoami`, `contact`, `projects`, `skills`, `theme <color>`, `sleep`, `clear`, and `exit`.
  - `Trash.bin` — Archived debug logs with Notepad preview.
  - `Settings.cpl` — 8 monochrome-accent color themes, CRT scanline toggle, camera parallax toggle, and safe HTTPS link configuration.
- **Zero-Dependency Procedural Graphics & Audio:** Uses a 128×128 offscreen pixel-art renderer and Web Audio API synthesizer with zero external media dependencies.

## Repository Structure
```text
├── index.html             # Production single-file application (UTF-8, trilingual, privacy-hardened)
├── README.md              # Project documentation and deployment guide
├── AGENTS.md              # Engineering rules, conventions, and acceptance criteria for AI assistants
└── docs/
    ├── 01_Report.pdf      # Complete TSIS #01 requirements, UML, testing, review, and reflection report
    ├── 03_AI_Evidence.pdf # Preserved AI prompts, outputs, and human verification records
    └── 04_Demo.txt        # Public HTTPS URL, commit tag, and known limitations
```

## Local & Hosted Setup
1. **Local Execution:** Open `index.html` directly in any modern browser (Chrome, Firefox, Edge, Safari) or serve locally via `python -m http.server 8000`.
2. **InfinityFree Deployment:** Upload `index.html` into the `htdocs/` directory via InfinityFree File Manager or FTP and access via your `https://*.freedev.app` subdomain.

## License & Attribution
- **Original Code & Procedural Art:** © 2026 Rakhymzhan Kuanysh. Released under the MIT License.
- **Typography:** *Inter*, *JetBrains Mono*, *Silkscreen*, and *Anton* loaded via Google Fonts under the SIL Open Font License (OFL 1.1).