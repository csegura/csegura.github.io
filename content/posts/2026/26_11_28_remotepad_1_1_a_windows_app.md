+++
title = 'RemotePad 1.1: A Windows App to Draw on Any Screen from a Tablet'
date = 2026-11-28
tags = ['remotepad', 'c++', 'windows', 'linux', 'x11', 'tablet']
image = "/images/remotepad/gui-qr.png"
description = "RemotePad 1.1 adds a Windows application with a window and monitor picker, a QR code for the tablet, a tray icon and an installer. It still draws on any window from a tablet browser."
draft = false
+++

I have released **RemotePad** 1.1.0. RemotePad lets you draw over an application window of your computer from the browser of a tablet or a phone on the same network. The first version of 2023 was an experiment for Linux. It is now a C++20 program for Linux (X11) and Windows, and this release adds a Windows application with a window, so that you do not need a terminal.

The source is on [GitHub](https://github.com/csegura/remotepad), under the MIT license.

## What RemotePad does

The program shows a screenshot of the target window on the tablet. You draw on it with a finger or a pen, and the strokes appear on the real window of the computer, on a transparent layer above it. The application below keeps working: you can still click and type in it while the drawing is visible. This is useful for a lesson, a talk or a review, where you want to circle a part of the screen from the other side of the room.

Everything is in one binary. The web page for the tablet is embedded in the program, so there is nothing to install on the tablet. You open `http://<ip of the computer>:50005` in any browser.

## The Windows application

Before 1.1, you started RemotePad with `remotepad.exe` in a console. Now there is also `remotepad-gui.exe`, a normal window with the same engine inside:

![The RemotePad window on Windows, stopped. The target list, the preview and the Start button are visible.](/images/remotepad/gui-windows.png)

- **Pick the target.** The list shows the open windows and the screens (**Full screen - Monitor N**). The buttons above the list show only the windows of one monitor. **Choose by click** selects the window under the mouse, and ESC cancels.
- **See what you pick.** A live thumbnail of the selected window or screen helps you to avoid the wrong one.
- **Start and stop.** Set the port (the default is 50005) and press **Start**.
- **Open it from the tablet with a QR code.** While the session runs, the window shows the address and a QR code. Scan it with the tablet, or press **Copy** to get the address.

![The same window while a session runs, with the QR code for the tablet.](/images/remotepad/gui-qr.png)

- **Clear drawings.** The new button removes the strokes from the computer and from every connected tablet. It does the same as the hotkey `CTRL+SHIFT+,`, and it is enabled only while a session runs.
- **Clean exit.** When you stop the session or close the application, the drawings and the overlay are removed. Nothing stays on the screen.
- **Tray icon.** Closing the window keeps the session running in the notification area. The tray menu shows the window, stops the session or quits.
- **One instance.** If you start it again, the existing window comes to the front.
- **English and Spanish.** The interface follows the display language of Windows. The screenshots above are in Spanish.

The look follows Windows 11: rounded cards, the accent colour of the system, and a light or dark theme that follows the system. The program also has a new logo, drawn as vector art, from 16 to 256 pixels.

## Choose a whole monitor

Until now, the target was a window. In 1.1 the target can also be a whole monitor. The overlay and the capture then cover a screen rectangle. This is the simple choice when you present on one screen and switch between several applications.

## An installer

`tools\release.ps1` packs both programs in a zip file. With the option `-Installer` it also builds `RemotePad-Setup-<version>.exe` with [Inno Setup 6](https://jrsoftware.org/isinfo.php). The shortcuts that the installer creates use `Documents\RemotePad` as the working folder, and the screenshots that you take from the tablet are saved there.

## Inside the change

Some decisions behind this release:

- **One engine for two programs.** The code of the session moved into a static library, `remotepad_core`. The console program and the window program both link it, and the console program behaves as before.
- **The session runs inside the GUI process.** The old way started a second process with `--run` and stopped it with a named event. The window now runs the session in its own process, and `WebServer::isReady()` lets it wait until the port is open before it stops. For this reason you must not run `remotepad.exe` and the window on the same port at the same time.
- **Actions from other threads go through a queue.** `WinOverlay::requestAction` queues an action, so the thread of the window never touches the overlay directly.
- **Error codes, not text.** `Session::start` returns codes, and the strings for English and Spanish live in one place (`src/gui/strings.*`).
- **QR codes** come from the generator of Nayuki (MIT license), which is in the repository as source.

## What stays the same

The tablet page has the same buttons: refresh, three colours and a colour picker, three brush sizes, a pen-only switch that ignores the palm, undo, clear (tap twice to confirm), screenshot, full screen and end. The hotkeys are `CTRL+SHIFT+,` to clear and `CTRL+SHIFT+Q` to quit. The Linux version is unchanged: it needs X11 (sorry, Wayland), and it has the optional `--preview` window that OBS can capture.

## Try it

On Windows, build it with Visual Studio 2022 (`cmake --preset vs2022-x64`, then `cmake --build --preset vs2022-x64-release`). This gives `remotepad.exe` and `remotepad-gui.exe`. On Linux, run `make`. The readme has the details, a VS Code shortcut to start RemotePad on the current window, and the full list of options. I wrote the first post about this project in [2023]({{< ref "23_07_16_remotepad.md" >}}); tell me what you miss.
