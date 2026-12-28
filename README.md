# Master Storyteller: AI Story Writing Skill

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](./LICENSE)
[![Agent Skill](https://img.shields.io/badge/Agent-Skill-blue.svg)](https://github.com/narawitsuraphan/master-storyteller)
[![Works with Codex, Claude Code, and more](https://img.shields.io/badge/works%20with-Codex%20%C2%B7%20Claude%20Code%20%C2%B7%20any%20SKILL.md%20agent-informational.svg)](#install)
[![English + Thai](https://img.shields.io/badge/languages-English%20%2B%20%E0%B9%84%E0%B8%97%E0%B8%A2-green.svg)](#)
[![AI-assisted: Claude](https://img.shields.io/badge/AI--assisted-Claude%20(Anthropic)-7C3AED.svg)](#acknowledgments)

An installable agent skill for AI-assisted creative writing in English and Thai. Works with **Codex, Claude Code, and any tool that supports the SKILL.md format**. Use it to write original fiction, short stories, fairy tales, fables, scenes, and chapters, or develop characters, plots, and story outlines.

## Example prompts

Once installed, just ask your AI assistant naturally:

- *"Write a 500-word Thai fairy tale about a clever cat and a moon festival."*
- *"Help me develop a villain with a sympathetic backstory for my fantasy novel."*
- *"Draft an opening scene: a detective meeting her former mentor at a train station in the rain."*
- *"ช่วยแต่งนิทานก่อนนอนสั้นๆ เรื่องเด็กชายกับหิ่งห้อย"*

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

## Acknowledgments

This skill was developed with AI assistance from **[Claude](https://claude.ai)** by **Anthropic** — credited transparently here rather than through commits under an AI identity.

- Skill design, structure, and documentation: human-authored, AI-assisted
- Development assistance: Claude (Anthropic)

## คำขอบคุณ

Skill นี้พัฒนาด้วยความช่วยเหลือจาก AI **[Claude](https://claude.ai)** โดย **Anthropic** — การให้เครดิตทำอย่างโปร่งใสผ่านส่วนนี้ แทนการ commit ในชื่อบัญชี AI

- การออกแบบโครงสร้าง skill และเอกสาร: ผู้พัฒนาเขียนเอง โดยให้ AI ช่วย
- ความช่วยเหลือในการพัฒนา: Claude (Anthropic)
