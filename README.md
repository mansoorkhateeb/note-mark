<div align="center">

# 📝 NoteMark

### A minimal, distraction-free Markdown notes app for the desktop.

[![Electron](https://img.shields.io/badge/Electron-28-47848F?style=for-the-badge&logo=electron&logoColor=white)](https://www.electronjs.org/)
[![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)

**Status: work in progress.** The editor and UI work; notes are not saved to disk yet.

</div>

---

## About

NoteMark is a lightweight note-taking app built with Electron, React and TypeScript. It has a
frameless, draggable window, a sidebar of notes with last-edited times, and a rich **Markdown
editor** (MDXEditor) that renders formatting as you type.

## Features

- ✍️ **Live Markdown editing**: headings, lists, quotes and Markdown shortcuts, rendered as you type
- 🗂️ **Notes sidebar** with previews and "last edited" times
- ➕🗑️ **New and delete note** buttons
- 🪟 **Frameless window** with a custom draggable top bar, a floating note title and macOS vibrancy
- 🧠 State managed with **Jotai** atoms

### Roadmap

- [ ] Read and write notes as `.md` files in a user folder (main-process IPC)
- [ ] Autosave
- [ ] Search
- [ ] Packaged releases for Windows, macOS and Linux

## Tech stack

Electron 28 · electron-vite · React 18 · TypeScript · Tailwind CSS · MDXEditor · Jotai · electron-builder

## Getting started

```bash
git clone https://github.com/mansoorkhateeb/note-mark.git
cd note-mark
npm install
npm run dev            # start in development mode
```

Build an installer:

```bash
npm run build:win      # or build:mac / build:linux
```

## Project structure

```
src/
├── main/              # Electron main process (window creation)
├── preload/           # context bridge
├── renderer/src/
│   ├── components/    # AppLayout, MarkdownEditor, NotePreviewList, buttons...
│   ├── store/         # Jotai atoms (+ mock notes for now)
│   └── hooks/, utils/
└── shared/            # types shared by main and renderer
```

## License

[MIT](LICENSE)
