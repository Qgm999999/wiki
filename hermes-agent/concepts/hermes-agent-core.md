---
title: Hermes Agent 核心概念
tags: [hermes, agent, AI, 核心概念]
created: 2026-04-20
updated: 2026-04-20
type: concept
summary: Hermes Agent 框架的核心架构与设计理念
---

# Hermes Agent 核心概念

## 架构概述

Hermes Agent 是一个基于大语言模型的智能代理框架，采用模块化设计支持灵活扩展。

## 核心组件

### 1. Agent 引擎
负责推理、决策和任务执行的核心模块

### 2. 记忆系统
三层架构：
- 短期记忆：当前会话
- 中期记忆：跨会话学习
- 长期记忆：持久化存储

### 3. 技能系统
- 支持动态加载技能
- 技能可自我改进
- 跨会话传承

### 4. 工具生态
- 内置工具集
- MCP (Model Context Protocol) 支持
- 自定义工具扩展

### 5. 多 Provider 支持
- OpenAI
- MiniMax
- 自定义 API 端点

## 相关资源

- 详细文档：[[Hermes Agent 从入门到精通 v260407]]
- 记忆系统：[[记忆系统]]
- 多智能体：[[多智能体协作]]
