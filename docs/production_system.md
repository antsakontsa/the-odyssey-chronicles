# Production System

This document covers how episodes are made: directing style, narrative modes, performance, sound and audio mix rules, picture quality, scientific presentation, operational guardrails, QA, and temporary render handling. Universe canon lives in [`universe_bible.md`](universe_bible.md). Publishing, cadence, and the 3-pillar storage architecture live in [`publishing_system.md`](publishing_system.md).

## Cinematic Documentary-Adventure Directing Guideline (LOCKED)

- **Explore the wider world freely:** The camera must NOT stay glued to Nora and Pip continuously. Cut freely across Earth, orbital construction, ARK's rotating biosphere, ordinary residents, scientists, maintenance robots, laboratories, cryo-seed vaults, life-support machinery, and deep space. Visual storytelling serves the world and the science first.
- **Concrete character activities (no aimless walking-and-talking):** Whenever Nora and Pip appear on screen, show them performing **concrete, purposeful activities** — examining holographic orbital models, scanning botanical or water samples, checking HELIOS sensor pods and cockpit instruments, or observing a destination through the panoramic viewport — rather than simply walking down corridors talking.
- **Unified grounded 3D CGI parity:** Nora, Pip, background ARK residents, and maintenance robots must all share the exact same standardized, grounded, human-proportioned 3D CGI animation style (natural human head-to-body proportions, natural human eye size, warm cinematic 3D lighting and shading) and fluid motion quality across every shot — never mixing mismatched styles, oversized cartoon eyes/heads, or frozen low-detail crowds.

## Visual Style Standardization Rule (LOCKED)

- **Standardized grounded 3D CGI style:** ALL characters — Nora, Pip, and every background ARK resident — must share **one standardized, grounded, human-proportioned 3D CGI animation style**: natural human head-to-body proportions, natural human eye size, and warm cinematic 3D lighting and shading.
- **Forbidden prompt terms:** Strictly **FORBID** `"Pixar"`, `"Disney"`, `"chibi"`, or oversized cartoon eyes/heads in all image and video generation prompts.
- **Approved Master Style References:** `nora_pip_master_ref.png` + `master_style_anchor.png` are the approved Master Style References, replacing `character_sheet_v2.jpg`.
- **Mandatory pre-animation gate:** Every episode keyframe must use the locked **Master Style Anchor image** + **Master Character Reference** + verbatim **Master Style Prompt Prefix**, and must pass a **Visual Style Parity Gate BEFORE video animation starts**.
- **Verbatim Master Style Prompt Prefix (LOCKED):**

> `Stylized 3D CGI animated feature film still, rendered EXACTLY like the people in the reference image: simplified smooth CGI character models with soft clay-like matte skin, slightly stylized but natural adult human proportions, small natural-sized eyes (same eye size as the residents in the reference), simple hair shapes, soft warm golden cinematic lighting, matte-painterly textures. Characters must look like the same 3D movie as the reference residents. Strictly NOT photorealistic, NOT a real photograph, NOT live-action, and NOT Pixar/Disney cartoon: no large eyes, no big head, no doll face.`

## Three narrative modes

- Nora's visual performance with Pip (concrete activities, mouth naturally closed).
- Nora's warm 1st-person documentary voiceover narration (`NORA (V.O.)` — "I / we").
- Independent cinematic science and world visualizations.

Nora and Pip do not need to stay on screen continuously. Cut freely to their POV and to independent phenomenon visualizations while Nora's voiceover carries the story. When a scientific phenomenon is being explained, the picture may leave the ARK or HELIOS environment entirely. Visual storytelling serves the subject; characters are not forced into every shot.

## Expedition Environment Rhythm (LOCKED)

The voyage must feel like a lived-in expedition, not a sequence of identical cockpit shots. Across the series, deliberately vary three complementary visual environments:

