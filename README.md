<div align="center">

# 🎯 Priority-First Task Triage

### An AI agent skill for turning an overloaded task list into a day that actually fits.

[![Agent Skill](https://img.shields.io/badge/agent_skill-priority_first_task_triage-blueviolet?style=for-the-badge)](skills/priority-first-task-triage/SKILL.md)
[![Category](https://img.shields.io/badge/category-productivity-success?style=for-the-badge)](#what-this-skill-does)
[![Series](https://img.shields.io/badge/series-1_repo_1_skill-orange?style=for-the-badge)](#the-daily-series)
[![Last Commit](https://img.shields.io/github/last-commit/baron23324458/agent-skill-priority-first-task-triage?style=for-the-badge&color=orange)](https://github.com/baron23324458/agent-skill-priority-first-task-triage/commits/main)
[![Stars](https://img.shields.io/github/stars/baron23324458/agent-skill-priority-first-task-triage?style=for-the-badge&color=yellow)](https://github.com/baron23324458/agent-skill-priority-first-task-triage/stargazers)
[![Forks](https://img.shields.io/github/forks/baron23324458/agent-skill-priority-first-task-triage?style=for-the-badge&color=teal)](https://github.com/baron23324458/agent-skill-priority-first-task-triage/forks)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=for-the-badge)](CONTRIBUTING.md)

</div>

---

## ✨ What This Skill Does

An overloaded list fails in a predictable way: everything looks urgent, so
you start with whatever is loudest or easiest — and the one task that
actually mattered slips to tomorrow.

**Priority-First Task Triage** inverts the order. Rank every task on
deadline, impact, and effort *before* scheduling anything, time-box only
the few that fit the real available hours, and say out loud what is being
deferred, delegated, or dropped. A plan that pretends everything fits is
a wish list with times attached.

Use it for planning a day or week, deciding what to do first, and
re-planning after an interruption.

## 🚀 How to Use

1. Open [`skills/priority-first-task-triage/SKILL.md`](skills/priority-first-task-triage/SKILL.md).
2. Drop that folder into your agent's skills directory, **or** paste the
   `SKILL.md` contents into your agent's instructions/context.
3. Ask for a plan — triggers include *"what should I do first"*, *"plan
   my day"*, *"prioritize these tasks"*, and *"I have too much to do"*.

## 🧭 The Workflow at a Glance

1. **Capture everything**, then count the real available hours.
2. **Make each task executable** — a concrete next action, not a topic.
3. **Rank** on deadline (hard vs soft), impact, and effort.
4. **Time-box the few that fit** inside capacity, buffer included.
5. **Decide the rest explicitly** — defer, delegate, drop, or shrink.
6. **Name one first action** and a stop rule for the main task.
7. **Re-triage** when something urgent lands; displace, don't stack.

Full instructions, guardrails, examples, and the quality checklist live in
[`SKILL.md`](skills/priority-first-task-triage/SKILL.md).

## 🗓️ The Daily Series

This repository is part of a daily series by
[@baron23324458](https://github.com/baron23324458):

> **One new repository + one new agent skill, every day. No duplicates.**

Each skill gets its own repository so it can be starred, forked, and used
independently. The series registry lives in
[`catalog.json`](https://github.com/baron23324458/agent-skills-daily/blob/main/catalog.json)
in the agent-skills-daily repository, so no skill is ever repeated.

| Date | Skill | Repository |
|------|-------|------------|
| 2026-12-22 | Evidence-First Research | [agent-skills-daily](https://github.com/baron23324458/agent-skills-daily) |
| 2026-12-23 | Repro-First Debugging | [agent-skill-repro-first-debugging](https://github.com/baron23324458/agent-skill-repro-first-debugging) |
| 2026-12-24 | Audience-First Drafting | [agent-skill-audience-first-drafting](https://github.com/baron23324458/agent-skill-audience-first-drafting) |
| 2026-12-27 | Schema-First Data Cleaning | [agent-skill-schema-first-data-cleaning](https://github.com/baron23324458/agent-skill-schema-first-data-cleaning) |
| 2026-12-28 | Priority-First Task Triage | This repo |

## 🤝 Contributing

Improvements to this skill are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

## 📜 License

[MIT](LICENSE) — use this skill freely in your own agents and products.
A ⭐ star is always appreciated!
