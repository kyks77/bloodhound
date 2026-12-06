# AGENTS.md — Repository Engineering Guidelines

## Project Scope & Purpose
This repository contains **Bloodhound // KR Inc. — Windows Terminal OS**, a personal portfolio web application developed for KBTU Software Engineering TSIS #01. It must remain a **single-file, zero-dependency static HTML/CSS/JS application** (`index.html`) deployable directly to InfinityFree shared hosting without build steps.

## Mandatory Constraints & Privacy Rules
1. **No Private Identifiers:** Never add personal phone numbers, WhatsApp links, home addresses, student IDs, grades, transcripts, API keys, or passwords.
2. **Trilingual Parity (`en`, `ru`, `kz`):** Every user-facing label, heading, project entry, or status message added to `I18N.en` MUST have complete, natural translations in `I18N.ru` and `I18N.kz`. Use `document.documentElement.lang = 'kk'` when Kazakh is active.
3. **Security & Sanitization:**
   - Escape all user-provided strings rendered in `cmd.exe` via `escapeHtml()`.
   - Validate any user-edited URLs in `Settings.cpl` to enforce `https://` protocol schemes only.
   - Include `rel="noopener noreferrer"` on all `target="_blank"` anchors.
4. **Self-Contained Assets:** Do not reference local audio/video/image files that are absent from `htdocs/`. Rely on inline SVG, HTML5 Canvas, and Web Audio API synthesis.
5. **Responsive Compatibility:** Preserve the `@media (max-width: 768px)` rules ensuring windows fit within `94vw` without horizontal overflow on mobile devices.

## Acceptance Criteria Checklist
- [ ] All 7 desktop applications (`projects`, `education`, `resume`, `personal`, `cmd`, `trash`, `settings`) open, focus, minimize, maximize, and close cleanly.
- [ ] Language switcher updates all visible text across EN, RU, and KZ without page reload.
- [ ] Education and Personal Info accurately present KBTU, major, previous high school, completed subjects, extracurriculars, future plans, and a Privacy Statement.
- [ ] Zero console errors when offline or when external Google Fonts are blocked.