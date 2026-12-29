<p align="center">
  <img src="./assets/readme-cover.webp" alt="Auto-Evolution: a nautilus whose newest chamber is coral" width="100%">
</p>

# Auto-Evolution

**English** · [中文](README.zh.md)

**Your agent fixed this last Tuesday. Give it a way to remember.**

A nautilus adds one chamber at a time and never discards the old ones. Auto-Evolution does the same for Claude Code: when a command fails, the scene is saved to a draft. You add the cause and the fix. The draft becomes a skill the agent can read next time.

It is a set of shell scripts and Markdown files. No server, no database, and nothing leaves your machine.

<p align="center">
  <img src="./assets/figure-evolution.svg" alt="Five steps from failure to skill, drawn beside a nautilus shell. Scripts do the first three: capture the command and error in episodes.jsonl, write a draft with blanks to fill, and list repeated work at session end. A person does the last two: judge the cause, and keep the result in the community folder." width="100%">
</p>

## What a failure leaves behind

A build fails right after the agent read a skill called `api/retry.md`. This is the draft it leaves, shortened:

```markdown
---
name: auto-error-20261229-075517
type: error
skill_context: api/retry.md
status: pending
---

# Error: error TS2532: Object is possibly undefined.

## Command
npm run build
Exit code: 2

## Context
- Last skill used: api/retry.md

## Analysis
- **Symptom**: TODO - describe what happened
- **Cause**: TODO - explain why
- **Fix**: TODO - how to resolve
```

The machine records what it can observe: the command, the output, and the last skill in use. It leaves the cause blank, because that is the part it cannot know. You fill it in, or ask Claude to propose an answer and check it.

## Three kinds of memory

| | Holds | Written by |
|---|---|---|
| **Episodes** | What happened: skills opened, commands run, failures | The hooks, one line per event |
| **Patterns** | What keeps happening | Claude, when you run `/evolve` |
| **Skills** | What to do about it | You and Claude, from a draft |

Each step up is a judgement, so each step up needs a person.

## Set it up

You need Claude Code, Bash and `jq`.

**1. Install into your project**

```bash
curl -fsSL https://raw.githubusercontent.com/MavCui/Auto-Evolution-Agent-Skills/main/install.sh | bash
```

**2. Add the adapter.** Claude Code sends each event as [JSON on standard input](https://code.claude.com/docs/en/hooks), while the capture script expects arguments. Save this as `.claude/skills/evolution/hooks/stdin.sh`:

```bash
#!/bin/bash
# Claude Code sends each event as JSON on stdin. This turns it into arguments.
here="$(cd "$(dirname "$0")" && pwd)"
event="$(cat)"
get() { jq -r "$1 // empty" <<<"$event"; }

case "$(get .hook_event_name)" in
  PreToolUse)
    bash "$here/capture.sh" "$(get .tool_name)" "$(jq -c .tool_input <<<"$event")" ;;
  PostToolUse)
    bash "$here/capture.sh" post-bash "" 0 ;;
  PostToolUseFailure)
    error="$(get .error)"
    code="$(sed -nE '1s/^Exit code ([0-9]+).*/\1/p' <<<"$error")"
    [ -n "$code" ] && error="$(tail -n +2 <<<"$error")"
    bash "$here/capture.sh" post-bash "$error" "${code:-1}" ;;
  SessionEnd)
    bash "$here/reflect.sh" ;;
esac
```

**3. Register it** in `.claude/settings.json`:

```json
{
  "hooks": {
    "PreToolUse": [
      { "matcher": "Read|Write|Edit|Bash",
        "hooks": [{ "type": "command", "command": "bash .claude/skills/evolution/hooks/stdin.sh" }] }
    ],
    "PostToolUse": [
      { "matcher": "Bash",
        "hooks": [{ "type": "command", "command": "bash .claude/skills/evolution/hooks/stdin.sh" }] }
    ],
    "PostToolUseFailure": [
      { "matcher": "Bash",
        "hooks": [{ "type": "command", "command": "bash .claude/skills/evolution/hooks/stdin.sh" }] }
    ],
    "SessionEnd": [
      { "hooks": [{ "type": "command", "command": "bash .claude/skills/evolution/hooks/stdin.sh", "timeout": 10 }] }
    ]
  }
}
```

This replaces the bundled `settings.example.json`, which passes shell variables that Claude Code does not set.

**4. Start clean.** The repository ships with sample events so the dashboard has something to show. Empty them before your first session:

```bash
: > .claude/skills/evolution/memory/episodes.jsonl
echo '{"patterns": [], "updated": ""}' > .claude/skills/evolution/memory/patterns.json
```

## Living with it

Work as usual. When you want to look back, ask:

| Say | You get |
|---|---|
| `/retrospective` | A review of what the session taught you |
| `/evolve` | Drafts and patterns turned into a proposed skill |
| `/dashboard` | The memory, drawn as a page |

These are instructions in [`SKILL.md`](skills/evolution/SKILL.md) that Claude follows, not separate programs.

<details>
<summary><strong>See the dashboard</strong> (sample data)</summary>

<p align="center">
  <img src="docs/dashboard-preview.png" alt="Dashboard with sample data: 9 skills used, 40 episodes, 5 patterns, and lists of recent activity and suggestions" width="800">
</p>

</details>

<details>
<summary><strong>What is on disk</strong></summary>

```text
.claude/skills/evolution/
├── SKILL.md            entry point for Claude
├── config.json         capture settings
├── hooks/              capture.sh, reflect.sh, lib.sh
├── memory/
│   ├── episodes.jsonl  raw events
│   ├── patterns.json   recurring behaviour
│   └── drafts/         waiting for your judgement
├── reports/            session reports, dashboard.html
├── templates/          skill.md, error.md
└── community/          skills you kept
```

</details>

## Know before you rely on it

- **Drafts contain command output.** Read them before you commit; an error message can include a token or a path.
- **An empty search counts as a failure until you fix one setting.** The bundled filter does not match. In `config.json`, set `"ignore_command_patterns": "(^| )(rg|grep|test)( |$)"` and searches that find nothing stop creating drafts.
- **Nothing expires by itself.** The retention periods in `config.json` describe the intended policy. No script deletes old events yet.
- **`improvements.md` may be missing.** The session report is always written first. The suggestions file is skipped when every failure is already linked to a skill.

## Next

Cross-project sync, model-assisted validation and shared community knowledge are planned. To contribute a skill, follow the [community guide](skills/evolution/community/README.md). The design is described in [ARCHITECTURE.md](skills/evolution/ARCHITECTURE.md).

[MIT](LICENSE)
