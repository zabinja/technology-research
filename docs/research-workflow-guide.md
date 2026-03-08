# Beginner's Guide: Claude Code + NotebookLM Research Workflow

A step-by-step guide to setting up the YouTube → NotebookLM automated research pipeline using Claude Code skills.

---

## What You're Building

This workflow lets you type a research topic and get back a polished, source-grounded deliverable (guide, summary, infographic, podcast) — automatically. Claude Code handles the searching and orchestration; NotebookLM handles the heavy analysis, for free.

```
You type a topic
      ↓
Claude Code searches YouTube for relevant videos
      ↓
Videos are pushed to NotebookLM as sources
      ↓
NotebookLM analyses the content
      ↓
You receive a finished deliverable (blueprint, slides, podcast, etc.)
```

No manual copy-pasting. No hallucinated content — everything is grounded in real video transcripts.

---

## Before You Start

You need four things:

| Requirement | Where to get it |
|---|---|
| Claude Code installed | [claude.ai/code](https://claude.ai/code) |
| A Google account | [google.com](https://google.com) — free tier is fine to start |
| NotebookLM access | [notebooklm.google.com](https://notebooklm.google.com) — free, sign in with Google |
| Python 3.10+ | [python.org](https://python.org) — required for the NotebookLM API library |

The NotebookLM skill in Claude Code is powered by **notebooklm-py**, an open-source Python library that wraps NotebookLM's API. You'll install this in Step 2.

> **Note:** notebooklm-py uses undocumented Google APIs. It is unofficial, not affiliated with Google, and APIs may change without notice. It's well-suited for personal projects and research pipelines.

---

## Step 1 — Set Up NotebookLM

1. Go to [notebooklm.google.com](https://notebooklm.google.com)
2. Sign in with your Google account
3. You'll see your notebook list (empty to start — that's fine)
4. Leave the tab open; you'll come back here to verify things are working

**Free tier limits:** 100 notebooks, 50 sources each, 50 chat queries/day, 3 audio overviews/day. More than enough to get started.

---

## Step 2 — Install notebooklm-py and the NotebookLM Skill

The NotebookLM skill is powered by **[notebooklm-py](https://github.com/teng-lin/notebooklm-py)**, an open-source Python library. You install the library first, then it installs the Claude Code skill for you.

**2a — Install the library with browser support:**

```bash
pip install "notebooklm-py[browser]"
playwright install chromium
```

The `[browser]` extra and Playwright are required for the first-time Google login step.

**2b — Install the Claude Code skill:**

```bash
notebooklm skill install
```

This command registers the NotebookLM skill with Claude Code automatically. You do not need to find or copy any skill files manually.

**2c — Authenticate with your Google account:**

The first time you run a NotebookLM command, a Chromium browser window will open and ask you to sign in to Google. Sign in with the same account you use for NotebookLM. This is a one-time step — your session is saved after that.

**Test it:** Open Claude Code and ask: *"What can the NotebookLM skill do for me?"*

It will describe its capabilities — this confirms the skill loaded correctly.

---

## Step 3 — Install the YouTube Search Skill in Claude Code

The YouTube Search skill lets Claude Code search YouTube programmatically and return structured results (title, creator, views, duration, date).

1. Open Claude Code
2. Type `/plugin` and press Enter
3. In the search bar, type **youtube search**
4. Click Install on the YouTube Search skill
5. Restart Claude Code when prompted (`/exit`, then reopen)

**Test it:** Ask Claude Code: *"Search YouTube for 5 videos about AI research tools"*

You should see a structured list with titles, creators, and view counts. If you see results, the skill is working.

---

## Step 4 — Run Your First Research Query

You're ready. Here's how to run the full pipeline:

### Option A — All at once (recommended for beginners)

Tell Claude Code what you want to research:

> *"Research the topic 'prompt engineering best practices'. Search YouTube for 5 relevant videos, push them to NotebookLM, and give me a blueprint guide summarising the key techniques."*

Claude Code will:
1. Search YouTube for matching videos
2. Show you the list (you can verify the sources before it proceeds)
3. Push the video URLs to NotebookLM
4. Ask NotebookLM to analyse and produce the blueprint guide
5. Return the finished guide to you

### Option B — Step by step (more control)

Run each step separately if you want to review sources before committing:

**Step 4a — Search:**
> *"Use the YouTube search skill to find 5 videos about prompt engineering best practices."*

Review the list. If a video looks off-topic, tell Claude Code to swap it out.

**Step 4b — Push to NotebookLM:**
> *"Push those videos to a new NotebookLM notebook called 'Prompt Engineering Research'."*

**Step 4c — Request a deliverable:**
> *"Ask NotebookLM to create a blueprint guide from those sources."*

---

## Step 5 — Choose Your Deliverable

NotebookLM can produce different outputs from the same sources. Tell Claude Code which you want:

| Deliverable | What to ask for |
|---|---|
| Blueprint / guide | *"Give me a step-by-step blueprint guide"* |
| Summary | *"Give me a concise summary of the key ideas"* |
| Podcast audio | *"Generate an audio overview"* (3/day on free tier) |
| Slide outline | *"Create a slide deck outline"* |
| Q&A | *"Give me the top 10 questions and answers from these sources"* |
| Flashcards | *"Generate flashcards for the key concepts"* |

---

## Step 6 — Verify in NotebookLM

After the workflow runs, open [notebooklm.google.com](https://notebooklm.google.com) and you'll see your new notebook. Inside it:

- The video sources are listed on the left panel
- You can hover over any citation to see the exact source text it came from
- You can ask follow-up questions directly in the NotebookLM chat

This is worth doing once to understand how the tool works. After that, you can do everything through Claude Code without opening the NotebookLM tab at all.

---

## Understanding What's Happening Under the Hood

### Why two tools instead of one?

Claude Code alone would need to read and analyse all the video transcripts itself — that uses a lot of tokens (which costs money and takes time). NotebookLM is a free, pre-built analysis system (built by Google on Gemini). By routing the analysis through NotebookLM, the cost is near zero and the results are source-grounded, meaning NotebookLM won't make things up — it can only answer from the videos you gave it.

### What are skills?

Skills are instruction files (called `SKILL.md`) that tell Claude Code how to do a specific task. There are two types:

- **Capability uplift skills** — things Claude Code can't do on its own (like searching YouTube)
- **Encoded preference skills** — things Claude Code could figure out, but you want done in a specific, repeatable way

The YouTube + NotebookLM workflow is an encoded preference skill: Claude Code could do each step individually if you described them manually every time. The skill encodes the exact sequence so you just describe the topic and it handles the rest.

### Why is the analysis source-grounded?

NotebookLM only answers questions based on the sources you uploaded. It doesn't draw on general internet knowledge. This means:

- Every claim can be traced to a specific video
- You can verify any citation by hovering over it
- You won't get confident-sounding wrong answers about the topic

The trade-off: if none of your videos cover something, NotebookLM will tell you rather than invent an answer.

---

## Extending the Workflow

Once the basics are working, you can chain more steps:

### Add a PowerPoint output
> *"Take the blueprint guide from NotebookLM and create a PowerPoint presentation from it."*

(Requires a PowerPoint skill — install it the same way via `/plugin`)

### Research from documents instead of YouTube
You can push PDFs, web URLs, or pasted text to NotebookLM instead of videos:

> *"Create a NotebookLM notebook from these three URLs and give me a comparative analysis."*

### Save deliverables to your repo
> *"Save the blueprint guide as a markdown file in my /research folder."*

---

## Troubleshooting

**The skill isn't triggering**
Try being explicit: *"I want to use the YouTube search skill to..."* If it still doesn't trigger, verify the notebooklm-py skill installed correctly by running `notebooklm skill install` again in your terminal.

**The Google login window doesn't appear / authentication fails**
Make sure you installed with `pip install "notebooklm-py[browser]"` (note the `[browser]` extra) and ran `playwright install chromium`. Without these, the auth flow can't open a browser window.

**NotebookLM returns no results**
Check that the video URLs were actually pushed. Ask Claude Code: *"Show me what sources were uploaded to NotebookLM."* If the notebook is empty, the push step may have failed — ask Claude Code to retry.

**Audio overview not generating**
The free tier allows 3 audio overviews per day. If you've hit the limit, either wait until the next day or upgrade to Google AI Pro ($19.99/month) for higher limits.

**Results feel shallow**
Add more sources. 5 videos gives a reasonable overview; 10–15 gives deeper coverage. Ask Claude Code to search for more: *"Find 10 more videos on this topic and add them to the existing notebook."*

---

## Privacy Note

The free NotebookLM tier (personal Google account) is fine for public or non-sensitive research. If you're uploading confidential work documents, use a paid Google Workspace plan with NotebookLM — this provides enterprise data handling with no training on your data. See the `notebooklm.md` chat log in this repo for a full breakdown of the pricing tiers and data handling differences.

---

## Quick Reference

```
Install skills:  /plugin → search → install → /exit → restart
Run research:    "Research [topic]. Search YouTube for [N] videos,
                  push to NotebookLM, give me a [deliverable type]."
Verify sources:  notebooklm.google.com → open notebook
Extend:          chain with PowerPoint skill, save to files, use docs instead of videos
```

---

*Guide written March 2026. Based on docs in this repository: `ClaudeCode-NotebookLM.md`, `ClaudeCodeSkillCreator-ReferenceDoc.md`, and `agent-skills-concept.md`. NotebookLM API library: [teng-lin/notebooklm-py](https://github.com/teng-lin/notebooklm-py).*
