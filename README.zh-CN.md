# Serenity.skill

**把你的投资 Agent 变成约束优先的产业链研究伙伴。**

给它一个市场和方向，它会联网查资料、拆产业链、找最难绕开的约束环节、筛上市公司、给出研究队列，并说明什么证据会让判断降级。

[English README](README.en.md)

```text
主题 -> 为什么现在看 -> 系统压力 -> 约束阶梯
-> 候选公司 -> 证据账本 -> 研究队列 -> 降级触发器 -> 下一步核验
```

## 它能做什么

Serenity.skill 是一个给投资研究 Agent 用的 Skill。它的重点是让 Agent 先判断真实约束，再讨论股票。

它适合这些任务：

- 深度调研 AI 基建、半导体、CPO、先进封装、电力设备、机器人、材料、测试设备等产业链方向。
- 在美股、港股、A 股、台股、日股、韩股、欧股里做候选公司筛选。
- 挑战单家公司 thesis：它到底处在哪个约束环节，证据强度够不够，客户是否绕得开，融资和治理风险有多大。
- 像研究伙伴一样聊天：把想法从“故事”推到“证据”。
- 用本地 Python 脚本做瓶颈控制力打分。

它最适合带有联网、浏览器、财报公告、市场数据和 Python 工具的 Agent 环境。仓库里的脚本只处理本地输入。

## 快速安装

### Codex / OpenAI Agent Skills / 通用 Agent Skills 客户端

用户级安装：

```bash
SKILL_DIR="$HOME/.agents/skills/serenity-skill"
mkdir -p "$SKILL_DIR"
cp -R SKILL.md LICENSE references assets scripts examples agents "$SKILL_DIR"/
```

项目级安装：

```bash
SKILL_DIR=".agents/skills/serenity-skill"
mkdir -p "$SKILL_DIR"
cp -R SKILL.md LICENSE references assets scripts examples agents "$SKILL_DIR"/
```

### Claude Code

用户级安装：

```bash
SKILL_DIR="$HOME/.claude/skills/serenity-skill"
mkdir -p "$SKILL_DIR"
cp -R SKILL.md LICENSE references assets scripts examples agents "$SKILL_DIR"/
```

项目级安装：

```bash
SKILL_DIR=".claude/skills/serenity-skill"
mkdir -p "$SKILL_DIR"
cp -R SKILL.md LICENSE references assets scripts examples agents "$SKILL_DIR"/
```

### Hermes Agent

```bash
SKILL_DIR="$HOME/.hermes/skills/research/serenity-skill"
mkdir -p "$SKILL_DIR"
cp -R SKILL.md LICENSE references assets scripts examples agents "$SKILL_DIR"/
```

### OpenClaw / 其他 AgentSkills-compatible 客户端

把 `SKILL.md`、`LICENSE`、`references/`、`assets/`、`scripts/`、`examples/`、`agents/` 放进对应客户端的 `serenity-skill/` 目录即可。README 和项目维护文档只用于 GitHub 展示，不需要安装到运行目录。

## 直接这样用

```text
用 serenity-skill 深度调研现在 A 股 AI 半导体产业链，
先给结论卡片和约束阶梯，再找 5 个最值得优先研究的标的，给出证据口、排序理由和降级触发器。
```

```text
用 serenity-skill 挑战这家公司“CPO 核心供应商”的说法。
它到底处在哪个约束环节？证据够不够？什么情况说明这个判断应该降级？
```

```text
我想学习 Serenity 式产业链研究方法。
每次只问我一个问题，带我从大趋势拆到约束环节、证据和降级触发器。
```

## 输出风格

它的回答应该像一个很强的研究伙伴在跟你讲判断：

```text
我的结论先放前面：先进封装设备和光通信上游材料先查，AI 服务器电源链放在第二组。
原因是前两组更接近扩产时绕不开的约束，市场也更容易先追下游故事。

证据账本里第一优先级是客户认证和产能证据。故事之外还需要订单、认证、毛利率或收入结构变化，
否则这个标的只能算待验证线索。
```

它会尽量少用黑话。内部可以走复杂研究流程，最终回答保持正常对话。

## 本地打分脚本

生成模板：

```bash
python scripts/serenity_scorecard.py --template > my-company.json
```

运行评分：

```bash
python scripts/serenity_scorecard.py --format md my-company.json
```

校验 Skill：

```bash
python scripts/validate_skill.py .
```

## 仓库边界

这是一个独立的公开方法论改写项目，灵感来自 [Serenity / @aleabitoreddit](https://x.com/aleabitoreddit) 公开内容中可观察到的研究范式，并在 MIT 许可下保留原始版权声明。它帮助做研究、排序和推理。仓库脚本只处理本地输入，功能范围限于研究辅助。

公司事实应以公告、交易所文件、财报、电话会、监管/项目文件、专利、标准、可信媒体和专业分析为依据。

## License

MIT
