简体中文 | [English](README_en.md)

# AI Learning Coach 🧠

把 AI 变成你的「私人学习系统」，而不是搜索引擎。本 Skill 基于**六步闭环学习法 + 五阶段能力地图**，帮你在学任何技能（技术或非技术）时，始终清楚：

- **我在第几阶**（入门 → 进阶 → 熟练 → 精通 → 大神）
- **下一步去哪**
- **我是不是真的懂了**（而不是"看懂了"）

## 它能做什么

把下面这套方法论固化成标准流程，并内置可直接复制的提示词模板：

1. **搭学习阶梯** —— 把技能拆成 5 个等级，每层给出「掌握什么 / 常见错误 / 进阶标准」。
2. **筛选资源** —— 挑 5 个最值得看的资源 + 7 天路径，砍掉噪音。
3. **抓核心 20%** —— 找出撬动 80% 结果的 20% 内容，做成「N 次 × 2 小时」计划，每次带练习 + 复盘。
4. **AI 考官** —— 一次只问一个问题（易 → 难），答完即打分、只补缺口，考到答不上来为止。
5. **一页速查表** —— 每个主题压成一页（定义 / 概念 / 例子 / 错误 / 检查清单 / 5 自测题）。
6. **费曼反馈** —— AI 先用 12 岁孩子能懂的话讲，你讲回去，它指出混淆与假懂，循环重讲。

## 目录结构

```
ai-learning-coach-skill/
├── SKILL.md                # 技能定义：六步闭环工作流 + 触发条件 + 产出清单
├── references/
│   └── prompts.md          # 五阶段定义 + 每步可复制的提示词模板
├── LICENSE                 # MIT 许可证
└── ai-learning-coach-skill.zip   # 打包分发包（供市场/手动安装）
```

## 安装与使用

### 方式一：Claude Code（推荐）

将本仓库克隆后，把技能目录复制到 Claude Code 的 skills 目录即可自动生效：

```bash
git clone https://github.com/YNDSlll/ai-learning-coach-skill.git
mkdir -p ~/.claude/skills
cp -r ai-learning-coach-skill ~/.claude/skills/ai-learning-coach
```

- 用户级：`~/.claude/skills/ai-learning-coach/SKILL.md`（所有项目可用）
- 项目级：复制到仓库内 `.claude/skills/ai-learning-coach/`（随 Git 共享给团队）

在 Claude Code 中输入 `/ai-learning-coach` 或直接描述任务（如「用 AI 学 TypeScript」），技能即按六步闭环带你学习。

### 方式二：Codex CLI

本技能兼容 OpenAI Codex CLI，技能目录遵循官方约定：

```bash
git clone https://github.com/YNDSlll/ai-learning-coach-skill.git
mkdir -p ~/.agents/skills
cp -r ai-learning-coach-skill ~/.agents/skills/ai-learning-coach
```

- 用户级：`~/.agents/skills/ai-learning-coach/`
- 项目级：复制到仓库内 `.agents/skills/ai-learning-coach/`（随 Git 提交）

在 Codex 中描述任务（如「帮我用 AI 制定学习计划」），Codex 会依据 SKILL.md 的描述自动匹配并触发；也可显式调用。

### 方式三：WorkBuddy Skill

将本仓库内容放到 `~/.workbuddy/skills/ai-learning-coach/`，在对话中说「用 AI 学 XX 技能」「帮我制定学习计划」「AI 当我的教练」等，Skill 即自动触发，按闭环带你学习。

### 方式四：作为通用提示词

直接参考 `references/prompts.md` 中的模板，或把独立的「AI 学习教练系统提示词」粘贴到任意 AI 对话开头，即可在任何 AI 上复用同一套方法。

## 方法来源

本 Skill 的方法论整理自 B 站视频 **《如何用 Claude 以 10 倍速度学习任何东西》**：

▶ https://www.bilibili.com/video/BV1eGTj69EKB/?share_source=copy_web&vd_source=611344375cb0051710bf6a4392b39c67

视频核心观点：**AI 能让你快 10 倍，但前提是别把它当搜索框，而要当「私人老师 + 学习系统」**。作者将六步技巧（学习阶梯 / 筛选资源 / 核心 20% / AI 考官 / 速查表 / 费曼反馈）定义为一套完整闭环——本 Skill 即对该方法论的工程化固化，并补充了「五阶段能力地图」与求职场景适配。

## 适用场景

- 学新技术 / 新技能，不知道从哪开始、怎么规划
- 想要练习素材、自测题、速查表、费曼式复盘
- 想随时定位自己的水平与进阶路径
- 想把学习产出（错题本 / 项目库 / 知识卡片）整理沉淀，并用于求职（JD 差距分析、模拟面试、简历改写）

## License

[MIT](LICENSE)
