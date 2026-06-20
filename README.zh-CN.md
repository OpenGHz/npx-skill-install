<!-- Language switch -->
[English](README.md) | 简体中文

# npx-skill-install

> 只需安装[一次](https://github.com/vercel-labs/skills) [agent 技能](https://github.com/vercel-labs/skills)，即可让所有 AI 编程 agent 都能用上 —— 通过一个共享的技能 hub。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Skill: SKILL.md](https://img.shields.io/badge/type-agent--skill-blue.svg)](npx-skill-install/SKILL.md)
[![Shell: bash](https://img.shields.io/badge/shell-bash-89e051.svg)](npx-skill-install/scripts)

`npx skills` 可以把一个技能安装到多个 agent —— Claude Code、Codex、Cursor、
Gemini CLI、GitHub Copilot、OpenCode —— 每个 agent 都有各自的 `skills` 目录。逐个
agent 安装既浪费又容易出现不同步。**npx-skill-install** 是一个 agent 技能，它把更聪明
的做法自动化：保留一个真实的**hub**技能目录，并把每个 agent 的 `skills` 目录软链接到
它，这样一次安装就能覆盖所有 agent。

它打包了一个一次性诊断脚本和一个安全的软链接设置脚本，外加一个 `SKILL.md`，用来教
agent 完整的 *检查 → （软链接）→ 安装 → 校验* 工作流。

## 为什么要用 hub？

```
Without a hub                          With a hub
─────────────                          ──────────
~/.claude/skills/  (copy A)            ~/.claude/skills   ─┐
~/.codex/skills/   (copy B)            ~/.codex/skills    ─┤
~/.cursor/skills/  (copy C)            ~/.cursor/skills   ─┼─►  ~/.agents/skills  (one real dir)
~/.gemini/skills/  (copy D)            ~/.gemini/skills   ─┤
~/.copilot/skills/ (copy E)            ~/.copilot/skills  ─┘
   install 5×, update 5×                  install once, update once
```

当每个 agent 的 `skills` 目录都是指向同一个 hub（约定为 `~/.agents/skills`）的软链接
时，安装一个技能就会落到 hub 中，并立即对所有 agent 可见。

## 快速开始

这是一个 **agent 技能** —— 它应当被安装到你的 AI 编程 agent 能发现的位置，然后通过
自然语言触发。你也可以直接运行打包的脚本。

### 安装技能

```bash
# From a skills registry/repo with npx skills:
npx -y skills add OpenGHz/npx-skill-install -s npx-skill-install -g -y

# …or symlink the skill folder into your hub manually:
ln -s "$(pwd)/npx-skill-install" "$HOME/.agents/skills/npx-skill-install"
```

### 使用

直接告诉你的 agent，例如：

> “帮我把 `baoyu-translate` 技能安装到我所有的 agent 上。”

技能会先运行检查，必要时建议设置软链接，然后只安装一次。

### 直接运行脚本

```bash
# 1. One-shot diagnostic: what's installed + do agent dirs share one hub?
bash npx-skill-install/scripts/check-skills-setup.sh <skill-name>

# 2. Preview converging every agent's skills dir onto the hub:
bash npx-skill-install/scripts/setup-symlinks.sh --dry-run

# 3. Apply it (non-destructive; backs up real dirs first):
bash npx-skill-install/scripts/setup-symlinks.sh
```

## 工作原理

1. **检查（一次性）。** `check-skills-setup.sh` 读取 `npx skills list -g --json` 来
   报告已安装的技能，并用 `readlink -f` 解析每个 agent 的 `skills` 目录，判断它们是否
   都汇聚到同一个 hub。它会打印一个机器可读的 `SUMMARY` 块（`CONVERGED=yes|no`、
   `HUB=...`、以及每个技能的安装状态）。
2. **软链接（可选，推荐）。** 如果这些目录没有汇聚，`setup-symlinks.sh` 会把它们汇聚
   到 hub。真实目录会被合并进 hub（不覆盖），并在软链接替换它之前移动到带时间戳的
   `.backup-*` 备份 —— 不会删除任何内容。
3. **安装。** 已汇聚 → 只安装一次（`-a "<one agent>"`）；未汇聚 → 安装到每个 agent
   （`-a '*'`）。
4. **校验。** 重新运行检查，确认该技能现在对所有 agent 都可见。

完整的 agent 工作流见 [`npx-skill-install/SKILL.md`](npx-skill-install/SKILL.md)。

## 项目结构

```
npx-skill-install/                 # repo root
├── npx-skill-install/             # the installable skill
│   ├── SKILL.md                   # workflow + triggering metadata
│   └── scripts/
│       ├── check-skills-setup.sh  # read-only diagnostic (installed + convergence)
│       └── setup-symlinks.sh      # converge agent dirs onto the hub (safe)
├── README.md
├── README.zh-CN.md
├── LICENSE
└── …community & hygiene files
```

## 环境要求

- `bash`、`node`/`npx`（`skills` CLI 会在首次使用时拉取并缓存）。
- 默认在用户/全局范围工作（`-g`）；也支持项目级范围。

## 安全性

- `check-skills-setup.sh` 不会修改任何内容。
- `setup-symlinks.sh` 不会删除数据：真实目录会被复制进 hub 而不覆盖，并在软链接前备份
  到 `<dir>.backup-<timestamp>`。
- 默认 hub 为 `~/.agents/skills`；可用 `--hub <path>` 覆盖。

## 参与贡献

欢迎提交 issue 和 PR —— 请参阅 [CONTRIBUTING.md](CONTRIBUTING.md) 和我们的
[行为准则](CODE_OF_CONDUCT.md)。安全问题报告请见 [SECURITY.md](SECURITY.md)。

## 许可证

[MIT](LICENSE) © 2026 OpenGHz
