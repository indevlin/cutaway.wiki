# Cutaway

[![Release](https://img.shields.io/github/v/release/indevlin/cutaway?style=flat-square)](https://github.com/indevlin/cutaway/releases)
[![Platform](https://img.shields.io/badge/platform-Linux%20%7C%20Windows%20%7C%20macOS-blue?style=flat-square)](Getting-started)
[![License](https://img.shields.io/github/license/indevlin/cutaway?style=flat-square)](https://github.com/indevlin/cutaway/blob/main/LICENSE)
[![Discord](https://img.shields.io/badge/Discord-Indevlin-5865F2?style=flat-square)](https://discord.indevlin.com)

Makes films from still pictures. A scene is one text file: which picture,
where the camera looks, and who says what, filled in as a form in the window or
written by hand. Cutaway works out the timing, moves
the camera, cuts between angles, speaks the lines in each character's own
voice, adds captions and sound, and writes an .mp4 ready to upload.

![Part of a scene made from three drawings](https://raw.githubusercontent.com/indevlin/cutaway/main/docs/images/scene.gif)

- The camera moves; the people don't have to. Pushes, pans, tilts, held-camera
  drift, and people lifted off their background so the two shift apart.
- Conversations cut themselves: to whoever speaks, away during a long line,
  never back to the angle already showing.
- Every character has one saved voice, made on your own computer. Each new line
  is compared with it and tried again if it strays.
- Voices are invented from a description by a choice of models, or cast from recordings of
  people who agreed to it, and compared so that no two are mixed up.
- Without voices it still works: captions are timed to be read.
- One scene can be several films: a YouTube video, a Short, a Reel, a square post,
  each with its own framing where it needs one.
- A window where every setting is a field with what it can be, a terminal
  interface, and commands.
- Only what changed is drawn again.

![The window, with a scene's preview](https://raw.githubusercontent.com/indevlin/cutaway/main/docs/images/window.png)

| | |
|---|---|
| ![Framing a picture by eye](https://raw.githubusercontent.com/indevlin/cutaway/main/docs/images/framing.png) | ![Every cut on one sheet](https://raw.githubusercontent.com/indevlin/cutaway/main/docs/images/storyboard.png) |
| ![A neon title card](https://raw.githubusercontent.com/indevlin/cutaway/main/docs/images/cards.png) | ![The terminal interface](https://raw.githubusercontent.com/indevlin/cutaway/main/docs/images/terminal.png) |

## Install

Cutaway needs [ffmpeg](https://ffmpeg.org/download.html). Download the archive for Linux,
Windows or macOS from the [releases page](https://github.com/indevlin/cutaway/releases),
unpack it, and run `cutaway`. With nothing after it, it opens the window.
[Getting started](Getting-started) has the details for each system.

Character voices need a speech model and an NVIDIA GPU as well:
[docs/voices.md](Character-voices).

## A first scene

```sh
cutaway config set root ~/cutaway
cutaway new dockside/ds0001 'The night shift'
cp PICTURES ~/cutaway/projects/dockside/scenes/ds0001/shots/
cutaway frame ds0001              # click on shots to make views
$EDITOR ~/cutaway/projects/dockside/scenes/ds0001/scene.yaml
cutaway board ds0001              # every cut on one sheet
cutaway speak ds0001              # generate the lines
cutaway render ds0001 --draft     # half size, quickly
cutaway render ds0001             # render/ds0001.mp4, with captions and a transcript
```

Or do all of it in the window. [From nothing to a finished film](From-nothing-to-a-finished-film) goes
through a whole one.

## Where things are

```
~/cutaway/                        the root: your work
  voices/                         voices any project can use
  projects/PROJECT/
    project.yaml
    global/                       characters/  voices/  shots/  styles/  templates/
    resources/                    fonts/  art/  docs/
    scenes/SCENE/
      scene.yaml  shots/  lines/
      render/                     the finished film

~/.local/share/cutaway/           the application's own files
  config.yaml  voice/  voice-voxcpm/  models/
  cache/                          everything that can be made again
```

## Made with Cutaway

- **Kumo Crew**, a comic series in ongoing development. Its films are on
  [YouTube](https://www.youtube.com/@KumoCrewTales), and its episodes on
  [kumocrew.org](https://kumocrew.org).

## Documentation

Start at [docs/index.md](Contents). The same pages are in the window's Help
menu, under `?` in the terminal interface, in `cutaway help`, and on the
[wiki](https://github.com/indevlin/cutaway/wiki).

## Building and testing

```sh
git clone --recurse-submodules https://github.com/indevlin/cutaway.git
cd cutaway
scripts/build.sh --deps       # one binary, in dist/
python3 -m pytest
```

On Windows, `scripts\build.ps1 -Deps`. The options, and how releases are made, are in
[docs/building.md](Building-it). The speech model is stood in for by tests/stubs, so
the tests need no GPU.

## Questions and bugs

Bugs and ideas go in [GitHub issues](https://github.com/indevlin/cutaway/issues/new/choose); questions are welcome on the
Indevlin Discord, **[discord.indevlin.com](https://discord.indevlin.com)**, or by email to
support@indevlin.com. Run it with `--debug` to get a log to attach: it leaves out passwords,
tokens and keys. See [CONTRIBUTING.md](https://github.com/indevlin/cutaway/blob/main/CONTRIBUTING.md) and [docs/problems.md](Problems-and-bug-reports).

## License

Cutaway is open source, under the [MIT License](https://github.com/indevlin/cutaway/blob/main/LICENSE). What it's built on keeps its own
licenses, listed in [THIRD-PARTY-NOTICES.md](https://github.com/indevlin/cutaway/blob/main/THIRD-PARTY-NOTICES.md).
It comes with no warranty and no liability: see [DISCLAIMER](https://github.com/indevlin/cutaway/blob/main/DISCLAIMER).
