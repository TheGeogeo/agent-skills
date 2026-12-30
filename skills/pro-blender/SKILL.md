---
name: pro-blender
description: Build or revise detailed 3D models in Blender from a brief, drawings or photos. Use for multipart props, products, machines and vehicles, including editable Blender scenes, product renders, turntables and animated assemblies. Skip for standalone image generation or embedding an existing model on a website.
license: MIT
metadata:
  version: "1.0.0"
  repository: "https://github.com/TheGeogeo/agent-skills"
---

# Pro Blender

Work backwards from the closest view and the required motion. A hinge visible in a close-up needs a believable pivot and clearance. A distant fixed hinge may only need a convincing outline.

## Choose the shortest useful path

- Identify the Blender executable and version, or the available scene integration. If neither is accessible, deliver a project-specific Blender Python script with run instructions and mark it unexecuted. Never report a scene or render that was not produced.
- For an existing scene, inspect its units, collections, transforms, dependencies and animation first. Keep unrelated work intact and save a separate revision unless replacement was requested.
- For a small edit, change the relevant geometry or material, compare against the original from the same camera and skip the other stages.
- For a new assembly, follow the sections below. A request for a plan or concepts ends at that deliverable.

## Resolve the design

1. Extract the requested outputs, fixed dimensions, visible features, moving parts, framing and delivery constraints. Separate design drawings from examples of lighting or finish. Ask only about missing choices that materially affect the result and cannot be inferred.
2. Use an existing design directly. When concepts or missing views would help, prefer **GPT Image** if the host offers it and its use is authorized. Otherwise use supplied material or rough local renders. Do not silently switch generators. Follow [visual development](references/visual-development.md) in both cases.
3. Treat generated views as design suggestions. The user's brief and reliable dimensions win any conflict. State important estimates.
4. Define observable acceptance before detailing: critical joins, intended gaps, motion range, silhouette and output requirements. Keep it stable unless the user changes it.

## Build and inspect

1. For a multipart model, follow [assembly design](references/assembly.md). Record dimensions, coordinate conventions and shared interfaces once in the project, drive the model from them and check the arithmetic before building detail.
2. Block out the volumes, attachment points and pivots. Check front, side and hero views, plus motion extremes. Preview the intended camera and lighting while they are still cheap to change.
3. Refine one functional group at a time: largest shapes, then joints and edge profiles, then surface detail visible at delivery size. Keep stable names, editable parts and shared materials. Recheck neighboring groups after changing a shared dimension.
4. Use [Blender execution and review](references/render-review.md) for scripted builds, scene checks, previews and final output. Compare the evidence to the brief, correct the most consequential mismatch and repeat the affected checks. If the same defect persists, revisit its assumed cause before rendering again.

Work in one session by default. When separate agents are explicitly authorized and available, give each builder a disjoint module and the same dimensions. One coordinator keeps the shared interfaces and the final assembly. Label self-review accurately.

## Deliver

Return the artifacts with their paths, key measured results, assumptions still affecting the design and the checks that could not run. Distinguish generated concepts, previews and final renders. Get approval for any new spend or transfer of private material.
