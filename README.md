# mhxy-guide-qa：梦幻西游（端游）攻略问答 skill

一个自带知识库的 Agent Skill。用户问梦幻西游端游的玩法问题时，Agent 先在内置知识库里检索，再给出带出处的回答。可以问的内容包括日常和周常、副本、抓鬼封妖、五开、新区开荒、商人赚钱、召唤兽/孩子/装备养成、性价比、时间安排等。

知识库由一套攻略合集提炼而成：约 440 份 docx/doc/pdf/pptx/xlsx/txt，外加约 1100 张图片 OCR。资料年代约 2016–2023。skill 完全自包含，运行时不依赖原始文档。

## 目录结构

```
mhxy-guide-qa/
├── SKILL.md                 # skill 定义：触发描述、文件地图、回答流程、禁止事项
├── README.md                # 本文件
└── 知识库/
    ├── README.md            # 知识库索引：文件→主题→原始目录对照、检索同义词表、已知缺口
    ├── 00-日常性价比总览.md   # 跨主题结论，回答"玩什么最划算"先看这里
    ├── 01-限时活动与周常.md
    ├── 02-日常任务与常规刷钱.md
    ├── 03-单人玩法与帮派.md
    ├── 04-副本奇遇与神器.md
    ├── 05-高难挑战-地宫地煞天罡归墟.md
    ├── 06-新区开荒与五开.md
    ├── 07-老区起号与场景挂机.md
    ├── 08-商人与经济系统.md
    ├── 09-角色养成-召唤兽孩子装备.md
    └── 原文提取/             # 可选，本仓库不含（见"版权与免责"）
```

仓库内容约 0.75 MB。`知识库/原文提取/` 是原始攻略逐字全文和 OCR，涉及原作者版权和广告内容，没有公开；不装它 skill 也能正常工作，只是坐标、题目答案这类细节无法回查原文。

## 安装

### 方式一：npx skills（推荐）

用 [skills CLI](https://github.com/vercel-labs/skills) 安装，它会自动识别本机装了哪些 Agent（Claude Code、Codex、Cursor、Gemini CLI、GitHub Copilot、OpenCode 等），并装到对应的 skills 目录：

```bash
# 装到当前项目（交互选择 Agent）
npx skills add uknowzheng/mhxy-guide-skills

# 装到用户目录，所有项目可用
npx skills add uknowzheng/mhxy-guide-skills -g

# 指定 Agent、跳过确认
npx skills add uknowzheng/mhxy-guide-skills -g -a claude-code -y

# 只看仓库里有哪些 skill，不安装
npx skills add uknowzheng/mhxy-guide-skills --list
```

没装 Node 时可以用 Bun：把 `npx` 换成 `bunx`。更新和卸载：

```bash
npx skills update mhxy-guide-qa
npx skills remove mhxy-guide-qa
```

### 方式二：git clone

skills CLI 不支持的 Agent（如 omp），直接克隆到它的 skills 目录。目录名必须是 `mhxy-guide-qa`（与 `SKILL.md` frontmatter 中的 `name` 一致），不能用仓库名：

```bash
# omp（用户级）
git clone https://github.com/uknowzheng/mhxy-guide-skills.git ~/.omp/agent/skills/mhxy-guide-qa
# Claude Code（用户级）
git clone https://github.com/uknowzheng/mhxy-guide-skills.git ~/.claude/skills/mhxy-guide-qa
```

更新时在该目录里执行 `git pull`。

各 Agent 的 skills 目录位置：

| Agent | 用户级位置 | 项目级位置 |
|---|---|---|
| omp | `~/.omp/agent/skills/mhxy-guide-qa/` | `<项目>/.omp/skills/mhxy-guide-qa/` |
| Claude Code | `~/.claude/skills/mhxy-guide-qa/` | `<项目>/.claude/skills/mhxy-guide-qa/` |
| Codex 等通用目录 | `~/.agents/skills/mhxy-guide-qa/` | `<项目>/.agents/skills/mhxy-guide-qa/` |

其他支持 `SKILL.md` 规范的 Agent 按各自的 skills 目录放置即可。`SKILL.md` 里的路径都相对于 skill 目录，换位置不用改。

### 检查是否装好

```bash
npx skills list -g                  # skills CLI 安装的
omp skill list | grep mhxy          # omp：能列出 mhxy-guide-qa 就说明已发现
```

## 使用

装好后直接提问即可，问题匹配 skill 描述时 Agent 会自动加载。示例：

- 梦幻西游日常玩法有哪些性价比高的？
- 上班族每天 1–2 小时单开，该做哪些日常？
- 109 五开一天怎么安排，收入大概多少？
- 新区第一周怎么开荒？选什么门派五开？
- 天罡星天退星怎么打？
- 吸附石怎么吸高连？哪个时辰？
- 龙宫孩子怎么养？

回答流程见 `SKILL.md`，大致如下：

1. 用 `知识库/README.md` 定位主题；性价比类问题先读 `00-日常性价比总览.md`。
2. 按关键词和同义词 grep 提炼稿，只读命中的小节。
3. 坐标、题目答案、具体数值等细节不够时，若本地装有 `原文提取/`，再去查它。
4. 先给结论，再给依据，标注出处（知识库文件 + 小节，必要时附原始文档名）。答案依赖玩家情况时分层建议；知识库没有的信息直说"攻略库未覆盖"。

## 内容约定

- **数字照搬原文**：金钱、经验、次数、配置等数字都按原文口径保留，多为 109 级五开口径，具体见各节说明。
- **OCR 标注**：句末标"（OCR）"的内容来自截图识别，可能有错字或缺位。识别不清的数值没有写入，只标"OCR 不清"或"识别不全"。
- **推断标注**：原文没写、由编者推断的内容，标"推断，未经截图证实"。
- **说法冲突**：不同资料说法冲突时并列写出，不替用户判断。
- **性价比速查**：每个专题文件末尾都有一张速查表；`00` 是跨专题汇总。

## 已知局限

- **时效**：资料成文于约 2016–2023 年，游戏多次改版。开放时间、奖励数值、机制以游戏内当前公告为准。
- **缺资料**：比武大会没有资料；`175单开` 原文件为空；地宫 1–79 层没有逐层资料；生死劫的开放时间和奖励、押镖押金、天籁之音收益表、坐骑装饰各层属性等，截图识别不全。完整清单见 `知识库/README.md` 的"已知缺口"。
- **不覆盖手游**：只有少量口袋版内容。

## 版权与免责

- 原始攻略由"梦幻大聪明"团队整理，来源包括团队自写、网上收集、付费购买、合作伙伴和水友提供。原作者声明：攻略免费，仅供兴趣分享和娱乐，**禁止用于任何商业行为**。分发本 skill 请遵守这一要求。
- 提炼稿（00–09）是重新整理的内容，没有收录原文中的广告、微信号、网盘和购买链接。原始攻略全文（`原文提取/`）不在本仓库公开。
- 本 skill 不推荐任何违反游戏用户协议的第三方外挂或多开工具。

## 更新记录

- 2026-11-26：首个版本。从攻略合集抽取全文并提炼 00–09 专题；补齐全部内嵌图片的 OCR，逐份对照原文复核；知识库并入 skill 目录，去掉对原始文档目录的依赖；公开仓库只发布提炼稿。
