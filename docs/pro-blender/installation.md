# Install Pro Blender

Copy the entire [pro-blender directory](../../skills/pro-blender/) into your agent's skills folder. The [repository README](../../README.md#installation) lists the folders for Claude Code and Codex, and explains updates. The same files work with both agents.

Start a new session, then invoke the skill with `/pro-blender` in Claude Code or `$pro-blender` in Codex.

## Check the setup

1. Try the [planning example](usage.md#check-a-design-without-rendering). It reads the included data without launching a render.
2. Before asking for a scene, confirm that your agent can run `blender --version` or reach your Blender integration. Give it the executable path if Blender is outside your search path or you have several versions.
