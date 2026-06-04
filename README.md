# chinese-longform-writing

中文深度写作 skill。用于中文长文、非虚构、特稿、商业报道、产业分析、汽车图文、金融/科技/民生类媒体稿、海外权威媒体中文版参照稿的写作、改写、审稿和结构规划。

已适配 Codex、Claude Code 和 Claude Skills 的 `SKILL.md` 目录结构。

这个 skill 的目标不是让文字“更有文采”，而是让文章更像成熟中文媒体编辑处理过的稿件：事实清楚，结构稳，判断有证据，语言克制、具体、自然。

## 适用场景

- 中文非虚构特稿、人物特写、公共议题报道
- 调查/解释报道、商业深度稿、公司/产业分析
- 汽车技术科普、试驾测评、市场解读图文
- 金融、科技、民生类传统媒体式报道
- BBC News 中文、纽约时报中文网、FT 中文网、Condé Nast 中文媒体矩阵等海外权威媒体中文版参照稿
- 2018 年前国内优秀中文媒体参照稿
- 公众号/头条号/短视频素材改成长阅读文章
- AI 草稿去套话、去空泛判断、重建证据和结构

## 核心原则

- 先确认事实、问题和结构，再处理语言。
- 每个判断都要能回答“依据是什么”。
- 开头三段内必须有事实增量。
- 细节必须解释人物、关系、机制或矛盾，不能只制造气氛。
- 不用情绪词补足证据缺口。
- 不把真人采访、试驾笔记、现场记录改成无菌书面语。

## 重点能力

### 材料门检

借鉴 `qu-ai-wei` 的方法，动笔前先判断材料状态：

- 真人采访、现场记录、试驾笔记：保留声口和具体动作，只整理结构。
- AI 草稿或公关稿：清理套话、抽象万能词和缺证据判断。
- 信息流碎片素材：先筛选、归并、补足过渡，再重搭长文结构。

### 汽车图文改写

面向汽车头条号、短视频脚本、品牌资料和试驾笔记，提供三类结构：

- 技术科普：用户痛点 → 原理白话解释 → 场景价值 → 差异化与局限。
- 实测测评：用户纠结 → 试驾场景 → 分层体验 → 竞品适配人群 → 购买建议边界。
- 市场解读：行业背景 → 可核数据 → 技术/供应链/产品矩阵拆因 → 可持续性边界。

### 2010 年前传统媒体参照

补充汽车、金融、科技、民生四类传统媒体报道方法：

- 汽车：把车型放回家庭消费、城市道路、能源政策和产业链。
- 金融：沿资金、报表、公告、审计、法院/监管文件建立证据链。
- 科技：拆清技术路线、标准、供应链、牌照、成本和用户需求。
- 民生：从个体遭遇追到规则和执行链条，而不是停在同情。

### 海外权威媒体中文版与 2018 年前国内媒体

专项学习 BBC News 中文、纽约时报中文网、FT 中文网、Condé Nast 中文媒体矩阵，以及 2018 年前国内专业媒体写法：

- 国际议题：全球事实，本地解释，分清新闻、分析、评论和专栏。
- 外媒中文化：清理翻译腔，但保留限定条件、专名和证据边界。
- 生活方式/商业文化：用物件、空间、材质、价格带、用户行为承载审美判断。
- 国内 2010-2018：保留事实链、多方回应和社会后果，避免热点概念替代证据。

## 目录结构

```text
.
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── automotive-platform-writing.md
    ├── calibration-observations.md
    ├── claude-code-compatibility.md
    ├── global-chinese-media-writing.md
    ├── marketing-longform-sources.md
    ├── media-style-cards.md
    ├── pre2010-media-writing.md
    ├── revision-checklist.md
    ├── structure-patterns.md
    └── style-rubric.md
```

## 安装

### Codex

把仓库放到 Codex skills 目录下：

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/mjlens-spec/chinese-longform-writing.git ~/.codex/skills/chinese-longform-writing
```

如果已经有旧版本，可以进入目录后更新：

```bash
cd ~/.codex/skills/chinese-longform-writing
git pull
```

### Claude Code

把仓库放到 Claude Code 的个人 skills 目录下：

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/mjlens-spec/chinese-longform-writing.git ~/.claude/skills/chinese-longform-writing
```

也可以放到项目内：

```bash
mkdir -p .claude/skills
git clone https://github.com/mjlens-spec/chinese-longform-writing.git .claude/skills/chinese-longform-writing
```

Claude Code 会根据 `SKILL.md` 的 `description` 自动发现，也可以通过目录名对应的 slash command 触发。

### Codex 与 Claude Code 共用

如果你希望两个工具使用同一份规则，推荐分别 clone 到各自默认目录，更新时分别 `git pull`。也可以用符号链接共享同一份本地仓库，但要确保 `SKILL.md` 位于 `~/.claude/skills/chinese-longform-writing/` 下。

## 使用方式

在 Codex 中直接说明任务即可，例如：

```text
使用 chinese-longform-writing，帮我把这批汽车头条号素材改成一篇公众号长文。
```

```text
用 chinese-longform-writing 审一下这篇金融稿，重点看证据链和结论边界。
```

```text
按 2010 年前传统媒体式民生报道的方法，帮我重搭这篇稿子的结构。
```

```text
参考 BBC News 中文和 FT 中文网的写法，把这个国际财经议题改成中文解释稿。
```

## 维护说明

- 主工作流写在 `SKILL.md`。
- 具体稿型、风格参照和终稿检查放在 `references/`。
- 新增领域规则时，优先沉淀到 reference，避免主文件过长。
- 所有规则都服从真实性底线：不编造时间、地点、人物、数据、引语和现场。
