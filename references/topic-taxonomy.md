# GitHub Topics 分类法

## GitHub Topics 规则

- 全小写 + 连字符分隔（`ai-product-manager` 不写 `AI_Product_Manager`）
- 单 topic 长度 ≤ 50 字符
- 每 repo 上限 **20 个**，但 GitHub 默认 surface 前 ~12 个
- 命名归一：`ai-tools` `aitools` `ai_tools` GitHub 自动归并到 `ai-tools`
- topic 是搜索 + 发现的主入口，不是装饰

## 6 类分布

为 Claude/AI skill 类 repo 设计。每类 1-3 个，总 10-15 个。

### 1. 生态（必有，2-3 个）

|topic|何时用|
|---|---|
|`claude-skill`|Claude Skill 项目必加|
|`claude-code`|Claude Code 用户向 skill|
|`anthropic`|Anthropic 官方 / SDK 项目|
|`mcp`|MCP server|
|`agent-skill`|Claude Agent SDK skill|
|`ai-skill`|跨 AI 生态 skill|

**默认组合**：`claude-skill` + `claude-code` + `anthropic`

### 2. 受众（推荐，1-2 个）

|topic|何时用|
|---|---|
|`ai-product-manager`|AI PM 向|
|`product-manager`|通用 PM|
|`developer`|开发者向|
|`designer`|设计师向|
|`creator`|内容创作者|
|`writer`|写作向|
|`researcher`|研究者|
|`indie-hacker`|独立开发者|

### 3. 用途/动作（必有，2-3 个）

最关键 — 这是用户搜索时的主关键词。

|topic|何时用|
|---|---|
|`daily-brief`|每日简报类|
|`code-review`|代码审查|
|`script-writing`|剧本/脚本写作|
|`content-generation`|内容生成|
|`video-generation`|视频生成|
|`storyboard`|分镜板|
|`repo-management`|repo 管理|
|`documentation`|文档生成|
|`research-assistant`|研究助手|
|`automation`|自动化|
|`data-extraction`|数据抽取|
|`intelligence-report`|情报简报|

### 4. 数据源/集成（视情况，0-3 个）

|topic|何时用|
|---|---|
|`producthunt`|抓 PH|
|`github-trending`|抓 GH trending|
|`hacker-news`|抓 HN|
|`reddit`|抓 Reddit|
|`twitter`|抓 Twitter|
|`arxiv`|抓 arxiv|
|`webfetch`|用 WebFetch|
|`websearch`|用 WebSearch|
|`github-api`|用 GitHub API|
|`jimeng`|集成即梦|
|`seedance`|集成 Seedance|

### 5. 技术（推荐，1-2 个）

|topic|何时用|
|---|---|
|`prompt-engineering`|prompt 工程|
|`llm`|LLM 应用|
|`rag`|RAG|
|`agent`|agent 系统|
|`markdown-to-pdf`|MD → PDF|
|`workflow-automation`|工作流自动化|
|`text-generation`|文本生成|
|`image-generation`|图像生成|
|`tts`|TTS|
|`ocr`|OCR|

### 6. 语言/区域（视情况，0-2 个）

|topic|何时用|
|---|---|
|`chinese`|中文 repo / 中文输出|
|`english`|英文优先|
|`zh-cn`|简体中文|
|`zh-tw`|繁体中文|
|`bilingual`|双语|
|`china`|中国市场专向（如红果短剧）|

## 实证组合

### pm-daily-brief（15 个）

```
生态: claude-skill, claude-code, anthropic
受众: ai-product-manager, product-manager
用途: daily-brief, ai-news, intelligence-report
源:   producthunt, github-trending, hacker-news
技术: webfetch, prompt-engineering, markdown-to-pdf
语言: chinese
```

### ai-short-drama（12 个）

```
生态: claude-skill, claude-code, anthropic
受众: (creator 隐式)
用途: ai-short-drama, micro-drama, short-drama, ip-creation, chinese-drama
源:   jimeng, seedance, ai-video
技术: prompt-engineering
语言: (chinese-drama 已隐含)
```

## 加 topic

```bash
# 单次加多个
gh repo edit <owner>/<repo> \
  --add-topic claude-skill \
  --add-topic claude-code \
  --add-topic anthropic \
  ...

# 删除
gh repo edit <owner>/<repo> --remove-topic <topic>

# 验证
gh repo view <owner>/<repo> --json repositoryTopics
```

## 反模式

| 加法 | 为什么烂 |
|---|---|
| 加 20 个塞满 | GitHub 只 surface 前 ~12，多了被截 |
| 加 `awesome` `cool` | 不可搜，无意义 |
| 加 `<repo-name>` 自身 | 自我引用，浪费 slot |
| 加 `wip` `experimental` | 主页直接劝退 |
| 加大写 / 下划线 | GitHub 自动改名，造成混乱 |
| 加版本号 `v1` `v2` | 永远过时 |
| 跟风加无关 topic（如 `python` 但项目是 markdown） | 搜索误伤 |

## 选 topic 决策树

1. **生态 3 个先放上**（`claude-skill` `claude-code` `anthropic`）
2. **想 1-2 个核心动作**——用户搜什么会找到我？放进去
3. **数据源/集成是否对外暴露**？是 → 加。否 → 跳
4. **受众明确**？是 → 加 1 个。模糊 → 跳
5. **技术差异化**？是 → 加 1 个。通用 → 跳
6. **语言定位强**？是 → 加 1 个
7. **总数 10-15 = 上限**。再多砍。
