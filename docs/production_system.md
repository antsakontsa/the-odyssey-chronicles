# Production System

This document covers how episodes are made: narrative modes, performance, sound, picture quality, scientific presentation, operational guardrails, QA, and temporary render handling. Universe canon lives in [`universe_bible.md`](universe_bible.md). Publishing, cadence, and the 3-pillar storage architecture live in [`publishing_system.md`](publishing_system.md).

## Three narrative modes

- Nora's visual performance with Pip, mouth naturally closed.
- Nora's warm documentary voiceover narration.
- Independent cinematic science visualizations.

Nora and Pip do not need to stay on screen continuously. Cut freely to their POV and to independent phenomenon visualizations while Nora's voiceover carries the story. When a scientific phenomenon is being explained, the picture may leave the ARK or HELIOS environment entirely. Visual storytelling serves the subject; characters are not forced into every shot.

## No Lip-Sync / Voiceover Narration Only (LOCKED)

Never generate on-camera lip-sync or talking mouths for Nora. Nora acts, walks, observes, smiles subtly, and interacts visually with Pip with her mouth naturally closed while her warm documentary voiceover narration tells the story. This eliminates AI face/mouth morphing and creates a sleek animated documentary journal style.

## Restrained hand gestures

Nora's hands are free (no tablet), but she does not constantly spread or wave them. Gestures are used selectively to emphasize an important point or to indicate something being shown.

## POV and cinematic cutaways

Nora and Pip are not continuously on screen. Cut freely to their point of view and to independent visualizations (planets, black holes, and similar) when Nora's narration carries the story.

The ARK and other environments also live without the leads: ordinary people, maintenance robots, and background work. Avoid excessive repetition of the same camera angles, animations, camera moves, and scene structures. Movement is natural and smooth: no artificial camera motion, jitter, or unnecessary movement. Use animation, 3D visualization, infographics, and scale shots whenever they help understanding.

## Background Character 3D Parity & Dynamic Shot Pacing

Background ARK residents and maintenance robots must be modeled, lit, and animated in the exact same high-craft 3D animated character style and fluid motion quality as Nora & Pip — never frozen statues or distant low-detail crowds.

Prefer crisp 5–6 second dynamic shots over long static shots:

- Living resident cutaways
- Tight Nora & Pip character beats
- Cinematic POV/environment cutaways

## Pip's locked chirp-only audio canon

Pip communicates only with expressive electronic R2-D2-style chirps that have clearly different emotional states — never spoken English. Nora understands Pip naturally; the viewer receives the meaning through Nora's reaction or a subtle subtitle. Pip's electronic sounds form a restrained, personal sound profile that fits the situation. Subtle curious droid chirps land in natural pauses.

## Locked Voice Identity (ALWAYS THE SAME)

- **Nora's voice MUST ALWAYS remain the exact same voice** across every long episode, Short/Reel/TikTok, and test. Use the exact same TTS engine, speaker ID (`en-US-AriaNeural` once approved by owner), pitch, calm documentary rate, and EQ chain. Never substitute or drift to another voice without explicit owner approval.
- **Pip's electronic chirp profile** must also use the exact same synthesis palette and emotional tone family across all episodes.

## Environment soundscapes

- A mood-matched music bed plus diegetic detail sounds in every scene.
- The ARK, HELIOS, planetary surfaces, and space-research situations each have their own distinct soundscape.
- Background sounds as the situation requires: faint crowd murmur, footsteps, machine hum, robot movement, ventilation, work, welding, and technological operating sounds.
- Speech is always the top layer; music and ambience sit clearly underneath.
- Ambience does not vanish at random in the middle of a space; the soundscape follows the picture.
- Effects are synced to visual events (for example HELIOS's startup sound at the moment of startup).
- Intentional silence is used; not everything is filled with music.
- Every video is checked on headphones and speakers; speech stays clear on mobile.

## Picture and motion quality

- Nora: native smooth animation movement; exactly two hands in every frame; emotional state matches the story; mouth naturally closed, with no on-camera lip-sync.
- Natural, smooth animation. No artificial camera motion, jitter, or unnecessary movement.
- Background residents and maintenance robots match Nora & Pip in 3D craft and fluid motion.

## 1080p Full HD standard

- **Resolution:** Every delivered video is produced in **1080p Full HD**: `1920x1080` 16:9 for long YouTube episodes, `1080x1920` 9:16 for short-form videos.
- **Method:** Independent space and science visualizations (with no reference image) are generated natively at 1080p. Shots that use character and vessel reference images (native 720p) are scaled with high-quality sharpening to 1080p before delivery.

## Scientific Rigor Standard

The series no longer promises "100% scientific accuracy." The working standard is:

- All factual claims are based on reliable sources.
- Uncertainties are stated openly.
- Theories are distinguished from confirmed observations.
- Phenomena are never oversimplified in a way that alters meaning.
- Unverified information is never presented as fact.

Supporting rules that remain in force:

- **Fictional frame, real science:** The future, Nora, Pip, and the vessels are fiction; all other scientific information is based on real research.
- **Source priority:** NASA, ESA, other space agencies, universities, and peer-reviewed publications.
- **Claim checking:** Every major claim, number, measurement, and date is checked against the original or official source.
- **Uncertainty:** Confirmed observations, theories, hypotheses, and open questions are kept distinct; speculation is not presented as fact.
- **Source list:** Every episode includes direct links to the sources that specifically support the video's claims.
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
- Visual rhythm: alternate voiceover character beats, living resident cutaways, wide space views, details, animations, and infographics.
- Accessibility: clear English subtitles; understandable even to viewers who do not know space science.
- International audience: avoid unnecessarily difficult vocabulary; complex concepts are explained without losing accuracy.
- Respect for the viewer: no misleading titles, exaggerated promises, or distorting thumbnails.

## QA checklist

Before delivery, check:

- Script
- Facts and sources, against the Scientific Rigor Standard
- Audio quality
- Voice identity matches the locked profile: Nora's exact same TTS engine, speaker ID, pitch, calm documentary rate, and EQ chain; Pip's exact same chirp synthesis palette and emotional tone family
- Subtitles
- Animation continuity
- Image correctness against approved references
- No Nora lip-sync or talking mouths; voiceover narration only
- Background residents and maintenance robots match Nora & Pip in 3D craft and motion
- Shot pacing prefers crisp 5–6 second dynamic shots over long static shots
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
