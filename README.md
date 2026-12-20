# The Odyssey Chronicles

*The Odyssey Chronicles* is a chronological, science-grounded animated space adventure series. Nora and Pip travel from their home aboard the ARK, exploring real worlds and cosmic phenomena in story order.

## Series

- **Nora & Pip** — Nora is the human explorer and narrator. Pip is her floating camera-drone companion. They are the series' only speaking duo.
- **ARK** — The Mothership and home. A massive rotating ark that carries a living society: habitats, biodomes, seed vaults, research spaces, and the hangar where HELIOS is serviced and launched.
- **HELIOS** — The Exploration Vessel. Nora and Pip's small glass-domed scout craft, used for close study of planets, moons, and other destinations.

The production rules, canon, and continuity live in [`docs/production_bible.md`](docs/production_bible.md). Episode 1's script is in [`episodes/ep01/script.md`](episodes/ep01/script.md).

## Repository layout

```
.
├── README.md
├── .gitignore
├── docs/
│   └── production_bible.md
├── episodes/
│   └── ep01/
│       └── script.md
├── assets/
│   ├── characters/
│   │   └── character_sheet_v2.jpg
│   ├── vessels/
│   │   ├── ark_mothership_sheet.jpg
│   │   └── helios_exploration_vessel_sheet.jpg
│   ├── environments/
│   ├── audio/
│   └── scenes/
└── analytics/
```

| Path | Purpose |
| --- | --- |
| `docs/` | Production bible, series continuity, and related production notes |
| `episodes/` | Per-episode scripts and episode-specific notes |
| `assets/characters/` | Approved character reference sheets |
| `assets/vessels/` | Approved vessel reference sheets (ARK and HELIOS) |
| `assets/environments/` | Reusable environment references for future episodes |
| `assets/audio/` | Reusable audio references and sound-profile notes |
| `assets/scenes/` | Approved reusable scene references |
| `analytics/` | Per-publication analytics logs |

## Video storage policy

Finished videos are **never** stored in this GitHub repository.

Videos are published only on YouTube. Local and temporary video files are deleted after publication. Git ignores all video files (`*.mp4`, `*.mov`, `*.mkv`, `*.webm`, `*.avi`, `*.m4v`) so they cannot be committed here.

This repository holds notes, the production bible, scripts, source lists, approved reference images, reusable production assets, and analytics logs.
