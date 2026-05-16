# Thinking Framework Matcher / 思维框架匹配器

[English](#english) | [中文](#中文)

---

<a name="english"></a>
## 🧠 Thinking Framework Matcher

**Automatically detect the best thinking frameworks for your problem — then apply them with you.**

When you face a complex decision, a messy problem, or just feel stuck, this skill acts as your thinking partner. It identifies your situation, matches 2–5 of the 110+ thinking frameworks from the database, and walks through them *with* you — not at you.

> **Not a lecturer. A sparring partner.** It doesn't tell you what to think — it sharpens how you think.

---

### ✨ What It Does

| Feature | Description |
|---------|-------------|
| 🎯 **Smart Framework Matching** | Automatically matches 2–5 most suitable frameworks based on your problem type |
| 🧭 **Orientation Detection (GT0–GT5)** | Silently detects whether you're exploring vs. protecting a conclusion — and adapts its approach |
| 📚 **110+ Frameworks** | Covers Decision, Strategy, Expression, Learning, Systems, Risk, Negotiation, Psychology & more |
| 🔗 **Framework Synergies** | Recommends powerful framework combinations (e.g., First Principles + Inversion) |
| 💡 **Challenge & Stress-Test** | Actively challenges assumptions, runs pre-mortems, checks blind spots |
| 🌏 **Chinese + English** | Fully bilingual — triggers and outputs work in both languages |

---

### 🚀 Quick Start

#### Install in WorkBuddy

```bash
# Option 1: Install from local path
npx skills add C:/Users/36364/.workbuddy/skills/thinking-framework-matcher -g -y

# Option 2: Install from GitHub (after you publish)
npx skills add https://github.com/sandrodro-max/thinking-framework-matcher -g -y
```

#### Trigger Keywords

Just talk to WorkBuddy naturally — or use these trigger phrases:

- `帮我分析一下...` / `Analyze this for me...`
- `我该怎么选？` / `How should I decide?`
- `挑战我的想法` / `Challenge my thinking`
- `我漏了什么？` / `What am I missing?`
- `反过来想` / `Think in reverse`
- `压力测试这个方案` / `Stress-test this plan`
- Or name any framework directly: `SMART`, `SWOT`, `第一性原理`, `PREP`, `金字塔原理`...

---

### 📖 How It Works (6-Step Flow)

```
Step 1: Understand Context    → Clarify the real problem
Step 2: Detect Orientation   → GT0-GT5 (exploring vs. protecting a conclusion)
Step 3: Select Frameworks    → 2-5 best-fit frameworks
Step 4: Apply Frameworks     → Walk through each conversationally
Step 5: Challenge & Test     → Reverse probe, pre-mortem, blind spot check
Step 6: Synthesize & Close   → Key insights, decisions, assumptions to monitor
```

---

### 📚 Framework Database (110+ Frameworks)

| Category | Count | Examples |
|----------|-------|---------|
| 🎯 Decision & Judgment | 13 | SMART, Decision Tree, Opportunity Cost, Pre-Mortem, Regret Minimization |
| 📊 Strategy & Analysis | 14 | SWOT, First Principles, PEST, Porter's Five Forces, Game Theory |
| 💬 Expression & Communication | 8 | PREP, Pyramid Principle, SCQA, Six Thinking Hats, Golden Circle |
| 🎯 Goal & Execution | 7 | OKR, Eisenhower Matrix, PDCA, MoSCoW |
| 🧠 Cognition & Learning | 11 | Feynman Technique, Simon's Method, Dunning-Kruger, Metacognition |
| 💡 Innovation & Creativity | 8 | SCAMPER, Inversion, Analogical Thinking, Reframing |
| 🌐 Systems & Global | 9 | Systems Thinking, Second-Order Thinking, Emergence |
| ⚠️ Risk & Probability | 6 | Bayesian Updating, Base Rate, Black Swan, Barbell Strategy |
| 🤝 Negotiation & Game | 5 | BATNA, ZOPA, Schelling Point, Tit-for-Tat |
| 🧠 Psychology & Behavior | 5 | Loss Aversion, Anchoring, Status Quo Bias |
| ⚖️ Ethics & Responsibility | 3 | Trolley Problem, Utilitarianism, Deontology |
| 🔬 Physics/Bio/Econ Analogies | 21 | Entropy, Evolution, Network Effect, Marginal Utility |

📖 **Full framework reference:** [`references/frameworks.md`](references/frameworks.md)

---

### 🔗 Recommended Framework Synergies

| Combination | Effect |
|-------------|--------|
| First Principles + Inversion | Deconstruct to basics, then flip the perspective |
| Pre-Mortem + Second-Order Thinking | Imagine failure, trace cascading causes |
| SWOT + Scenario Planning | Map your position across multiple futures |
| Bayesian Updating + Steel Manning | Update beliefs by seriously considering the strongest counterargument |
| Opportunity Cost + Regret Minimization | What you give up vs. what you'll regret not doing |
| Systems Thinking + Second-Order Thinking | Global view + cascade effect tracking |

---

### 🛠️ Skill Structure

```
thinking-framework-matcher/
├── SKILL.md              # Main skill logic (6-step workflow)
├── _meta.json            # WorkBuddy skill metadata
├── _skillhub_meta.json   # SkillHub publishing metadata
├── LICENSE               # MIT License
├── README.md             # This file
├── CHANGELOG.md          # Version history
└── references/
    └── frameworks.md     # 110+ framework database (1108 lines)
```

---

### 💡 Example Session

**You:** "我在纠结要不要换工作，帮我分析一下"

**Skill:**
> ## 问题理解
> 你在纠结是否换工作 — 这是一个高风险职业决策。
>
> ## 匹配框架
> 根据您的情况，我为您匹配了 3 个思维框架：
> 1. **10/10/10 规则** — 从时间维度评估决策
> 2. **遗憾最小化框架** — 贝索斯用来做离职决定的框架
> 3. **SWOT 分析** — 系统评估现状 vs 新机会
>
> 让我们从 10/10/10 规则开始...

---

### 🤝 Contributing

Found a missing framework? Want to improve the matching logic? PRs are welcome!

1. Fork this repo
2. Add your framework to `references/frameworks.md` (follow existing format)
3. Update the framework count in this README
4. Submit a PR

---

### 📚 Further Reading

- *Thinking, Fast and Slow* — Daniel Kahneman
- *The Great Mental Models* — Shane Parrish
- *Super Thinking* — Gabriel Weinberg
- *Poor Charlie's Almanack* — Charlie Munger
- *Antifragile* — Nassim Taleb

---

### 📄 License

[MIT License](LICENSE) — free to use, modify, and share.

---

<a name="中文"></a>
## 🧠 思维框架匹配器

**自动识别最适合你问题的思维框架 —— 然后和你一起应用它们。**

当你面临复杂决策、棘手问题，或只是感到困惑时，这个技能充当你的思维伙伴。它会识别你的情境，从 110+ 框架数据库中匹配 2–5 个最合适的框架，并**和你一起**走完分析过程 —— 而不是单向灌输。

> **不是讲师，是切磋伙伴。** 它不告诉你该想什么 —— 而是打磨你怎么想。

---

### ✨ 功能特性

| 功能 | 说明 |
|------|------|
| 🎯 **智能框架匹配** | 根据问题类型自动匹配 2–5 个最合适的思维框架 |
| 🧭 **思维取向检测 (GT0–GT5)** | 静默检测你是在探索真相还是保护结论 —— 并调整应对方式 |
| 📚 **110+ 框架覆盖** | 涵盖决策、战略、表达、学习、系统、风险、谈判、心理等多个维度 |
| 🔗 **框架协同推荐** | 推荐强力框架组合（如：第一性原理 + 逆向思考） |
| 💡 **挑战与压力测试** | 主动挑战假设、进行事前验尸、检查盲点 |
| 🌏 **中英双语** | 完全双语支持 —— 触发词和输出均支持中文和英文 |

---

### 🚀 快速开始

#### 在 WorkBuddy 中安装

```bash
# 方式一：从本地路径安装
npx skills add C:/Users/36364/.workbuddy/skills/thinking-framework-matcher -g -y

# 方式二：从 GitHub 安装（发布后）
npx skills add https://github.com/sandrodro-max/thinking-framework-matcher -g -y
```

#### 触发关键词

直接和自然对话即可 —— 或使用以下触发短语：

- `帮我分析一下...`
- `我该怎么选？`
- `挑战我的想法`
- `我漏了什么？`
- `反过来想`
- `压力测试这个方案`
- 或直接说出框架名称：`SMART`、`SWOT`、`第一性原理`、`PREP`、`金字塔原理`...

---

### 📖 工作流程（6 步确定性流程）

```
步骤 1：理解情境      → 澄清真正的问题
步骤 2：检测思维取向   → GT0-GT5（探索 vs. 保护结论）
步骤 3：选择思维框架   → 2-5 个最匹配框架
步骤 4：应用框架       → 用对话方式带用户穿过每个框架
步骤 5：挑战与压力测试 → 逆向探测、事前验尸、盲点检查
步骤 6：综合与收尾     → 关键洞见、决定、需要监控的假设
```

---

### 📚 框架数据库（110+ 框架）

| 分类 | 数量 | 示例 |
|------|------|------|
| 🎯 决策与判断 | 13 | SMART、决策树、机会成本、事前验尸、遗憾最小化 |
| 📊 战略与分析 | 14 | SWOT、第一性原理、PEST、波特五力、博弈论 |
| 💬 表达与沟通 | 8 | PREP、金字塔原理、SCQA、六顶思考帽、黄金圈 |
| 🎯 目标与执行 | 7 | OKR、艾森豪威尔矩阵、PDCA、MoSCoW |
| 🧠 认知与学习 | 11 | 费曼学习法、西蒙学习法、达克效应、元认知 |
| 💡 创新与创意 | 8 | SCAMPER、逆向思考、类比思维、重构框架 |
| 🌐 系统与环境 | 9 | 系统思维、二阶思维、涌现 |
| ⚠️ 风险与概率 | 6 | 贝叶斯更新、基线率、黑天鹅、杠铃策略 |
| 🤝 谈判与博弈 | 5 | BATNA、ZOPA、谢林点、以牙还牙 |
| 🧠 心理与行为 | 5 | 损失厌恶、锚定效应、现状偏差 |
| ⚖️ 伦理与责任 | 3 | 电车难题、功利主义、义务论 |
| 🔬 物理/生物/经济类比 | 21 | 熵、进化、网络效应、边际效用 |

📖 **完整框架参考：** [`references/frameworks.md`](references/frameworks.md)

---

### 🔗 推荐框架协同

| 组合 | 效果 |
|------|------|
| 第一性原理 + 逆向思考 | 拆解到基本真理，然后翻转视角 |
| 事前验尸 + 二阶思维 | 想象失败，追踪级联原因 |
| SWOT + 情景规划 | 在多个未来中映射你的位置 |
| 贝叶斯更新 + 钢铁人法 | 通过认真考虑最强反方来更新信念 |
| 机会成本 + 遗憾最小化 | 你放弃的 vs. 你会后悔没做的 |
| 系统思维 + 二阶思维 | 全局视角 + 级联效应追踪 |

---

### 🛠️ 技能文件结构

```
thinking-framework-matcher/
├── SKILL.md              # 主技能逻辑（6步工作流）
├── _meta.json            # WorkBuddy 技能元数据
├── _skillhub_meta.json   # SkillHub 发布元数据
├── LICENSE               # MIT 开源协议
├── README.md             # 本文件
├── CHANGELOG.md          # 版本历史
└── references/
    └── frameworks.md     # 110+ 框架数据库（1108 行）
```

---

### 💡 示例对话

**你：** "我在纠结要不要换工作，帮我分析一下"

**技能响应：**
> ## 问题理解
> 你在纠结是否换工作 — 这是一个高风险职业决策。
>
> ## 匹配框架
> 根据您的情况，我为您匹配了 3 个思维框架：
> 1. **10/10/10 规则** — 从时间维度评估决策
> 2. **遗憾最小化框架** — 贝索斯用来做离职决定的框架
> 3. **SWOT 分析** — 系统评估现状 vs 新机会
>
> 让我们从 10/10/10 规则开始...

---

### 🤝 贡献

发现框架缺失？想改进匹配逻辑？欢迎提交 PR！

1. Fork 本仓库
2. 将框架添加到 `references/frameworks.md`（遵循现有格式）
3. 更新本 README 中的框架计数
4. 提交 PR

---

### 📚 推荐阅读

- 《思考，快与慢》—— 丹尼尔·卡尼曼
- 《心智模型》—— 沙恩·帕里什
- 《穷查理宝典》—— 查理·芒格
- 《反脆弱》—— 纳西姆·塔勒布
- 《金字塔原理》—— 芭芭拉·明托

---

### 📄 许可证

[MIT 许可证](LICENSE) — 自由使用、修改和分享。

---

### ⭐ Star History

If this project helps you think better, give it a star ⭐
