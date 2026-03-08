# Claude Code Skill Creator — Reference Doc

Source: "Claude Code Skills Just Got a MASSIVE Upgrade" by Chase AI (YouTube, Mar 4, 2026)

## Overview

Anthropic released a major update to Claude Code: the new Skill Creator skill (also called the "new and improved skill creator"). It solves three core problems that existed with custom skills: (1) no systematic way to test skills, (2) no way to benchmark or improve them, and (3) Claude Code often failing to trigger the right skill. The Skill Creator brings software-development-style rigor — testing, benchmarking, and iterative improvement — to skills, without requiring users to write any code.

### The Two Types of Skills

### 1. Capability Uplift Skills

These skills make Claude Code do something it cannot do on its own. Example: a front-end design skill that produces high-quality UI (since current models tend toward "AI slop" design). As underlying models improve over time, these skills may become less necessary. Evals tell you when the model has caught up and the skill is no longer needed.

2. Encoded Preference Skills

These are workflow-style skills. Claude Code can already do the underlying tasks, but you want it done in a specific way — your way, or your team's way. These skills persist even as models improve because they encode preferences, not capability gaps. Example: a "YouTube Pipeline" skill that chains together a YouTube Search skill and a NotebookLM skill in a specific order, ending with a specific deliverable (e.g., a PowerPoint). The model could do each step individually, but the skill encodes the exact sequence and output format.

### Why the Distinction Matters

The two skill types are evaluated differently. Capability uplift skills need evals to detect when the model has improved enough to make them obsolete. Encoded preference skills need evals to ensure the workflow consistently executes in exactly the right way regardless of model updates.

## What the Skill Creator Does (4 Core Capabilities)

When you ask Claude Code what the Skill Creator can do, it tells you:

\- Create new skills from scratch

\- Modify and improve existing skills

\- Run evals and benchmarking

## - Optimize trigger descriptions (so Claude Code reliably fires the right skill)

How Benchmarking & Evals Work

The Skill Creator lets you run A/B tests comparing performance with a skill vs. without it. It supports parallel agents — multiple tests run simultaneously — so results come back faster. The benchmark output shows metrics like: token usage, pass rate, and total time. This gives you real data to make informed decisions about whether a skill is actually improving Claude's output.

Example shown in the video: Testing the official PDF Creation skill (a Claude Code plugin) using A/B benchmarking. Results showed clear differences in tokens used, pass rate, and total time between the "with skill" and "without skill" conditions.

## Trigger Description Optimization

One of the biggest pain points with skills was that Claude Code often failed to trigger the right skill at the right time. The Skill Creator fixes this by optimizing the skill's trigger description — the plain-language text that tells Claude Code when to use the skill. After optimization, trigger accuracy improved dramatically. The video shows a before/after example of a skill description that was rewritten by the Skill Creator. The optimized version is significantly more specific and reliable.

### How to Install & Use the Skill Creator

Installation

Inside Claude Code, type: /plugin — then search for "skill creator" in the search bar. It is an official Claude Code plugin. After installing, Claude Code will prompt you to exit (/exit) and restart. Once restarted, the Skill Creator is ready to use.

### Usage

Tip: If you're unsure what the Skill Creator can do, just ask Claude Code: "What can the skill creator skill do for me?" To invoke it for a specific task, say: "I want to use the skill creator skill to [do X]" — or just describe what you want and Claude Code will pick it up automatically once the skill is installed.

## Walkthrough: Building a Skill from Scratch

The video walks through creating a new skill end-to-end using the Skill Creator. The process is entirely conversational — you describe what you want the skill to do in plain language and Claude Code handles the rest. The Skill Creator will: draft the skill description, generate test cases (evals), run those evals, review the results, and refine the skill description based on what it learns. You do not need to write any YAML or code yourself.

## Key Takeaways

\- Skills are now maintainable — you're no longer flying blind about whether they work.

\- You can benchmark any skill — official plugins or your own custom ones.

\- The trigger description optimization alone is a massive win — it solves one of the most frustrating daily issues with Claude Code skills.

\- Encoded preference skills are future-proof — they won't become obsolete because they encode how you want things done, not what the model can't do.

\- This tool applies engineering-level rigor to AI skill development — testing and iteration — without requiring any coding knowledge from the user.

## Resources Mentioned

\- Master Claude Code (Chase AI's course): https://www.skool.com/chase-ai

\- Chase AI Website: https://www.chaseai.io

\- Anthropic Blog Post (Skill Creator announcement): https://claude.com/blog/improving-skills

\- Free Community (tons of AI resources): https://www.skool.com/chase-ai-community

## Video Timestamps

\- 0:00 — Why This is Huge

\- 2:47 — Skill Types & Evals

\- 7:27 — The Tests

\- 8:59 — Using Skill-Creator in Claude Code

\- 11:15 — More Resources