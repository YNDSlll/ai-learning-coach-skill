English | [简体中文](README.md)

# AI Learning Coach 🧠

Turn AI into your **personal learning system** instead of a search box. This skill implements a **six-step closed-loop learning method + a five-stage competency map**, so that when you learn any skill (technical or not) you always know:

- **Where you stand** (入门 / 进阶 / 熟练 / 精通 / 大神 — beginner to master)
- **What to study next**
- **Whether you truly understand** (instead of just "I watched it and got it")

## What it does

It turns the following methodology into a standard workflow, and ships copy-ready prompt templates:

1. **Build the learning ladder** — decompose the skill into 5 levels; each states *what to master / common mistakes / gate to advance*.
2. **Filter resources** — pick the 5 most worthwhile resources + a 7-day path; cut the noise.
3. **Extract the core 20%** — find the ~20% that drives 80% of outcomes, turn it into an *N sessions × 2 hours* plan with practice + review each time.
4. **AI examiner** — one question at a time (easy → hard), score each answer, re-explain only what was missed, until you stall.
5. **One-page cheat sheet** — compress each topic into one page (definition / concepts / examples / errors / checklist / 5 self-test questions).
6. **Feynman feedback** — AI explains like to a 12-year-old, you explain back, it flags vagueness and fake understanding, loop until clear.

## Structure

```
ai-learning-coach-skill/
├── SKILL.md                # Skill definition: six-step workflow + triggers
├── references/
│   └── prompts.md          # Five-stage definitions + copy-ready prompt templates (Chinese)
├── README.md               # Chinese documentation
├── README_en.md            # English documentation
├── LICENSE                 # MIT license
└── ai-learning-coach-skill.zip   # Packaged distribution
```

## Install & Use

### Option 1: Claude Code (recommended)

Clone this repo, then copy the skill folder into Claude Code's skills directory; it takes effect automatically:

```bash
git clone https://github.com/YNDSlll/ai-learning-coach-skill.git
mkdir -p ~/.claude/skills
cp -r ai-learning-coach-skill ~/.claude/skills/ai-learning-coach
```

- User-level: `~/.claude/skills/ai-learning-coach/SKILL.md` (available in all projects)
- Project-level: copy into `.claude/skills/ai-learning-coach/` inside your repo (shared with the team via Git)

In Claude Code, type `/ai-learning-coach` or just describe a task (e.g. "learn TypeScript with AI"), and the skill walks you through the six-step loop.

### Option 2: Codex CLI

This skill is compatible with OpenAI Codex CLI; the skill directory follows the official convention:

```bash
git clone https://github.com/YNDSlll/ai-learning-coach-skill.git
mkdir -p ~/.agents/skills
cp -r ai-learning-coach-skill ~/.agents/skills/ai-learning-coach
```

- User-level: `~/.agents/skills/ai-learning-coach/`
- Project-level: copy into `.agents/skills/ai-learning-coach/` inside your repo (committed to Git)

In Codex, describe a task (e.g. "help me build a study plan with AI"); Codex matches and triggers based on the SKILL.md description, or you can invoke it explicitly.

### Option 3: WorkBuddy Skill

Place this repo at `~/.workbuddy/skills/ai-learning-coach/`. In a conversation say "用 AI 学 XX 技能" / "帮我制定学习计划" / "AI 当我的教练" and the skill triggers automatically, walking you through the loop.

### Option 4: As a universal prompt

Reference the templates in `references/prompts.md`, or paste the standalone "AI 学习教练系统提示词" into any AI chat to reuse the same method on any assistant.

## Source / Credits

This skill's methodology is based on the Bilibili video **"How to Learn Anything 10x Faster with Claude" (如何用 Claude 以 10 倍速度学习任何东西)**:

▶ https://www.bilibili.com/video/BV1eGTj69EKB/?share_source=copy_web&vd_source=611344375cb0051710bf6a4392b39c67

The video's core thesis: **AI can make you 10x faster — but only if you stop treating it as a search box and start treating it as a "personal teacher + learning system."** The author frames six techniques (learning ladder / resource filtering / core 20% / AI examiner / cheat sheet / Feynman feedback) as one complete closed loop. This skill is an engineering-ready implementation of that method, with an added five-stage competency map and job-seeking adaptations.

## License

[MIT](LICENSE)
