# Wiki Schema

## 目录结构
```
wiki/
├── SCHEMA.md        # 本文件 - 结构定义
├── index.md         # 首页 - 知识库概览
├── log.md           # 更新日志
├── entities/        # 实体 - 具体事物、人、事件
│   └── [entity-name].md
├── concepts/        # 概念 - 抽象理论、方法论
│   └── [concept-name].md
└── raw/             # 原始资料 - 未经加工的笔记/摘录
    └── [source-name].md
```

## 命名规范
- 文件名： kebab-case (小写+连字符)
- 标签： 在文件顶部 YAML front matter 中定义

## 元数据格式
```yaml
---
title: 标题
tags: [tag1, tag2]
created: 2026-04-20
updated: 2026-04-20
type: entity|concept|raw
summary: 一句话描述
---
```
