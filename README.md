# PDF Notes

**Study any PDF like it's a notebook.** Open a PDF, and every page gets a ruled note page right beside it. Write, draw, type maths, paste images, highlight the text, and add as many extra note pages as you need. No iPad required. It all runs in your browser.

![PDF Notes: a PDF page on the left, a ruled note page with typed maths and a sketch on the right](docs/screenshot.png)

## Why

Taking notes on a PDF is easy on a tablet and awkward on a laptop. PDF Notes gives you the "notebook next to the textbook" setup on any computer: the page on the left, your own space on the right, lined up page by page.

## Features

**On the PDF page**
- The page looks exactly like the original, with text you can select, copy and search
- Highlight text: select it and choose **Highlight**, or just select it with the Marker tool on
- **Copy** or **Add to notes** straight from your selection
- **Snip** any part of a page into your notes. Its text stays selectable and searchable
- **OCR** for scanned pages with no text layer (German + English; see [Limits](#limits))

**On the note pages**
- Ruled paper like a school notebook (grid and blank paper too)
- Pen and highlighter with colours and sizes, plus an eraser. Pen pressure works with a stylus
- Text boxes that sit on the lines, with maths written in LaTeX: `$x^2$`, `$$\int_0^1 f(x)\,dx$$`
- Paste, drop or insert images, then move and resize them
- Add extra note pages **beside** the current one and scroll sideways to them

**Everywhere**
- Search across the book's text and your own notes
- Undo / redo for everything, including highlights
- Autosave in your browser. It reopens the PDF at the page where you stopped
- Save your notes to a file and load them back, as a backup or to move them to another computer
- Keyboard shortcuts for everything (see below)

## Getting started

**Use it online:** open the GitHub Pages link for this repo (see [Hosting](#hosting-on-github-pages)).

**Use it offline:** download `index.html` and open it in Chrome, Edge or Firefox. That's it. There's no build step and nothing to install. (It still needs an internet connection the first time, to load its libraries.)

Then click **Open a PDF**, or drag one onto the page.

## Keyboard shortcuts

| Keys | Action |
|---|---|
| `V` `T` `P` `H` `E` `S` | Select, Text, Pen, Marker, Eraser, Snip |
| `I` | Insert an image |
| `1`–`6` | Pick a colour |
| `[` `]` | Smaller / bigger pen |
| `N` | Add a note page beside the current one |
| `←` `→` | Previous / next note page |
| `Ctrl+Z` / `Ctrl+Y` | Undo / redo |
| `Delete` | Remove the selected text box or image |
| `G` | Go to a page |
| `/` or `Ctrl+F` | Search |
| `+` `−` | Zoom in / out |
| `Esc` | Deselect, close menus |

## Your data

Everything stays on your computer. The PDF and your notes are stored in your browser (IndexedDB) and are never uploaded anywhere. Because of that:
- Notes are tied to one browser on one computer. Use **File → Save notes file** to back them up or move them.
- Clearing your browser's site data deletes them. Keep a notes file if they matter to you.
- The app matches notes to the PDF itself, not its file name, so renaming the PDF is fine.

## Hosting on GitHub Pages

1. Push this repo to GitHub.
2. Go to **Settings → Pages**, set the source to the `main` branch and the root folder, and save.
3. After a minute the app is live at `https://<your-username>.github.io/<repo-name>/`.

## How it works

It's a single `index.html` file with plain HTML, CSS and JavaScript, and no framework or build step.

| Part | Library |
|---|---|
| Showing PDF pages and their selectable text | [PDF.js](https://mozilla.github.io/pdf.js/) |
| Maths in text boxes | [KaTeX](https://katex.org/) (rendered as MathML) |
| OCR for scanned pages | [Tesseract.js](https://tesseract.projectnaptha.com/) |

Libraries load from the jsDelivr CDN. Drawing uses HTML canvas, and notes are saved as JSON in IndexedDB.

## Limits

- OCR doesn't work when the app is embedded somewhere that blocks downloads, such as a claude.ai artifact. It works on GitHub Pages or when you open the file directly.
- Notes don't sync between devices yet. Use the notes file to move them.
- No "export as PDF with notes" yet.

## Ideas for later

- Export the PDF and notes side by side as one PDF
- Sync through a cloud folder
- Shapes and straight-line tools
- Run OCR on all scanned pages at once
