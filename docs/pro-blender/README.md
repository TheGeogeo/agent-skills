# Pro Blender

Turn a sketch, photo or written brief into an editable Blender scene. The skill guides an agent through sizing parts, checking how they meet and move, and inspecting the result from the intended camera. It also handles focused changes to an existing scene.

For example, a product turntable may look correct from the front while a moving carriage clips a stop behind it. The [worked assembly](../../skills/pro-blender/references/assembly.md#worked-check) shows how to catch that problem from dimensions before committing to a render.

## What you need

- An agent that can read the [skill folder](../../skills/pro-blender/) and work in your project.
- Blender, through its command line or an integration your agent can use. Without it, the agent can still prepare a script and explain what remains unverified.
- Optionally, GPT Image for concept variants or missing views, in a session that already exposes it. Installing the skill does not add image generation. Your references and local previews are enough.

The skill contains instructions and a [sample assembly](../../skills/pro-blender/assets/slider.json), with no scripts. The agent writes any build script in your project to match your Blender version.

[Installation](installation.md) · [Example requests](usage.md) · [Agent instructions](../../skills/pro-blender/SKILL.md)
