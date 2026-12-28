# Master Storyteller: AI Writing Skills

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](./LICENSE)
[![Agent Skill](https://img.shields.io/badge/Agent-Skill-blue.svg)](https://github.com/Yuna-Dev-Ai2026/master-storyteller)
[![Works with Codex, Claude Code, and more](https://img.shields.io/badge/works%20with-Codex%20%C2%B7%20Claude%20Code%20%C2%B7%20any%20SKILL.md%20agent-informational.svg)](#install)
[![English + Thai + Chinese](https://img.shields.io/badge/languages-English%20%2B%20%E0%B9%84%E0%B8%97%E0%B8%A2%20%2B%20%E4%B8%AD%E6%96%87-green.svg)](#)

A collection of six installable agent skills for AI-assisted creative writing in English, Thai, and Chinese. Works with **Codex, Claude Code, and any tool that supports the SKILL.md format**.

## What's inside

Each skill lives in its own folder under `skills/` — install only the ones you need:

| Skill | Folder | What it does |
|---|---|---|
| **Master Storyteller** | `skills/master-storyteller` | Original fiction, short stories, fairy tales, fables, scenes, chapters, characters, plots, and outlines |
| **Master Character Designer** | `skills/master-character-designer` | Character design: wants vs needs, flaws that drive the plot, distinct voices, earned arcs |
| **Master Worldbuilder** | `skills/master-worldbuilder` | Worlds with magic/tech systems that have real costs, cultures derived from geography, histories with wounds |
| **Master Plot Doctor** | `skills/master-plot-doctor` | Diagnoses and repairs plots: sagging middles, flat arcs, motivation gaps, deus ex machina |
| **Master Poetry Craft** | `skills/master-poetry-craft` | Poetry with real sound rules: sonnet and haiku, กลอนสี่/กลอนแปด, 绝句/律诗/现代诗 |
| **Master Dialogue Polisher** | `skills/master-dialogue-polisher` | Dialogue repair: distinct voices, subtext over statement, natural rhythm |

## Example prompts

Once installed, just ask your AI assistant naturally:

- *"Write a 500-word Thai fairy tale about a clever cat and a moon festival."*
- *"Design a villain for a heist story who is not a greedy mogul."*
- *"Design a magic system where every spell has a price."*
- *"The middle of my novel sags — diagnose and propose two fixes."*
- *"แต่งกลอนแปดให้หน่อย เรื่องฝนตกวันนี้"*
- *"帮我写一首关于离别的绝句。"*
- *"These two characters sound the same — fix their voices."*

The storytelling skill picks a quick mode for short requests, or a staged blueprint → outline → draft → polish process for longer projects.

## Download

- [Download all skills as a ZIP](https://github.com/Yuna-Dev-Ai2026/master-storyteller/archive/refs/heads/main.zip)
- [Browse the skills folder](https://github.com/Yuna-Dev-Ai2026/master-storyteller/tree/main/skills)

## Install

Works with Codex, Claude Code, and any SKILL.md-compatible agent tool. Download and extract the ZIP, then copy the skill folder(s) you want into your agent's skills directory:

- **Codex**: `$CODEX_HOME/skills/` (default `~/.codex/skills/`)
- **Claude Code**: `~/.claude/skills/`
- **Other agents**: their equivalent skills folder — every skill is a standard SKILL.md package, no modifications needed.

PowerShell (install all):

    $codexHome = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $HOME ".codex" }
    $skillsPath = Join-Path $codexHome "skills"
    New-Item -ItemType Directory -Force -Path $skillsPath | Out-Null
    Copy-Item -Recurse -Force ".\skills\*" $skillsPath

macOS or Linux (install all):

    CODEX_DIR="${CODEX_HOME:-$HOME/.codex}"
    mkdir -p "$CODEX_DIR/skills"
    cp -R skills/* "$CODEX_DIR/skills/"

To install a single skill, copy just that folder, e.g. `skills/master-poetry-craft`. Restart your agent if the skills do not appear.

## License

The skills are shared under [Creative Commons Attribution 4.0 International (CC BY 4.0)](./LICENSE). You may share and adapt them, including commercially. Credit **narawitsuraphan**, link to this repository and the license, and indicate whether you made changes.

## ภาษาไทย

ชุด skill สำหรับ AI ช่วยเขียนงานสร้างสรรค์ 6 skill ใน repo เดียว ใช้ได้กับ **Codex, Claude Code และเครื่องมือใดที่รองรับรูปแบบ SKILL.md** รองรับภาษาไทยและอังกฤษ: แต่งนิยายและเรื่องเล่า, ออกแบบตัวละคร, สร้างโลก, วินิจฉัยและแก้พล็อต, แต่งกวี และแก้บทสนทนา — คัดลอกโฟลเดอร์ skill ที่ต้องการไปวางที่ `CODEX_HOME/skills/` หรือ `~/.claude/skills/` จากนั้นเริ่มโปรแกรมใหม่

## 中文

六个 AI 创意写作 skill 合集，支持 **Codex、Claude Code 及任何支持 SKILL.md 格式的工具**，支持中文和英文：小说与故事创作、人物设计、世界观构建、情节诊断修复、诗歌创作、对话打磨 — 将所需的 skill 文件夹复制到 `CODEX_HOME/skills/` 或 `~/.claude/skills/`，然后重启工具即可。

## Acknowledgments

These skills were developed with AI assistance from **Claude** (Anthropic) — credited transparently here rather than through commits under an AI identity.

## คำขอบคุณ

Skill ชุดนี้พัฒนาด้วยความช่วยเหลือจาก AI **Claude** (Anthropic) — การให้เครดิตทำอย่างโปร่งใสผ่านส่วนนี้ แทนการ commit ในชื่อบัญชี AI