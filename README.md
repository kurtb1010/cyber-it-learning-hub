# Latverian Cyber Academy — Technical Mastery Program

A responsive, browser-based study dashboard for the CompTIA A+ and Security+ certification objectives.

## Study roadmap
- **Spring 2027 — CompTIA A+ V15**
  - Core 1: 220-1201
  - Core 2: 220-1202
- **Summer 2027 — CompTIA Security+ V8**
  - SY0-801 only (not SY0-701)

The dashboard is organized around the five published objective domains for each exam. Each domain includes a scope checklist and a short original practice checkpoint. A score of at least 80% is required to pass a checkpoint and unlock the next domain. Checkpoints can be retried without limit and show explanations after submission.

## Features
- Doctor Doom-inspired palette: charcoal, gunmetal silver, muted green, and dark neutral tones.
- Sequential domain unlocking.
- Three-question checkpoint for every domain.
- Score tracking, best score per domain, attempts, study-hour log, and journal.
- Export/import JSON progress backups.
- Responsive layout for desktop and mobile.

## Run / deploy
This is a static site. Open `index.html` locally, or enable GitHub Pages for the repository using **Settings → Pages → Deploy from a branch → main → /(root)**.

## Progress storage
Progress is saved in browser local storage under `doomStudyHubV2`. It is specific to the browser and device; it does not automatically synchronize between devices. Use **Export progress** before changing devices or clearing browser data, then **Import backup** on the other device.

## Content note
The module structure follows the CompTIA A+ V15 (220-1201 and 220-1202) and Security+ SY0-801 (V8) exam objective domains. Checklists summarize subject areas and are intended as a study roadmap, not a replacement for the full official objectives documents. All included quiz questions are original practice questions, not actual CompTIA exam items or exam dumps.
