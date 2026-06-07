# Reality-Driven Iteration

[![MIT License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/spec-1.0.0-green.svg)](https://github.com/liuhengyuan666/reality-driven-iteration)

> **Seek understanding before optimization. Every iteration must increase understanding, not just change code.**
>
> A behavioral SOP for AI agents that intercepts blind debugging and premature optimization, enforcing a reality-first investigation protocol.

Compatible with [OpenCode](https://opencode.ai) / [OhMyOpenAgent](https://github.com/code-yeongyu/oh-my-openagent) and any platform supporting Skills.

---

## ⚡ Why This Skill?

| The Problem in Vanilla Agents | The RDI Way |
| :--- | :--- |
| **Shotgun debugging** — changing 10 things at once, not knowing which fixed it | **One variable at a time** — isolated iteration with mandatory mechanism explanation |
| **Metric worship** — "improve latency by 20%" without asking *why* | **Target the reality goal** — trace the metric back to the real-world objective it proxies |
| **Assumption drift** — "this *should* work because it looks right" | **Assumption audit** — explicitly separate `[verified facts]` from `[unverified assumptions]` |
| **Premature optimization** — refactoring before understanding the root cause | **Debug Pyramid** — lock reality → observation → measurement → implementation → assumption, bottom-up |
| **Cognitive debt** — "it works, don't touch it" | **Build Knowledge, Not Features** — every iteration must yield new understanding |

---

## 🧠 Core Philosophy

> **不要优化你的想法。优化你对现实的理解。**
> (Don't optimize your ideas. Optimize your understanding of reality.)

The Reality-Driven Iteration skill installs a **cognitive circuit breaker** into the agent's execution loop:

1. **Intercept** — Detect trigger phrases (`optimize`, `refactor`, `fix`, `debug`, `error`, `性能优化`).
2. **Halt** — Pause any code-writing impulse.
3. **Audit** — Run the Debug Pyramid (Reality → Observation → Measurement → Implementation → Assumption).
4. **Isolate** — Modify one variable at a time.
5. **Explain** — If it works, say *why* it works.
6. **Log** — Emit a structured `iteration_summary` capturing understanding gained.

---

## 🚀 Quick Start

Add this to your project's `opencode.json`:

```json
{
  "skills": {
    "urls": [
      "https://raw.githubusercontent.com/liuhengyuan666/reality-driven-iteration/main/"
    ]
  }
}
```

OpenCode will automatically download and cache the Skill. No MCP server required — this is a pure behavioral SOP.

### Local Install (Project-Level)

```bash
mkdir -p .opencode/skills/reality-driven-iteration
curl -o .opencode/skills/reality-driven-iteration/SKILL.md \
  https://raw.githubusercontent.com/liuhengyuan666/reality-driven-iteration/main/reality-driven-iteration/SKILL.md
```

### Global Install

```bash
mkdir -p ~/.config/opencode/skills/reality-driven-iteration
curl -o ~/.config/opencode/skills/reality-driven-iteration/SKILL.md \
  https://raw.githubusercontent.com/liuhengyuan666/reality-driven-iteration/main/reality-driven-iteration/SKILL.md
```

---

## 🎯 Trigger Scenarios

The skill activates automatically when the user intent matches any of the following:

| User says | Skill action |
| :--- | :--- |
| "Fix this bug / 为什么报错了" | Run Debug Pyramid from Reality layer downward |
| "Optimize / 优化一下" | Halt. Ask: *what real-world goal does this optimize for?* |
| "Refactor / 重构" | Halt. Verify assumptions before touching code |
| "Vibe coding error" | Audit measurement & observation layers for false signals |
| "Performance tuning" | Challenge the metric. Is it measuring the right thing? |

---

## 🔧 The Debug Pyramid

When activated, the agent executes the pyramid **bottom-up** (most fundamental first):

```text
         ┌─────────────────┐
         │   Assumption    │  ← Code really implements the design?
         │  & Implementation│
         ├─────────────────┤
         │   Measurement   │  ← Metric actually measures the goal?
         │  & Observation  │
         ├─────────────────┤
         │     Reality     │  ← The phenomenon itself is real?
         └─────────────────┘
```

**Priority for fixes**: Cognitive error > Measurement error > Implementation error > Parameter error.

---

## 📂 Repository Structure

```text
reality-driven-iteration/
├── README.md                          # This file
├── LICENSE                            # MIT License
├── index.json                         # OpenCode skill discovery index
└── reality-driven-iteration/          # Skill directory
    └── SKILL.md                       # ⭐ Agent SOP — core behavioral contract
```

This is a lightweight, single-file skill. No runtime dependencies, no MCP server.

---

## 📜 License

MIT License — see [LICENSE](LICENSE) for details.