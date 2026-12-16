# Family Through the Lens

A self-contained, offline-capable family photo slideshow editor with a **Silver Cinema** visual theme.

## Features

- 1920 × 1080 cinematic preview at 30 FPS.
- Add, replace and remove photos; drag image files onto the preview to add them.
- Edit captions, scene duration, Polaroid size, position and crop.
- Drag scene cards in the Film reel to reorder scenes. Keyboard alternative: select a scene and press **Alt + ← / →**.
- Build a family tree with up to two parent links per photo.
- Save and reopen a JSON project. Photos are embedded in the project file.
- Export a standalone HTML playback file.
- Export MP4 when supported by the browser's video encoder; WebM may be available as a fallback.
- Browser-local autosave and automatic recovery of the latest session using IndexedDB.
- Optional Background Animation Engine: cinematic bokeh, light rays and film scratches with adjustable atmosphere, intensity and speed. **Disabled by default**; the original Silver Cinema background animation remains the default.

## Run locally

1. Download `index.html`.
2. Open it in a modern desktop browser (Chrome or Edge recommended).
3. Add photos and edit the scenes.
4. Use **Save JSON** periodically to keep a portable backup.

The editor does not require a server or external JavaScript/CSS libraries. Photos remain in the browser while editing; the app does not upload them to a remote service.

## Video export notes

Video export depends on browser codec support and available memory. Keep the tab visible while recording. The frame-by-frame MP4 path uses the browser's WebCodecs implementation when available; otherwise the app may use MediaRecorder or offer WebM. Always play the exported file in a separate video player and verify the full duration, frame rate and final family-tree scene before sharing.

## Local storage and privacy

The latest editable project is autosaved in the browser's IndexedDB storage for this site/origin. Clearing browser site data can remove that autosave. The JSON export is the portable backup. A standalone HTML export embeds the selected photos and should be treated as a private file if it contains personal family images.

## Known limitations

- No undo/redo history yet.
- Family-tree placement is automatic and may need refinement for large or complex families.
- Video export has not been validated across all browser/codec combinations.
- Large photo collections can use substantial browser memory and produce large JSON/HTML/video files.

## Repository

This repository contains the editor source. Do not commit private family photos or exported projects containing personal images.
