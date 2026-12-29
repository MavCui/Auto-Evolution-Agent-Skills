<p align="center">
  <img src="./assets/readme-cover-zh.webp" alt="Auto-Evolution：鹦鹉螺，最新的一格是珊瑚色" width="100%">
</p>

# Auto-Evolution

[English](README.md) · **中文**

**这个错误，Agent 上周二刚修过。给它一个记住的办法。**

鹦鹉螺每长大一次，就多一格，旧的从不丢掉。Auto-Evolution 让 Claude Code 也这样积累：命令失败时，现场自动存成草稿；你补上原因和修法；草稿成为技能，下次 Agent 可以直接读到。

它只有几个 shell 脚本和 Markdown 文件。没有服务器，没有数据库，数据不离开你的电脑。

<p align="center">
  <img src="./assets/figure-evolution-zh.svg" alt="从失败到技能的五步，配一只鹦鹉螺。前三步由脚本完成：把命令和报错记入 episodes.jsonl，写成留有空白的草稿，会话结束时指出重复的事。后两步由你完成：判断原因，把结论存进 community 目录。" width="100%">
</p>

## 一次失败会留下什么

Agent 刚读过技能 `api/retry.md`，构建就失败了。它会留下这样一份草稿（有删节）：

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

机器只记它看得见的：命令、输出、最后用到的技能。原因那一栏空着，因为它无从知道。你可以自己写，也可以让 Claude 先提出一个答案，由你核对。

## 三层记忆

| | 存什么 | 谁来写 |
|---|---|---|
| **事件** | 发生了什么：读过的技能、跑过的命令、失败 | 钩子脚本，每件事一行 |
| **模式** | 什么在反复发生 | 你运行 `/evolve` 时，由 Claude 整理 |
| **技能** | 遇到了该怎么做 | 你和 Claude，从草稿改写 |

每上一层都是一次判断，所以每一层都要有人点头。

## 安装

需要 Claude Code、Bash 和 `jq`。

**1. 装进你的项目**

```bash
curl -fsSL https://raw.githubusercontent.com/MavCui/Auto-Evolution-Agent-Skills/main/install.sh | bash
```

**2. 加一个适配脚本。** Claude Code 通过[标准输入传递 JSON](https://code.claude.com/docs/en/hooks)，而采集脚本读的是命令行参数。把下面的内容存为 `.claude/skills/evolution/hooks/stdin.sh`：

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

**3. 在 `.claude/settings.json` 里登记**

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

请用这段配置代替自带的 `settings.example.json`，后者依赖的 shell 变量，Claude Code 并不提供。

**4. 清掉示例数据。** 仓库自带一批示例事件，方便预览仪表盘。第一次使用前先清空：

```bash
: > .claude/skills/evolution/memory/episodes.jsonl
echo '{"patterns": [], "updated": ""}' > .claude/skills/evolution/memory/patterns.json
```

## 日常使用

照常工作。想回头看的时候，对 Claude 说：

| 输入 | 得到 |
|---|---|
| `/retrospective` | 这次会话学到了什么 |
| `/evolve` | 把草稿和模式整理成一份技能提案 |
| `/dashboard` | 把记忆画成一页图 |

它们是写在 [`SKILL.md`](skills/evolution/SKILL.md) 里、由 Claude 执行的说明，不是独立的程序。

<details>
<summary><strong>看看仪表盘</strong>（示例数据）</summary>

<p align="center">
  <img src="docs/dashboard-preview.png" alt="示例数据的仪表盘：用过 9 个技能，40 条事件，5 个模式，以及近期活动和建议" width="800">
</p>

</details>

<details>
<summary><strong>磁盘上有什么</strong></summary>

```text
.claude/skills/evolution/
├── SKILL.md            Claude 的入口
├── config.json         采集设置
├── hooks/              capture.sh, reflect.sh, lib.sh
├── memory/
│   ├── episodes.jsonl  原始事件
│   ├── patterns.json   反复出现的行为
│   └── drafts/         等你判断
├── reports/            会话报告、dashboard.html
├── templates/          skill.md, error.md
└── community/          留下来的技能
```

</details>

## 使用前要知道

- **草稿里有命令输出。** 提交前先读一遍，报错信息可能带着令牌或路径。
- **改一项设置，空搜索才不算失败。** 自带的过滤规则匹配不上。把 `config.json` 里的这一项改成 `"ignore_command_patterns": "(^| )(rg|grep|test)( |$)"`，没搜到结果就不再生成草稿。
- **没有东西会自动过期。** `config.json` 里的保留天数是设计目标，目前没有脚本会删除旧事件。
- **`improvements.md` 有时不会生成。** 会话报告总会先写好；当所有失败都已对应到某个技能时，建议文件会被跳过。

## 接下来

计划中：跨项目同步、模型辅助校验、社区知识共享。想贡献技能，请看[社区指南](skills/evolution/community/README.md)；设计说明在 [ARCHITECTURE.md](skills/evolution/ARCHITECTURE.md)。

[MIT](LICENSE)
