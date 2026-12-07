# brand/

Reusable brand material for every video in this workspace: logos and marks, licensed fonts,
brand music or stingers, colour tokens, a one-page brand sheet.

Nothing here is read by a render directly. When a project needs a file, copy it into that
project's `assets/` (render paths are always relative to the project, `assets/...`, never a
leading `/` or a path outside the project).

Suggested layout as it fills up:

```
brand/
├── logos/       svg/png marks, app icons
├── fonts/       licensed .woff2 files
├── audio/       stingers, brand track
└── BRAND.md     colours, type, do/don't notes
```
