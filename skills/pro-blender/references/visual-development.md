# Visual development

## Decide whether an image adds information

Being able to chat about or read images does not mean the session can generate them. Look for an exposed image generation tool, and check whether it accepts a reference image before planning views based on one. Keep private designs on the machine unless the user has authorized the transfer.

| Starting point | Useful next step |
| --- | --- |
| Dimensioned drawings or approved design | Extract landmarks and proportions. Build a rough model directly. |
| One perspective photo | Mark the visible silhouette, symmetry, contact points and occlusions. Estimate hidden features separately. |
| Open design brief | Explore a few distinct silhouettes. Use a single direction if the user delegated the choice and alternatives add little. |
| No authorized image tool | Build variations from simple solids in Blender with one camera and lighting setup. If Blender is unavailable too, describe the options with dimensions. |

If a requested deliverable is itself a generated image and generation is unavailable, say so.

## Direct an image pass

For comparable concepts, keep the same framing, materials, lens, light and scale cue. Vary one decision that affects modeling, such as the support structure of an inspection lamp.

> Full view of a compact inspection lamp on a neutral workbench. Front three-quarter view from just above the head. Satin blue metal base, frosted rectangular diffuser, soft light from camera left. Keep the 160 mm round base and 240 mm head. Show the head supported by a single offset arm. Leave all joints visible. No labels or branding.

For a second option, change only the support to a fork with two pivots. Compare the options by visible balance, range of motion and ease of assembly. If the user asked to pick, stop at the choice. Otherwise proceed with the direction that best fits the brief.

For matching views, condition on the chosen design when supported. Request only views that resolve a modeling question.

> Show this same lamp directly from its right side in orthographic projection. Keep the base, head, pivot locations, number of fasteners and material boundaries unchanged. Include the entire object on a plain background. Keep the base horizontal.

Check whether the joint count, handedness or proportions drifted. Do not invent a hidden mechanism from a contradictory view. When exact agreement matters, render orthographic views from the same Blender geometry.

## Recover a usable scale

In a true orthographic view, divide a known length by its pixel span. If a 160 mm base spans 400 px, an arm width of 35 px corresponds to 14 mm when parallel to the image plane. Calibrate each view independently. Perspective, foreshortening and stylized drawings can invalidate the ratio.

Compare silhouette overlays only after aligning landmarks and camera projection. A mismatch that grows toward the frame edges can indicate a lens mismatch. Check the lens and camera distance before reshaping a model that already matches measured dimensions.
