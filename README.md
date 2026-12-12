# AI Job Search — WorkBuddy 版

把 Claude Code 求职框架 [ai-job-search](https://github.com/ai-job-search-dev/ai-job-search)
迁移到 WorkBuddy 的独立版本。评估职位匹配度、定制简历、写求职信、准备面试、追踪投递结果。

## 快速开始

1. **建档**：说「帮我初始化求职档案」，它会问你一批问题并填好 `CANDIDATE.md`。
   一次性把简历贴给它提取，比逐题答快。
2. **评估职位**：直接发职位链接，会先给匹配度评分并问你是否继续。
3. **投递**：说「帮我投这个」+ 链接，走完整流程（评估 → 定制简历 → 求职信 → 编译 PDF）。

不用记命令，说人话即可：「找找新职位」「给我排个序」「下周面试帮我准备」「被拒了」。

## 技能

| 命令 | 作用 |
|------|------|
| `/setup` | 初始化个人档案 |
| `/scrape` | 抓取新职位 |
| `/rank` | 批量打分排序 |
| `/apply` | 定制简历与求职信并投递 |
| `/interview` | 面试准备 |
| `/outcome` | 记录投递结果 |
| `/upskill` | 技能差距与学习计划 |
| `/expand` | 从材料中补充档案 |
| `/reset` | 重置档案 |
| `/html-report` | 生成投递看板 |
| `/add-portal` | 接入招聘网站 |
| `/add-template` | 换简历/求职信模板 |
| `/gmail-sync` | 从邮箱同步状态 |
| `/notion-sync` | 同步到 Notion |

## 依赖

| 依赖 | 用途 | 必需 |
|------|------|------|
| Python 3 | 工具链（纯标准库） | ✅ |
| lualatex + xelatex | 编译简历与求职信 PDF | 投递时必需 |
| pypdf | ATS 文本层验证 | 可选 |
| bun | 招聘门户 CLI | 可选 |

LaTeX 需要的宏包：`moderncv`、`fontawesome6`、`import`、`realscripts`、
`textpos`、`titlesec`、`lato`、`raleway`。

## 结构

```
.workbuddy/skills/job-*/     15 个技能
.workbuddy/agents/           3 个子代理定义
.workbuddy/PERMISSIONS.md    权限约定
CANDIDATE.md                 候选人档案
cv/ cover_letters/           LaTeX 模板
tools/                       Python 工具链
```

## 与原项目的差异

| Claude Code | WorkBuddy |
|-------------|-----------|
| `$ARGUMENTS` | 技能入参，写作 `<ARGS>` |
| `${SCRATCHPAD}` | `$TEMP/ai-job-search/`（见下方说明） |
| `subagent_type: X` | 通用子代理 + 内联 `.workbuddy/agents/X.md` |
| `python3` | `python`（Windows） |
| `settings.json` 权限 | `.workbuddy/PERMISSIONS.md` 约定 |
| `CLAUDE.md` | `CANDIDATE.md` |

**关于临时目录**：`fetch_page.py` 和 `posting_guard.py` 只接受系统临时目录
（`tempfile.gettempdir()`）、`/tmp`（非 Windows）、`documents/applications/`
和 `documents/postings/`，其他路径一律拒绝。技能文档里统一写作
`$TEMP/ai-job-search/`——在 Git Bash / PowerShell 下会展开为当前机器的真实
临时目录，换机器无需改任何文件。若你的 shell 不展开 `$TEMP`，请自行替换为
实际路径。

**权限模型有降级**：原项目靠工具级白名单保证抓取组件无法写文件，
本版改为在子代理提示词中声明只读不写——这是约定而非强制。

## 隐私

`CANDIDATE.md` 填完后含真实姓名、电话、邮箱、学历、工作经历。
**推送到 GitHub 前请确认仓库是私有的。**

## 许可

MIT，源自 [ai-job-search](https://github.com/ai-job-search-dev/ai-job-search)。
