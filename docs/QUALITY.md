# Reference and motion review

## Image to model

1. Confirm the subject, art direction, body proportions, approved height and production use. Present full silhouettes for character comparisons. Use a fixed neutral pose for modeling.
2. Match scale, framing, lighting and floor across front, back, character left and character right. Record which way the character faces. Prefer four orthographic renders of the same geometry where accuracy is essential.
3. Use a mannequin, silhouette, depth or normal guide for structure. Keep the final artwork consistent. Avoid pasting guide renders over finished art. A guide cannot guarantee consistent generation.
4. Inspect both hands at full size. For ordinary human hands check five digits, thumb orientation relative to the palm, occlusion, consistent thickness, finger spacing and wrist transitions. Do not force hidden fingers into view. Check elbow and knee direction, hair volume, seams and clothing folds across views.
5. Flag uncertain regions. Redraw faulty views from approved references when patching would distort them. Keep a transparent master and four aligned PNGs. Compare the imported model against the reference before approving geometry.

## Deformation suite

Inspect rest, head turn in both directions, shoulders overhead, elbows, palm rotation, curl, point, grip, walk, run, crouch, sit and kneel. Include front, side and close views, normal and slow playback. Check both cheeks follow the head, lips close at rest, fingers avoid the palm, joints retain volume, feet stay planted and fabric clears legs. Verify deliberate asymmetry survives. Record frame numbers and repeat failed poses after correction.

A prior single-character feasibility study tested a 56-bone rig, finger animation and two mouth shapes. It exposed face weighting, skirt compression, fixed body coordinates and a silent failure where a model export retained shape names but lost motion. Treat this as a regression list. The source assets are outside this repository.

## Runtime cost and delivery

Keep source and editable rig separate. For a fresh external autorig, prepare an unrigged neutral FBX. For Unity test a rigged FBX with the appropriate Generic or Humanoid mapping. Use GLB for browser delivery. Reimport and compare animated values at silence, speech, lip rounding and hand poses. A correct editor preview alone cannot verify the delivered file.

Measure mesh, textures, weights, blend shapes, animation tracks, joint counts, per-vertex influences, frame time and memory separately. Use the same camera, device and number of instances. Compare facial and body detail levels at gameplay distances. Keep detailed controls in the master, bake runtime motion and choose budgets from measurements. No universal bone count or texture limit is implied.
