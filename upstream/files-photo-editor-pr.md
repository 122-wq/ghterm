# PR: files: add a photo editor to the editor tab

Open: https://github.com/muxy-app/extensions/compare/main...122-wq:extensions:files-photo-editor?expand=1

Title:

    files: add a photo editor to the editor tab

Body (fills in their pull_request_template.md):

---

## Extension

- **Name:** `files`
- **Version:** 1.22.0 (was 1.21.4)
- **New or update:** update

## What it does

Raster images already open in the `files` editor tab as a read-only preview. This adds an editing mode beside it: the tab grows a **View | Edit** switch for images, the file tree gets an **Edit Image…** entry, and the palette a **Photo: Edit Image…** picker over every image in the workspace. Nothing changes for anyone who never switches to Edit.

| Tool | What it does |
| --- | --- |
| **Crop** | Draw a rectangle anywhere on the picture or drag its eight handles; free-form or locked to 1:1 / 4:3 / 3:2 / 16:9 / original, exact width and height fields, thirds guides, arrow-key nudging. `Enter` previews the result. |
| **Rotate** | Any angle, not only quarter turns — a −180…180 slider at 0.1° steps, a typed value, ±0.1°/±1° buttons, ±90° quick turns, mirroring on both axes, and a trim that crops to the largest rectangle free of the empty corners a tilt leaves behind. |
| **Resize** | Pixel width and height with an aspect lock, percentage scaling, presets, fit-longest-side. Downscaling runs in halving steps so large reductions stay smooth. |
| **Color** | Exposure, brightness, contrast, saturation, vibrance, temperature, tint, hue, gamma, sharpen, plus black & white and invert. |

Every edit is undoable (`⌘Z` / `⇧⌘Z`); a whole slider drag or crop gesture is a single step.

Preview and export share one render pipeline (mirror → rotate → crop → resize → colour), so the saved file matches the screen. The preview runs on a downscaled copy of the source and only falls back to the full resolution when the zoom level needs those pixels; the export always uses the original.

Saving overwrites the image after one confirmation per tab, or writes `name-edited.ext` beside it. Format can stay as the original or switch to PNG / JPEG / WebP with a quality slider; JPEG gets a white matte where a rotation left transparency.

## Permissions

No new permissions — the manifest list is unchanged from 1.21.4.

- `files:read` — reading the image bytes (via the existing `base64` helper) and `stat` for the size readout.
- `files:write` — writing the edited image back, and the base64 chunks it is assembled from.
- `commands:exec` — `muxy.files.write` is UTF-8 only, so the encoded bytes go out as base64 chunks that one **fixed** shell command reassembles (`src/lib/image-write.js`). Fixed on purpose: Muxy remembers exec consent per exact shell string, so the user is asked once rather than per save. Already used by the extension for reading binaries and `open`.
- `panels:write`, `tabs:write`, `commands:run-script`, `git:read` — unchanged, used as before.

## Checklist

- [x] Directory name equals `manifest.name`.
- [x] `node scripts/validate.mjs files` passes locally.
- [x] `README.md` is present with a short description.
- [x] `marketplace.icon` is set (SVG, or square PNG ≥256×256).
- [x] At least one `marketplace.screenshots` entry (PNG, 1600×1000).
- [x] Only permissions actually used are declared.
- [x] Source is readable (not minified/obfuscated).
- [x] Bumped `version` if this updates an existing extension.

## Testing

- `npm run build` in `extensions/files` — clean.
- `node --test tests/*.test.mjs` — 51 pass, 21 of them new: angle wrapping, rotated bounds, the largest inscribed rectangle used by *Trim edges*, crop clamping, aspect fitting, resize locking, percentage scaling, tone LUT neutrality and white-balance direction, copy-path helpers, and edit-state cleanliness.
- The render pipeline and the editor UI were driven in headless Chromium against a synthetic image: mirroring, 90° and 30° rotation (bounding box and transparent corners), crop, resize, grayscale, invert and brightness produce the expected pixels; a crop drag is one undo step and round-trips through undo/redo; per-degree rotation reflows the output size; the base64 chunk + shell write path runs end to end.
- Used daily on a real workspace on macOS since.

Where the code lives: `src/photo/` (`state.js`, `pipeline.js`, `adjust.js`, `crop-overlay.js`, `controls.js`, `photo-editor.js`, `icons.js`), pure geometry/tone maths in `src/lib/photo-math.js` with the tests, binary output in `src/lib/image-write.js`. Existing files change only where the editor tab, the tree's context menu and the language helpers hook it up. Theming and sizing follow the `muxy-extension` skill — every colour is a `--muxy-*` variable, no hardcoded palette.

Happy to split this into a separate extension instead if you would rather keep `files` lean — it lives in the editor tab because that is where images already open, but the pipeline itself has no dependency on the explorer.

## Screenshot / recording

<!-- перетащи сюда 1–2 скриншота редактора -->
