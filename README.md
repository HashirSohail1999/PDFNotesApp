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
- **Automatic OCR** for scanned PDFs: pages with no text are read in the background as soon as you open the PDF, starting with the page you're on, so you can select, copy and search them (German + English; see [Limits](#limits)). Each book is only read once, and the text is saved with your notes
- **Bookmark** pages with ☆ or `B`
- **Night reading** (`D`) turns PDF pages dark with light text

**On the note pages**
- Ruled paper like a school notebook (grid and blank paper too)
- Pen and highlighter with colours and sizes, plus an eraser. Pen pressure works with a stylus
- Text boxes that sit on the lines, with maths written in LaTeX: `$x^2$`, `$$\int_0^1 f(x)\,dx$$`
- Text in any size: **A− / A+** in the tool bar, before, while or after typing
- **Shapes** (`L`): line, arrow, rectangle and ellipse. Hold Shift with the Pen or Marker for a straight line
- **Lasso**: with the Select tool, drag a loop around ink to move, resize or delete just that part
- Paste, drop or insert images, then move and resize them
- Add extra note pages **beside** the current one and scroll sideways to them

**Everywhere**
- Search across the book's text and your own notes
- **Sidebar** (`C`) with the PDF's table of contents, page thumbnails, and a list of bookmarked pages and pages with notes
- **Export as PDF with notes**: each page beside its notes, ready to print or share
- Drag the divider between the page and the notes to give either side more room (double-click to reset)
- **Focus mode** (`F`) hides the tool bar
- Undo / redo for everything, including highlights
- Autosave after every change, in your browser and in a notes file on your computer
- Install it as an app and open PDFs with **right-click → Open with → PDF Notes**. It works offline
- Reopens each PDF at the page where you stopped
- Themes: match your computer, Light, Dark, Sepia, Forest, Rose, Midnight, Mocha or High contrast
- Keyboard shortcuts for everything (see below)

## Getting started

1. Open the app's GitHub Pages link (see [Hosting](#hosting-on-github-pages)) in **Chrome or Edge**.
2. Click **Open a PDF**, or drag one onto the page.
3. Press **Ctrl+S**. The save dialog opens in the PDF's folder with the name filled in (`Lecture 3.pdf` → `Lecture 3.pdfnotes`), so just click Save. From then on every change is saved to that file automatically.

### Install it as an app, then open PDFs straight from your computer

1. On the start screen click **Install as an app**, or use the install icon in the address bar.
2. Now right-click any PDF on your computer, choose **Open with**, then **PDF Notes**. On Windows you can also make it the default app for PDFs.
3. The installed app works offline too.

> "Open with" and the auto-saved notes file need Chrome or Edge on a computer, and the app has to be served over https (GitHub Pages is fine). In other browsers everything else still works, and you can back up notes with **File → Download a copy of my notes**.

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
| `Ctrl+S` | Save notes next to the PDF (asks where the first time, then just saves) |
| `Ctrl+Shift+S` | Save notes as a different file |
| `Ctrl+Shift+<` / `>` | Smaller / bigger text (or `[` `]` with a text box selected) |
| `L` | Shapes (press again to switch: line, arrow, rectangle, ellipse) |
| `Shift` + draw | Straight line with Pen or Marker; with Shape, squares, circles and 15° angles |
| `V` + drag | Lasso ink to move, resize or delete it |
| `B` | Bookmark this page |
| `C` | Sidebar: contents, pages, marked |
| `D` | Night reading for PDF pages |
| `F` | Focus mode |
| `Delete` | Remove the selected text box, image or lassoed ink |
| `G` | Go to a page |
| `/` or `Ctrl+F` | Search |
| `+` `−` | Zoom in / out |
| `Esc` | Deselect, close menus |

## Where your notes are saved

Your notes are saved in up to two places, both on your own computer. Nothing is ever uploaded.

| Where | What | When |
|---|---|---|
| **Browser storage** (IndexedDB) | Your notes, highlights and a copy of the PDF | Instantly, after every change |
| **Your notes file** (`<book>.pdfnotes`, next to the PDF) | Your notes and highlights | After every change, once you've pressed **Ctrl+S** the first time |

- **The notes file is the safe copy.** It survives clearing the browser, reinstalling, or switching computers. Keep it next to the PDF, or in a synced folder like OneDrive or Google Drive.
- **When you reopen a PDF,** the app compares the two copies and uses whichever is newer.
- **After a browser restart** Chrome may ask once to allow saving to the file again. Press **Ctrl+S** or click **Reconnect notes file** (top left).
- **To get your notes back** after clearing the browser, or on another computer: open the PDF, then **File → Load notes file** and pick the `.pdfnotes` file. It reconnects, and auto-saving carries on.
- Notes are matched to the PDF's contents, not its name, so renaming or moving the PDF is fine.
- The app asks the browser to keep its storage permanent, so it isn't cleared automatically when the disk is full.

**What's in the notes file?** A `.pdfnotes` file is plain JSON (older `.notes.json` files still load): your text boxes, your drawings (as PNG images), your snips and your highlights, grouped by page.

## Hosting on GitHub Pages

1. Push this repo to GitHub.
2. Go to **Settings → Pages**, set the source to the `main` branch and the root folder, and save.
3. After a minute the app is live at `https://<your-username>.github.io/<repo-name>/`.

## How it works

Plain HTML, CSS and JavaScript, with no framework or build step.

```
index.html             the whole app
manifest.webmanifest   makes it installable, and registers it for .pdf files ("Open with")
sw.js                  service worker: caches the app and libraries so it works offline
icons/                 app icons
docs/screenshot.png    the picture above
```

| Part | Library |
|---|---|
| Showing PDF pages and their selectable text | [PDF.js](https://mozilla.github.io/pdf.js/) |
| Maths in text boxes | [KaTeX](https://katex.org/) (rendered as MathML) |
| OCR for scanned pages | [Tesseract.js](https://tesseract.projectnaptha.com/) |

Libraries load from the jsDelivr CDN and are cached for offline use. Drawing uses HTML canvas. Notes are saved as JSON in IndexedDB, and to your notes file through the [File System Access API](https://developer.mozilla.org/docs/Web/API/File_System_API). "Open with" uses the [File Handling API](https://developer.chrome.com/docs/capabilities/web-apis/file-handling).

## Limits

- OCR doesn't work when the app is embedded somewhere that blocks downloads, such as a claude.ai artifact. It works on GitHub Pages or when you open the file directly.
- Notes don't sync between devices by themselves. Keep the notes file in a synced folder, or carry it over.
- Installing, "Open with" and the auto-saved file only work in Chrome or Edge, served over https.
- In the exported PDF, the book pages are pictures, so their text isn't selectable there. Text you typed in your notes stays selectable.
- The lasso picks up ink only. Select text boxes and images by clicking them.

## Ideas for later

- Lasso that also picks up text boxes and images
- Pen presets you can switch between quickly
