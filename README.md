# Jarvis Frameroom

Jarvis Frameroom is the video editor with motion graphics of **[Jarvis](https://github.com/Nikith5949/jarvis-desktop-app)**: a
standalone desktop app that Jarvis, Jarvis Code and Claude Code can drive through MCP and skills.

- **What it does:** Non-linear video editing (timeline, trims, colour, audio, titles, captions, export), with EffectCraft's motion graphics (compositions, animated text, shapes, keyframes, expressions) to be merged in.
- **Project files:** `.frame` (it also opens FilmCraft projects).
- **Theme:** matches the Jarvis interface.

## Status

This repository is a fork of **[FilmCraft](https://github.com/storytold/filmcraft)**, renamed and being
adapted for Jarvis. Until the rename lands in the code, the programs it builds are still called
`filmcraft` and `filmcraft-cli`. Work in progress:

1. Branding module: one place for the name, icons, file extension, data folders and
   environment variables, then the rename of everything users see.
2. Jarvis theme for the editor interface.
3. Jarvis features (presets, looks, edit styles, agent tools) in new crates, so updates from
   upstream keep merging cleanly.

The plan lives in Jarvis's [docs/media-suite-plan.md](https://github.com/Nikith5949/jarvis-desktop-app/blob/main/docs/media-suite-plan.md).

## Credits and licence

Based on **FilmCraft** by the ArtCraft team and contributors, used under the MIT or Apache-2.0
licence (at your option); see [LICENSE-MIT](LICENSE-MIT), [LICENSE-APACHE](LICENSE-APACHE) and
[NOTICE](NOTICE). Files changed in this fork say so. Jarvis Frameroom is not affiliated with or endorsed by
ArtCraft; the ArtCraft and FilmCraft names and logos belong to their owners and are not used for this
app. The original README is kept in [docs/UPSTREAM-README.md](docs/UPSTREAM-README.md).
