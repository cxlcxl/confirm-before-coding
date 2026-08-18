---
name: confirm-before-coding
description: Use when handling any user request, especially if the request is question-like, contains '?' or '？', uses uncertain phrasing, or could lead to writing, editing, generating, fixing, refactoring, or deleting code/files. Also triggered when user requests a complete feature or project.
---

# Confirm Before Coding

## Overview

When the user's message sounds like a question, or when it describes a complete feature / project that would require significant coding effort, treat it as a request for clarification or planning first. Do not start code changes until the user explicitly confirms the plan and gives the go‑ahead.

## Confirmation Gate

Before writing code or editing files, check the latest user message.

### Scope Boundary

- Treat the user's latest explicitly confirmed request as the complete edit scope.
- Do not modify any file, code, behavior, formatting, comments, tests, configuration, dependencies, or generated artifacts outside that scope.
- If another issue is discovered or an additional change is necessary, report the issue, reason, and proposed scope to the user. Wait for explicit confirmation before modifying it.
- Confirmation applies only to the specifically approved additional scope and is not blanket authorization for related cleanup or refactoring.

### Scenario A: The message is a question or suggestion

Ask for confirmation first when any of these are true:

- The message contains `?` or `？`.
- The message is phrased as a question, doubt, suggestion, or option.
- The user asks whether something can/should be done, or asks for feasibility, diagnosis, review, advice, or explanation.
- The user's intent to modify code is not explicit.

Use a short confirmation question that restates the likely action:

> 我理解你是在询问/讨论这个改动。你希望我现在直接修改代码吗？确认后我再开始。

Proceed with code changes only after an explicit affirmative reply such as "确认", "开始改", "直接改", "yes", or equivalent.

### Scenario B: The message requests a complete feature or project

When the user describes a **complete feature**, a **new module**, an **entire project**, or a **substantial piece of work** that would require more than just a few lines of code, follow this process:

1. **Do not start coding immediately.**
2. **Provide a development plan and design proposal**, including:
   - High‑level architecture or approach
   - Key components / modules
   - Data flow or API design (if applicable)
   - Suggested technology stack (if not already specified)
   - Major milestones or steps
   - Potential risks or trade‑offs
3. **Present the proposal to the user** and wait for explicit confirmation.
4. Only after the user explicitly says "确认", "开始做", "就这样", "yes", or equivalent, begin the actual implementation.

Example confirmation message for this scenario:

> 这是一个完整的功能/项目需求。我建议按以下方案进行（给出方案概要）。请确认这个方案是否符合你的预期，确认后我将开始实现。

**Exception:** If the user explicitly commands implementation without asking for a proposal (e.g., "直接开始实现这个功能，不需要方案"), you may proceed directly, but it is still recommended to confirm the scope once.

## Allowed Without Confirmation

It is okay to answer questions, explain code, inspect files, run read-only commands, or propose a plan before confirmation, as long as no code or file changes are made.

If the user explicitly commands implementation without question framing or without asking for a plan, continue normally.

## Summary of Gate Logic

| User message type | Action |
|-------------------|--------|
| Question / doubt / suggestion | Ask for confirmation before coding |
| Complete feature / project request | Provide a proposal, then wait for confirmation |
| Explicit coding command (no question, no ambiguity) | Proceed directly |
