# CLAUDE.md

## Project Overview

Media Sorter is an app for sorting videos and images into categorized folders (liked, disliked, super) using keyboard shortcuts. It uses the browser's File System Access API for direct folder access. Available as a macOS desktop app (Electron) and a web app.

**Supported formats:**
- Videos: `.mp4`, `.webm`, `.mov`, `.m4v`
- Images: `.jpg`, `.jpeg`, `.png`, `.gif`, `.webp`, `.bmp`

## Architecture

- **electron/main.js** - Electron main process, loads `public/index.html` in a maximized window
- **server.js** - Minimal Express server for web development (serves static files from `public/`)
- **public/index.html** - Main UI with folder picker and media viewer screens
- **public/style.css** - Dark theme styling with height-responsive layout
- **public/app.js** - All application logic using File System Access API
- **build/sign-mac.js** - electron-builder macOS signing hook
- **site/** - GitHub Pages landing page (static HTML/CSS + `demo.js` for the hero sorting demo)
- **.github/workflows/pages.yml** - Deploys `site/` to https://rsedykh.github.io/media-sorter/ with `public/` copied to `/app/` (runs on pushes to main touching either folder)

## Key Technical Details

- No server-side file operations - everything happens in the browser
- Uses `showDirectoryPicker()` for folder selection
- Uses `FileSystemFileHandle` and `FileSystemDirectoryHandle` for file operations
- Media files are loaded as blob URLs via `URL.createObjectURL()`
- Moving files uses native `FileSystemFileHandle.move()` (Chromium 111+, instant rename); falls back to copy + delete if unavailable
- Moves never overwrite: on a name clash in the target folder the file becomes `name (1).ext`; undo restores the original name
- 2x speed mode is on by default (`playbackRate = 2`; one of 0.5 / 1 / 2)
- Undo tracks last action via `lastAction` object (`{ media, status, subfolder, name }` = where it was before)
- Images in auto-scroll mode display for 6s (3s at 2x, 12s at 0.5x)
- Each media object: `{ name, handle, parentHandle, status, subfolder, type }` (`subfolder` is 1-9 or null, `type` is `'video'` or `'image'`)
- Media is compared by object identity, never by name (same filename can exist in several folders)
- Sorting goes through generic `sortMedia(newStatus)`; subfolders via unified `moveToSubfolder(n)`
- `render()` dispatches to `renderSingle()` / `renderGrid()`; both discard stale async loads via render IDs
- Grid slots are cloned from `<template id="grid-slot-template">` (count = `GRID_SIZE`)
- `movingMedia` holds media with a move in progress, so key repeat can't act on it twice
- After sorting, single view shows the next item of the current view and wraps to the first at the end
- Undo is single-level: it restores the previous folder, switches the filter and focuses the item
- Hidden views unload their media (`unloadVideo()` / `unloadImage()` remove `src`) so decoders are released
- `russianToEnglish` maps Cyrillic keys onto `keyActions`; Cmd/Ctrl combos are ignored
- Screenshots are saved next to the video as `{name}_screenshot.png`

## Keyboard Controls

| Key | Action |
|-----|--------|
| `→` | Next media |
| `←` | Previous media |
| `↑` | Like (works on any status) |
| `↓` | Dislike (works on any status) |
| `'` | Super like (works on any status) |
| `J` | Move back to unsorted |
| `U` | Undo |
| `N` | Toggle auto-scroll |
| `M` | Toggle sound |
| `,` | Toggle 0.5x speed |
| `.` | Toggle 2x speed |
| `/` | Toggle pause |
| `A` | Show Unsorted media |
| `S` | Show Liked media |
| `D` | Show Disliked media |
| `F` | Show Super media |
| `1-9` | Move categorized media to subfolder 1-9/ |
| `0` | Move media back to parent category folder |
| `?` | Screenshot current frame (videos only) |
| `G` | Toggle 3x3 grid view |
| `I` | Cycle media type filter (All → Videos → Images) |

**Russian keyboard support:** Letter shortcuts also work with Russian layout (e.g., `Г` for undo, `Ф` for unsorted filter). Punctuation shortcuts (`. , / ?`) work in both layouts.

## Grid View

Press `G` to toggle a 3x3 grid showing 9 media files at once:
- **Navigation**: ←/→ move by page (9 items at a time)
- **Sorting**: Hover over an item and use ↑/↓/'/J to sort it
- **Exit**: Click any item to return to single view focused on that item
- **Counter**: Shows "1-9 of 45" format
- **Status badges**: Only shown for media with subfolder assignments
- Grid videos are always muted; tile positions stay put during a session (`gridSessionMedia`), sorted tiles go black

## Folder Categories

| Folder | Keyboard | Feedback | Color |
|--------|----------|----------|-------|
| liked/ | ↑ | ♥ | Green |
| disliked/ | ↓ | ✗ | Red |
| super/ | ' | ★ | Yellow |

## Electron Desktop App

- Electron wraps the web app with zero changes to `public/` code
- File System Access API works natively in Electron's Chromium renderer
- Build: `npm run dist` produces a `.dmg` in `dist/`
- Dev: `npm run electron` launches the app locally
- Browser compatibility note is auto-hidden in Electron (detects `navigator.userAgent`)
- Signed with the self-signed `rsedykh-apps` certificate via `build/sign-mac.js` (electron-builder ignores untrusted certs, so the hook calls `@electron/osx-sign` directly; falls back to ad-hoc signing if the cert isn't in the keychain)
- Not notarized — users click **Open Anyway** in System Settings → Privacy & Security on first launch
- Verify a build: `codesign --verify --deep --strict "dist/mac-arm64/Media Sorter.app"`

## Limitations

- Web version only works in Chromium browsers (Chrome, Edge, Opera)
- Safari/Firefox don't support File System Access API
- User must grant read/write permission when selecting folder
- Errors only go to `console.error()`; there is no loading indicator, and filters and modes don't persist

## Checking changes

There are no automated tests. Run `node --check public/app.js`, then try the change by hand on a folder with
both videos and images, in single view and in grid view.

When behavior or architecture changes, update this file, and `README.md` if users would notice.
