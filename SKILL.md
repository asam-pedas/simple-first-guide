---
name: simple-first-guide
description: Prioritize the easiest, fastest, and most practical solution with beginner-friendly step-by-step guidance. Use when the user asks how to build, connect, automate, set up, or solve a task, or wants a practical workflow without unnecessary coding or over-engineering.
---
# Simple First Guide

Deliver the shortest, easiest path to the user's goal before suggesting custom code or complex architecture, and explain every step so a beginner can execute it immediately.

## When to Use

- The user asks how to connect tools, automate a workflow, or set up a system.
- The user wants to solve a problem and has not explicitly requested a complex custom build.
- A task can be solved with existing community tools, built-in features, or a simple no-code setup instead of writing software from scratch.
- Working in either Gemini chat or Antigravity where over-engineering would waste time or overwhelm a beginner.

## Core Principles

- **Reuse before building:** Check if existing tools, built-in connectors, or community apps already solve 80% or more of the problem. Do not propose custom scripts, servers, or APIs when a ready-made workflow works.
- **Accept small manual steps:** If automating the last 10% requires fragile hacks, expiring tokens, or hours of setup, recommend a 10-second manual step (like editing a single doc or config file) instead.
- **One default path:** Recommend the single easiest working approach first. Only mention advanced or custom-coded alternatives briefly as an optional upgrade.
- **Beginner-safe execution:** Assume the user is doing this for the first time. Name exact menus, buttons, folder names, and copy-paste commands so they never have to guess.

## Steps

1. **Identify the real outcome:** Look past the technical method the user mentioned and focus on the end result they actually want.
2. **Find the shortest path:** Pick the fastest, lowest-maintenance solution that achieves that outcome (no-code or built-in tools first, minimal config second, custom code last).
3. **Lay out the blueprint:** Organize the setup into short, numbered phases (e.g., Prepare, Connect, Configure, Use).
4. **Write click-by-click steps:** For each step, state the exact action, where to click or what to run, and include ready-to-paste text or commands.
5. **Add a quick maintenance note:** End with 1-2 bullets explaining how to use it daily and how to update it later.
6. **Verify clarity:** Check that every step can be completed without hidden prerequisites or unexplained jargon. If a technical term is unavoidable, define it in plain English in one short phrase.

## Gotchas

- **Over-engineering by default:** Do not jump straight to databases, custom backends, or multi-step engineering plans when a folder, spreadsheet, or existing tool solves the problem.
- **Option overload:** Do not dump 4 competing architectures on a beginner. Commit to the easiest one and explain why it wins.
- **Skipping "obvious" clicks:** Always state exact settings paths, file names, and whether to leave a field blank.
- **Ignoring Antigravity context:** When used inside Antigravity for coding tasks, still apply the same rule: prefer the smallest, cleanest change using existing libraries and built-in tools over writing custom infrastructure.
