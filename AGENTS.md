# SideKick — Chrome Extension

## What this is

A Manifest V3 Chrome Extension that opens a side panel. No bundler, no npm, no tests.

## Key files

| File | Role |
|---|---|
| `manifest.json` | Extension manifest — entrypoint for everything |
| `service-worker.js` | Background service worker (runs on install) |
| `sidepanel.html` | Side panel UI shell |
| `sidepanel.js` | Side panel logic (currently a stub) |

## How to test

1. Go to `chrome://extensions`
2. Enable **Developer mode** (top-right toggle)
3. Click **Load unpacked** and select this directory
4. Click the extension icon in the toolbar to open the side panel

## Dev workflow

- Edit files directly — no build or reload step needed
- After changes, click the refresh icon on the extension card in `chrome://extensions`
- `sidepanel.js` runs in the side panel's isolated context; `service-worker.js` runs as a service worker

## Gotchas

- `<select id="site-select">` in `sidepanel.html` is empty — wired up in `sidepanel.js` (currently just `console.log`)
- `declarativeNetRequest` permission is declared but unused
- No CI, no lint, no tests — agent must not assume standard JS tooling exists
