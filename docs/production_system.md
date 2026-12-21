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

## Viewer experience during production

- A strong opening: interest is created in the first 30 seconds; no long logo animations or unnecessary introductions.
- A story hook: an interesting question, observation, or mystery at the start, which the episode answers.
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


## Audience Engagement — Story-Integrated CTA Standard (LOCKED)

Every long-form episode includes two carefully placed audience invitations. They must feel like a natural extension of Nora's expedition, never a generic interruption or a repeated “like, subscribe, comment” speech.

### 1. Mid-episode like invitation
- Include exactly one brief spoken like invitation in the middle portion of the episode, normally after the viewer has received a meaningful scientific discovery or explanation and before the next investigation develops.
- Use the actual narrative context: connect the invitation to the discovery, question, or value just delivered. Avoid placing it in the opening hook or interrupting a dramatic scientific reveal.
- Use a subtle 3–4 second in-world mission-log / HUD cue with the series' cyan/brass visual language and a small thumbs-up glyph. It must look like part of the ARK/HELIOS interface, not a large pop-up or fake YouTube UI control.
- The exact timestamp is a starting hypothesis, not a permanent fixed minute. Begin around the middle section (roughly 45–65% of the episode) and refine it using the channel's own retention data.

### 2. Closing subscribe and notification invitation
- Include one concise, value-led invitation near the end, connected to the next mission or the promise of the continuing series.
- Nora may invite viewers to subscribe and turn on notifications so they can follow the next investigation. Do not repeat this request several times.
- Reserve the final 15–20 seconds for YouTube's native end-screen elements: channel Subscribe plus one relevant next episode or playlist. Keep the final image cinematic and leave clear safe areas; do not bake fake clickable YouTube controls into the video.
- YouTube's end-screen elements are added in YouTube Studio after upload. YouTube permits end screens in the final 5–20 seconds and provides end-screen element click-rate analytics.

### 3. Evidence and optimization
- A 2026 peer-reviewed study analyzing 8,500 English-language YouTube videos from the USA, UK, Canada, and Australia found that verbal like prompts were most effective when placed mid-video. The same study did not find a statistically significant effect from direct verbal subscribe prompts alone. This is directional evidence, not a guarantee or an exact timestamp rule; it also did not assess non-verbal CTAs.
- Therefore, the like prompt belongs mid-video after value delivery. The subscribe prompt should explain the future value of following an ongoing expedition and be reinforced by the native end-screen Subscribe element.
- After enough uploads, optimize using our own audience-retention graph around the exact CTA timestamp, likes per view, subscribers gained per 1,000 views, and end-screen element click rate. Do not move the CTA solely on generic “best time” claims; let the channel's own data decide.
