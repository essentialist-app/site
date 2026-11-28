+++
title = 'Essentialist — Plain-Text Markdown Flashcards with FSRS'
description = 'Local-first spaced repetition flashcards in plain Markdown, powered by FSRS. Free, open-source apps for Linux, macOS, Windows, Android, and terminal.'
date = 2026-06-06T00:00:00Z
+++

<div class="hero">

# Spaced repetition in plain Markdown.

<p class="hero-sub">Local-first flashcards powered by FSRS. Write cards in any editor. Review on desktop, Android, or terminal.</p>

<div class="hero-actions">
  <a class="hero-btn hero-btn-primary" href="#download">Download Essentialist</a>
  <a class="hero-btn hero-btn-secondary" href="https://github.com/essentialist-app/essentialist">View Source on GitHub</a>
</div>

<p class="hero-trust">MIT Licensed · Zero Telemetry · Works Offline · Go + Fyne + TUI</p>

</div>

{{< themeImage light="./question.png" dark="./question-dark.png" alt="Essentialist desktop app showing a Markdown flashcard" >}}

## Why Essentialist

- **Plain-text longevity**: Store every deck as a standard `.md` file. Organize folders with Git, Syncthing, or any file manager.
- **FSRS scheduling**: Schedule reviews with the [Free Spaced Repetition Scheduler (FSRS)](https://github.com/open-spaced-repetition/fsrs4anki) via `go-fsrs`.
- **Pure-Go LaTeX math**: Render inline (`$...$`) and block (`$$...$$`) math expressions offline with no external LaTeX installation.
- **Complete privacy**: Essentialist makes zero network requests. Your notes and review history stay on your device.
- **Keyboard-driven**: Review cards quickly with `1–4` FSRS rating keys and light or dark themes.

## Markdown Card Syntax {#syntax}

Each deck is a plain-text [Markdown](https://en.wikipedia.org/wiki/Markdown) file (for example, `sample.md`). Put as many decks as you want in the same directory.

Each card starts with a level-2 heading (`##`) for the question. Everything below it until the next `##` heading is the answer. Essentialist stores your review progress in a hidden sidecar file (`<dir>/.<deck>.db`, such as `.sample.md.db`), keeping your Markdown notes clean.

```markdown
## What format stores Essentialist decks?

Questions and answers live in plain **Markdown** files.

## Which Markdown elements work?

- Lists and nested bullets
- **Bold**, *italic*, and tables
- Emojis like :rocket:

## What is Euler's identity?

$$
e^{i\pi} + 1 = 0
$$

Inline expressions such as $\pi = \frac{c}{d}$ also render directly.
```

> **Note**: LaTeX math rendering runs in pure Go. Complex LaTeX environments and embedded images are not yet supported.

## Flashdown Terminal UI {#flashdown}

Prefer the command line? **Flashdown** is the companion Terminal User Interface (TUI) built on the same Go and FSRS core. It reads the exact same `.md` decks and `.db` sidecar files.

Install Flashdown with Go:

```shell
go install github.com/essentialist-app/essentialist/cmd/flashdown@latest
```

Run a review session:

```shell
flashdown [-a] [-n <number of cards>] <deck_file> [<deck_file> ...]
```

![Flashdown terminal user interface showing a flashcard review](./flashdown-screenshot.png)

## Download {#download}

Get the latest prebuilt release from [GitHub Releases](https://github.com/essentialist-app/essentialist/releases/latest):

| Platform | Package | Notes |
| :--- | :--- | :--- |
| **Linux** | `essentialist.flatpak` / `essentialist-linux` | Flatpak bundle (Wayland + X11) or standalone amd64 binary |
| **macOS** | `Essentialist.dmg` | Drag-and-drop macOS application bundle |
| **Windows** | `essentialist.exe` | Standalone x64 executable |
| **Android** | `Essentialist.apk` | Sideloadable APK; import decks from local storage |
| **Terminal (TUI)** | `flashdown` | `go install github.com/essentialist-app/essentialist/cmd/flashdown@latest` |

## Contributing & Issues

Essentialist is free, open-source software under the MIT license. Report bugs or request features on [GitHub Issues](https://github.com/essentialist-app/essentialist/issues).
