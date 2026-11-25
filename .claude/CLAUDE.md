The rules shared by every coding agent are in the file Codex reads, imported on the next line. Edit them there. This file holds only what is specific to Claude Code.

@~/.codex/AGENTS.md

# Subagent Models: Never Fable

**Agents I spawn never run on Fable.** Fable has its own weekly cap (50% of the
weekly budget), and a 19-agent Fable workflow on 2026-11-16 used that entire cap
in one afternoon, locking Fable out for the rest of the week.

- **Workflow scripts:** pass `model` on every `agent()` call. Use `'opus'` by
  default, and `'sonnet'` or `'haiku'` for mechanical stages. Never leave it
  unset: an agent without it inherits the session model, which may be Fable.
  This overrides the workflow-authoring skill's "default to omitting model".
- **Agent tool:** set `model` to `opus`, `sonnet` or `haiku`, never `fable`.
  Don't use `subagent_type: "fork"` for heavy work while the session is on
  Fable, because a fork always runs on the parent's model and ignores `model`.
- **The parent session** may stay on Fable. The rule applies to the agents it spawns.
- **Exception:** only when I explicitly ask for Fable agents in that request.

# Tool Usage - Skills

**When you need to check what a skill contains or get guidance from it, invoke it with the `Skill` tool** - don't search the filesystem for skill files. The `Skill` tool is the correct way to access skill content.

Example: If asked "does the <skill-name> skill have X?", do this:
```
<invoke name="Skill">
  <parameter name="skill"><skill-name></parameter>
</invoke>
```

NOT this:
```
<invoke name="Read">
  <parameter name="file_path">~/.claude/skills/<skill-name>/SKILL.md</parameter>
</invoke>
```

# Codex MCP Usage

The tool is `mcp__codex-swarm__codex` (the MCP server is named `codex-swarm`, not
`codex` -- `mcp__codex__codex` does not exist and will fail as an unknown tool).

**The server documents its own semantics in its tool descriptions**: when to use
async over sync and the client-side timeout that forces it, why `codex_wait` must
be called in the same turn, why not to shorten its timeout, and when a reported
failure is not a real failure. Read them there instead of duplicating them here.
Source lives in `~/Programming/codex-mcp-async`, shipped as `codex-mcp-swarm` on
PyPI; if guidance is missing or wrong, fix the tool description rather than this
file, so every client gets it.

Host-specific facts the server cannot know:

- **Never specify the `model` parameter.** This host starts the server with
  `-c model=gpt-6.2-sol -c model_reasoning_effort=max`, so every call already
  runs the intended model. Passing `model` only swaps it for a worse one.
- **Do not pass `sandbox` or `approval-policy`.** The server is started with
  `-c approval_policy=never -c sandbox_mode=danger-full-access`, and a per-call
  value *overrides* that default -- so passing `workspace-write` "to be safe"
  silently restricts Codex below what this host intends. Pass one only when
  deliberately boxing a task in.

**Treat Codex as a competent coworker.** Do NOT paste full diffs, file contents,
or large context into the Codex prompt. Codex has its own tools -- it can run
`git diff`, read files, and search code with grep/glob. Give it a concise task
description and let it explore the codebase itself. In a git repo, just tell it
what to review/do and it will run the appropriate git commands.

**There is no semantic code search.** `claude-context` was removed on 2026-08-11
from Claude Code, from `~/.codex/config.toml`, and from every project `.mcp.json`.
Do not reference `search_code`, `index_codebase`, or any `mcp__claude-context__*`
tool -- none of them exist for either side.

# Host-specific / personal overrides

Machine-local instructions (personal context, infrastructure, host-specific skill routing, private paths) live in an untracked local file imported below. It is absent on fresh clones / other machines, in which case only the shared instructions above apply.

@~/.claude/CLAUDE.local.md