- **ARK — home and mothership:** Show its inhabited biosphere, residential areas, greenhouses, laboratories, observation galleries, mission archive, command spaces, and hangar. Use ARK naturally for preparation, return, analysis, repair, rest, and the feeling of home.
- **HELIOS — field exploration:** Show Nora and Pip conducting purposeful close research from the small craft: controlled orbital surveys, flybys, instrument scans, remote observations, and landings only where the environment and mission design make them plausible.
- **Independent cinematic science visualizations:** Let the camera leave both vessels to explain planetary weather, interiors, magnetic environments, star physics, cosmic structures, and other phenomena. These images do not need Nora or Pip in frame.

Vary the balance from episode to episode. Not every episode needs an ARK interior scene, and not every scientific explanation needs to return to the cockpit. However, the audience must regularly experience ARK as a real home and operating mothership, HELIOS as the active exploration craft, and the wider universe beyond both. Revisit ARK at natural story moments; do not force implausible returns or break travel continuity just to insert a location.

Every script must state where Nora, Pip, ARK, and HELIOS are at the start and end of the episode, and any travel or rendezvous must be consistent with the Series Bible. When ARK appears as a remote cutaway receiving a data packet, make clear that the view is a separate location/time beat rather than an impossible simultaneous physical presence of Nora and Pip.

## First-Person Voiceover Only / Zero Lip-Sync (LOCKED)

- **100% first-person voiceover (`NORA (V.O.)`):** Every episode is narrated exclusively in Nora's first-person voice ("I / we") from start to finish. Never switch to third-person narration ("Meet Nora...") and never write on-camera spoken dialogue lines.
- **Zero lip-sync:** Never generate on-camera lip-sync or talking mouths for Nora. Nora acts, examines instruments, observes, smiles subtly, nods, and interacts visually with Pip with her mouth naturally closed while her warm documentary voiceover tells the story. This eliminates AI face/mouth morphing and creates a sleek animated documentary-adventure style.

## Restrained hand gestures

Nora's hands are free (no tablet), but she does not constantly spread or wave them. Gestures are used selectively to inspect equipment, adjust a holographic display, or react naturally to Pip.

## POV and cinematic cutaways

Nora and Pip are not continuously on screen. Cut freely to their point of view and to independent visualizations (planets, moons, rotating habitats, black holes, and similar) when Nora's narration carries the story.

The ARK and other environments also live without the leads: ordinary people, maintenance robots, and background work. Avoid excessive repetition of the same camera angles, animations, camera moves, and scene structures. Movement is natural and smooth: no artificial camera motion, jitter, or unnecessary movement. Use animation, 3D visualization, infographics, and scale shots whenever they help understanding.

## Background Character 3D Parity & Dynamic Shot Pacing

Background ARK residents and maintenance robots must be modeled, lit, and animated in the exact same high-craft feature-film 3D animated character style and fluid motion quality as Nora & Pip — never frozen statues or distant low-detail crowds.

Prefer crisp 5–6 second dynamic shots over long static shots:

- Living resident and world cutaways
- Concrete Nora & Pip activity beats
- Cinematic POV and science/environment cutaways

## Pip's locked hovering & chirp-only canon

- **Always hovering:** Pip is a small matte-white and brass spherical drone that **always hovers/glides smoothly in mid-air** — never wheeled, never rolling.
- **Chirp-only audio:** Pip communicates exclusively with expressive electronic R2-D2-style chirps that convey clear emotional states — never spoken English. Nora understands Pip naturally; the viewer receives the meaning through Nora's visual reaction, narration, or a subtle italicized cue. Pip's electronic sounds form a restrained, personal sound profile that lands cleanly in natural pauses.

## Locked Voice Identity (ALWAYS THE SAME)

