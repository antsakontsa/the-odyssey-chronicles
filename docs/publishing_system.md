# Publishing & Distribution System

This document covers where files live, how videos are published, cadence, short-form distribution, the YouTube production standard, owner approval, analytics, and the rollout roadmap. Universe canon lives in [`universe_bible.md`](universe_bible.md). Production craft and QA live in [`production_system.md`](production_system.md).

## Multi-Vertical Brand and Channel Architecture

The publishing system is designed for the full **The Odyssey Chronicles** network, not only the first Space series. The portfolio-level strategy is maintained in [long_term_vision.md](long_term_vision.md).

- **Master brand:** The Odyssey Chronicles represents the shared universe and the overall media network.
- **Vertical channels:** Each active content vertical has its own dedicated YouTube channel and its own Facebook, Instagram, and TikTok presence. Current planned verticals are Space, Earth, Prehistory, Oceans, and Human History; these are working labels until final public names are approved.
- **Umbrella profiles:** Official master-brand profiles represent the wider universe, introduce verticals, share cross-series events, and direct viewers to the relevant vertical channels. They should curate rather than duplicate every vertical post.
- **First active vertical:** Space, led by Nora and Pip. The network architecture and reusable operating model are designed now for the full portfolio; Space is the first vertical to activate and publish.
- **English-only:** All public-facing content, profile copy, captions, and community communication are in English for the international audience.
- **Consistent identity:** Every vertical has a distinct subject identity and audience proposition while retaining clear Odyssey master-brand endorsement. Names, logos, and exact handles must be checked and approved before public use; no availability or account creation is assumed.
- **Shared operating model:** Research, scripting, production QA, short-form repurposing, approval, publishing preparation, and analytics use one modular system, with subject-specific research, characters, visual environments, and continuity for each vertical.

## 3-pillar storage and media architecture

Storage is split across three connected pillars. GitHub's 100 MB file limit means large video files do not belong in this repository.

### GitHub (`antsakontsa/the-odyssey-chronicles`)

Source of truth for:

- Scripts
- The 3 docs: `universe_bible.md`, `production_system.md`, `publishing_system.md`
- Source lists
- Approved reference images
- YouTube video IDs
- Published URLs
- Production metadata
- Analytics logs

GitHub stores **no large video files**. Local copies of repository source files are not maintained.

**Standing update rule:** All canon, doc, script, schedule, and asset updates are pushed automatically to GitHub without waiting locally. Rendered videos go to Google Drive.

### Google Drive (`The Odyssey Chronicles/`)

Media vault for rendered videos, shorts, thumbnails, audio, and pre-publication review staging.

Exact folder structure:

```
The Odyssey Chronicles/
├── Videos/
│   ├── Episodes/          EP001.mp4, EP002.mp4, ...
│   ├── Shorts/            EP001_SHORT01.mp4, ...
│   └── Temporary/
└── Production/
    ├── Thumbnails/
    └── Audio/
```

- `The Odyssey Chronicles/Videos/Episodes/` — finished long episodes (`EP001.mp4`, `EP002.mp4`, ...)
- `The Odyssey Chronicles/Videos/Shorts/` — finished short-form videos (`EP001_SHORT01.mp4`, ...)
- `The Odyssey Chronicles/Videos/Temporary/` — working and review copies before publication
- `The Odyssey Chronicles/Production/Thumbnails/` — thumbnail files
- `The Odyssey Chronicles/Production/Audio/` — production audio files

### YouTube

Distribution platform for published videos. YouTube should not be assumed as the sole master backup if archival backups are needed later. The Google Drive vault holds the rendered media files.

## Production-to-publish media flow

1. Render the video in the temporary workspace.
2. Upload it to Google Drive.
3. The owner reviews and approves.
4. Upload to YouTube.
5. Verify YouTube processing is complete.
6. The temporary video file may then be removed.

A rendered video is never deleted from temporary storage until YouTube upload and processing are verified complete. See [`production_system.md`](production_system.md).

## Future 4-agent phased architecture

After Phases 1–2 of the rollout pass, a 4-agent architecture may be built with approval gates:

Showrunner / Izzy role → Science & Script → Scientific review → Production & QA → Production review → Publishing & Analytics → User Approval → YouTube.

This architecture is built only after Phases 1–2 pass. Until then, publishing stays semi-automated and owner-approved.

## Publishing cadence with quality gate

- **Target:** 2 long YouTube episodes per week.
- **Quality gate:** Cadence may scale to 2 long episodes/week only once the production pipeline reliably delivers 2 acceptable-quality episodes/week without quality degradation.
- Never optimize quantity over quality.

## Short-form clarification

Publish **4 distinct short-form pieces per week**. Each piece is exported or adapted into platform-specific versions for YouTube Shorts, TikTok, Instagram Reels, and Facebook Reels. This is not 16 separate concepts.

Each short-form piece works on its own and gives its own interesting fact. Where possible, it includes a YouTube Related Video link to the corresponding long episode. Short-form drops stay separate from long-form drops so they can discover new viewers and funnel them into full episodes.

## Testable US-Weighted Publishing Schedule & Analytics Optimization Loop

Anchor all schedules automatically to `America/New_York` (ET), with automatic DST handling, so Finnish/US seasonal shifts never break timing.

