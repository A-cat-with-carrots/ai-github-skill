# GitHub Description 公式

## 长度限制

GitHub 仓库 description 字段：**350 字符上限**。
- 中文 1 字符 ≈ 1 chars，约 100-150 字到顶
- 英文 1 词 ≈ 5 chars，约 50-70 词到顶

## 公式

```
[名称] [类别] — [触发短语] → [核心输出 + 关键卖点 1-3 个] + [产物形态]
```

5 部分：
1. **名称**：`AI 产品经理每日情报简报` / `精细化 AI 短剧 IP 创作`
2. **类别**：`Claude Skill` / `Claude Code skill` / `MCP server`
3. **触发短语**（用 `『』` 引用）：`一句『今天有啥新的』` / `一句『粗糙想法』`
4. **核心输出 + 卖点 1-3 个**：用 `+` 串联
5. **产物形态**：`中文 Markdown/PDF 双输出` / `9 宫格分镜 + 即梦 prompt`

## 实证对比

### 例 1：pm-daily-brief

**前（裸分类）**：
> AI产品经理每日情报简报 Claude Code skill

**后（公式）**：
> AI 产品经理每日情报简报 Claude Skill — 一句『今天有啥新的』 → 三源融合（PH/GH/HN）+ 用户画像加权 + TL;DR 60 秒摘要（🚀机会/⚠️风险/🌊趋势）+ Top 3-5 深读（每条带 🎯 今天具体动作）+ 全列表 [跟进/关注/噪音] triage + 跨源 pattern 综合，中文 Markdown/PDF 双输出

**为什么后者好**：
- 触发短语具象（"今天有啥新的"）
- 卖点列了 5 个具体特性，不是"高质量"
- 受众明确（AI PM）
- 产物明确（中文 MD + PDF）

### 例 2：ai-short-drama

**好示范**：
> 精细化 AI 短剧 IP 创作 Claude Skill — 一句粗糙想法 → 可直接喂给即梦/Seedance 2.0 出片的完整 IP 包（IP 简报 + 节奏地图 + 设定圣经 + 9宫格分镜 + 自我批判）

**拆解**：
- 名称：`精细化 AI 短剧 IP 创作`
- 类别：`Claude Skill`
- 触发：`一句粗糙想法`（隐式 `『』`）
- 输出 + 卖点：`即梦/Seedance 出片的完整 IP 包` + 5 子产物
- 产物形态：括号列举

## 反模式

| 写法 | 为什么烂 |
|---|---|
| `Awesome tool for X` | 空洞，无信息 |
| `My personal Claude skill` | 不告诉别人**功能** |
| `WIP - work in progress` | 占位描述，等于没描述 |
| `<repo-name>` 的英文翻译 | 重复 repo 名 |
| 全大写 / 全感叹号 | 营销味重，反感 |
| 列 ≥ 5 个卖点 | 流水账，挑 3 个最强的 |
| 用 emoji 替代关键词 | 搜索引擎抓不到 |

## 写作建议

1. **先写 5 部分草稿**，再砍到 100 字
2. **触发短语优先选最具象、最易记**——用户怎么呼唤你就怎么写
3. **卖点选 vs 替代品的差异化**，不是描述 feature
4. **受众明确**——AI PM ≠ 通用 PM ≠ 开发者
5. **产物形态紧跟最后**——让人知道交付什么

## 用 gh 改

```bash
gh repo edit <owner>/<repo> --description "<新描述>"

# 验证
gh repo view <owner>/<repo> --json description
```

**坑**：
- description 含 `"` 要转义或用单引号包
- 含 `--`、`@`、$ 要小心 PowerShell 解析，必要时用 `--%` stop-parsing
- 描述更新后约 30 秒在 GitHub 页面可见
