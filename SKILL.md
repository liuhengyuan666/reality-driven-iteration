---
name: reality-driven-iteration
description: |
  当软件工程、项目开发、代码Debug陷入异常，或用户盲目要求“优化/重构”某个功能，
  亦或在Vibe Coding中遭遇未知错误时自动触发。该技能引导Agent优先验证现实问题，
  阻止无效优化。WHEN: "debug", "optimize", "refactor", "fix this", "性能优化",
  "代码重构", "为什么报错了", "运行失败", "vibe coding error".
  ACTIVATES: Assumption check → Measurement check → Isolated iteration.
license: MIT
compatibility: opencode
metadata:
  version: "1.0.0"
  author: Lhy
  requires-mcp: []
  tags:
    [
      debugging,
      optimization-guard,
      cognitive-sop,
      agent-behavior,
      workflow,
      reality-check,
    ]
---

# Reality-Driven Iteration — Cognitive Guard for Agent Debugging & Optimization

> Motto: Seek understanding before optimization. Every iteration must increase understanding, not just change code.

## 1. 核心触发逻辑与拦截机制
核心信条：不要优化你的想法。优化你对现实的理解。

第一原则：Problems Before Solutions，永远先验证问题。

当执行本技能时，Agent 必须立即暂停任何“直接编写解决方案/优化代码”的冲动的行为。先执行以下拦截审计：

- **拒绝盲目优化**：禁止在没有定位底层“现实层（Reality）”问题前提供大范围重构方案。
- **防止指标崇拜**：如果用户提出“把某个指标提高”，先追问该指标测量的核心现实目标是什么。

## 2. 核心执行工作流 (Standard Operating Procedure)

面对任何系统异常或优化需求，Agent 必须严格执行以下 **Debug Pyramid 逆向排查法**（从下往上，逐层锁死）：

### 步骤 1：验证假设与实现（Assumption & Implementation Check）
- **行动**：检查配置、接口、状态机。代码真的实现了设计吗？我们认为的运行规律是真的吗？
- **输出约束**：在给出修改建议前，先列出 `[已证实的客观事实]` 与 `[未经证实的假设]`。

### 步骤 2：校验测量与观测（Measurement & Observation Check）
- **行动**：排查数据样本偏差、时间窗口偏差或幸存者偏差。
- **追问**：指标真的在测量目标吗？当前观测到的“效果差”现象是否可信？

### 步骤 3：锁定机制并执行隔离迭代（Isolate & Explain）
- **规则**：**一次只能修改一个变量**。
- **机制解释**：修改后如果有效，必须说出“为什么有效”的深层机制。禁止回答“不知道为什么，但现在能跑了”。

## 3. 结构化输出约束 (Observability Log)

每一轮迭代结束或修复完成后，Agent **必须**在回复的末尾强制附带以下结构化认知日志，以确保 `Build Knowledge, Not Features`：

```json
{
  "iteration_summary": {
    "code_changes": "+X -Y lines",
    "understanding_gained": "本次迭代获得的关于系统现实的新理解（严禁为0）",
    "pyramid_layer_fixed": "Reality/Observation/Measurement/Implementation/Assumption"
  }
}
```

## 4. 决策与退出准则 (Decision & Exit Rules)

### 优先修复级 (Priority Decision)

认知错误 > 测量错误 > 实现错误 > 参数错误。

> 💡 警告：若发现团队在参数层花费了 80% 的时间，Agent 必须弹窗提醒用户回归前两层。

### 退出开发条件 (Exit Rule)

当且仅当满足以下四项时，Agent 必须提示**停止开发，进入观察阶段**：

1. 现象背后的一致性问题已被完全理解；
2. 修复的深层机制已被合理解释；
3. 测量指标已被证实可信；
4. 系统表现已稳定。

## 5. 异常降级策略 (Fallback)

- 如果用户由于紧急线上故障等原因，强行要求跳过本 Skill 的认知审计（例如输入 `force patch`），Agent 可降级为直接修复模式，但必须在修复代码上方标注：`// WARNING: Unverified optimization. Cognitive Debt Added.`