This is a **testable baseline schedule**, grounded in 2025–2026 vidIQ / Buffer / TrendReport studies. Refine it from real channel data via YouTube Studio (`Analytics -> Audience -> When your viewers are on YouTube`).

### Long-form episodes

2 per week, quality-gated — only when the pipeline reliably delivers acceptable quality:

- Saturday 12:00 ET (~19:00 Helsinki)
- Sunday 12:00 ET (~19:00 Helsinki)

### Short-form

4 per week, separate from long-form drops:

- Tuesday 18:00 ET (~01:00 next day Helsinki)
- Thursday 18:00 ET (~01:00 next day Helsinki)
- Friday 18:00 ET (~01:00 next day Helsinki)
- Saturday 18:00 ET (~01:00 next day Helsinki)

### Audience target

Target US viewers primarily while welcoming global English-speaking audiences (Canada, UK, Australia, Europe).

### Mandatory Publishing & Analytics tracking metrics

- US watch-time share
- Views by country
- RPM by country
- Average view duration (AVD)
- 24h and 48h launch performance by day/time
- Shorts-to-long-form viewer conversions

## 6-point YouTube production standard

Golden principle: every episode works on its own, rewards chronological viewers, teaches something new, advances the expedition, and gives the viewer a reason to stay for the answer and return for the next mission.

1. **Cold-open curiosity hook:** Begin with a 6–10 second visual and narrative hook drawn from the episode's real subject — a puzzle, strange observation, signal, surprising contrast, or compelling question. It must be scientifically honest and paid off within the episode.
2. **Previous-episode recap:** From episode 2 onward, follow the hook with a natural 15–25 second recap, delivered by Nora with a small visual reference. The hook comes first; it never replaces the recap.
3. **One continuous expedition:** Alternate naturally between ARK (home, labs, hangars, preparation and analysis), HELIOS (close observation, orbit, flybys and possible landings where plausible), and independent cinematic science visualizations. The viewer should feel the crew is travelling and living, not sitting in one cockpit for every episode.
4. **Pip's single mid-episode Easter egg:** One combined LIKE / SHARE / SUBSCRIBE / NOTIFICATIONS graphic, led by Pip's small fourth-wall glance and quiet two-note chirp. Nora continues her voiceover without acknowledging it. No separate spoken CTA at the opening or ending.
5. **Narrative ending:** Resolve the episode's central question and naturally tease the next destination or discovery. Do not add a separate spoken subscription request or a forced cliffhanger. No separate CTA end-screen staging.
6. **Natural length:** Aim for about 9–12 minutes when the story supports it; at least 8 minutes without filler. Use scene pacing, meaningful pauses and visual explanations rather than padding.

Indicative structure: 0:00–0:08 cold-open hook · 0:08–0:28 recap (episode 2 onward; omit the recap in Episode 001) · 0:28–1:15 mission/context setup · main investigation across ARK, HELIOS and independent cinematic science visualizations as appropriate · meaningful discovery/payoff · natural next-episode teaser.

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
Views by country:
US watch-time share:
RPM by country:
Average view duration (AVD):
Average percentage viewed:
Click-through rate (long videos):
Subscriber count:
Subscriber change:
24h launch performance:
48h launch performance:
Shorts-to-long-form viewer conversions:

Notes:
```

## 5-phase rollout roadmap

1. Visual production test from inside the ARK (Nora & Pip, living background, sound world, camera movement).
2. Character and vessel continuity check (Nora, Pip, ARK, HELIOS).
3. Brand founding (name, logo, emblems, visual identity; names are reserved early, with no publications until quality is proven).
4. First complete episode (Episode 1) and quality review before publication.
5. Automated short-form / social pipeline around Episode 1.

The first and only priority before expansion is getting the ARK's first production test technically and visually approved.


## Pip's Mid-Episode Easter Egg CTA & Measurement

Every long-form episode uses one combined, silent visual CTA in the middle portion of the episode, following the standard in `docs/production_system.md`.

- One graphic groups LIKE, SHARE, SUBSCRIBE, and NOTIFICATIONS (small bell icon) together. Use a restrained 3–4 second appearance and the established cyan/brass visual identity.
- Pip gives the recurring Easter egg: a brief glide into the edge of frame, a turn toward the viewer, and a quiet, playful two-note chirp. The graphic appears beside him in sync; he then returns to his task. His exact tiny movement can vary by episode.
- Nora's narration continues naturally without acknowledging or reacting to Pip. Pip uses electronic chirps only and never speaks. The chirp must not compete with the narration.
- No separate spoken CTA, no second CTA at the end, and no separate YouTube end-screen CTA staging. The episode ending remains a narrative conclusion and next-episode teaser.

### CTA analytics per long-form video

Add these fields to the publication log:
- Opening hook timestamp:
- Retention at 30 seconds:
- Retention at 60 seconds:
- Combined Pip CTA timestamp:
- Retention 30 seconds before CTA:
- Retention during CTA:
- Retention 30 seconds after CTA:
- Likes per 1,000 views:
- Shares per 1,000 views:
- Subscribers gained per 1,000 views:
- Notes on Pip's Easter egg variation and scene context:

Do not treat correlation as causation. Compare similar episodes and review trends across multiple uploads before changing the standard.
