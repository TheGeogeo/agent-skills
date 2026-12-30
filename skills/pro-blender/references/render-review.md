# Blender execution and review

## Run a reproducible build

Use the project's existing runner when it works. Otherwise create a project-local script for the installed Blender version. For a new scene, an example invocation from the project directory is

```sh
blender --background --factory-startup --disable-autoexec --python-exit-code 1 --python build.py
```

Here `build.py` is the project script you write. Use the resolved executable, quoting paths for the current shell. For an existing file, pass a working copy before `--python`. Keep embedded scripts disabled unless reviewed and authorized.

- Resolve paths relative to the project script. For a fresh build remove factory objects from the new scene. On rebuilds isolate generated objects in named collections so edits elsewhere survive.
- Prefer the data API for linking objects, parenting, materials and animation. When an operator needs an active object, mode or selection, set that context deliberately. Background mode has no interactive viewport.
- Apply scale where needed for predictable bevel widths on new meshes. Preserve existing rig and constraint transforms.
- Set the active camera, resolution percentage, color management, engine and output path explicitly for new shots. Keep previews separate from delivery files.
- Log the Blender version, command, exit status and errors. On failure, start from the first relevant traceback.

## Inspect the geometry Blender actually evaluates

Set the scene frame with `scene.frame_set(frame)`. Obtain an updated dependency graph and use evaluated objects for measurements. For tight world bounds, transform evaluated mesh vertices with the evaluated world matrix. Include instances using their instance transforms. Release temporary meshes with `to_mesh_clear()` on the object that created them.

Check joins against the specified contact planes or clearances. Inspect silhouette, shading seams, flipped normals, unintended duplicate surfaces and visible support points. Use a neutral material pass to isolate shape from lighting and a close-up or wire overlay to diagnose a specific defect. Open surfaces can be intentional. Require a closed mesh only where the output needs it.

## Review a shot

1. Test framing at preview resolution. Use a broad key to reveal curvature and a contrasting reflection to read edge profiles. Check shadows and highlights on the actual materials. Compare the same camera before and after each correction.
2. For a seamless turntable of `N` frames beginning at frame 1, use `angle = 2π × (frame - 1) / N`. With linear rotation keys at 1 and N+1, render only 1 through N. Keep the rotation root at the intended center. Check the last-to-first transition.
3. For motion, inspect the start, end, fastest movement and closest approach. Scrub or review a continuous preview for pops, sliding contacts or flicker. Bake history-dependent simulations before rendering frames out of order.
4. If comparing against a finish reference, match display scale, crop and exposure where appropriate. Evaluate silhouette, material response, lighting and motion separately. Record the most visible issue with a frame or crop, likely cause and next check. If images cannot be viewed, report only the numerical checks completed.

## Verify the delivery

- **Editable scene.** Save to the intended path and reopen in a clean process. Check linked assets, missing textures, camera, frame range and the hero pose. Include authorized dependencies or document what must remain linked.
- **Still.** Inspect the final file at delivery resolution. Confirm format, pixel dimensions, crop and requested alpha. Check fine edges and noise at full size.
- **Sequence or video.** Time a representative final frame before a long render. Use a numbered image sequence when practical. On resume, skip only readable frames from the same settings and build. Verify the expected range, dimensions and decodability. Check the encoded duration, frame rate and playback if a movie was requested.
- **Export.** Reimport into a clean scene or inspect in the target viewer. Check scale, orientation, materials and requested animation. Keep the editable source separate from any destructive export preparation.
