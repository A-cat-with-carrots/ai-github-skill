# README 风格指南

## 总目标

让新用户在 **第一屏（约 1 屏 = 30 行）** 内：
1. 知道这是什么
2. 知道为什么用它（vs 替代方案）
3. 看到具象触发示例

后续段是 install / usage / 深入。

## Section 配方（17 段，按出现顺序）

### 1. 标题 + Tagline（1 行）

```markdown
# <skill-name>

> **<一行价值主张：这是什么样的工具>**
> <一行触发→输出说明：一句『X』 → Y>
```

**坑**：tagline 写"powerful tool for X"——空洞。要写**具体动作 → 具体产物**。

### 2. Badges（3 个起步）

```markdown
[![Skill](https://img.shields.io/badge/Claude-Skill-blueviolet)](https://docs.anthropic.com/en/docs/claude-code)
[![License](https://img.shields.io/badge/License-MIT-blue)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)]()
```

**按真实情况加**：CI / coverage / npm version / downloads / Discord。
**不要加**：LinkedIn 风的"Made with ❤️"、"Built in <city>"。

### 3. 它是什么（核心段）

```markdown
## 它是什么

在 X 里说一句——

> "<具象触发短语，10-20 字>"

——技能自动 <动作>，<时间> 内产出 <受众> 看的 <产物形态>：

- **🔵 输出 1**（一句话价值）
- **🔵 输出 2**（...）
- ...

不是"<容易混淆的标签>"，是 **<本 skill 真实定位>**。
```

**铁律**：触发短语必须**真实可输入**。"今天有啥新的" √；"用户输入需求" ✗。

### 4. 为什么做它（对比表）

**整篇最有说服力的段**。≥ 8 行表才有说服力，否则砍掉换 bullet。

```markdown
## 为什么做它

<一句行业 / 市场背景>

市面上的 <类别> 普遍存在：

| 通病 | 本 skill 改进 |
|------|--------------|
| 通病 1 | 改进 1 |
| 通病 2 | 改进 2 |
| ... | ... |

底层赌注：**<one-liner 核心赌注>**。
```

**坑**：通病列得太抽象。要列**具体行为**——"Top 5 死板硬凑" 不写"输出质量不高"。

### 5. 安装（两法）

```markdown
## 安装

### 方法 1：克隆到 Claude Code 全局 skills 目录

\`\`\`bash
# Windows PowerShell
git clone https://github.com/<owner>/<repo>.git "$HOME\.claude\skills\<name>"

# macOS / Linux
git clone https://github.com/<owner>/<repo>.git ~/.claude/skills/<name>
\`\`\`

### 方法 2：作为项目本地 skill

\`\`\`bash
cd <your-project>
mkdir -p .claude/skills
git clone https://github.com/<owner>/<repo>.git .claude/skills/<name>
\`\`\`

重启 Claude Code（或新开会话），技能自动加载。
```

加 **依赖小节** 如有外部依赖（gstack / dreamina / ffmpeg 等）。

### 6. 用法（触发词 + 流程图）

```markdown
## 用法

在 Claude Code 里说一句：

\`\`\`
> <最常用触发短语>
\`\`\`

或任意触发词：

- /<skill-slash-command>
- 中文触发 1 / 中文触发 2
- English trigger 1 / English trigger 2

技能自动触发，按 N 步流程跑：

\`\`\`
Step 1：...                  ─┐
Step 2：...                   │
...                            ├─→ <总耗时>
Step N：...                  ─┘
\`\`\`
```

### 7-9. 中段（按 skill 形态选）

**API/数据 skill**：加"数据源 / fallback 表"
**流程 skill**：加"N 步流程速览"（每步 3-5 行）
**输出 skill**：加"输出模板"（markdown 块）

### 10. 文件结构

```markdown
## 文件结构

\`\`\`
<skill-name>/
├── SKILL.md       # 主入口
├── README.md      # 本文件
├── LICENSE        # MIT
└── references/    # 深度文档
\`\`\`
```

### 11. 自定义（编号 4-6 项）

每项 = **改哪个文件 + 改哪行 + 改成什么**。
**坑**：写"按需修改"——空洞。要给精确锚点。

### 12. 为什么是 skill 不是脚本（可选）

适用于"看起来 Python 脚本就够了"的 skill。3 段：
- 综合是价值，scraping/CRUD 不是
- LLM 推理优势在哪
- 维护性优势

### 13. 已知限制

4-6 条 bullet。**真实限制**——运行时长、quota、依赖、单用户硬编码。
**不要写**："文档不全"——那不是限制，是 TODO。

### 14. 版本历史

```markdown
- **v1**：<一句话, 主要做什么 + 关键缺陷>
- **v2**：<改进 1, 改进 2，单一最大改进标注>
- **v3**（当前）：
  - 改进 1
  - 改进 2
  - ...
```

**铁律**：每版列**关键改进**，不写"修了 bug"。

### 15. 贡献

4-5 条**重点方向**——不是"PR welcome"。
"加源（Reddit / Twitter / arxiv）" √
"欢迎贡献" ✗

### 16. 致谢

上游灵感 / 工具链 / 评审流程。

### 17. License

MIT 链接到 LICENSE 文件。

## 写作铁律

- **中文为主**（除非英文社区），技术术语保留英文
- 一句话点评**信息密度高**——不是"不错的工具"，是"用 X 解决 Y last-mile"
- 不堆形容词。事实 + 判断
- 链接全 markdown `[text](url)` 格式
- 触发示例必须**具象可输入**
- 对比表 ≥ 8 行才放，否则换 bullet
- 版本史每版列**关键改进**而非 bugfix

## 反模式

| 写法 | 为什么烂 | 改 |
|---|---|---|
| `> Powerful tool for X` | 空洞 | `> 一句『X』 → Y` |
| 表 3 行就放 | 没说服力 | 砍掉换 bullet |
| `## Features\n- Fast\n- Easy` | LinkedIn 简历 | 「它是什么 / 为什么做它」二选一 |
| `## Roadmap` | 通常没人维护 | 删了 |
| 大段 emoji 装饰 | 视觉污染 | 仅 section header 1 个 emoji |
| 把 SKILL.md 复制过来 | 重复 | README 是营销，SKILL.md 是说明书 |
