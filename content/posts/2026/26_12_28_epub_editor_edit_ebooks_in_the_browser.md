+++
title = 'EPUB Editor: Edit and Read Ebooks in Your Browser'
date = 2026-12-28
tags = ['epub', 'svelte', 'typescript', 'tiptap', 'cloudflare', 'pdf', 'ebooks']
image = "/images/epub_editor/editor.webp"
description = "EPUB Editor is a web app that opens, edits, reads and saves EPUB books, converts text PDFs and Markdown to EPUB, and exports to Markdown. Everything runs in the browser and no file is uploaded."
lastmod = 2026-12-30
draft = false
+++

I have built **EPUB Editor**, a web app to open an EPUB book, fix it, read it and save it again. It also converts a PDF with text to an EPUB. You can use it now at [epub-editor.romheat.net](https://epub-editor.romheat.net/).

The main point is privacy: **everything runs in your browser.** The book is read, edited and written on your computer, and no file is uploaded to a server. The site is only static files.

![The editor: the chapters on the left, the text in the middle and the find and replace bar open.](/images/epub_editor/editor.webp)

*Update of 30 December 2026: autosave and drafts, a Tools tab for bulk clean-up, tables in the editor, and Markdown import and export. See [What changed after the first version](#what-changed-after-the-first-version).*

## Why I made it

Ebooks from many sources have small errors: a page marker such as "Page 1 of 254" in the middle of a sentence, a wrong chapter title, a missing cover, an index that does not work. I wanted an editor for these jobs that I can open in a tab, with no upload and no account. Its layout follows the editor of e-booka.online.

## What it does

- **Opens EPUB 2 and EPUB 3.** Each chapter is a page that you can select, rename, add, delete and move by drag and drop.
- **Edits the text** with a rich text editor (TipTap): headings, bold, italic, strikethrough, links, links to other chapters, lists, quotes, images and a rule. The classes, ids and styles of the book are kept.
- **Finds and replaces in all chapters,** with an option for a regular expression and for the case. It changes text only, so the tags and the attributes of the book are never touched. There is an option to remove the paragraphs that the replacement leaves empty, and the last replacement can be undone. This is how I remove page markers in one step.
- **Edits the index of the book.** *Rebuild index* makes it from the headings, with a depth that you choose. You can then edit, hide or rename each entry, and create a contents page with links. The export writes `nav.xhtml` for EPUB 3 and `toc.ncx` for old readers.
- **Edits the metadata and the cover.**
- **Reads the book** in a page view, with two columns on a wide screen, a bar of progress, a table of contents and a size of text that you can change. You can check the whole book before you save it.
- **Converts a PDF to EPUB,** if the PDF has text. See the limits below.
- **Imports and exports Markdown.** You can open a `.md` file, or a `.zip` with a Markdown file and its images, and write a book outside the app. The export is one Markdown file, or a zip with the images when there are any.
- **Has a light and a dark theme.** The reader also changes the colors of the book in the dark theme, because many books expect a white page.

- **Cleans a whole book at once.** The Tools tab removes all images, empty paragraphs, links or custom styling in every chapter, with one level of undo.
- **Keeps your work.** The app saves an unsaved book as a draft in your browser, and offers to resume it when you come back.

![The Contents tab: the depth of the index, the buttons to rebuild it and to create a contents page, and one line for each entry.](/images/epub_editor/contents.webp)

![The reader: a chapter on two pages, with the progress bar and the buttons for the size of the text.](/images/epub_editor/reader.webp)

The screenshots use a short story that I invented for the demo, so that no real book is shown.

## What changed after the first version

- **Autosave.** A crash or a closed tab lost all the work of an editing session. Now the book is saved to IndexedDB, which is storage inside your browser, and the app offers to resume it. The drafts stay on your computer, so the files still never leave it.
- **Bulk clean-up.** Cleaning a converted book chapter by chapter was slow. The Tools tab does the same job for all chapters in one step.
- **Page markers on PDF import.** The conversion now removes lines with a page marker anywhere on a PDF page, not only in the margins, and joins the sentence that the marker interrupted. A bare number is removed only when it is part of a series of numbers, so that numbers in the content stay.
- **Markdown.** Import sanitizes raw HTML with DOMPurify, because the Markdown parser (marked) does not. The export uses turndown with its GitHub-style tables plugin, and I did not write my own converter.
- **Tables in the editor.** A chapter that I edited lost the layout of its tables. The editor now has table nodes with plain output, because the default output adds column widths and styles that the book never had. A table with a short row is completed before the editor loads it, because the editor's own repair adds the missing cells on the left and moves the values to the wrong column. `sup` and `sub` are kept too: without them `10<sup>6</sup>` became `106`.
- **The start page** scrolls with the scrollbar of the browser, and the tabs of the header no longer cover the buttons of the toolbar.

## How it is built

The app is Svelte 5 with TypeScript and Vite, without a framework for routing. It was about 3,900 lines (without the tests) at the first version. The EPUB container is read and written with JSZip. The deploy is a static site on Cloudflare Workers, with no Worker script, because there is no server work to do.

Some decisions that I would like to explain:

- **One model, all paths relative to the book.** The parser turns an EPUB into a `Book` object: chapters, files, metadata and index. All paths in it are relative to the folder of the OPF file. The writer always makes the same layout. A test that reads and writes a book found that the first version broke the paths of books whose OPF was in another folder.
- **XML first, then HTML.** A chapter is parsed as XML, and only if that fails does the app use the forgiving HTML parser. The HTML parser treats `<span/>` as an open tag and swallowed the text after it. The text then moved or disappeared, and I had no error to show.
- **The export checks its own work.** Each chapter is validated as XML before it is written. Text pasted from Word can have characters and tags that strict readers reject, so the app removes them first. File names with spaces or `%` are percent-encoded in the links, and the model keeps the plain names.
- **A warning, not a silent drop.** If the app cannot keep a file (it is outside the package, it is missing in the archive, or a page of the book is not XHTML), it shows the list in a banner.
- **The zip has no folder entries,** because some strict readers reject them.
- **Book content is untrusted.** The reader shows the book in a frame with `sandbox` and no scripts, and a content security policy that blocks every remote load. A book cannot call a server, and it cannot run code in the page.
- **The PDF code loads only when needed,** so a person who only edits EPUB files does not download it.

## PDF to EPUB

The conversion runs in the browser with pdf.js. It gets the lines and the paragraphs from the positions of the text. A heading is a line with a font at least 1.15 times larger than the body text, and bold and italic come from the font names. The chapters split at the top-level bookmarks of the PDF, or, if there are none, at the first level of heading that is used more than once. The images and the cover are kept.

I did not add OCR. A cloud OCR would upload your file, which is the thing that I want to avoid, and an OCR in the browser is slow and less accurate. A PDF with fewer than 10 characters a page on average is refused as a scan. Tables, lists, footnotes and links are not converted, and a page with columns can come out in the wrong order. Check the result in the reader before you save.

## Limits

- **Some things are lost when you save.** The app does not keep the attributes of `<body>` and `<html>`, the styles in the `<head>` of a chapter, extra authors, subjects and dates, the reading direction, fixed-layout settings and encryption data. Every CSS file is linked from every chapter. A file outside the package folder is skipped, with a warning.
- **An edited chapter can lose markup.** The editor keeps `class`, `id` and `style` on paragraphs, headings, quotes, lists and images, but it drops `div` and `span` elements that it does not know. A chapter that you do not touch is kept exactly as it was read.
- **An EPUB 2 book is saved as EPUB 3.**
- **The reader is horizontal and left to right.** A book with vertical text or right-to-left text can be read, but it is not laid out as printed.
- **I have not run EPUBCheck** on the exported files yet. The chapters are checked as XML, but that is not the same as a full validation. I also have to test the PDF import in Firefox and Safari.
- **Links to a removed chapter** are not detected yet.
- **The page loads Google Analytics** to count visits. The code never sends book data to it, and the files do not leave your computer.

The source repository is private for now, so I link only the app. If you try it with a book that breaks, tell me which one and what happened.
