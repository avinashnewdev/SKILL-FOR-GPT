# 01 — Computer Setup and Visual Style Extraction

## Step 1 — Prepare the computer

### Reusable assistant prompt
```text
Inspect my computer and prepare a project environment for creating 3D animated previsualizations with Three.js and exporting them as MP4 files using FFmpeg.

Before making changes:
1. Identify my operating system, CPU, RAM, GPU, available storage, and installed development tools.
2. Check the current official installation instructions and licenses for Node.js, Three.js, and FFmpeg.
3. Explain the required packages, disk space, and any system changes.
4. Prefer free and open-source tools.
5. Do not install, remove, or change system settings until you show me the plan and receive my approval.
6. Use a small test project first. Confirm that it can render a simple animation and export a short MP4.
7. Document exact versions, commands, and test results in the project README.

Do not assume my hardware can handle complex scenes. Start with low-poly geometry, low preview resolution, limited shadows, and simple materials.
```

### Setup record
Record:
- Operating system and build.
- CPU, RAM, GPU, driver, and free storage.
- Node.js and package-manager version.
- Three.js version and project setup method.
- FFmpeg version and available codecs.
- Test scene render result and MP4 playback result.
- Any performance limitation.

Do not paste private system identifiers, license keys, credentials, or personal paths into this public repository.

## Step 2 — Analyse three reference videos

Put three reference videos in a local project folder only when you own them or have permission to process them. If they are hosted online, follow the platform's access and download rules. A public viewing link is not automatically permission to download or reuse the footage.

### Reusable analysis prompt
```text
Analyse the three authorised reference videos in the project folder.

For each video:
1. Extract a representative set of frames at regular intervals and at important shot changes. Record the timestamp for every sampled frame.
2. Analyse the colour palette, exposure, contrast, lighting direction and softness, camera movement, shot duration, framing, lens perspective where it can be reasonably estimated, depth of field, texture, and editing rhythm.
3. Identify patterns shared by all three videos and differences that appear intentional.
4. Estimate measurable values where possible, such as average shot duration, approximate dominant colours, contrast range, camera-movement frequency, and proportion of wide/medium/close shots.
5. Mark every numerical value as measured, estimated, or subjective. Do not invent camera settings that cannot be observed.
6. Separate objective observations from aesthetic interpretation.
7. Save the analysis in style.md using the project style template.
8. Include source filename, timecode, and a short description for every important observation.

Do not copy scenes or distinctive creative expression. Extract general visual principles that can be adapted into an original film.
```

### Example frame-analysis measurements
Use values as estimates, not absolute truth:
- Dominant palette: list HEX samples and approximate percentage.
- Contrast: low / medium / high, plus measured luminance statistics if available.
- Average shot duration: seconds.
- Camera movement: static / pan / tilt / dolly / tracking / handheld / crane / mixed.
- Framing distribution: approximate wide / medium / close-up percentage.
- Lighting: hard / soft, motivated source, direction, and colour temperature estimate.
- Image texture: clean / grainy / hazy / high-detail / stylised.
- Edit rhythm: average cut interval and notable slow/fast sections.

## Step 3 — Reuse the style file on later animations

### Reusable prompt
```text
Before creating a new animation, read the project's style.md.

Use it as a continuity reference for palette, contrast, lighting, texture, camera language, composition, and editing rhythm. Apply only the principles that fit the new story. If the story requires a deliberate change, document the change and its dramatic reason in the new scene brief.

Do not copy a reference video's exact shots, characters, locations, logos, or protected creative expression.
```
