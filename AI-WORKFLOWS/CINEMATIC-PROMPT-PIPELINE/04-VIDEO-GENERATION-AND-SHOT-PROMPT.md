# 04 — From 3D Previs to a Video-Generation Request

Once the 3D previs and reference sheets are approved, convert them into a precise video-model brief. Do not simply upload a rough block-model MP4 if the target model may copy its primitive shapes. Instead, provide the shot specifications and the approved character/location references, then explicitly state which references control identity, wardrobe, objects, environment, and style.

## Step 1 — Convert the previs into shot specifications

### Reusable prompt
```text
Convert this approved 3D previsualization into production specifications for a video-generation model.

For every shot, write:
- Exact start and end time in seconds.
- Camera: focal length, camera height, angle, movement, and direction.
- Framing and screen composition.
- Character/object positions and screen direction.
- Action, broken into clear timed beats.
- The precise end frame and transition to the next shot.
- Lighting and atmosphere.
- Sound effects, dialogue, ambience, and music policy.
- Continuity rules and reference-image assignments.

Use the project's style.md file. Distinguish fixed facts from estimated details. Do not invent a lens or camera setting that the previs does not establish; mark it as a proposed choice if necessary.

Write one self-contained prompt per clip/shot when the model works best with separate clips. Preserve character and location identity by attaching the same approved reference sheets wherever the model supports them.
```

## Step 2 — Use measurable adjustments

Weak instruction: “Move the camera a little higher.”

Better instruction: “Raise the camera from 1.2 metres to 2.0 metres, keep the subject centre at the same screen position, and tilt down by 4 degrees.”

Use metres, seconds, degrees, focal lengths, frame-rate, and aspect ratio wherever they clarify the shot. Avoid excessive precision when the source is only an estimate.

## Step 3 — Example of one shot

```text
Shot 4, from 9.8 to 13.3 seconds.

Camera: 24 mm lens, handheld, at eye height. Track backward along the wet avenue.

Framing: The giant occupies the left half of the frame, with the top of its head cropped out. People run past close to the lens.

Action: At 11.0 seconds, the giant's shoulder strikes the red tower on the right. The tower cracks through its upper third, tilts, and collapses into heavy concrete slabs, bricks, and glass.

End: At 12.6 seconds, a wall of dust rolls down the avenue and completely engulfs the lens.

Light: The street remains in cool blue shadow; warm golden sunlight touches only the upper part of the giant.

Sound: Concrete cracking and glass falling. No music.
```

## Prompt checklist
- Is the subject's identity locked to the correct reference?
- Are location, props, costumes, and geography consistent?
- Is the camera path physically possible?
- Are subject scale and movement weight believable?
- Is every action visible and understandable in the available time?
- Does the shot have a clear beginning, progression, and end frame?
- Are sound and dialogue explicitly specified?
- Are negative constraints useful and not contradictory?
- Have all model limitations and rights been checked?

## Important note for clips longer than one generation
When multiple clips are stitched together, identity, voice, light, music, and motion may drift. Reuse the approved reference images and audio references where the model supports them. For a consistent score, it is often safer to generate or license the music separately and mix it in post-production.
