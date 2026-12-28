# Master Storyteller: AI Story Writing Skill

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](./LICENSE)
[![Agent Skill](https://img.shields.io/badge/Agent-Skill-blue.svg)](https://github.com/narawitsuraphan/master-storyteller)
[![Works with Codex, Claude Code, and more](https://img.shields.io/badge/works%20with-Codex%20%C2%B7%20Claude%20Code%20%C2%B7%20any%20SKILL.md%20agent-informational.svg)](#install)
[![English + Thai + Chinese](https://img.shields.io/badge/languages-English%20%2B%20%E0%B9%84%E0%B8%97%E0%B8%A2%20%2B%20%E4%B8%AD%E6%96%87-green.svg)](#)
[![AI-assisted: Claude](https://img.shields.io/badge/AI--assisted-Claude%20(Anthropic)-7C3AED.svg)](#acknowledgments)

An installable agent skill for AI-assisted creative writing in English, Thai, and Chinese. Works with **Codex, Claude Code, and any tool that supports the SKILL.md format**. Use it to write original fiction, short stories, fairy tales, fables, scenes, and chapters, or develop characters, plots, and story outlines.

## Example prompts

Once installed, just ask your AI assistant naturally:

- *"Write a 500-word Thai fairy tale about a clever cat and a moon festival."*
- *"Help me develop a villain with a sympathetic backstory for my fantasy novel."*
- *"Draft an opening scene: a detective meeting her former mentor at a train station in the rain."*
- *"ช่วยแต่งนิทานก่อนนอนสั้นๆ เรื่องเด็กชายกับหิ่งห้อย"*
- *"帮我写一个关于老木匠和月亮灯的睡前童话。"*

The skill picks a quick mode for short requests, or a staged blueprint → outline → draft → polish process for longer projects.

## Download

- [Download the skill as a ZIP](https://github.com/narawitsuraphan/master-storyteller/archive/refs/heads/main.zip)
- [Browse the skill folder](https://github.com/narawitsuraphan/master-storyteller/tree/main/skills/master-storyteller)
- [Open SKILL.md](https://raw.githubusercontent.com/narawitsuraphan/master-storyteller/main/skills/master-storyteller/SKILL.md)

This repository contains the Master Storyteller skill by itself.

## What this AI story-writing skill can do

- Draft original stories, fairy tales, fables, scenes, and chapters.
- Develop characters, settings, conflicts, plots, and outlines.
- Revise a draft for character voice, detail, pacing, and continuity while preserving the writer's intent.
- Use a quick mode for shorter requests or a staged blueprint, outline, draft, and polish process for longer projects.

It is designed for fiction and narrative writing. It is not intended for essays, summaries, marketing copy, or factual writing.

This is a downloadable agent skill for narrative writing, not a standalone story-generator app.

## Part of the Master Storyteller series

- **Master Storyteller** (this repo) — story writing
- [Master Character Designer](https://github.com/narawitsuraphan/master-character-designer) — character design
- [Master Worldbuilder](https://github.com/narawitsuraphan/master-worldbuilder) — world building
- [Master Plot Doctor](https://github.com/narawitsuraphan/master-plot-doctor) — plot diagnosis and repair
- [Master Poetry Craft](https://github.com/narawitsuraphan/master-poetry-craft) — poetry in three languages
- [Master Dialogue Polisher](https://github.com/narawitsuraphan/master-dialogue-polisher) — dialogue repair

All six skills work with Codex, Claude Code, and any SKILL.md-compatible agent, in English, Thai, and Chinese.

## Related skill

For Git and GitHub workflows, pull requests, releases, and roleplay repositories, see [Git & RP Workflow](https://github.com/narawitsuraphan/git-rp-workflow-skill).

## Install

Works with Codex, Claude Code, and any SKILL.md-compatible agent tool. Download and extract the ZIP, then copy the complete skill folder into your agent's skills directory:

- **Codex**: `$CODEX_HOME/skills/` (default `~/.codex/skills/`)
- **Claude Code**: `~/.claude/skills/`
- **Other agents**: their equivalent skills folder — the skill is a standard SKILL.md package, no modifications needed.

PowerShell:

    $codexHome = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $HOME ".codex" }
    $skillsPath = Join-Path $codexHome "skills"
    New-Item -ItemType Directory -Force -Path $skillsPath | Out-Null
    Copy-Item -Recurse -Force ".\skills\master-storyteller" $skillsPath

macOS or Linux:

    if [ -n "$CODEX_HOME" ]; then
      CODEX_DIR="$CODEX_HOME"
    else
      CODEX_DIR="$HOME/.codex"
    fi
    mkdir -p "$CODEX_DIR/skills"
    cp -R skills/master-storyteller "$CODEX_DIR/skills/"

Restart your agent if the skill does not appear. You can usually invoke it directly (for example **$master-storyteller** in Codex), or it may be selected automatically when a request matches.

## License

The skill is shared under [Creative Commons Attribution 4.0 International (CC BY 4.0)](./LICENSE). You may share and adapt it, including commercially. Credit **narawitsuraphan**, link to this repository and the license, and indicate whether you made changes.

## ภาษาไทย

Master Storyteller เป็น agent skill สำหรับ AI ช่วยเขียนนิยายและงานสร้างสรรค์ ใช้ได้กับ **Codex, Claude Code และเครื่องมือใดที่รองรับรูปแบบ SKILL.md** ใช้แต่งเรื่องสั้น นิทาน เทพนิยาย ฉากและบทต่าง ๆ รวมถึงพัฒนาตัวละคร พล็อต และโครงเรื่องได้ทั้งภาษาไทยและภาษาอังกฤษ

### ทำอะไรได้บ้าง

- แต่งนิทาน เรื่องสั้น ฉาก และบทต่าง ๆ
- ช่วยพัฒนาตัวละคร ฉากหลัง ความขัดแย้ง พล็อต และโครงเรื่อง
- ปรับร่างงานเขียนให้เสียงตัวละครชัด รายละเอียดเฉพาะตัว จังหวะดี และเรื่องราวต่อเนื่อง โดยรักษาเจตนาของผู้เขียน
- ใช้โหมดด่วนกับคำขอสั้น หรือวาง blueprint และโครงเรื่องก่อนเขียนและเกลาฉบับยาว

เหมาะกับงานนิยายและเรื่องเล่า ไม่ได้ออกแบบมาสำหรับเรียงความ สรุป โฆษณา หรือการเขียนข้อเท็จจริง

### ดาวน์โหลดและติดตั้ง

- [ดาวน์โหลด skill เป็น ZIP](https://github.com/narawitsuraphan/master-storyteller/archive/refs/heads/main.zip)
- [ดูโฟลเดอร์ skill](https://github.com/narawitsuraphan/master-storyteller/tree/main/skills/master-storyteller)

แตก ZIP แล้วคัดลอกโฟลเดอร์ **skills/master-storyteller** ทั้งโฟลเดอร์ไปไว้ที่โฟลเดอร์ skills ของเครื่องมือที่ใช้ — Codex: **CODEX_HOME/skills/** (ค่าเริ่มต้น .codex/skills) หรือ Claude Code: **~/.claude/skills/** จากนั้นเริ่มโปรแกรมใหม่ หากยังไม่เห็น skill มักเรียกใช้ชื่อตรงๆ ได้ หรือโปรแกรมจะเลือกให้อัตโนมัติเมื่อคำขอตรงกับงานของ skill

### ใบอนุญาต

เผยแพร่ภายใต้ CC BY 4.0 สามารถแชร์และดัดแปลงได้ รวมถึงใช้เชิงพาณิชย์ โดยให้เครดิต **narawitsuraphan** ลิงก์ repository และใบอนุญาต พร้อมระบุการเปลี่ยนแปลง ดูรายละเอียดใน [LICENSE](./LICENSE)

## 中文

Master Storyteller 是一个 agent skill，用于 AI 辅助创意写作，支持**英语、泰语和中文**。可用它创作原创小说、短篇故事、童话、鹪言、场景与章节，也可以发展人物、情节和故事大纲。

### 功能

- 撰写童话、短篇、场景与各类故事章节
- 帮助发展人物、背景、冲突、情节与大纲
- 在保留作者意图的前提下修改草稿，提升人物声音、细节、节奏与连贯性
- 短请求使用快速模式；长作品则采用 blueprint → 大纲 → 初稿 → 打磨的分阶段流程

适用于小说与叙事写作，不适用于论文、摘要、营销文案或事实性写作。

### 下载与安装

- [下载 skill ZIP 包](https://github.com/narawitsuraphan/master-storyteller/archive/refs/heads/main.zip)
- [浏览 skill 文件夹](https://github.com/narawitsuraphan/master-storyteller/tree/main/skills/master-storyteller)

解压后将 **skills/master-storyteller** 文件夹复制到你的工具的 skills 目录（Codex: `CODEX_HOME/skills/`，Claude Code: `~/.claude/skills/`），然后重启工具即可。

### 许可证

基于 CC BY 4.0 发布，可共享与改编，包括商业使用。请署名 **narawitsuraphan**，附上仓库链接与许可证，并说明是否做了修改。详见 [LICENSE](./LICENSE)。

## Acknowledgments

- Skill design, structure, and documentation: human-authored, AI-assisted
- Development assistance: Claude (Anthropic)

## คำขอบคุณ


- การออกแบบโครงสร้าง skill และเอกสาร: ผู้พัฒนาเขียนเอง โดยให้ AI ช่วย
- ความช่วยเหลือในการพัฒนา: Claude (Anthropic)
