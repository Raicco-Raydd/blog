---
title: "mdutils：把 Markdown 当成结构化数据来用"
date: "2026-11-28"
tags: ["项目", "工具", "AI"]
description: "Markdown 工具箱：解析、编辑、生成三件事，CLI 与 Python 双形态，顺手给 AI Agent 一套只改目标区块的接口。"
---

# mdutils：把 Markdown 当成结构化数据来用

> Markdown 真正麻烦的不是"写"，而是"改"。

改一个章节、挪一段话、整体替换某个标题下的内容——手工做还行，交给脚本或模型，就容易变成**整篇重写**：diff 一大片、格式被悄悄改掉、细节也跟着丢。

mdutils 就是为这件事写的。

---

## 一、它解决什么问题

把一份 Markdown 拆成三种操作：

| 能力 | 具体做什么 |
|:--|:--|
| **解析** | 标题层级、区块、代码块、表格、YAML frontmatter |
| **编辑** | 替换 / 删除 / 插入区块，标题后插入，区块后插入（级别继承） |
| **生成** | 表格、列表、代码块、链接、标题 |

同一套逻辑，两种形态：**CLI** 和 **Python API**。

---

## 二、30 秒上手

```bash
# 看文档结构
mdutils read MEMORY.md headings

# 抽出某一节
mdutils read README.md extract-section "功能模块"

# 生成一张表
mdutils generate table "姓名,分数" "张三,95" "李四,88"
```

Python 侧直接调用：

```python
from mdutils.parser import extract_section
from mdutils.generator import table

section = extract_section("README.md", "功能模块")
print(section)
```

---

## 三、为什么它适合给 Agent 用

大模型改文档最典型的问题：**不动的地方也动了**。

结构化接口把这件事拆开：

1. 先解析出区块边界
2. 只对目标区块做替换或插入
3. 其余部分字节不变

模型只需要产出那一小段新内容，剩下的由工具兜底。

此外，"区块后插入、级别继承锚点"这点很实用——追加内容时不用关心当前是二级还是三级标题，工具会自己算。

---

## 四、顺手做了个 Web 界面

- **本地版**：FastAPI，深色双栏预览，目录行悬停出现编辑/删除，支持替换与插入两种模式，20 层撤销
- **纯前端版**：核心逻辑用 JS 重写，可离线、可静态托管；主题支持日间 / 夜间 / 跟随系统，编辑器还带 Vim / Emacs 键位

---

## 五、现状

- 版本：**v2.3.2**
- 形态：CLI + Python 包 + Web UI + 纯前端 WebApp
- 已发布到 skillhub，作为 Agent 技能使用

---

## 写在最后

如果你也在做"让 AI 维护文档"这类事，mdutils 处理的是最烦的那层胶水：

**把 Markdown 从"一大段文本"，变成"可以定位、可以局部修改的结构"。**

一旦这件事成立，很多自动化才真正可靠。
