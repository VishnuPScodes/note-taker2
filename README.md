# Paper Notes

A personal notetaker in one self-contained `index.html` (HTML + CSS + vanilla JS, no build step, no login, no server).

- Notes are saved as readable `.json` files in a folder on your computer that you choose (File System Access API, Chrome/Edge). The browser's IndexedDB is only a fast cache.
- Realistic notebook-paper editor, `/` slash commands, checklists, toggles, dropdowns, highlighter, images saved to `/attachments/`.
- Recently deleted notes go to `/_trash/` and can be restored for 30 days.

## Run locally
Open `index.html` in Chrome or Edge.

## Deploy
Static site — on Vercel, import this repo with Framework Preset **Other** and no build command.
