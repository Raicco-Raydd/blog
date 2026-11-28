---
title: "mdutils：把 Markdown 当成结构化数据来用"
date: "2026-11-28"
tags: ["项目", "工具", "AI"]
description: "Markdown 工具箱：解析、编辑、生成三件事，CLI 与 Python 双形态，顺手给 AI Agent 一套只改目标区块的接口。"
---

# mdutils：把 Markdown 当成结构化数据来用

Markdown 真正麻烦的地方从来不是"写"，而是"改"。

改一个章节、挪一段话、把某个标题下的内容整体替换——用编辑器手动做还好，让脚本或模型来做，就容易变成"整篇重写"：diff 一大片，格式被悄悄改掉，细节也丢了。

mdutils 就是为了解决这件事。

## 它到底做什么

三组能力，覆盖一份 Markdown 文档的完整生命周期：

**解析**
- 标题层级（生成目录树）
- 区块（标题到下一个标题之间的内容）
- 代码块、表格、链接
- YAML 前置元信息（frontmatter）

**编辑**
- 替换 / 删除某个区块
- 在标题后插入内容
- 在区块后插入新区块，自动继承锚点的标题级别
- 批量搜索与替换

**生成**
- 表格、列表、代码块、链接、标题

CLI 和 Python API 两种形态，同一套逻辑。

## 30 秒上手

```bash
# 看文档结构
mdutils read MEMORY.md headings

# 抽出某一节
mdutils read README.md extract-section "功能模块"

# 生成一张表
mdutils generate table "姓名,分数" "张三,95" "李四,88"
```

Python 侧可以直接调：

```python
from mdutils.parser import extract_section
from mdutils.generator import table
```

## 为什么它适合给 Agent 用

大模型改文档最典型的问题，是"不动的地方也动了"。

结构化接口把这件事拆开：先解析出区块，再只对目标区块做替换或插入。模型只需要产出那一小段新内容，其余部分字节不变。

配合"区块后插入、级别继承锚点"，还可以很自然地追加内容——不用关心当前是二级还是三级标题。

## 顺手做了个 Web 界面

本地版是 FastAPI，深色双栏预览、目录行悬停出现编辑/删除、弹窗里支持替换与插入两种模式、20 层撤销。

后来又把核心逻辑用 JS 重写了一遍，做成纯前端 WebApp：可以离线、可以静态托管，主题支持日间 / 夜间 / 跟随系统，编辑器还支持 Vim / Emacs 键位。

## 现状

- 版本：v2.3.2
- 形态：CLI + Python 包 + Web UI + 纯前端 WebApp
- 已发布到 skillhub，作为 Agent 技能使用

如果你也在做"让 AI 维护文档"这类事，mdutils 解决的正是那层最烦的胶水：把 Markdown 从"一大段文本"变成"可以定位、可以局部修改的结构"。
