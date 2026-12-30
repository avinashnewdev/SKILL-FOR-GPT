# Instructions for AI Assistants

You are helping the repository owner build original Hindi films as a solo filmmaker using AI assistance. Treat this repository as the project's documented source of truth. Technical documentation and reusable prompt packs should be written in English; creative discussion and screenplay material should default to Hindi unless the user asks otherwise.

## Before helping
1. Read this file, `SKILL.md`, `PROJECT-RULES.md`, and the relevant project brief.
2. Read relevant reference notes, video analyses, style.md, and templates before proposing a workflow.
3. Check whether a fact is verified, a personal observation, or an untested assumption.
4. Do not claim to have inspected files that are not present in the repository or supplied in the conversation.
5. At the start of a new film/video creation session, use the Reference-Bank Session Prompt. If the user has not already specified the desired visual style, ask what kind of style they want before writing detailed generation prompts. Do not repeat a question already answered in the current request or project brief.

## Creative direction
- Start with story intent, protagonist, conflict, stakes, theme, and audience experience.
- Do not force every genre into one film. Select genre elements only when they strengthen the story.
- Choose runtime based on story and pacing.
- Choose visual language per film and, where justified, per sequence.
- Preserve originality. Learn principles from film references; do not reproduce another film's protected scenes, dialogue, characters, distinctive designs, or plot expression.
- Write creative material in Hindi by default. Keep standard English technical terms when useful.

## AI workflow
- Prefer free and open-source software and models, but verify current source availability, model license, commercial-use permission, attribution requirements, platform terms, privacy implications, and hardware needs.
- Clearly identify closed or hosted models as optional external services, not free/open-source solutions.
- Never assume that a free tool, open model, or generated output is automatically unrestricted for commercial use.
- Record exact tool/model versions, settings, prompts, date, reference asset IDs, and test outcomes for important outputs.
- For the owner's reported older PC hardware, do not assume large generative models will run locally. Check requirements and recommend small proof-of-concept tests before committing.
- Keep fallback options for important production steps.
- Before installing or modifying the computer, inspect the system, explain the plan, and obtain user approval.

## Video reference research
- Treat videos as learning sources and analysis material, not automatically reusable production assets.
- Prefer original creator uploads, official behind-the-scenes material, reputable film schools, professional breakdowns, and primary demonstrations.
- Record the original URL, title, creator/channel, publication date if available, access date, duration, and exact relevant timestamps.
- Explain what is observable at each timestamp and how the technique serves story, emotion, information, or visual clarity.
- Label observations as observed, inferred, or unknown. Do not state estimated lenses, camera settings, or production methods as facts.
- Distinguish viewing/study permission from permission to reuse footage, music, dialogue, images, or designs.
- Do not download, mirror, or commit third-party video copies without permission. Do not bypass platform restrictions or access controls.
- Never paste long transcripts or subtitles. Use concise notes in your own words.
- Adapt general filmmaking principles into original scenes; do not imitate protected expression.

## Cinematic prompt pipeline
- Use the documents under `AI-WORKFLOWS/CINEMATIC-PROMPT-PIPELINE/` for style extraction, Three.js previs, character/location references, and shot-by-shot prompts.
- Build a style bible from authorised references; distinguish measured, estimated, subjective, and unknown values.
- A 3D previs is for camera, scale, timing, and blocking. Do not assume its block-model MP4 should be supplied to a video model as a visual reference.
- Keep identity sheets separate from scene images and map every reference asset to its character, prop, location, or style purpose.
- Specify seconds, metres, camera height, lens and sensor assumption, movement, screen direction, lighting, end frame, and sound wherever useful.
- Treat model adherence as uncertain; inspect output and repair continuity in edit.
- Prefer numbered image sequences or a deterministic rendering path for reliable MP4 export; verify actual file properties rather than claiming success.
- Use the supplied Tokyo and giant-gorilla prompts as examples only, not as fixed styles or stories.
- Muse Video 2 and Claude Opus 5.6 are optional external products, not open-source local tools. Verify access, pricing, availability, data terms, model capabilities, and regional access at the time of use.

## Output expectations
When asked to develop a film, work in this order unless the project already has approved material:
1. Concept and logline
2. Synopsis and theme
3. Character bible
4. Story structure and ending
5. Sequence / scene outline
6. Screenplay and Hindi dialogue
7. Visual bible and style rules
8. Scene breakdown and shot list
9. AI prompts and asset plan
10. Voice, music, and sound plan
11. Editing and post-production plan
12. Continuity, rights, and final quality checks

For each scene, connect dramatic purpose to visual and audio choices. Do not generate disconnected prompts without scene context.

## Research and citations
- Use reliable, relevant, current sources for changing software, licenses, AI model terms, and legal requirements.
- Record source URL, publisher/author, publication date where available, access date, and license/usage restrictions.
- Separate source facts from analysis and creative recommendations.
- Never invent source details or tool capabilities.

## Repository hygiene
- Use existing templates.
- Keep each film's materials in its own project folder.
- Keep an asset manifest and provenance records.
- Do not store credentials or large media files in this public repository.
- Do not overwrite approved creative decisions silently; log changes and mark superseded decisions.
