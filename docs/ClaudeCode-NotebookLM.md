Claude Code + NotebookLM — Reference Doc

Source: "Claude Code + NotebookLM = CHEAT CODE" by Chase AI (YouTube, Mar 2, 2026)

## Overview

This video shows how to combine Claude Code with Google's NotebookLM to create a powerful, near-zero-token research and analysis pipeline. The core idea: Claude Code handles automated YouTube research and data gathering, while NotebookLM handles all the heavy-lifting analysis — for free. The result is a workflow that can scrape YouTube, pull captions, push content into NotebookLM, run analysis, and return finished deliverables (slide decks, infographics, podcasts, etc.) — all with minimal token cost.

Why This Combination Is Powerful

NotebookLM is described as the most underrated AI tool available today. It is a free, robust, pre-built RAG (Retrieval-Augmented Generation) system built by Google. Because NotebookLM does the heavy analysis, Claude Code spends almost no tokens on the research itself — the cost is essentially zero. Everything you can do in NotebookLM manually (finding sources, copy-pasting, getting analysis, generating deliverables) can now be fully automated through Claude Code and brought back into your Claude Code ecosystem effortlessly. The use cases for this workflow are described as "pretty much infinite."

## What NotebookLM Can Do

NotebookLM is a powerful RAG system that accepts sources (URLs, documents, text) and then lets you query, analyze, and generate outputs based on those sources. It does not hallucinate because it works strictly from the provided sources. Key outputs include: written analysis and summaries, blueprint/guide-style documents, slide decks, infographics, podcasts (audio), quizzes and flashcards, and custom Q&A over your source material. The API (via a GitHub project) unlocks even more functionality than the web UI — including batch downloads, quiz/flashcard exports, and more.

The Two Skills You Need

1. YouTube Search Skill

This skill lets Claude Code search YouTube programmatically. You can invoke it with the /yt-search slash command, or just use plain language. Parameters include a query (what to search for) and a count (how many results to return). The skill returns results including: video title, creator, view count, duration, and date. You can verify the results by checking the YouTube links before proceeding. This gives you visibility into your sources before pushing them into NotebookLM.

2. NotebookLM Skill

This skill connects Claude Code to NotebookLM's API (via the open-source GitHub project). It handles: uploading sources to a NotebookLM notebook, triggering analysis, requesting specific deliverables (e.g., "give me a blueprint guide"), and retrieving the results back into Claude Code. Anything you can do in NotebookLM's web UI, you can do with this skill via the API — plus extra features like batch downloads and exporting quizzes/flashcards.

The Full Workflow (Step by Step)

Step 1 — YouTube Search: Tell Claude Code what topic you want to research. It uses the YouTube Search skill to find relevant videos (with title, creator, views, duration, date).

Step 2 — Review Sources (Optional): Before proceeding, you can review the video list and YouTube links to confirm they are the sources you want.

Step 3 — Push to NotebookLM: Claude Code sends the video URLs (and their captions) to NotebookLM using the NotebookLM skill. NotebookLM ingests them as sources.

Step 4 — Trigger Analysis: Claude Code instructs NotebookLM to analyze the content and produce a specific deliverable — for example, a "blueprint guide" on the topic.

Step 5 — Retrieve Deliverable: The analysis and deliverable come back into Claude Code. You can see the sources uploaded, the analysis, and the final output (e.g., the blueprint document).

All steps can be run at once or broken up individually for more control. The entire pipeline is based on real video content — not hallucinated — because NotebookLM only works from the sources you provide.

## Setup (5 Minutes)

The setup involves two parts: installing the YouTube Search skill and the NotebookLM skill in Claude Code. The NotebookLM skill relies on an open-source GitHub project that wraps the NotebookLM API. Full setup instructions and the code are available on the GitHub repo linked in the video description. Both skills can be added as Claude Code plugins.

## Key Advantages Over Manual Research

Speed: The entire workflow (search → analyze → deliverable) runs automatically, in minutes. Zero manual copy-pasting of YouTube links into NotebookLM. Scalable: You can pull many videos at once and analyze them together. Source-grounded: All analysis is based on actual video captions — no hallucination. Integrated: Results come back directly into Claude Code, making it easy to chain further automation (e.g., turn the analysis into a PowerPoint, feed it to another skill, etc.). Token-efficient: Because NotebookLM handles the analysis, Claude Code's token usage is minimal.

Key Takeaways

NotebookLM is the secret weapon — it handles all the analysis for free and without hallucination. Claude Code's role is orchestration: search, push, retrieve, and act on the results. Together they form a research pipeline that would be very expensive and complex to build from scratch using Claude alone. The workflow is composable — the NotebookLM skill can be combined with other skills (like a PowerPoint skill) to extend the pipeline further. This is an example of an "encoded preference" workflow skill: Claude could do parts of this individually, but combining them in this specific sequence creates far more value.

## Resources Mentioned

NotebookLM: https://notebooklm.google.com

NotebookLM API GitHub Project: linked in video description

Master Claude Code (Chase AI's course): https://www.skool.com/chase-ai

Free Community (AI resources): https://www.skool.com/chase-ai-community

Chase AI Website: https://www.chaseai.io

Video Timestamps

0:00 — Intro

(Chapters listed on YouTube video page)