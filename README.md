# Superpowers for GitHub Copilot

A port of [obra/superpowers](https://github.com/obra/superpowers) (v5.0.6) for GitHub Copilot.

Superpowers is a complete software development methodology for your coding agents — brainstorming, TDD, systematic debugging, planning, code review, and more. This version is adapted to work with GitHub Copilot's custom instructions and Agent Skills system.

## Installation

### Option 1: Copy into your repo

Copy the `.github/` directory and `AGENTS.md` into the root of your repository:

```bash
# From this directory
cp -r .github/ /path/to/your/repo/.github/
cp AGENTS.md /path/to/your/repo/AGENTS.md
```

> **Important:** If you already have a `.github/copilot-instructions.md`, merge the contents rather than overwriting.

### Option 2: Global install (applies to all your repos)

Skills can be installed globally, but the bootstrap instructions (`copilot-instructions.md` and `AGENTS.md`) need a bit of extra setup since Copilot doesn't have a single global config file.

**Step 1: Install skills globally**

```bash
mkdir -p ~/.copilot/skills
cp -r .github/skills/* ~/.copilot/skills/
```

This makes all 14 skills available in every repo.

**Step 2: Set up global AGENTS.md (for Copilot CLI)**

```bash
cp AGENTS.md ~/.copilot/AGENTS.md
```

Then add this to your shell profile (`.bashrc`, `.zshrc`, etc.):

```bash
export COPILOT_CUSTOM_INSTRUCTIONS_DIRS="$HOME/.copilot"
```

Reload your shell (`source ~/.zshrc` or open a new terminal) for it to take effect.

**Step 3: Set up personal instructions (for VS Code)**

Copilot Chat in VS Code supports personal instruction files that apply to all workspaces:

1. Open the Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`)
2. Run `Chat: Open Chat Customizations`
3. Create a new personal instruction and paste the contents of `copilot-instructions.md`

This ensures the bootstrap instructions (skill inventory, workflow overview, platform adaptation notes) are present in every VS Code Copilot session.

**Quick copy-paste version:**

```bash
# All three steps at once
mkdir -p ~/.copilot/skills
cp -r .github/skills/* ~/.copilot/skills/
cp AGENTS.md ~/.copilot/AGENTS.md
echo 'export COPILOT_CUSTOM_INSTRUCTIONS_DIRS="$HOME/.copilot"' >> ~/.zshrc
source ~/.zshrc
```

Then do the VS Code personal instructions step manually.

### Verify Installation

Start a new Copilot Chat session and ask for something that should trigger a skill (e.g., "help me plan this feature" or "let's debug this issue"). Copilot should automatically invoke the relevant superpowers skill.

In VS Code, you can check the **References** list at the bottom of a Copilot Chat response — if instructions are being picked up, you'll see them listed there.

In Copilot CLI, run `/skills list` to see available skills.

## What's Inside

### Skills Library

**Core Workflow:**
- **brainstorming** — Socratic design refinement before coding
- **writing-plans** — Detailed implementation plans with TDD
- **executing-plans** — Batch execution with checkpoints
- **subagent-driven-development** — Fast iteration with two-stage review

**Testing & Debugging:**
- **test-driven-development** — RED-GREEN-REFACTOR cycle
- **systematic-debugging** — 4-phase root cause process
- **verification-before-completion** — Evidence before claims

**Collaboration:**
- **requesting-code-review** — Pre-review checklist and agent dispatch
- **receiving-code-review** — Technical rigor over performative agreement
- **dispatching-parallel-agents** — Concurrent task workflows

**Git Workflow:**
- **using-git-worktrees** — Parallel development branches
- **finishing-a-development-branch** — Merge/PR decision workflow

**Meta:**
- **using-superpowers** — Introduction to the skills system
- **writing-skills** — Create new skills following best practices

## Differences from Original

This port adapts the original Claude Code plugin for Copilot's ecosystem:

| Feature | Original (Claude Code) | This Port (Copilot) |
|---------|----------------------|---------------------|
| Entry point | Session-start hook | `.github/copilot-instructions.md` + `AGENTS.md` |
| Skills location | Plugin's `skills/` dir | `.github/skills/` |
| Skill loading | `Skill` tool | Copilot auto-detection + `/skill-name` |
| Task tracking | `TodoWrite` tool | Checkbox lists in plan files |
| Subagents | `Task` tool | Copilot agent mode (when available) |
| Config reference | `CLAUDE.md` | `AGENTS.md` |

### Limitations

- **Subagent dispatch:** Copilot's agent mode may not support the same level of subagent orchestration as Claude Code. Skills that rely heavily on subagent dispatch (like `subagent-driven-development`) will work best with Copilot's coding agent in agent mode. Otherwise, execute tasks inline.
- **Session hooks:** There's no automatic session-start hook in Copilot. The bootstrap instructions in `copilot-instructions.md` and `AGENTS.md` serve this purpose instead.
- **Premium tokens:** Skills work with any model Copilot routes to, including free-tier models. Quality may vary depending on the model's capability.

## Works Best With

- **VS Code** with Copilot Chat in agent mode
- **GitHub.com** with Copilot coding agent
- **Copilot CLI** with agent skills support

## Credits

Original Superpowers by [Jesse Vincent](https://blog.fsck.com) and [Prime Radiant](https://primeradiant.com). Licensed under MIT.

This port is an unofficial community adaptation. For the canonical version, see [github.com/obra/superpowers](https://github.com/obra/superpowers).

## License

MIT License — same as the original.
