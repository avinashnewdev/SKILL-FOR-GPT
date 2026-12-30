# 03 — Three.js Previsualization for Camera and Motion

Use Three.js to build a lightweight 3D previs before generating polished video. The previs is for solving staging, geography, scale, camera, timing, cuts, and movement—not for final visual quality.

## Step 1 — Build a 3D scene

### Basic scene prompt
```text
Create this original scene in Three.js: a gigantic fictional gorilla moving through a coastal city and damaging buildings.

Start with a rough previsualization only. Use simple geometry, no textures, and one flat colour per object:
- Giant creature: orange.
- Main tower: red.
- Infant creature: blue.
- City buildings and ground: grey.
- Sea and sky: simple neutral colours.

The purpose is to check the camera positions, scale, movement, geography, timing, and cuts. Do not spend time on realistic materials, fur, particles, or detailed models yet.

Organise the code into reusable functions for the environment, characters, buildings, cameras, and shot timeline. Keep all dimensions, positions, rotations, and durations in clearly named variables. Add a visible timeline/debug panel only in the previs version; it must not appear in the final film render.
```

## Step 2 — Ask for an eight-shot, 30-second previs

### Camera and blocking prompt
```text
This is only a previs to refine camera positions and movement. Use simple shapes, no textures, and one colour per object: the giant is orange, the tower is red, the infant is blue, and the city is grey.

Make a 30-second sequence divided into eight shots, with hard cuts between shots. For each shot:
1. Select a focal length in millimetres and state the assumed sensor size.
2. Set camera height, angle, position, target, and movement.
3. Describe framing and screen direction.
4. State the action and blocking.
5. Specify exact start and end times.
6. Describe what changes at each second of the shot.
7. State the end frame so the next cut can be checked.
8. Record continuity constraints and any object/character counts.

Use explicit numeric values. Say “raise the camera from 1.2 m to 2.0 m” rather than “raise it a little”.
Use a single clear cut at each shot boundary. No title cards, captions, or text overlays.

Export a review MP4. Prefer a deterministic frame-rendering or image-sequence workflow and use FFmpeg to assemble the MP4. If browser capture is used, explain its frame-rate limitations. Confirm the final duration, resolution, frame rate, and audio policy.
```

## Camera specification
Record for every shot:
- Lens in mm.
- Assumed sensor size (for example, full-frame 36 mm width). A lens number without sensor size does not determine field of view.
- Camera height in metres.
- Camera position and target in metres.
- Camera movement: start/end coordinates, speed, and easing.
- Subject position and screen direction.
- Shot duration in seconds.
- Frame rate and aspect ratio.

If a full-frame-equivalent lens is requested, convert it to a Three.js field of view using the assumed sensor width and document the conversion. Do not treat a digital zoom as camera movement.

## Step 3 — Timeline and export

### Export prompt
```text
Create a deterministic render/export path for the previs:
- Set the target frame rate and exact total frame count.
- Render each shot at its correct start and end frame.
- Ensure hard cuts happen on exact frame boundaries.
- Export a numbered image sequence or another lossless intermediate.
- Use FFmpeg to combine frames into MP4 with the selected H.264 settings.
- If sound is not part of the previs, export silent video and state that clearly.
- Verify the resulting MP4 duration, frame rate, resolution, and that all eight shots appear in the correct order.
- Save the export command and render settings in the project notes.

Do not silently claim that an MP4 was exported if the export process failed. Report the actual output path and any errors.
```

## Step 4 — Character and scene sheets
After the rough previs is approved, create reference sheets for characters, props, buildings, and locations. Use [02 — Character and Location Sheets](02-CHARACTER-AND-LOCATION-SHEETS.md).

The final reference sheets should be identity guides, not studio backgrounds that accidentally appear in the generated film.

## Step 5 — Turn the previs into video-model instructions
Use [04 — Video Generation and Shot Prompting](04-VIDEO-GENERATION-AND-SHOT-PROMPT.md). Describe the scene for each shot using time, camera, framing, action, ending, light, sound, and continuity.

## Practical limitation
Three.js previs is not a substitute for full production VFX. On the reported older PC, begin with primitive geometry, limited draw calls, modest shadow quality, and short preview sequences. Only increase complexity after a measured performance test.
