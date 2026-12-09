# Claude Code tooling: install prompt

Paste everything inside the block below into a Claude Code session opened on this folder.

```text
Install the tools below for this Godot project, one at a time, in the order listed. Read CLAUDE.md first for the project context: "The Last Thread", a 2D side-scrolling Metroidvania made with Godot 4.7.2, VS Code, LDtk and possibly Aseprite. The art will be pixel art or hand-drawn.

Machine facts (already checked):
- Godot 4.7.2 editor: C:\Program Files (x86)\Godot\Versions\v4.7.2\Godot_v4.7.2-stable_win64.exe
- Godot 4.7.2 console: C:\Program Files (x86)\Godot\Versions\v4.7.2\Godot_v4.7.2-stable_win64_console.exe
- Node 24 (npx), uv/uvx, git + git-lfs, gh are installed. Windows, PowerShell.
- The `claude` CLI may not be on PATH. If `claude mcp add` isn't available, add the server by editing this project's `.mcp.json` yourself (same shape the README shows for Claude Desktop/Code), then tell me to restart the session.

Rules for every item:
1. Open the repo and read its README, plus its SKILL.md if it is a skill. Before installing anything, tell me in 2–3 lines what it does, what it will install, and where. Use the install command from the README; don't guess one.
2. Ask me "Install? (yes / skip)" and wait for my answer. Never install two items at once.
3. Put skills in this project's `.claude/skills/` folder, not in ~/.claude. Register MCP servers in this project's `.mcp.json`.
4. If the repo is deprecated, archived, has no commits in over a year, says it doesn't support Godot 4.x, or asks for an API key or payment, say so and let me decide.
5. Don't run any script from a cloned repo until you've read what it does. Never put secrets into tracked files.
6. After each install, check that it works (the server is listed / starts, or the skill folder and its SKILL.md frontmatter are in place). Then tell me if I need to restart Claude Code before it takes effect.
7. Keep the checklist in `docs/claude-tooling.md` current: mark each item installed, skipped or failed, plus a one-line note. Update it after every item.

Items:

Godot and code
1. context7 MCP (up-to-date Godot docs) — https://github.com/upstash/context7
2. godot-gdscript skill — https://github.com/gamedev-skills/awesome-gamedev-agent-skills (only the `godot-gdscript` skill)
3. godot-gdscript-patterns skill — https://github.com/wshobson/agents (only that skill, from plugins/game-development)
4. Godot skill (GdUnit4 tests, exports) — https://github.com/Randroids-Dojo/Godot-Claude-Skills (it says it's deprecated; use the marketplace version it points to)
5. Godot MCP server — https://github.com/Coding-Solo/godot-mcp (GODOT_PATH = the console exe above)
6. Godot MCP Runtime (screenshots of the running game) — https://github.com/Erodenn/godot-mcp-runtime (ask whether I want this in addition to #5)
7. Claude Code Game Studios — https://github.com/Donchitos/Claude-Code-Game-Studios (list which agents/skills it adds before installing; I may want only some; it must not overwrite CLAUDE.md)

Level authoring
8. LDtk Importer Godot plugin — https://github.com/heygleeson/godot-ldtk-importer (a Godot addon, not a Claude tool: put it in `addons/`, check that it loads with Godot 4.7.2 by running the console exe with `--headless --path . --editor --quit`, and tell me to enable it under Project Settings → Plugins)

Art
9. Aseprite MCP — https://github.com/diivi/aseprite-mcp (ask for my Aseprite path first; skip if I say I'm not using Aseprite)
10. pixel-mcp — https://github.com/willibrandon/pixel-mcp (an alternative to #9; ask which one I want, not both)
11. pixelcore — https://github.com/xikhar/pixelcore (only if I confirm the pixel-art direction)

Audio
12. sound-design skill and design-film-score skill — check whether they are already available in this session (skills list / plugins). If not, tell me how to enable them; don't fetch copies from random sources.

Design and docs
13. create-design-md skill — https://github.com/ibelick/skills/blob/main/skills/create-design-md/SKILL.md
14. ui-skills-root skill — https://github.com/ibelick/skills/blob/main/skills/ui-skills-root/SKILL.md

Optional (ask before even looking at these)
15. make-the-film — https://github.com/JamesDimachkie/make-the-film
16. clara — https://github.com/sherwinvishesh/clara

When everything is done, show me the final checklist and every restart or manual step still left for me.
```
