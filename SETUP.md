# Claude + Copilot Cowork Scaffold

A VS Code workspace setup that pairs GitHub Copilot (inline completions) with Claude Code (agentic tasks) into a Cowork-like environment.

## How it works

| Tool | Role |
|---|---|
| **GitHub Copilot** | Inline code completions as you type |
| **Claude Code** | Agentic tasks in the terminal — file editing, research, spec writing, memory |
| **CLAUDE.md** | Persistent project context Claude reads automatically every session |
| **TASKS.md** | Shared task list updated via slash commands |
| **`.claude/commands/`** | Custom slash commands = Cowork-style skills |

---

## Setup

### 1. Install Claude Code
```bash
npm install -g @anthropic-ai/claude-code
```

### 2. Copy scaffold into your project root
Copy everything from this folder into your project root. Files that already exist (like `.vscode/`) should be merged, not replaced.

### 3. Open the workspace
```bash
code workspace.code-workspace
```
Or rename `workspace.code-workspace` to `<your-project>.code-workspace`.

### 4. Install recommended extensions
VS Code will prompt you — accept all recommendations. Key ones:
- `GitHub.copilot` + `GitHub.copilot-chat`
- `anthropic.claude-code` (Claude Code IDE integration)
- `gruntfuggly.todo-tree` (surfaces TODO/TASK/CLAUDE tags)

### 5. Fill in CLAUDE.md
Edit `CLAUDE.md` with your real project name, stack, and architecture. Claude reads this every session.

---

## Slash Commands

Run these inside Claude Code (`claude` in terminal):

| Command | What it does |
|---|---|
| `/remember <note>` | Saves a note to CLAUDE.md |
| `/task <description>` | Adds a task to TASKS.md |
| `/done <task>` | Marks a task complete in TASKS.md |
| `/standup` | Generates a standup from tasks + recent commits |
| `/spec <feature>` | Writes a full PRD to `specs/<feature>.md` |
| `/review [file or "staged"]` | Reviews code for bugs, security, performance |
| `/research <topic>` | Researches a topic and saves findings to `research/` |

---

## VS Code Tasks

Access via `Terminal → Run Task` or `Cmd+Shift+P → Tasks: Run Task`:

- **Claude: Start** — opens Claude Code in a dedicated terminal panel
- **Claude: Run /standup** — runs standup non-interactively and prints output
- **Claude: Review staged changes** — reviews your staged git diff
- **Claude: Update memory** — prompts for a note and saves it to CLAUDE.md

---

## Copilot + Claude: who does what?

Use **Copilot** for:
- Line/function completions while typing
- Quick one-liners in Copilot Chat
- Autocomplete in boilerplate-heavy files

Use **Claude Code** for:
- Anything touching multiple files
- Tasks with memory/context (it reads CLAUDE.md)
- Research, spec writing, code review
- Anything you'd describe as a "workflow" rather than a completion

---

## File layout after setup

```
your-project/
├── CLAUDE.md              ← project memory (Claude reads this automatically)
├── TASKS.md               ← shared task list
├── workspace.code-workspace
├── .vscode/
│   ├── extensions.json
│   ├── settings.json
│   └── tasks.json
├── .claude/
│   └── commands/          ← slash commands (skills)
│       ├── remember.md
│       ├── task.md
│       ├── done.md
│       ├── standup.md
│       ├── spec.md
│       ├── review.md
│       └── research.md
├── memory/                ← optional: longer-form reference docs
├── specs/                 ← created by /spec
└── research/              ← created by /research
```
