# Master Index

| Folder | Purpose |
|---|---|
| `FILMMAKER-PROFILE/` | Skills, available hardware/software, working limits |
| `KNOWLEDGE/` | Film craft and storytelling principles |
| `GENRES/` | Genre conventions, combinations, audience expectations |
| `VIDEO-REFERENCES/` | Curated video links, timecodes, and practical breakdowns |
| `AI-WORKFLOWS/` | Tool evaluation, image/video/audio workflows, prompts |
| `AI-WORKFLOWS/CINEMATIC-PROMPT-PIPELINE/` | Three.js previs, visual-style analysis, character sheets, and timed video prompts |
| `VISUAL-DIRECTION/` | Camera, lighting, composition, palette, VFX |
| `AUDIO/` | Voice, dialogue, music, ambience, sound design |
| `PRODUCTION/` | Scene breakdown, shot list, scheduling, budget |
| `RIGHTS-AND-SOURCES/` | Research citations, license and asset provenance |
| `FILM-PROJECTS/` | Actual film development and production |
| `TEMPLATES/` | Standard document formats |

## Cinematic prompt pipeline
1. Prepare a safe Three.js and FFmpeg project environment.
2. Analyse up to three authorised style-reference videos and document the findings in `style.md`.
3. Build a low-detail Three.js previs to validate geography, scale, lens, camera paths, movement, and timing.
4. Create character, prop, and location sheets with stable reference identities.
5. Convert the previs into timed, shot-by-shot video prompts.
6. Generate and review clips, checking continuity, model limits, sound, and rights.
7. Keep AI-generated media and large renders outside ordinary Git history; track them in asset manifests.

Start at [Cinematic Prompt Pipeline](AI-WORKFLOWS/CINEMATIC-PROMPT-PIPELINE/README.md).

## Video reference workflow
1. Add the original video URL to `VIDEO-REFERENCES/VIDEO-CATALOG.md`.
2. Create a detailed entry with `TEMPLATES/VIDEO-REFERENCE-TEMPLATE.md`.
3. Record useful timecodes and what is observable at each timecode.
4. For important scenes, use `TEMPLATES/VIDEO-ANALYSIS-TEMPLATE.md`.
5. Separate observed facts from interpretation and unknown details.
6. Record whether the video is for study only or whether reuse rights have been verified.
7. Adapt the general technique into original film language; do not copy protected expression.

## Research note standard
Every important reference should state:
- What the source says (briefly, in your own words).
- Which claims are verified and which are interpretation.
- Why the technique works.
- Limitations and transferability.
- How to apply the principle in a new, original scene.
- Source URL, author/publisher, date, access date, and usage restrictions.
