# Changes in this fork (Jarvis Frameroom)

This repository is a fork of [FilmCraft](https://github.com/storytold/filmcraft) by the ArtCraft
team, used under MIT OR Apache-2.0. As Apache-2.0 section 4(b) asks, this file records how files
were changed. Every change is in git history (`git log upstream/main..`).

## Rename to Frameroom

- The display name "FilmCraft" became "Frameroom" in the Rust sources (`apps/`, `crates/`):
  window and dialog text, messages, the Windows product information, comments and tests.
- Programs: `frameroom.exe` (the editor, from `apps/filmcraft`) and `frameroom-cli.exe` (the
  headless engine and MCP server, from `apps/filmcraft-cli`).
- Its own data, log and crash-report ids (`frameroom`), so it never shares settings with an
  installed FilmCraft.

Kept on purpose, so existing projects and tools keep working: crate names (`filmcraft-*`), the
project format id (`filmcraft.project`, `.fcproj` files), interchange metadata keys and the
`FILMCRAFT_*` environment variables.

Still says FilmCraft: one message that comes from the shared `craft-libs` library ("saved by a newer
version of FilmCraft"), shown only when opening a project saved by a newer version. It changes when
that library is forked too.

## Jarvis look

- `crates/ui-egui/src/jarvis_theme.json`: the Jarvis palette (near-black ink surfaces, cool blue
  accent, the same token names as the suite's Studio theme). Frameroom draws the Studio slot, its
  default Darkest look, with it (`appearance::jarvis_theme`, applied in `framework.rs`); the other
  looks are unchanged.

## Own links and updates

- Help, About and Home link to `github.com/Nikith5949/frameroom` (source, releases, issues) and to
  Jarvis, with one "Credits: ArtCraft" link to the upstream project.
- The header's Discord button and the Home screen's ArtCraft wordmark are removed.
- The updater (`UPDATE_APP` in `crates/ui-egui/src/lib.rs`) checks only `Nikith5949/frameroom`
  releases, as "Frameroom" by Jarvis (`ai.jarvis.frameroom`), so it can never replace the app with
  upstream FilmCraft.

## Voices, hints and icon

- Text to Speech's natural voices (`neural-voices`, Kokoro-82M, downloaded on first use) are in the
  default build, as in upstream's official builds.
- Pen, Rectangle, Ellipse and the Type tools say how to use them in the status bar.
- New app icon (`assets/app-icon/`, see `LICENSE.txt` there), also in the About dialog.

## Sharper text and icons

- Letters are hinted to whole pixels and start on whole pixels, so small text is not soft at 100% scaling (`crisp` in `crates/ui-egui/src/appearance.rs`).
- Icon lines have their full weight (`stroke.icon` in `sizes.json`).
- Dim labels are brighter in the dark theme.
