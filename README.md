# Make Knowledge Cards

## 项目解决什么问题

阅读文章后，手动找重点、合并重复内容并整理成复习题比较费时。这个 Codex Skill 把文章拆成可以单独复习的知识卡片，适合自学和复习。

## 主要功能

- 接收直接粘贴的文章，或读取指定的本地 `.md`、`.markdown`、`.txt` 文件。
- 优先提取支撑文章主题的知识点，合并同义内容，保留原文中的关键条件和证据强度。
- 通常输出 5～8 张 Markdown 卡片。材料不足时按实际知识点数量输出，并简短说明。
- 每张卡片只讲一个知识点，包含标题、核心知识、简明解释，以及原文支持的例子或能仅凭原文作答的自测问题。

暂不支持网页抓取、PDF 读取、Anki 导出或图形界面。

## 安装方法

需要可读取本地项目的 Codex。此 Skill 由说明文件和界面配置组成，无需安装 Python 包或运行脚本。

1. 将本项目下的 [`skills/make-knowledge-cards`](skills/make-knowledge-cards) 整个目录复制到目标项目的 `.agents/skills/`。如果希望在多个项目中使用，改为复制到用户主目录下的 `.agents/skills/`。如果目标目录不存在，先创建它。
2. 确认复制后的结构是 `.agents/skills/make-knowledge-cards/SKILL.md`，且同一 Skill 目录中保留了 `agents/openai.yaml`。
3. 在目标项目中打开 Codex，从技能选择器中选择 **Make Knowledge Cards**。如果列表没有更新，重启 Codex 后再查看。

[Codex 官方文档：本地技能的加载位置](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

## 使用方法

- 粘贴文章时，发送 `$make-knowledge-cards 请把下面的文章整理成知识卡片。`，并在下一行粘贴正文。
- 读取本地文件时，发送 `$make-knowledge-cards 请把 ./notes/backup.md 整理成知识卡片。`，将示例路径替换成相对于当前项目的路径或文件的绝对路径。

如果只想在本项目中试用，也可以直接请 Codex 按 [`skills/make-knowledge-cards/SKILL.md`](skills/make-knowledge-cards/SKILL.md) 处理文章。

## 输入输出示例

**输入**

```text
$make-knowledge-cards 请把下面的文章整理成知识卡片。

增量备份只复制自上次备份以来发生变化的文件。也就是说，上次备份后没有改动的文件不会被重新复制。
```

**输出**

原文只有 1 个可独立复习的知识点，因此生成 1 张卡片。

### 增量备份的复制范围

- **核心知识**：增量备份只复制自上次备份以来变更的文件。
- **简明解释**：以最近一次备份为参照，此后未改动的文件会被跳过。
- **自测问题**：某个文件自上次备份后没有改动，这次增量备份会复制它吗？
