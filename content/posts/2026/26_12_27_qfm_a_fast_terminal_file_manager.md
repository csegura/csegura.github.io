+++
title = 'qfm: A Small, Fast File Manager for the Terminal'
date = 2026-12-27
tags = ['qfm', 'rust', 'terminal', 'tui', 'linux', 'wsl']
image = "/images/qfm/screenshot.svg"
description = "qfm is a terminal file manager written in Rust: fuzzy filter, preview, git marks, search inside files, safe copy, move and trash, and a shell that follows you to the folder you leave."
lastmod = 2026-12-30
draft = false
+++

I have released **qfm**, a terminal file manager written in Rust. You type to filter the list, you look at the preview, and you press Enter. When you leave, your shell can follow you to the folder that you were in. It is under the MIT license, and the source and the releases are on [GitHub](https://github.com/csegura/qfm).

![qfm with a filtered file list, a marked file and a preview.](/images/qfm/screenshot.svg)

I used a small shell function built on fzf. It was fast, but it could not mark files, show git state, search inside files or copy safely. I wanted all of these without the weight of a big file manager. qfm is about 6,400 lines of Rust.

## What it does

- **Fuzzy filter** as you type. `.log` also finds `notes.long-page.txt`, and `.log$` matches the end of the name.
- **Preview** of text files with syntax highlighting, of folders with the colors of your `LS_COLORS`, and of images (Sixel, Kitty or iTerm2 when the terminal has one, block characters if not).
- **Recursive lists** of all files or all folders, and **search inside files** with `rg`. A result opens your editor at its line.
- **Git marks** (`M`, `A`, `D`, `?`, `U`) and the current branch.
- **File operations:** new file or folder, rename, copy, move and trash. You can mark several items with Tab and work on them together.
- **Jump** to the folders that zoxide knows, and add up the size of a folder.
- **Keys you can change** in a plain file: `qfm --print-keys > ~/.config/qfm/keys.conf`, then remove the `#` of a line and edit it.
- **`cd` on exit.** A program cannot change the folder of its parent shell, so Ctrl+X writes the folder to a file, and a small function (`fm`) reads it and runs `cd`.

Search inside files with `Ctrl+G`: the list shows each match with its line, and the preview shows the file.

![Content search for "todo": three matches in three files, and the preview of the selected one.](/images/qfm/search.svg)

The list follows changes on disk, and the sort order, the view and the cursor position of the last 500 folders stay between sessions.

## Rules that protect your files

A file manager that deletes or replaces by mistake is worse than none. These are the rules in the code. The picture shows the question of the permission fix for a script with mode `777`:

![The permission fix asks first, and shows the change: 777 to 755.](/images/qfm/perms.svg)


- **Nothing is replaced.** A copy whose name exists becomes `name (2).txt`. A move or a rename that would replace something stops with a message.
- **A copy gets its final name only when it is complete.** If you cancel or it fails, the part is removed.
- **Delete goes to the trash** of the drive, and never removes for good. If a drive cannot have a trash, qfm says so and deletes nothing.
- **A move to another drive copies first,** and then puts the original in the trash. My first version deleted the original, and that lost files that were added during the copy.
- **The permission fix only removes bits.** Files that come from Windows look executable (`777`). Alt+M shows what it would change, and it waits for `y`. Folders, scripts that start with `#!` and Linux programs go to `755`, and other files go to `644`. A `640` file stays `640`: an earlier idea with one fixed target made a `640` secret readable by everyone. The code checks the mode and the path again before each `chmod`, because a file can change while the question is open.
- **Questions that do not fit on the screen are refused,** because nobody can answer a question that they cannot read.

## Problems that I solved

Most of the work was not in the screen. Some of the decisions that I recorded:

- **Windows drives are slow.** I use WSL, and a file on `/mnt/c` or `/mnt/e` takes about 3 ms to read. A folder of 5,000 files blocked the screen for 16 seconds. qfm now reads the details of the files once, 16 at a time. The folder preview first ran `ls`, and `ls --color` took 7 seconds for a large folder and delayed every later preview. qfm now builds that preview itself, from the names only.
- **inotify does not see Windows changes on `/mnt`.** For this reason the list reads the folder again every 2 seconds (less often in slow folders).
- **The terminal can close under you.** The library that reads the keys can loop for ever after a hangup. A small module ends the process when the terminal is gone.
- **Terminals send some keys as other keys.** `ctrl+alt+m` arrived as Enter, and it ran the wrong action. qfm now refuses key names that a terminal cannot send. Enter, Esc and Backspace cannot be changed, so a wrong file cannot leave a question without an answer.
- **Late results must not win.** Every job on a background thread (preview, walk, git, `rg`) carries a number, and a result for an old job is dropped. A late `git` error once replaced the message of the editor.
- **Small dependencies are a risk too.** I wrote the trash code and did not use the `trash` crate, because that crate is not maintained. I replaced `chrono` with `jiff` for the same reason (advisory RUSTSEC-2026-0543). The key file is a plain `action = key` list and not TOML, to avoid a dependency for one list.

## Install

There is a Debian package for amd64 and arm64. It holds a static binary (built for musl), so it does not need a recent glibc:

```
deb=qfm_0.2.1_$(dpkg --print-architecture).deb
base=https://github.com/csegura/qfm/releases/download/v0.2.1
curl -fL -O $base/$deb -O $base/$deb.sha256
sha256sum -c $deb.sha256
sudo apt install ./$deb
echo '. /usr/share/qfm/qfm.sh' >> ~/.zshrc
```

The last line adds the `fm` function. You can also build it from source with `make install`. The CI builds and tests the packages on both architectures, and tests the packaged binary, because that is the one that people install.

Press `?` inside qfm to see all keys:

![The key popup of qfm, with the keys grouped by what they do.](/images/qfm/help.svg)

The screenshots in this post come from the real program, on a demo folder.

It needs Linux or WSL. Some features use other programs when they exist: `git`, `rg`, `bat`, `zoxide`, and `code` for VS Code.

## Coming next: other programs for some files

A file manager cannot show every kind of file. I am adding `view` lines to `keys.conf`, so that Enter opens some extensions in another program and qfm comes back when you close it:

```text
view csv tsv xlsx docx = qv
view db sqlite sqlite3 = qsql
```

Ctrl+E still opens the editor, and a content search result still opens the editor at its line. The first line uses [qv]({{< ref "26_12_28_qv_view_and_edit_documents_and_spreadsheets.md" >}}), my viewer for documents and spreadsheets. This is not in release 0.2.1 yet.

## What is not done

I have not tried Ctrl+O (open with the default Windows application), Ctrl+Y (copy the path) and Alt+C (open VS Code) with every real Windows program. They use `explorer.exe` and `clip.exe`, and the tests use stand-ins. It needs Linux or WSL. It is version 0.2.1, so tell me what breaks.

I took the palette, the fuzzy filter, the `rg` search and the hangup handling of qfm for my other new program, [qv]({{< ref "26_12_28_qv_view_and_edit_documents_and_spreadsheets.md" >}}), a viewer and editor for documents and spreadsheets.