- **Nora's voice MUST ALWAYS remain the exact same voice** across every long episode, Short/Reel/TikTok, and test. Use the exact same commercial-safe TTS engine, speaker ID, pitch, calm documentary rate (`0.90x`), and warm EQ chain (`highpass 70 Hz`, `+2.2 dB @ 220 Hz`, `-3.0 dB @ 5200 Hz`, gentle `2.5:1` compression, `-16 LUFS`). Never substitute or drift to another voice without explicit owner approval.
- **Leading commercial-safe local TTS candidate (pending owner sign-off):** **Kokoro-82M (`kokoro-onnx`, Apache 2.0 license)** — 100% free, unlimited, local CPU execution, fully permitted for monetized YouTube channels, with locked warm female voices (e.g., `af_heart` at `0.90x`). Free tiers that prohibit commercial YouTube monetization (such as `edge-tts`, Azure Free F0, ElevenLabs Free, Fish Audio Free, F5-TTS, and XTTS-v2) are excluded from the permanent channel voice lock.
- **Pip's electronic chirp profile** must also use the exact same synthesis palette and emotional tone family across all episodes.

## Audio Mix Rule & Environment Soundscapes (LOCKED)

- **NO continuous synthetic background drones (LOCKED):** **NEVER** use continuous synthetic hull hum, air-circulation drones, or noisy ambient hiss in the background — they fatigue viewers and muddy narration.
- **Clean music bed under voiceover:** Fill the background cleanly with **quiet, mood-fitting cinematic music** sitting clearly underneath Nora's voiceover (speech is always the top layer).
- **Brief, tasteful spot SFX only:** Reserve environmental and mechanical sounds (waterfalls, footsteps, holographic chimes, scanner sweeps, ship latches, and HELIOS's distinctive harmonic startup) strictly for **brief, tasteful spot sound effects (SFX)** synced to specific visual moments.
- **Distinct world signatures:** ARK, HELIOS, planetary surfaces, and deep-space vistas each keep their own musical mood and spot-SFX palette.
- **Intentional silence:** Use brief, deliberate musical breaths and quiet moments at transitions rather than wall-to-wall sound.
- **Playback check:** Every video is checked on headphones and speakers so speech stays crisp and fatigue-free on mobile and desktop alike.

## Picture and motion quality

- Nora: native smooth animation movement; unified feature-film 3D style matching background residents; exactly two hands in every frame; emotional state matches the story; mouth naturally closed, with zero on-camera lip-sync.
- Pip: always hovering smoothly, never wheeled or rolling.
- Natural, smooth animation. No artificial camera motion, jitter, frozen background figures, or static-water still-frame artifacts.

## 1080p Full HD standard

- **Resolution:** Every delivered video is produced in **1080p Full HD**: `1920x1080` 16:9 for long YouTube episodes, `1080x1920` 9:16 for short-form videos.
- **Method:** Independent space and science visualizations (with no reference image) are generated natively at 1080p. Shots that use character and vessel reference images (native 720p) are scaled with high-quality sharpening to 1080p before delivery.

## Scientific Rigor Standard

The series no longer promises "100% scientific accuracy." The working standard is:

- All factual claims are based on reliable sources.
- Uncertainties are stated openly.
- Theories and future engineering concepts are distinguished clearly from confirmed observations and existing hardware.
- Phenomena are never oversimplified in a way that alters meaning.
- Unverified information is never presented as fact.

Supporting rules that remain in force:

- **Fictional frame, real science:** The future, Nora, Pip, and the vessels are fiction; all other scientific information is based on real research.
- **Source priority:** NASA, ESA, other space agencies, universities, Crop Trust / institutional archives, and peer-reviewed publications.
- **Claim checking:** Every major claim, number, measurement, and date is checked live against the original or official source.
- **Uncertainty:** Confirmed observations, theories, hypotheses, and open questions are kept distinct; speculation is not presented as fact.
- **Source list:** Every episode includes direct links to the verified sources that specifically support the video's claims.
- **Visual accuracy:** Proportions, colors, surfaces, and properties are as correct as possible; artistic visualization must not mislead.
- **No invented results:** Research results, observations, statistics, or sources are never invented.

## Three operational guardrails

1. **Always use approved refs.** Approved reference images and 3D resources are used actively in every production stage. A text instruction alone is not enough.
2. **Link every major claim to its source.** Every major scientific claim is tied directly to the matching source in that episode's source list for later fact-checking.
3. **Archive reusable assets.** Approved shots, sound profiles, animations, and environments are stored as reusable production resources under `assets/`.

## Opening Curiosity Hook Standard (LOCKED)

Every episode opens with one short, story-native curiosity hook before the main explanation. The purpose is to make the viewer wonder what is about to be discovered and give them a clear reason to stay for the answer.

- Duration: approximately 6–10 seconds. Begin with a striking but truthful visual moment from the episode's central subject, then pose one precise question or reveal one intriguing contradiction.
- The hook must emerge from the actual science or the current mission: a signal Pip notices, an unexpected measurement, a puzzling surface feature, an unusual planetary condition, or a question raised by a real phenomenon.
- Do not use generic clickbait phrases, exaggerated danger, false urgency, fake anomalies, unsupported claims, or promises the episode does not fulfil.
- The hook creates an open question; the episode must progressively answer it. A small visual or narrative payoff should arrive early enough that the viewer trusts the story.
- For episodes 2 onward, the order is fixed: **6–10 second cold-open hook first, then the 15–25 second previous-episode recap, then the episode's main introduction.** The recap remains intact; it does not replace the hook or get pushed out.
- Nora delivers the hook as a natural part of her first-person voiceover. No direct address to the viewer, no presenter-style “you won't believe”, and no change to the locked voice or no-lip-sync rule.
- The hook should make viewers curious, not confused. It must be understandable without prior knowledge, while the recap rewards chronological viewers.
- Visuals should preview a genuine moment from the episode without revealing every answer. Let the camera, soundscape, and Nora's one or two sentences do the work.
- The ending pays off the episode's central question and naturally teases the next mission. Do not leave the main scientific question unresolved merely to force another view.

## Viewer experience during production

- A strong opening: a 6–10 second story-native cold-open hook, followed (from episode 2 onward) by the 15–25 second recap; no long logo animations or unnecessary introductions.
- A story hook: a specific, scientifically grounded question or observation that the episode answers.
- Natural progress: no artificial suspense or padding; every scene brings new information, atmosphere, or story.
- Visual rhythm: alternate concrete Nora & Pip activity beats, living resident cutaways, wide space views, details, animations, and infographics.
- Accessibility: clear English subtitles (exact canon spelling, e.g., `ARK`, never `A.R.K.`); understandable even to viewers who do not know space science.
- International audience: avoid unnecessarily difficult vocabulary; complex concepts are explained without losing accuracy.
- Respect for the viewer: no misleading titles, exaggerated promises, or distorting thumbnails.

## QA checklist

Before delivery, check:

- Script (100% 1st-person `NORA (V.O.)`, zero lip-sync, standalone + serialized continuity)
- Facts and sources, verified live against the Scientific Rigor Standard
- Audio quality and **Audio Mix Rule**: clean quiet cinematic music bed + brief tasteful spot SFX only; **zero** continuous synthetic hull hum, air-circulation drones, or ambient hiss
- Voice identity matches the locked commercial-safe profile (Kokoro-82M candidate once signed off by owner, `0.90x` pace, warm EQ chain; Pip's exact chirp synthesis palette)
- Subtitles (spelling, spacing, canon names such as `ARK` and `HELIOS`)
- Visual Style Standardization & Parity Gate passed BEFORE video animation starts (Master Style Anchor + Master Character Reference + verbatim Master Style Prompt Prefix; grounded human-proportioned 3D CGI across Nora, Pip, background residents, and maintenance robots; zero forbidden Pixar/Disney/chibi/oversized-eyes drift; no frozen figures or static water)
- Image correctness against approved references (Nora has no tablet, two hands, mouth closed; Pip always hovering)
- Concrete Nora & Pip activity beats (not just walking and talking) and crisp 5–6 second dynamic shot pacing
- Connection to earlier episodes and universe canon
- 1080p Full HD delivery (`1920x1080` or `1080x1920`)

Standing QA rules:

- No mass-produced feel: every episode has its own angle, visualizations, and story structure; no identical videos made by swapping a planet name.
- Content value: every episode offers real new information or understanding.
- Copyright: only self-produced, licensed, or rights-checked material, music, and sounds.
- No publication without approval: the finished video is submitted for review first; publication requires separate approval.
- Production reporting: progress, technical problems, missing resources, and quality gaps are reported on one's own initiative.
- Do not hide problems: a shot, sound, animation, or claim that fails a requirement is reported; a failed step is not marked successful.

## Temporary render storage rule

Render videos in temporary workspace storage, then follow the production-to-publish media flow:

1. Render the video in the temporary workspace.
2. Upload it to Google Drive (`The Odyssey Chronicles/`).
3. The owner reviews and approves.
4. Upload to YouTube.
5. Verify YouTube processing is complete.
6. The temporary video file may then be removed.

**Never delete a rendered video from temporary storage until YouTube upload and processing are verified complete.**

Temporary renders, intermediate exports, and other video files are never committed to GitHub. GitHub stores scripts, the 3 docs, source lists, approved reference images, YouTube video IDs, published URLs, production metadata, and analytics logs. Google Drive is the media vault. YouTube is the distribution platform. See [`publishing_system.md`](publishing_system.md) for the full 3-pillar storage architecture, Drive folder structure, and the future 4-agent approval-gate plan.


## Audience Engagement — Pip's Mid-Episode Easter Egg CTA (LOCKED)

Every long-form episode includes exactly one combined viewer CTA, placed in the middle portion of the episode. It is a visual Easter egg led by Pip, not a spoken request and not a separate advertising break.

### The single combined CTA
- Timing: normally around 45–65% of the episode, after a meaningful science payoff and while Nora is continuing her ordinary first-person voiceover. Use the best natural beat in the middle section; do not interrupt a dramatic reveal or force an exact universal timestamp.
- The one compact graphic groups all audience actions together: LIKE, SHARE, SUBSCRIBE, and NOTIFICATIONS (represented by a small bell icon). Use the established restrained cyan/brass visual identity, low visual weight, and a short 3–4 second appearance.
- Pip creates the recurring Easter egg: he briefly glides into the edge of the composition, turns his optical face toward the viewer, and gives his familiar short, playful two-note electronic chirp. The combined CTA graphic appears beside him in sync with this little “notice the viewer” moment. Pip can vary the tiny movement or timing from episode to episode, while the recognisable gag and visual identity remain consistent.
- Pip never speaks words. His chirp stays quiet beneath Nora's narration and must not mask or interrupt it. He then smoothly returns to his research task.
- Nora continues the same sentence and narration without acknowledging, looking at, pausing for, or reacting to Pip or the graphic. No one else reacts. No pointing, dialogue, extra voiceover, sound sting, or extra CTA.
- Treat the graphic as a discreet viewer-facing editorial overlay associated with Pip's Easter egg, not as a physical control panel that changes ARK or HELIOS functionality.
- Do not add a spoken CTA at the start or end, a second CTA elsewhere, or a separate closing Subscribe/Notifications invitation. The ending remains devoted to the story conclusion and the next-episode teaser.

### Evidence and optimization
- The initial placement hypothesis is the middle portion (roughly 45–65% of runtime), but choose the actual story beat first and refine only after channel data exists.
- Record the actual combined-CTA timestamp. Compare retention 30 seconds before, during, and 30 seconds after it, likes per 1,000 views, shares per 1,000 views, and subscribers gained per 1,000 views.
- Preserve the Easter egg's unobtrusive feel. Do not make it larger or more intrusive merely to chase clicks; use multiple uploads' trends before making changes.
