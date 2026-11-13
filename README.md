# 降AI味·反向法则（Master Humanizer Skill）

一个自己踩坑总结出来的 **去 AI 味写作 Skill**，主要用来写公众号文章，也适配小说、时评、科普、技术分享等 7 种文体。

## 它解决什么问题

AI 写的东西有一套固定病根：空洞单字盖章（"稳""顺""绕"）、伪口语空壳（"说白了""你品"）、跳跃修辞、压缩叙事。逐词加黑名单必然失败——你禁"稳"它写"顺"，你禁"顺"它写"绕"。

这个 skill 的思路是 **模式优先，先写后检**：

- **模式优先**：词无限，模式有限。用检测问题逐句扫全文，不靠对照表穷举
- **先写后检**：先把文章写出来，写完再逐句通读，用检测问题逐条打勾，打不上的改掉

## 功能特性

- **18 条规则**：覆盖用词（模式 A/B/C + 规则 1-6）、叙事、结构三个层面，每条规则都带"检测问题"，可执行、可自查
- **7 种文体路由**：按文体加载补充规则，不搞一刀切

| 文体 | 补充文件 | 关键差异 |
|------|---------|---------|
| 小说 | `genres/novel.md` | 对话放宽、白描优先、心理描写克制 |
| 时评 | `genres/commentary.md` | 立场鲜明、指名道姓 |
| 哲思小品文 | `genres/philosophical.md` | 区分 AI 金句与哲思收束、意象驱动 |
| 资源分享推荐文 | `genres/recommendation.md` | 第一手体验必需 |
| 科普文 | `genres/popular-science.md` | 精确数字优先、写明不确定性 |
| 技术分享文 | `genres/tech-sharing.md` | 踩坑过程、版本号必需 |
| 猜想讨论文 | `genres/speculation.md` | 须给倾向、禁止"拭目以待"结尾 |

- **字符层硬限制**：正文禁止直角引号（「」）与破折号（——），交稿前全文搜索清零

## 快速开始

```bash
git clone https://github.com/masterball-w/Master-humanizer-skill.git

# Claude Code（全局）
mkdir -p ~/.claude/skills && cp -r Master-humanizer-skill ~/.claude/skills/

# Cursor（全局）
mkdir -p ~/.cursor/skills && cp -r Master-humanizer-skill ~/.cursor/skills/
```

不支持 Agent Skills 的工具：把 `SKILL.md` 的内容作为系统提示词粘贴进去即可。

## 目录结构

```
Master-humanizer-skill/
├── SKILL.md          # 主文件：18 条规则 + 执行流程 + 自检清单
├── genres/           # 7 种文体的补充规则
└── docs              # 背景与方法论文章
```

## 相关项目

- [A-writer-should-do](https://github.com/masterball-w/A-writer-should-do) — 一个框架化蒸馏作家文风的 skill
- [lyric-writer-skill](https://github.com/masterball-w/lyric-writer-skill) — 多风格中文歌词创作 skill
- [supplement-checker](https://github.com/masterball-w/supplement-checker) — 拍照核查保健品成分证据的 skill
