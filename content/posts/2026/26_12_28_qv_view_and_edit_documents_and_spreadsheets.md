+++
title = 'qv: View and Edit Documents and Spreadsheets in the Terminal'
date = 2026-12-28
tags = ['qv', 'rust', 'terminal', 'tui', 'spreadsheet', 'markdown', 'linux', 'wsl']
image = "/images/qv/browser.png"
description = "qv is one small Rust program for the terminal: a file browser, a viewer for Markdown, Word, PowerPoint, Excel, PDF, EPUB and images, a text editor and a spreadsheet with formulas."
lastmod = 2026-12-30
draft = false
+++

I have released **qv**. It is one small program for the terminal, written in Rust. It is a file browser, a viewer, a text editor and a spreadsheet, and the keys are the same on every screen. It is under the MIT license, and the source is on [GitHub](https://github.com/csegura/qv).

*Update of 30 December 2026: version 0.2.0 shows image files and has Debian packages. See [Images](#images) and [Install and limits](#install-and-limits).*

![The file browser of qv, with a rendered Markdown page in the preview.](/images/qv/browser.png)

Before qv I used three Python programs for these jobs: a spreadsheet, a word editor and a file viewer. They worked, but they lost data without a warning in some cases, for example when you quit a changed spreadsheet. One Rust binary with one set of keys replaces the three. It is about 10,800 lines of code. Its file browser comes from [qfm]({{< ref "26_12_27_qfm_a_fast_terminal_file_manager.md" >}}), my file manager: I took the palette, the fuzzy filter, the `rg` search and the hangup handling from it, so both programs look and behave the same.

## What it reads

- **Markdown, text and code,** with a formatted page: headings, lists, quotes, boxed tables and highlighted code. `s` switches between the page and the source.
- **Word, PowerPoint, Excel, PDF, HTML and EPUB,** converted to the same formatted page. `qv --convert file` writes Markdown.
- **CSV, TSV and XLSX** as a spreadsheet.
- **Images** (PNG, JPEG, GIF, BMP, WebP, TIFF and ICO), since version 0.2.0.

This is the formatted page of a Markdown file, with a table, a list, a quote and a block of code:

![A Markdown file as a formatted page: headings with a rule, a boxed table, a list, a quote and highlighted code.](/images/qv/viewer.svg)

The source view shows the same file with line numbers, and code files get the colors of `bat`:

![A Rust file with syntax colors and line numbers.](/images/qv/source.svg)

You can edit text, Markdown and Word documents, and all three spreadsheet formats. PDF, PowerPoint and EPUB are read-only. Press `F1` on any screen to see its keys.

## The file browser

Type to filter the files with a fuzzy match. `Ctrl+F` lists all files below the current folder, `Ctrl+D` all folders, and `Ctrl+G` searches inside the files (it needs `rg`). A result opens the file at its line. The preview on the right shows the formatted page of the selected file. For a folder it shows the names only, because reading the content of every file of a large folder froze the screen.

![Search inside files: a result opens at its line.](/images/qv/search.png)

## The spreadsheet

The spreadsheet is the part that I used most. A formula follows Excel, with 37 functions (`SUM`, `IF`, `VLOOKUP`, `MATCH`, `DATE`, text and rounding functions) and references to other sheets (`Name!A1:B2`). The feature that I wanted most is the way Excel lets you build a formula: you type `=SUM(`, and then you **pick the cells** with the arrows or with the mouse. `Shift` or a drag makes a range, and the references get colors in the formula, as in the picture.

![A formula with its cell references in colors, while the cells are picked with the arrows.](/images/qv/formula.png)

The values of a formula are computed as you move: in this budget, the total of a column and the cost per person come from `=SUM(D2:D7)` and `=D8/B2`.

![A budget as a spreadsheet: numbers in green, formulas in orange, and the current cell in the bar above.](/images/qv/sheet.svg)

Click a column letter or a row number to select it, and the footer shows the size, the count, the sum and the average of the selection. `Ctrl+T` sums the numbers above, and `Ctrl+A` fits the width of a column.

`F1` shows all keys of the screen, with the functions that a formula can use:

![The key help of the spreadsheet: movement, mouse, edit, formula, file and the list of functions.](/images/qv/help.svg)

The screenshots in this post come from the real program, on a demo folder.

## Images

Since 0.2.0, qv shows image files in the preview of the browser and in a full screen of their own (`qv photo.png`). In a terminal with the Sixel, Kitty or iTerm2 protocol, such as Windows Terminal, kitty, WezTerm or iTerm2, the picture is sharp. Other terminals get block characters, at low resolution. A large image is scaled down to fit, and a small one keeps its size. Transparent parts show on gray. For a TIFF, only the first page is shown, and for an animation only the first frame, and the line above the picture says so. `r` reads the file again.

I use the same image libraries and limits as in [qfm]({{< ref "26_12_27_qfm_a_fast_terminal_file_manager.md" >}}), because qfm opens images outside the terminal and qv is the viewer. A review of this feature found three faults that I fixed before the release: transparent parts were black, scaling with the nearest pixel removed thin lines, and later pages or frames were hidden without a note. Two details of the terminal were also not obvious: the screen is cleared without `Terminal::clear`, because that call asks the terminal for the cursor position and reads input, and the signal handler starts before qv asks the terminal about image support, because a SIGTERM during that wait left the terminal in raw mode.

## Care with your data

My old programs lost data, so this is the part where I spent the most time. Two reviews of the code found silent losses, and I fixed them before the release. The rules:

- **Writes are atomic.** The program writes a new file and then renames it. A crash cannot leave half a file.
- **A lossy save keeps a copy.** Saving `.docx` or `.xlsx` keeps text, headings, bold, values and formulas, but it loses tables (docx), images and other formatting. Before the first overwrite, `qv` copies the old file to `<name>.bak`, and it warns on the screen.
- **A save that would lose data is refused:** when the file changed on disk after it was read, when the file is write-protected, and when a large CSV would be written with fewer rows than the source. A formula that Excel cannot read (it has `//` and `**` as operators, and Excel has not) cannot go to `.xlsx`.
- **Read-only when unsure.** A text file that is not valid UTF-8 opens read-only, and so does a CSV with broken quotes.
- **No quit with unsaved changes.** `:q!` discards them.
- **A number that does not fit shows `####`,** so that a cut number is never read as another one. The column fit once measured `384` while the cell showed `384.00`, and the fit turned totals into `####`. It now measures the text that the cell shows.

## Decisions that I would like to explain

- **I wrote a small CSV reader.** The `csv` crate drops blank lines, and that moves the rows and breaks the cell references of every formula below.
- **Formulas follow Excel, not my old program.** The old one hid errors, and it compared blanks and case in ways that gave wrong numbers without a sign. There are two deliberate differences: `SUM`, `MAX`, `AVERAGE` and similar functions also count numbers that are stored as text, because a real price workbook that I tried stored them so and showed 0.
- **Markdown goes through `pulldown-cmark`.** My own parser deleted characters and hid columns of tables.
- **HTML and EPUB are cleaned before the conversion.** The converter dropped the header cells of tables, and a self-closing `<script/>` hid the rest of a chapter. Neither gave an error. An EPUB is refused only when its chapters are encrypted: protected fonts are common in books that can be read.
- **The colors of code come from `syntect` and `two-face`,** so the grammars and the theme match `bat`. The `qv -p file` command prints with colors and line numbers, and streams the output so that a big file shows at once.
- **One key table for each screen** makes the footer and the help. A key cannot be missing from one of them.
- **`Esc` in the browser quits.** It first went back to the last viewed file, and `Esc` there returned to the browser, so the program never ended.

## Install and limits

qv runs on Linux and WSL. There is a Debian package for amd64 and arm64. It holds a static binary, so it does not need a recent glibc:

```
deb=qv_0.2.0_$(dpkg --print-architecture).deb
base=https://github.com/csegura/qv/releases/download/v0.2.0
curl -fL -O $base/$deb -O $base/$deb.sha256
sha256sum -c $deb.sha256
sudo apt install ./$deb
```

The `zip` library is built with deflate only, because its default features need a C compiler for the musl target, and Office and EPUB files use nothing else. To build from source, you need a recent Rust toolchain:

```
git clone https://github.com/csegura/qv.git
cd qv
make install
```

This builds the program and copies it to `~/.local/bin`. The first release build takes about 5 minutes on a Windows drive.

What it does not do, and the program warns about most of it when it meets it: pictures inside documents are not shown (and SVG files show as text), books with DRM cannot be read, the text of PDF pages with columns can come out in the wrong order, tables with joined cells can show values in the wrong column, and a save drops Word footnotes, headers and footers. I keep the list in the `TODO.md` of the project. It is version 0.2.0 and it is new, so tell me what breaks.
