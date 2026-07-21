# Diff Checker with Minimap & Navigation

A client-side text diff checker with a minimap, block/line-level merge controls, and inline word-diff highlighting.

## Features

- **Side-by-side diff** — compare two texts with line-level matching
- **Inline word diff** — highlights added/removed words within modified lines
- **Minimap** — visual overview of all changes; click to jump
- **Prev/Next navigation** — step through change blocks
- **Merge controls** — merge individual lines or entire blocks left-to-right or right-to-left
- **Live output** — the right column is continuously synced to a copyable output box
- **No server required** — everything runs in the browser

## Usage

1. Open `diff-checker.html` in any modern browser
2. Paste original text (left) and modified text (right)
3. Click **Compare Texts**
4. Use the minimap, Prev/Next buttons, or merge arrows to review and resolve changes
5. Copy the final result from the output box

## Dependencies

- [jsdiff](https://github.com/kpdecker/jsdiff) — loaded from CDN for word-level diffing
