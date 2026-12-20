# Publishing & Distribution System

This document covers where files live, how videos are published, cadence, short-form distribution, the YouTube production standard, owner approval, analytics, and the rollout roadmap. Universe canon lives in [`universe_bible.md`](universe_bible.md). Production craft and QA live in [`production_system.md`](production_system.md).

## Video and metadata storage architecture

GitHub's 100 MB file limit means large video files do not belong in this repository.

**GitHub stores ONLY:**

- Production source files
- Scripts
- Bibles
- Sources
- Reference images and assets
- Published video metadata: YouTube video ID, published URL, production metadata, and analytics logs

GitHub **never** stores large video files.

**YouTube hosts published videos.** YouTube should not be assumed as the sole master backup if archival backups are needed later.

**Temporary render storage** holds videos only until YouTube upload and processing are verified complete. A rendered video is never deleted from temporary storage until that verification is done. See the temporary render storage rule in [`production_system.md`](production_system.md).

`antsakontsa/the-odyssey-chronicles` is the single source of truth for repository content. Local copies of source files are not maintained.

## Publishing cadence with quality gate

- **Target:** 2 long YouTube episodes per week.
- **Quality gate:** Cadence may scale to 2 long episodes/week only once the production pipeline reliably delivers 2 acceptable-quality episodes/week without quality degradation.
- Never optimize quantity over quality.

## Short-form clarification

Publish **3–5 distinct short-form pieces per week**. Each piece is exported or adapted into platform-specific versions for YouTube Shorts, TikTok, and Instagram Reels. This is not 9–15 separate concepts.

Each short-form piece works on its own and gives its own interesting fact. Where possible, it includes a YouTube Related Video link to the corresponding long episode.

## 6-point YouTube production standard

Golden principle: every episode works on its own, but rewards chronological viewers; it teaches something new, advances the story, and leaves one reason to watch the next episode.

1. A 15–25 second story recap at the start (from episode 2 onward), as part of the dialogue, plus a small visual reference.
2. A hook for the next episode + `NEXT EPISODE:` on-screen text + end screen in the last 5–20 seconds.
3. Three navigation points: start (reference to the previous episode), midpoint (story reference + card), end (teaser + end screen); chronological playlists.
4. Natural length of about 9–12 minutes, at least 8 minutes when the content supports it; no filler; ad slots only at natural points.
5. The channel name appears diegetically in the universe (ARK insignia, HELIOS startup logo, mention in dialogue, end titles).
6. Standard episode structure (indicative): 0:00–0:25 recap · 0:25–1:00 hook · 1:00–2:00 transition · 2:00–7:30 science content · 7:30–9:00 deeper observation · 9:00–10:00 story progress · last 20 seconds teaser + end screen.

## Semi-automated owner-approved publishing

Izzy prepares the finished video, title, description, hashtags, thumbnail, and proposed publish time. Antti reviews and approves before any public publication. No complex API integrations at the start.

## Analytics log template

A mandatory analytics log is kept for every publication. YouTube recommendations are based on several viewer-specific signals; no single metric guarantees visibility.

Copy this template into `analytics/` for each publication:

```
Publication:
Platform:
YouTube video ID:
Published URL:
Publish date/time:
Format: long episode | short-form piece
Related long episode (if short-form):

Views:
Average view duration (AVD):
Average percentage viewed:
Click-through rate (long videos):
Subscriber count:
Subscriber change:
Shorts-to-long-video transitions (when available):

Notes:
```

## 5-phase rollout roadmap

1. Visual production test from inside the ARK (Nora & Pip, living background, sound world, camera movement).
2. Character and vessel continuity check (Nora, Pip, ARK, HELIOS).
3. Brand founding (name, logo, emblems, visual identity; names are reserved early, with no publications until quality is proven).
4. First complete episode (Episode 1) and quality review before publication.
5. Automated short-form / social pipeline around Episode 1.

The first and only priority before expansion is getting the ARK's first production test technically and visually approved.
