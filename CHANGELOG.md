# Changelog

What changed in Oxru, newest first. It has no releases or tags, and the version in `Cargo.toml` has stayed at 0.1.0 since the start, so changes are grouped by month.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## 2026-09

### Added

- Docs: a Sponsor button (Buy Me a Coffee), a support section and a contributing section in the README; a contact email that pointed nowhere was fixed.

## 2026-08

### Added

- First version: a small, fast code editor written in Rust that opens as its own window, or inside your terminal with `--term`, with the same keys and mouse support either way.
- All of a project's terminals as tabs inside the editor, with a grid view to see them all at once.
- A file tree, a file picker, tabs, syntax highlighting, undo and redo, and reloading files that change on disk.
- Settings for font size, theme colour and terminal frame rate, with live memory and FPS in the status bar.
- A one-line install script that builds Oxru from source with Cargo.
