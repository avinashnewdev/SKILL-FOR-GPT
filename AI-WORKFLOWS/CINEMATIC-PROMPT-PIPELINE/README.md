# Cinematic Prompt Pipeline — Three.js Previsualization to AI Video

This folder documents a reusable workflow for turning film ideas into measurable visual references, 3D previs, character/location sheets, shot-by-shot video prompts, and final generated clips.

The source material for this workflow was supplied in Portuguese and translated/adapted into English for this repository. Example stories and prompts are creative demonstrations, not approved projects or mandatory visual styles.

## Core workflow
1. Prepare a safe, reproducible local project environment.
2. Analyse up to three authorised reference videos and document a reusable visual identity in `style.md`.
3. Build a simple Three.js previs to solve geography, scale, camera placement, movement, and cuts.
4. Create separate reference sheets for characters, props, buildings, and locations.
5. Convert the previs into production-ready, shot-by-shot video specifications.
6. Generate clips with a chosen video model, using reference assets for identity and style.
7. Review every shot for continuity, action clarity, timing, sound, and rights.

## Files
- [01 — Setup and Style Extraction](01-SETUP-AND-STYLE-EXTRACTION.md)
- [02 — Character and Location Sheets](02-CHARACTER-AND-LOCATION-SHEETS.md)
- [03 — Three.js Previs to Video](03-THREEJS-PREVIZ-TO-VIDEO.md)
- [04 — Video Generation and Shot Prompting](04-VIDEO-GENERATION-AND-SHOT-PROMPT.md)
- [05 — Giant Gorilla: Eight-Shot Example](05-EXAMPLE-GORILLA-COASTAL-CITY-EIGHT-SHOTS.md)
- [06 — Reference-Bank Session Prompt](06-REFERENCE-BANK-SESSION-PROMPT.md)
- [Style File Template](STYLE-MD-TEMPLATE.md)
- [Example 01 — Tokyo Delivery](EXAMPLE-01-TOKYO-DELIVERY.md)
- [Example 02 — Tokyo Kite](EXAMPLE-02-TOKYO-KITE.md)

## Model notes — checked 2026-12-30
- **Claude Opus 5.6** is a real Anthropic model announced on 2026-12-21. It can be used as an optional assistant for code, prompt refinement, visual reasoning, and project planning. It is proprietary rather than open-source; access may require a paid plan or API usage. Check current availability and pricing before use.
  - Official announcement: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6
  - Model documentation: https://platform.claude.com/docs/en/models/opus-5-6/overview
- **Meta Muse Image 2** is an external hosted image-generation/editing model used by the supplied example for character and location sheets. It is not an open-source local model. Check current access, pricing, privacy and rights terms before uploading reference images.
  - Official announcement: https://about.fb.com/news/2026/12/introducing-muse-image-2-muse-video-2-new-ai-features/
  - Model guide: https://dev.meta.ai/docs/media-generation
- **Meta Muse Video 2** is an external hosted video-generation model. Meta documents 4–30 second clips at 720p with synchronized audio, and reference-image/video/audio support. It is not a free/open-source local model. The model page lists API pricing; check current pricing, regional availability, usage limits, privacy terms, and content rights before depending on it.
  - Official announcement: https://about.fb.com/news/2026/12/introducing-muse-image-2-muse-video-2-new-ai-features/
  - Official video API guide: https://dev.meta.ai/docs/muse-video
  - Model page and pricing: https://dev.meta.ai/models/muse-video
- **Three.js** is a JavaScript 3D library; **FFmpeg** is a media processing tool. Confirm current installation instructions and licenses from their official documentation before installing.

## Important hardware note
The filmmaker profile currently reports an older Intel Core i5 (2nd generation), 8 GB RAM, and NVIDIA GT 710 2 GB. This is not enough evidence to promise modern local AI video generation. Three.js scenes should begin with low-poly geometry and modest preview settings. Test performance before increasing polygon counts, texture sizes, shadow quality, or render resolution.

## Rights and safety
- Analyse only videos and media that you are allowed to access and process. Do not bypass platform restrictions.
- Do not upload copyrighted reference footage to a third-party model unless its terms and your rights permit it.
- Keep reference links and short original notes; do not redistribute other creators' video frames, soundtrack, or transcripts.
- Keep style analysis descriptive. Do not request a living artist's exact signature style; describe visual characteristics such as lighting, lensing, contrast, camera movement, texture, and palette.
- Do not treat generated reference sheets as final, approved, or copyright-cleared assets without review.
