# my-first-video

A workspace for HyperFrames videos: HTML/CSS/GSAP compositions that render to MP4.
Each video is its own self-contained HyperFrames project in its own folder.

## Videos

| Project | What it is | Format | Status |
| --- | --- | --- | --- |
| [`spare-ad/`](spare-ad/) | 20 s ad for "spare", a student budgeting app: rent-day hook, three features, Download free | 1080x1920, 30 fps | Built, checked, rendered (`out.mp4`, local only) |

Rendered files (`*.mp4`) are gitignored; the project source is committed. To keep a render in
git, force-add it or publish it as a GitHub Release.

## Structure

```
.
├── .agents/skills/      HyperFrames skill pack (installed once)
├── .media/              shared media cache (gitignored)
├── brand/               reusable brand assets, copied into a project's assets/ when needed
├── spare-ad/            one folder per video = one HyperFrames project
└── README.md
```

Every project folder has its own `index.html` (root composition), `compositions/` (scenes),
`assets/` (media it renders), `hyperframes.json`, `meta.json` and a `package.json` pinning its
CLI version. Projects never share files at render time.

## Workflow

### New video

1. Scaffold a fresh folder: `npx hyperframes init <name> --skip-skills --skill=hyperframes --resolution portrait --non-interactive`
2. Build and iterate in that folder.
3. Check: `npx hyperframes check --json` until clean.
4. Review: `npx hyperframes open <name>` (desktop app, no browser preview).
5. Render only on request: `npx hyperframes render --quality delivery -o out.mp4`.

### Edit an existing video

1. `npx hyperframes open <name>` for review.
2. After edits made in the app, run `npx hyperframes catch-up` before the next change.
3. Check, review, commit. Git is the version history - don't duplicate folders.

## Preferences

Standing rules live in HyperFrames memory (`~/.hyperframes/memory.json`, machine-wide) and in
each project's `AGENTS.md` (project-specific):

- open projects in the HyperFrames desktop app, never the browser preview;
- never render unless explicitly asked.
