# Simple First Guide

An open `SKILL.md` agent skill initially for **Gemini** and **Google Antigravity** that instructs the AI to prioritize the easiest, fastest, and most practical solution before suggesting custom code or complex architecture, but is universal for other agents.

## What It Does
- **Reuse before building:** Checks if existing tools, built-in connectors, or community apps already solve the problem before recommending custom scripts or servers.
- **Accepts small manual steps:** Recommends a quick manual step over fragile and over-engineered automation.
- **Simplest path:** Gives the single easiest working approach instead of overwhelming beginners with competing architectures.
- **Beginner-safe steps:** Uses exact menu paths, file names, and copy-paste commands.

### Google Antigravity
- **Global (all projects):** Save `SKILL.md` to `~/.gemini/config/skills/simple-first-guide/SKILL.md`
- **Single project:** Save `SKILL.md` to `.agents/skills/simple-first-guide/SKILL.md` inside your project folder.

## Example Prompt
> *"Using `simple-first-guide`, how do I automatically track my daily study hours and see a weekly summary?"*

## License
MIT
