# Make Knowledge Cards

## 项目解决什么问题

文章和笔记通常按阅读顺序展开，重点分散在不同段落里，回顾时还得重新翻找。`make-knowledge-cards` 是一个 Codex Skill，把值得记住的内容整理成可以逐张复习和自测的知识卡片。

## 主要功能

- 接受在对话中粘贴的文章，或读取指定的本地 Markdown（`.md`、`.markdown`）和 TXT（`.txt`）文件。
- 提取重要知识点并合并重复表述。每张卡片只讲一个知识点，通常生成 5～8 张。原文信息不足时，按实际数量输出并说明原因。
- 在对话中以 Markdown 返回卡片。每张包含标题、核心知识、简明解释，以及原文例子或能用卡片内容回答的自测问题。卡片内容以原文为依据。

暂不支持网页抓取、PDF、Anki 或独立图形界面。

## 安装方法

准备好可用的 Codex，在 Codex 中打开项目根目录。将 [`skills/make-knowledge-cards`](skills/make-knowledge-cards) 整个文件夹复制到项目根目录下的 `.agents/skills/`，使入口文件位于 `.agents/skills/make-knowledge-cards/SKILL.md`。如果 `.agents/skills/` 还不存在，先创建它。这个 Skill 只有说明和界面配置，运行时无需安装依赖。

安装后，在技能选择器中查找 `make-knowledge-cards`。如果暂未出现，重启 Codex 后再查看。[Codex 官方 Skill 指南](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

## 使用方法

- **粘贴文章**：发送「用 `$make-knowledge-cards` 把下面的文章整理成知识卡片」，并附上正文。
- **读取本地文件**：发送「用 `$make-knowledge-cards` 把 `notes/reading.md` 整理成知识卡片」，将示例路径替换为 Codex 可读取的实际 Markdown 或 TXT 文件路径。
- **直接试用**：在项目对话里请 Codex 先读取 `skills/make-knowledge-cards/SKILL.md` 并按其中规则生成卡片，然后粘贴正文或提供文件路径。

## 输入输出示例

**输入**

> 用 $make-knowledge-cards 把这段文字整理成知识卡片。团队在共享表格中将未知的数值留空，用 0 表示已确认没有数量。

**输出**

这段原文只有一个独立知识点，因此生成 1 张卡片。

### 区分未知数值和零

- **核心知识**：未知的数值留空，已确认没有数量时填 0。
- **简明解释**：空白表示数值尚未确认，0 表示数量已经确认为零。
- **自测问题**：共享表格里，数值尚未确认时应该留空还是填 0？
