---
title: 记忆系统
tags: [hermes, memory, AI, 记忆系统]
created: 2026-04-20
updated: 2026-04-20
type: concept
summary: Hermes Agent 三层记忆系统详解
---

# 记忆系统

## 三层记忆架构

### 短期记忆 (Short-term Memory)
- 当前对话上下文
- 即时推理依据
- 自动管理生命周期

### 中期记忆 (Medium-term Memory)
- 跨会话学习成果
- 用户偏好积累
- 技能经验沉淀

### 长期记忆 (Long-term Memory)
- 持久化知识存储
- 向量数据库支持
- 语义检索能力

## 记忆流转

```
用户输入 → 短期记忆 → 分析推理
                         ↓
                    学习提取
                         ↓
              中期记忆 ← → 长期记忆
```

## 相关概念

- [[Hermes Agent 核心概念]] - 核心架构
- [[多智能体协作]] - 多智能体记忆共享
