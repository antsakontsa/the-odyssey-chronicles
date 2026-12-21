# The Odyssey Chronicles

*The Odyssey Chronicles* is a shared, science-grounded animated universe and international media network. Its first active content vertical is Space, led by Nora and Pip; the long-term plan includes dedicated connected verticals for Earth, Prehistory, Oceans, Human History, and future discovery areas.

## Series

- **Nora & Pip** — Nora is the human explorer and narrator. Pip is her floating camera-drone companion. They are the series' only speaking duo.
- **ARK** — The Mothership and home. A massive rotating ark that carries a living society: habitats, biodomes, seed vaults, research spaces, and the hangar where HELIOS is serviced and launched.
- **HELIOS** — The Exploration Vessel. Nora and Pip's small glass-domed scout craft, used for close study of planets, moons, and other destinations.

Canon, production craft, and publishing rules are split so a production-tool change never rewrites universe canon:

- [`docs/long_term_vision.md`](docs/long_term_vision.md) — long-range shared-universe, multi-vertical brand, channel network, production, and social strategy
- [`docs/universe_bible.md`](docs/universe_bible.md) — world, characters, ARK & HELIOS, continuity logs
- [`docs/production_system.md`](docs/production_system.md) — how episodes are made, scientific rigor, QA, temporary renders
- [`docs/publishing_system.md`](docs/publishing_system.md) — 3-pillar storage, cadence, short-form, approval, analytics

Episode 1's script is in [`episodes/ep01/script.md`](episodes/ep01/script.md). Full script drafts for Episodes 002–012 are stored under their respective `episodes/epXX/script.md` paths; planning outlines are retained alongside them.

The long-range, non-canonical episode roadmap and expandable research topic families are in [`docs/episode_roadmap.md`](docs/episode_roadmap.md). Episode-specific planning outlines are stored under each `episodes/epXX/` folder.

`antsakontsa/the-odyssey-chronicles` is the GitHub source of truth for scripts, docs, source lists, approved reference images, and published-video metadata. Local copies of those source files are not maintained.

## Repository layout

```
.
├── README.md
├── .gitignore
├── docs/
│   ├── long_term_vision.md
│   ├── universe_bible.md
│   ├── production_system.md
│   └── publishing_system.md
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
| `docs/long_term_vision.md` | Long-term brand, multi-vertical channel network, social strategy, and expansion plan |
| `docs/universe_bible.md` | Locked universe canon and Series/Universe Bible continuity |
| `docs/production_system.md` | Production craft, scientific rigor, QA, and temporary render handling |
| `docs/publishing_system.md` | Publishing, cadence, short-form distribution, and storage architecture |
| `episodes/` | Per-episode scripts and episode-specific notes |
| `assets/characters/` | Approved character reference sheets |
| `assets/vessels/` | Approved vessel reference sheets (ARK and HELIOS) |
| `assets/environments/` | Reusable environment references for future episodes |
| `assets/audio/` | Reusable audio references and sound-profile notes |
| `assets/scenes/` | Approved reusable scene references |
| `analytics/` | Per-publication analytics logs and published-video metadata |

## 3-pillar storage and media architecture

- **GitHub (`antsakontsa/the-odyssey-chronicles`)** is the source of truth for scripts, the 3 docs (`universe_bible.md`, `production_system.md`, `publishing_system.md`), source lists, approved reference images, YouTube video IDs, published URLs, production metadata, and analytics logs. Large video files are never stored here.
- **Google Drive (`The Odyssey Chronicles/`)** is the media vault for rendered videos, shorts, thumbnails, audio, and pre-publication review staging:
  - `The Odyssey Chronicles/Videos/Episodes/` (`EP001.mp4`, `EP002.mp4`, ...)
  - `The Odyssey Chronicles/Videos/Shorts/` (`EP001_SHORT01.mp4`, ...)
  - `The Odyssey Chronicles/Videos/Temporary/`
  - `The Odyssey Chronicles/Production/Thumbnails/`
  - `The Odyssey Chronicles/Production/Audio/`
- **YouTube** is the distribution platform for published videos.

Production-to-publish media flow:

1. Render the video in the temporary workspace.
2. Upload it to Google Drive.
3. The owner reviews and approves.
4. Upload to YouTube.
5. Verify YouTube processing is complete.
6. The temporary video file may then be removed.

Git ignores all video files (`*.mp4`, `*.mov`, `*.mkv`, `*.webm`, `*.avi`, `*.m4v`, and other video formats). Intermediate and temporary videos must not be committed.
