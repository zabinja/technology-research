What is notebookLM why is it free what does it do.

Mar 3

Assembled sufficient knowledge to address NotebookLM comprehensively

**NotebookLM** is Google's AI research assistant, built on Gemini. The core idea is simple: instead of asking an AI about the world generally, you give it *your* documents and ask it about those. It becomes a dedicated expert on whatever you feed it.

**What it does**

You upload PDFs, Google Docs, website links, YouTube videos (it pulls transcripts), or paste text — then NotebookLM helps you query, summarise, and synthesise across all of it. [Elite Cloud](https://www.elite.cloud/post/notebooklm-pricing-2025-free-plan-vs-paid-plan-which-one-actually-saves-you-time/) The outputs go well beyond text summaries:

- **Audio Overviews** — converts your documents into a podcast-style conversation between two AI hosts. [Wikipedia](https://en.wikipedia.org/wiki/NotebookLM) This was the feature that made it go viral.
- **Deep Research** — acts as an autonomous research agent: give it a topic, it searches hundreds of sources and compiles a citation-backed report. [Case Western Reserve University](https://case.edu/utech/about/utech-news/google-notebooklm-receives-major-updates)
- **Data Tables** — synthesises your sources into structured tables, exportable to Google Sheets. [Google Workspace](https://workspaceupdates.googleblog.com/2025/12/transform-sources-structured-data-tables-notebooklm.html)
- **Slide decks, infographics, and video overviews** — all generated from your uploaded material. [Wikipedia](https://en.wikipedia.org/wiki/NotebookLM)
- Flashcards, quizzes, study guides, mind maps — all grounded in your sources.

**Why it's trustworthy-ish**

Because NotebookLM trains on your data to answer questions, it provides citations that quote your own sources directly — you can hover over any citation to verify the quoted text. Google also guarantees your data is not used to train the model unless you explicitly provide feedback. [Effortless Academic](https://effortlessacademic.com/notebook-lm-googles-newest-academic-ai-tool/)

**Why it's free**

Google hasn't said explicitly, but the pattern is clear: it's a strategic product, not a monetisation vehicle. It drives Gemini adoption, competes with Perplexity and ChatGPT, and pulls users deeper into the Google ecosystem (Workspace, Drive, Docs, Sheets). A premium tier — NotebookLM Plus — is included in Google One AI Premium and Google Workspace Standard plans from $14/user/month. [Elite Cloud](https://www.elite.cloud/post/notebooklm-pricing-2025-free-plan-vs-paid-plan-which-one-actually-saves-you-time/) The free tier is intentionally generous to get adoption.

Free tier gives you 100 notebooks, each with up to 50 sources (up to 500K words each), 50 chat queries per day, and 3 audio generations per day. [Effortless Academic](https://effortlessacademic.com/notebook-lm-googles-newest-academic-ai-tool/)

**The honest limitation**

It's mostly accurate, but occasional errors do occur [Substack](https://wondertools.substack.com/p/notebooklm-the-complete-guide) — factual mistakes do slip through, particularly in generated outputs like infographics or slides. It's a synthesis tool, not a fact-checker, and you should still verify anything consequential.

**Where it would fit for you**

Given your work — large amounts of reference documentation, architecture decisions, vendor comparisons — it's well-suited for building a notebook of sources (spec docs, GitHub repos, official docs) and querying across them without re-reading everything. The audio overview feature is genuinely useful for getting up to speed on dense material quickly.

How much is it if you pay? Would it be safe at an enterprise or more for personal use if the enterprise doesn’t pay

Mar 3

Marshaled pricing and enterprise safety considerations

Two separate questions worth answering properly.

------

**Pricing**

Google restructured this into four tiers in late 2025:

**Free** — 100 notebooks, 50 sources each, 50 chat queries/day, 3 audio overviews/day. **Plus** — available through Google Workspace plans starting at $14/user/month. **Pro** — bundled with Google AI Pro at $19.99/month, which also includes Gemini Advanced and 2TB storage. **Ultra** — part of Google AI Ultra at $250/month, aimed at power users and organisations needing the highest limits and best model access. [Elephas](https://elephas.app/blog/notebooklm-free-vs-plus)

So for personal use the practical entry point is $19.99/month (Pro), which bundles a lot beyond just NotebookLM. For a team on Google Workspace you'd likely already be paying the $14/user/month tier that includes Plus.

------

**The more important question: is it safe to use personally at an enterprise?**

This is where you need to be careful, and the answer is nuanced.

**The free/personal tier carries real risk.** The terms for personal Google accounts state that if users provide feedback, "human reviewers may review your queries, uploads, and the model's responses." That's an unacceptable confidentiality risk for sensitive business information. [Baytech Consulting](https://www.baytechconsulting.com/blog/b2b-executive-guide-google-notebooklm)

**The paid Workspace/Enterprise tier is a different product in terms of data handling.** For Workspace accounts on qualifying plans, Google does not train models on uploaded data, and sources stay private unless you explicitly share a notebook. [Google Workspace](https://workspace.google.com/products/notebooklm/) NotebookLM Enterprise goes further — your data stays within your Google Cloud project and cannot be shared externally. [Google](https://docs.cloud.google.com/gemini/enterprise/notebooklm-enterprise/docs/overview)

**The personal free account used for work data is the problem scenario.** If you're uploading EY documents — client work, internal architecture, anything confidential — into a personal free Google account, you're outside EY's data governance boundary entirely. The data is on Google's consumer infrastructure, not covered by any enterprise data processing agreement, and potentially reviewable by Google staff.

The honest framing for EY specifically: this isn't really a NotebookLM question, it's a shadow IT question. Using any consumer AI tool with confidential client data would be a problem under most professional services firms' policies — and EY, given its compliance posture, almost certainly has explicit policy on this. The tool itself is well-designed for enterprise use when procured properly. Used personally with work data, it's a data governance problem regardless of how Google has structured the privacy controls.

If you want to use it safely today for work purposes, the practical options are: use it only with genuinely public or non-confidential material on the free tier, or get it procured through Workspace where the data handling contractually matches enterprise expectations.

If I pay for Google one or whatever for space for all my drive and photos does that help with use?

Mar 3

Evaluated storage plan eligibility for premium features

Short answer: probably not, it depends which plan you're on.

Google One has two distinct categories of plan now. The basic storage plans — the ones most people have for Photos and Drive — are just storage. Google One gives you extra storage across Google Photos, Drive, and Gmail, but the AI benefits including NotebookLM are a separate tier. [Google One](https://one.google.com/about/)

The plan that bundles NotebookLM is called **Google AI Pro** (previously called Google One AI Premium). The Google AI Premium plan has a new name: Google AI Pro. It includes the same benefits — the Gemini app, NotebookLM, 2TB of storage, and more. [Google One](https://one.google.com/intl/en/about/google-ai-plans/) That's $19.99/month.

So if you're paying Google One for 100GB or 200GB of storage for photos, you're on a basic storage plan and NotebookLM stays at the free tier. You'd need to upgrade to AI Pro specifically to get the bundled NotebookLM Plus.

The math is actually reasonable — Google Drive's 2TB plan alone costs around $10/month, which means the storage represents roughly half the AI Pro subscription value, and you get NotebookLM Plus and Gemini Advanced on top. [Gadget Hacks](https://android.gadgethacks.com/news/google-one-slashes-prices-50-for-2026-ai-pro-plans/) So if you were going to pay for 2TB of storage anyway, the jump to AI Pro isn't a big stretch.

**On the enterprise data question though** — this doesn't change the picture from earlier. Google AI Pro is still a personal consumer account. The paid Workspace and Enterprise tiers offer explicit contractual guarantees of data privacy [Baytech Consulting](https://www.baytechconsulting.com/blog/b2b-executive-guide-google-notebooklm) that a personal Google One subscription does not. Paying more personally gives you higher limits and better features, but it doesn't give you enterprise-grade data handling or bring it inside EY's governance boundary. For personal/public information it's fine either way. For anything work-sensitive, the account type matters more than the tier.

![IMG_6656.jpeg](/api/90057ef9-d1c5-4ee1-8d76-b7e52f47f03b/files/2c7c7e06-ca6f-4cc2-b162-3f015654cf98/preview)

![IMG_6657.jpeg](/api/90057ef9-d1c5-4ee1-8d76-b7e52f47f03b/files/9c53c634-43c5-45dc-8f43-285838634308/preview)

This is where I’m at at the moment with family shared storage

Mar 3

Analyzed storage situation and plan compatibility constraints

Right, so that changes the picture quite a bit. A few things stand out from those screenshots.

You're already on a paid 5TB family plan — that's a storage-only Google One tier, not the AI Pro tier. So you're paying for storage but not getting the NotebookLM upgrade. The AI features live in a separate subscription lane.

The more immediate problem is that 4.17TB of your 5TB is Google Photos alone. You're basically running a photo archive at scale on Google's infrastructure, and you're 270GB away from hitting the wall.

The awkward thing about the AI Pro plan ($19.99/month) is that it only includes 2TB of storage — which would actually be a downgrade from your current 5TB. So you can't simply swap plans to get AI features, you'd need to keep the storage plan and add AI Pro on top, which starts to feel like paying twice.

Practically speaking, your options are:

**For storage:** Either upgrade to a higher Google One tier (they go above 5TB), or start offloading Google Photos to local storage or another service. 4.17TB of photos is a genuine archiving question, not just a "clean up a few things" problem.

**For NotebookLM access on a personal basis:** The free tier is probably fine for non-work use. The upgrade only makes sense if you're hitting the daily limits regularly.

**For work use:** The storage plan tier doesn't help with data governance regardless — that question stays the same.

What's in the family storage — is that mostly your photos or spread across the family members?

Mostly me but some spread.  You would think there would be an ungraded ai plan with additional storage

Mar 3

Identified pricing gap between mid and premium tier plans

You'd think so, and Google's answer to that is technically yes — but it's an absurd jump.

From what came up in the earlier search results, the tier structure is essentially:

- **AI Pro** — $19.99/month, 2TB storage + NotebookLM Plus + Gemini Advanced
- **AI Ultra** — $250/month, 30TB storage + highest limits across everything

There's nothing in between. So if you need more than 2TB *and* the AI features, Google's answer is a $250/month plan — which is genuinely hard to justify for personal use. That's $3,000 a year.

The gap you're identifying is real and frustrating. You're essentially a good customer — already paying for 5TB, family plan, deep in the Google ecosystem — and the upsell path to AI features either asks you to take a storage downgrade or pay twelve times more per month.

The honest read is that Google structured it this way deliberately. The 2TB AI Pro plan is priced to appeal to people who *don't* yet have a large storage footprint. For existing heavy storage users like you, there's no graceful upgrade path at the moment. You'd probably be better off treating them as two separate bills — keeping your storage plan as-is, and deciding independently whether the $19.99 AI Pro is worth it for the NotebookLM and Gemini features on a personal basis.

The 4TB+ photos situation is probably the bigger problem to solve regardless. That's a lot of eggs in one basket.

What’s the answer for Google Photos. I like having all my history in photos and seeing the memories

Mar 3

Weighed storage alternatives while prioritizing memories feature preservation

Honestly, the most pragmatic options depend on whether you're in the Apple ecosystem. Let me cut through the noise.

**If you're primarily iPhone/Apple:** iCloud is the path of least resistance. Apple Photos automatically groups files into Memories, uses AI for face and pet recognition, and search works across faces, locations, dates, and more. [Excire](https://excire.com/en/best-google-photos-alternatives/) You'd be swapping one big tech ecosystem for another, but it's deeply integrated into iPhone and the Memories feature is genuinely good. 200GB is £2.99/month, 2TB is £8.99/month — and Apple One bundles it with other services.

**If you're on Amazon Prime:** Amazon Photos offers unlimited photo storage for Prime members [Tom's Guide](https://www.tomsguide.com/buying-guide/best-google-photos-alternatives) — which you may already be paying for. It's not as polished as Google Photos but it handles the pure archiving problem cheaply if Prime is already in your life.

**If you want to stay in Google but just solve the cost problem:** The honest answer is just pay for a higher Google One storage tier. Your 5TB is nearly full, and the next tier up would give you breathing room without changing anything about how you work. You keep Memories, you keep the Google ecosystem. It's not glamorous advice but it's the least disruptive.

**The self-hosted angle** — tools like Immich have machine-learning-based Memories to relive moments, a geotagged map, face and object recognition [Android Authority](https://www.androidauthority.com/google-photos-vs-immich-3628122/), and it's genuinely comparable to Google Photos. But it requires a NAS or home server, and that's a meaningful technical commitment most people don't want to take on.

The Memories feature specifically is the thing that locks most people into Google Photos — it's genuinely hard to replicate well elsewhere. Ente is worth knowing about if privacy matters to you — it has automatic backups, album creation, and memories, with facial and object recognition running on-device rather than in the cloud. [Tonfotos](https://tonfotos.com/articles/Best-Google-Photos-Alternatives-in-2024/) But it's a smaller service and the library migration is always a pain.

What phone are you on? That probably decides this more than anything else.

What’s the next google tier

Mar 3

Recalled storage tier pricing structures and localized context

The tiers above 5TB are:

**10TB** — $49/month, **20TB** — $99/month, **30TB** — $149/month. There [Android Headlines](https://www.androidheadlines.com/google-one)'s no option to pay annually on these higher tiers.

So the next step up from your current 5TB ($24.99/month) is 10TB at $49/month — roughly double the cost for double the space. That would give you significant headroom given you're at 4.74TB now.

The annoying reality though is Google doesn't even show the 10TB, 20TB, and 30TB plans directly — you have to be on a 2TB plan first, then go into Settings → Change Membership → Upgrade options in the Google One app to access them. [Android Headlines](https://www.androidheadlines.com/google-one)

At your current usage pattern — 4.17TB just in Photos — 10TB would probably last you a good few years depending on how much you shoot. The honest question is whether ~$50/month is worth it just to stay in Google Photos, or whether that money is better spent differently (iCloud for example is much cheaper per TB).

Worth noting: Google AI Ultra, which is $250/month and includes 30TB, is currently only available in the US — the UK isn't in the initial rollout. [Android Central](https://www.androidcentral.com/google-one) So if you're in the UK, the Ultra tier isn't even an option yet, and the 10TB storage-only tier is probably your most realistic next step.

Now tell me about obsidian

Mar 3

Recalled knowledge about note-taking application

Obsidian is a note-taking and knowledge management app built around a simple idea: your notes are just plain markdown files stored locally on your own device. No proprietary database, no lock-in, no cloud dependency unless you choose it.

**The core concept**

You create a "vault" which is just a folder on your computer. Every note is a `.md` file. You can link notes to each other with `[[double brackets]]`, and Obsidian builds a visual graph of how all your notes connect. The idea is that knowledge compounds over time — you're building a personal knowledge base rather than a dump of disconnected notes.

**Why people love it**

The linking model is genuinely different. Rather than filing things into folders, you create connections between ideas and let structure emerge organically. A lot of people use it for "second brain" style thinking — capturing everything and letting it become searchable and interconnected over time. The graph view makes those connections visual.

It's also extremely extensible. There's a large plugin ecosystem — community-built — that adds things like calendars, task management, canvas views, templates, and a lot more. People build very elaborate personal systems on top of it.

**The privacy angle**

Everything is local by default. Google can't see it, nobody can. Your notes are yours. If you want sync across devices, Obsidian sells its own encrypted sync service, or you can use iCloud/Dropbox/OneDrive to sync the vault folder yourself.

**What it's not**

It's not a beginner-friendly tool out of the box. The power comes with some friction — you're configuring your own system rather than being handed one. It also doesn't have the Memories-style "on this day" nostalgia features that Google Photos has, though people do build daily journal systems in it.

**Pricing**

The core app is free. Obsidian Sync (their encrypted cloud sync) is $4/month. A commercial licence for business use is $50/year per user.

Given your work — architecture docs, decision logs, checkpoint documents — it's actually quite well suited to how you already think and write. The markdown-plus-diagrams approach you use naturally maps to how Obsidian works. Is that the angle you're curious about, or more general?

Yes. Does it surface the relationships?

Mar 3

Recalled Obsidian's relationship-surfacing capabilities confidently

Yes, that's actually the central feature — but in a few different ways with varying levels of sophistication.

**Graph view**

The most visible one. Every note is a node, every `[[link]]` is an edge. You get a live visual map of your entire vault. It sounds more impressive than it is in practice for most people — when you have hundreds of notes it becomes a hairball that's hard to navigate. More useful for small, focused vaults or zoomed-in local views.

**Local graph**

More practical than the full graph. Open any note and see just the notes that link to it or that it links to, one or two hops out. This is where it actually becomes useful — you open your "Aspire 13" note and immediately see every other note that references it.

**Backlinks panel**

Every note shows you all the other notes that link *to* it, automatically. This is quietly the most powerful feature. You write a note about MCP transport, and later when you mention it in three different architecture decision notes, the backlinks panel on the MCP note shows all three without you doing anything. Relationships surface themselves.

**Unlinked mentions**

Goes further — shows you notes that *mention* the same term but aren't formally linked. Catches implicit relationships you didn't deliberately create.

**Canvas**

A separate spatial view where you can manually arrange notes, images, and connections on an infinite board. More like a whiteboard — good for mapping out a design problem across multiple existing notes.

**Where it's genuinely strong for your use case**

The backlinks model fits architectural documentation well. You write a decision note about why you chose the Copilot SDK over the Extensions API. Later you write notes about session management, about BYOK, about the graduation flow. If they all reference that decision, the decision note accumulates backlinks automatically — it becomes a hub you can navigate back to, without you maintaining an index.

It's essentially what you're already doing manually with your checkpoint documents, except the cross-referencing happens automatically as you write.

**Where it doesn't help**

It doesn't infer relationships — it only surfaces ones that exist through links or text matches. It won't tell you that two notes are conceptually related if you never connected them. That gap is where some people bolt on AI plugins, which can do semantic search across your vault. There are a few community plugins that hook into local models or APIs for that.

Can ai see those relationships and use them? Are they stored in the file?

Mar 3

Identified knowledge question about Obsidian relationships and file storage

Good question, and the answer is nuanced.

**What's actually stored in the file**

The links are just text inside the markdown file. A `[[note name]]` is literally those characters in the file. So when an AI reads the file, it sees the link — but it sees it as text, not as a traversed relationship. It knows the link exists but it hasn't read the thing being linked to.

Metadata like tags, aliases, and properties are stored in a YAML frontmatter block at the top of each file — also plain text, also readable by anything.

The graph and backlinks aren't stored anywhere. They're computed at runtime by Obsidian from the file contents. There's no `relationships.json` or equivalent — Obsidian scans the vault and builds the graph in memory.

**So what can AI actually do with it**

It depends entirely on what gets put into context:

- If you feed an AI a single note, it sees that note's outgoing links as text references but hasn't read those files
- If you feed an AI your whole vault, it can reason across everything — including following the implied relationships between notes — but this gets expensive and hits context limits fast
- Tools like NotebookLM are actually quite good for this use case — upload your vault's markdown files as sources and it can query across the whole thing, implicitly using the connections

**The more interesting integration**

There are Obsidian plugins that make the vault queryable by AI in a smarter way. The most established is a plugin ecosystem around local models (Ollama etc.) or API-connected ones that do vector embeddings of your notes. Rather than dumping everything into context, they find semantically relevant notes for a given query and pull just those in. That's closer to genuine relationship-aware retrieval.

**For your specific use case**

Your checkpoint documents are already well-structured markdown with explicit cross-references. An AI given those files would reason across them reasonably well even without a proper graph traversal — because you've written the relationships explicitly in prose and document structure. The linking convention you use naturally makes the context self-describing.

The gap is scale. Right now with a handful of checkpoint docs it's manageable. If you built a vault over a year with hundreds of interconnected decision notes, you'd need the vector embedding approach to make it work — or something like NotebookLM treating the vault as a source corpus.

What is if I already have frontmatter in the docs?

Mar 3

Identified frontmatter compatibility question and prepared direct answer

If you already have frontmatter in your docs, you're ahead of most people — and it's genuinely useful for both Obsidian and AI.

**What Obsidian does with frontmatter**

Obsidian reads the YAML block natively. Properties like `tags`, `aliases`, `created`, `status` become queryable through its Dataview plugin — which lets you write queries like "show me all notes where status is draft and tag is architecture." It's essentially a lightweight database view over your vault, driven entirely by what's in the frontmatter.

**What AI does with frontmatter**

Unlike the graph relationships which are computed at runtime, frontmatter is right there at the top of the file — the first thing an AI reads. So if your frontmatter has:

yaml

```yaml
---
related: [prototype-tool-design, agent-skills-concept]
tags: [architecture, mcp, decision]
status: checkpoint
---
```

An AI reading that file immediately has structured relationship and classification data before it even hits the prose. That's meaningfully better than prose alone — it can use those fields to understand what the document is, what it relates to, and what kind of thing it is.

**The practical upside**

If your frontmatter already contains `related` or similar fields pointing to other documents, an AI with access to the vault can actually traverse those relationships explicitly — "this doc says it relates to X, let me also read X." That's closer to genuine graph traversal than relying on in-prose `[[links]]`.

**What would make it even more useful**

Consistency matters more than richness. A minimal but consistent schema across all your docs — same field names, same status vocabulary — makes it far more queryable by both Dataview and AI. If half your docs say `related` and half say `references`, neither tool can reliably use it.

What does your current frontmatter look like? If you're already using it systematically it might be closer to a proper knowledge graph than you realise.

It’s an automated design system that translates our daily meetings into design docs but there are now so many that there is sprawl. Same designs across multiple docs with different titles. I want to help AI to find those relationships it missed the first time

Mar 3

Identified semantic similarity problem and mapped knowledge graph enrichment solution

This is a really well-defined problem and it's solvable. What you're describing is retrospective relationship discovery — the docs exist, the relationships exist conceptually, but weren't captured at creation time.

**Why this happens**

Automated transcription-to-doc systems optimise for capture, not deduplication. Each meeting produces a doc in isolation. The system that wrote them didn't have context of what already existed. So you get "button component states" and "interactive button behaviour" and "component feedback patterns" as three separate docs that are all really the same design decision approached from different angles.

**The approach that works**

Vector embeddings are the right tool. Rather than keyword matching — which fails because the titles are different — you convert every document into a mathematical representation of its meaning, then find the ones that cluster together semantically. Docs that are about the same thing will be close in that space even if they share no words in their titles.

The workflow would be:

1. Embed all your docs against a model
2. For each doc, find its N nearest neighbours above a similarity threshold
3. Have an AI review those candidate pairs and confirm or reject the relationship — because similarity doesn't always mean duplication, sometimes it means legitimate reference
4. Write confirmed relationships back into frontmatter as `related`, `supersedes`, `duplicates`, or whatever schema fits your situation

**What you write back matters**

The relationship type is important information. There's a difference between:

yaml

```yaml
related: [doc-b]          # conceptually connected
duplicates: [doc-b]       # same design, different title  
supersedes: [doc-b]       # this one is the current version
consolidates: [doc-b, doc-c]  # this merged multiple
```

If you just write `related` for everything you lose the signal about which docs are canonical and which are noise.

**The practical question**

How are the docs stored — are they already in a vault or folder structure, and what's the volume roughly? That determines whether this is a one-afternoon script or something more involved. The embedding + comparison part is straightforward with the Anthropic API or OpenAI embeddings, but the write-back and review workflow needs a bit of thought to not make the sprawl worse.

GitHub repo

Mar 3

Architected semantic embedding strategy for repository documentation

Good — that's actually the cleanest setup for this. Everything is version controlled, you can do this as a one-off script or a recurring action, and writing back to frontmatter is just a commit.

**The basic shape of the solution**

A script that:

1. Clones or reads the repo locally
2. Parses every markdown file, extracts frontmatter + content
3. Embeds each doc
4. Finds similarity candidates
5. Optionally runs a review pass with an AI
6. Writes relationships back into frontmatter and commits

**Two ways to run it**

*One-off cleanup script* — you run it locally, review the output, commit the updated frontmatter manually. Good for the initial retrospective pass where you want human eyes on the relationships before they're written.

*GitHub Action* — runs on new commits, embeds new docs against the existing corpus, surfaces candidate relationships as a PR comment or updates frontmatter automatically. Good for stopping the sprawl from accumulating again.

**The part worth being careful about**

The review step. You don't want to write relationships back blindly — a similarity score above a threshold doesn't mean the relationship is meaningful. The right pattern is probably:

- High confidence (very high similarity) → write `duplicates` or `related` automatically
- Medium confidence → create a GitHub issue or PR comment listing candidates for human review
- Low confidence → ignore

That way the automation handles the obvious cases and surfaces the ambiguous ones rather than either missing everything or making a mess.

**Practical starting point**

Do you want to build this out? It's a reasonable afternoon's work as a Python script using the Anthropic embeddings API or OpenAI's, with PyYAML for the frontmatter read/write. I can draft the script if that's useful — or if you'd rather think through the schema design for the relationship types first, that's probably the decision that has the most downstream impact on how useful the result actually is.

What's the approximate doc count and do the files already have consistent frontmatter fields?

It’s in GitHub with copilot so probably the easiest is a well formed prompt I can create as an issue and assign to copilot

Mar 3

Architected GitHub issue structure for Copilot assignment

Exactly the right instinct. Copilot coding agent works best with issues that are specific about inputs, outputs, and acceptance criteria — not just describing the problem but describing what done looks like.

Here's a draft you can paste straight in:

------

**Title:** Retrospective relationship discovery and frontmatter enrichment for design docs

**Body:**

## Problem

The design doc corpus has accumulated sprawl — multiple documents covering the same design decisions with different titles, created in isolation by an automated meeting-to-doc pipeline. Relationships between related and duplicate docs were not captured at creation time.

## Goal

Build a script that analyses the markdown docs in this repo, identifies semantic relationships between them, and writes those relationships back into each document's YAML frontmatter.

## Approach

1. Walk the repo and collect all markdown files
2. For each file, parse the YAML frontmatter and extract the document body
3. Generate embeddings for each document using the OpenAI embeddings API (`text-embedding-3-small` is sufficient)
4. For each document, find its nearest neighbours by cosine similarity
5. Apply a tiered confidence model:
   - Similarity above 0.92 → write relationship automatically
   - Similarity between 0.80 and 0.92 → write to a review file for human inspection
   - Below 0.80 → ignore
6. Write confirmed relationships back into frontmatter using the schema below
7. Output a summary report of changes made and candidates needing review

## Frontmatter schema

Relationships should be written as arrays under these keys — use the most specific type that applies:

yaml

```yaml
duplicates: []        # same design decision, different title — these should be consolidated
related: []           # conceptually connected but distinct
supersedes: []        # this document replaces the linked one
consolidated_from: [] # this document was created by merging the linked ones
```

Values should be relative file paths from the repo root, not document titles, so links remain stable if titles change.

## Constraints

- Read-only pass first — the script should default to dry-run mode, printing what it would write without modifying files. A `--write` flag enables actual changes
- Do not overwrite existing frontmatter values — append to existing arrays rather than replacing them
- Preserve all existing frontmatter fields and formatting
- The script should be idempotent — running it twice should not duplicate entries
- Python preferred, dependencies should be minimal — `openai`, `pyyaml`, `numpy` are acceptable

## Acceptance criteria

-  Script runs against the repo and completes without error in dry-run mode
-  Output in dry-run mode clearly shows what would be written to which files
-  With `--write` flag, frontmatter is updated correctly and existing content is preserved
-  A `relationship-review.md` file is generated listing medium-confidence candidates with their similarity scores for human review
-  Running the script twice produces no duplicate entries in frontmatter

## Notes

- OPENAI_API_KEY should be read from environment, not hardcoded
- The review file should be human-readable — file path, proposed relationship type, similarity score, and a one-line summary of each candidate doc

------

The key things that make this work well for Copilot are the explicit dry-run/write separation, the idempotency requirement, and the concrete acceptance criteria checkboxes — it knows exactly what done looks like. Want me to adjust anything before you raise it?

Curious if notebook lm abilities can be simulated or replicated with a Code agent using a Gemini model? Or is notebook itself adding the abilities

Mar 5

Dissected NotebookLM's replicable versus proprietary capabilities

Good question and the answer is a clean split — some of NotebookLM is just smart prompting over a model, some of it is proprietary Google infrastructure that isn't exposed via API.

**The part you can replicate with a code agent**

Source-grounded Q&A is just RAG — retrieve relevant chunks from your documents, inject them into context, prompt the model to only answer from those sources and cite them. Any capable model including Gemini via API does this well. Summaries, study guides, briefing docs, flashcards, quizzes, data tables, mind maps as Mermaid — all of these are prompting problems. A code agent with Gemini could produce all of them from your document corpus.

The citation behaviour specifically — where it shows you exactly which source a claim came from — is also replicable. It's a prompting and output-parsing problem, not a proprietary capability.

**The part that's genuinely NotebookLM-specific**

Audio Overviews are the clear example. The text of the conversation between two hosts is a prompting problem — you could generate that script with any model. But the actual audio, the natural-sounding voices, the conversational cadence — that's Google's TTS infrastructure, not Gemini. You'd need a separate TTS service to replicate it, and it wouldn't sound the same.

Video Overviews and Infographics depend on Veo and Nano Banana Pro — Google's video and image generation models. Those aren't available via the Gemini API. You can't replicate those outputs with a code agent today.

Slide deck generation with actual visual design is similar — the layout and visual rendering is done by Google's infrastructure, not the language model.

**The honest framing**

NotebookLM is roughly 60% smart product design and prompting over Gemini, and 40% proprietary Google media generation capabilities. The text-based intelligence features are replicable. The media generation features aren't — at least not with Gemini alone.

For your specific use case — design doc corpus, relationship discovery, querying across structured markdown — a code agent with Gemini would actually cover everything you'd realistically need. The Audio Overview feature is the one thing that genuinely adds something you can't replicate, and it's probably not the thing you'd reach for in an architectural documentation context anyway.