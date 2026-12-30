# 02 — Character, Prop, and Location Reference Sheets

Use separate, controlled reference sheets to keep character identity, costume, props, and locations consistent across generated shots. These examples are for an original fictional giant gorilla story. Adapt them to the needs of the actual film.

## Reference-sheet rules
- Create one subject per image: no collages, labels, split screens, or layout boards unless explicitly needed.
- Use a neutral, consistent background and lighting for identity sheets.
- Create front, profile, rear, and body views as separate sheets.
- Keep the first approved reference image available when generating later views of the same character.
- Use the first approved reference as an identity anchor; describe which features must remain unchanged.
- Separate the head from the body when the generation workflow needs independent identity control.
- Keep the same reference ID and character name across the prompt library.
- Do not use an identifiable real person's face or voice without the necessary permission.

## Example: original colossal gorilla

The fictional creature has very long ivory-white fur with moss-green tips, charcoal skin, weathered grey granite plates on the crown and brow, moss, ferns, and tiny roots. It is calm, tired, intelligent, and protective. The baby gorilla has short ivory fur and no granite plates.

### 1. Head — straight front view
```text
Wildlife reference photograph, straight front view of one head, filling the frame. An original colossal male gorilla. Very long shaggy ivory-white fur around the face, damp and stained moss green at the tips. Dark charcoal skin, heavy brow ridge, deep natural wrinkles, wide flat nose with wet nostrils, mouth closed. Small amber-brown eyes, calm, tired and intelligent, looking straight into the lens. Along the crown and the brow grows a crust of weathered grey granite, like natural rock plates fused with the fur, with moss, small ferns and tiny roots in the cracks. No scars, no armour, no clothing. Even overcast light, plain flat mid-grey background. Shot on a 100 mm lens, every hair and pore readable, natural colour, one single head, centred. No text, no logo, no frame, no collage.
```

### 2. Head — exact left profile
```text
The same gorilla as in the reference image: same long ivory-white fur with moss green tips, same charcoal skin, same grey granite plates with moss and ferns on the crown. Exact left profile of the head, facing the left edge of the frame, mouth closed, amber eye visible, granite plates running from the brow back over the top of the skull. Wildlife reference photograph, even overcast light, plain flat mid-grey background, 100 mm lens, natural colour, one single head, centred. No text, no logo, no collage.
```

### 3. Body — straight front view, head excluded
```text
Body reference photograph of the same gorilla as in the reference image: same long ivory-white fur with moss green tips, same charcoal skin, same grey granite plates with moss and ferns. Straight front view, the animal stands upright on two legs with its very long arms hanging. The frame is cropped at the base of the neck: the head is outside the top edge of the picture, and everything from the neck down to the feet is visible. Broad bare charcoal chest, huge dark hands with heavy knuckles, short strong legs. Granite plates, moss, ferns and one small tree grow on the shoulders. Even overcast light, plain flat mid-grey background and floor, 50 mm lens, natural colour. One animal. No text, no logo, no collage.
```

### 4. Body — exact side view, head excluded
```text
Body reference photograph of the same gorilla as in the reference image: same long ivory-white fur with moss green tips, same charcoal skin, same grey granite plates with moss and ferns. Exact side view, walking on its knuckles towards the left. The frame is cropped at the neck: the head is outside the left edge of the picture, and the shoulder, the whole back, both arms, the hands, the rump and the legs are visible. The back rises like a small hill: granite slabs, moss, ferns, vines and three little rainforest trees rooted in the fur. Even overcast light, plain flat mid-grey background and floor, 50 mm lens, natural colour. One animal. No text, no logo, no collage.
```

### 5. Remove only the head from an existing body sheet
Use this as an image-editing instruction with the approved body sheet as the input image.
```text
Edit this picture. Remove ONLY the head of the animal, with its beard and the fur around the face. Keep everything else exactly as it is, in exactly the same position and size: the body, both arms, the hands, the chest, the legs, the shoulders with the rocks, the moss and the little tree, the light, the framing and the plain grey background. Where the head was there is only plain grey background. The neck ends low between the shoulders in a soft natural tuft of short ivory fur with a little moss, like a creature costume standing without its mask. Clean and calm, no wound, no blood, no hole. No text.
```

### 6. Rear view — back shaped like a hill
```text
The same gorilla as in the reference image, seen from behind and slightly above, sitting curled up asleep with its head tucked down in front of it and hidden. From this angle its back looks like a rounded granite hill covered in rainforest: big grey rock slabs, moss, ferns, hanging vines and a dozen small trees, with long ivory-white fur showing between the rocks and along the edges. Reference photograph, even overcast light, plain flat mid-grey background, 50 mm lens, natural colour. One animal. No text, no logo, no buildings, no collage.
```

### 7. Infant gorilla
```text
The infant of the gorilla in the reference image, same species: short fluffy ivory-white fur, smooth charcoal face, large round amber eyes, small ears, one little tuft of green moss with a tiny fern on the crown, no rocks at all. Sitting on a plain floor, full body, straight front view, both hands on the floor, mouth closed, curious and a little scared. Real young animal, wildlife reference photograph, even overcast light, plain flat mid-grey background, 70 mm lens, natural colour. One animal. No text, no logo, no collage.
```

### 8. Red tower
```text
Prop reference photograph of one building, isolated. An invented 1970s concrete apartment tower, 24 floors, about 80 metres tall, simple rectangular block, painted a faded brick red that has peeled in places. Repeating small balconies with laundry, air conditioners and satellite dishes, stained concrete slabs, two blue plastic water tanks on the flat roof. Three-quarter view from street level far away, straight verticals, the whole building visible from the ground to the roof, one clean corner facing the camera. Soft overcast light, plain flat mid-grey background, nothing else around it. No signs, no letters, no people, no logo.
```

### 9. Fictional Brazilian coastal city
```text
Location photograph of an invented Brazilian seaside city, squeezed between steep granite hills covered in rainforest and a grey sea. Late afternoon after heavy rain, low sun breaking through storm clouds from behind the hills, wet concrete apartment blocks from the 1970s packed close together, blue plastic water tanks on the roofs, tangled power lines, puddles shining on a long straight avenue, mist caught between the hills. One of the hills in the distance is rounder and paler than the others. High view from a rooftop, 35 mm lens, real photograph, natural contrast, fine grain. No famous landmark, no statue, no cable car, no text, no signs, no logo.
```

## Consistency workflow
1. Approve the front head sheet first.
2. Generate the profile sheet using the front sheet as the identity reference.
3. Generate body sheets from the approved head/character reference and keep the head out of the crop as specified.
4. Generate the rear view and the infant separately.
5. Generate the red tower and city as isolated location/prop references.
6. Create an asset manifest entry for every approved sheet.
7. Test all references in a simple two-shot sequence before attempting complex action.

## Quality-control checklist
- Does the face remain the same across front and profile views?
- Are fur colour, moss tips, granite plates, eyes, skin, and proportions consistent?
- Are there accidental extra limbs, fingers, duplicate trees, or duplicate characters?
- Does the scale of the creature match the intended story world?
- Are the tower's floor count, balconies, roof tanks, and colour consistent?
- Does the city preserve geography, coastline, hill shapes, and street direction?
- Are the generated images free of text, logos, watermarks, and unwanted framing?
- Are tool/model terms and source-image rights recorded?
