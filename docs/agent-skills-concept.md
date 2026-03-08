# Agent Skills — A Grounded Assessment

## What Skills Actually Are

Agent Skills are directories containing a `SKILL.md` file plus optional scripts, templates, and supporting documents. An agent reads the skill name and description to decide whether to load it for a given task. If it decides the skill is relevant, the contents are injected into context.

The scripts and resources in the directory have no inherent capability — they don't auto-execute. The `SKILL.md` must explicitly instruct the agent to use them. The directory is a co-location convention, not a runtime.

```mermaid
graph TD
    A[Agent receives prompt] --> B{Relevance match\nagainst skill descriptions}
    B -->|Match| C[Load SKILL.md into context]
    B -->|No match| D[Proceed without skill]
    C --> E{SKILL.md references\nexternal resources?}
    E -->|Yes| F[Load scripts / docs\non demand]
    E -->|No| G[Execute with instructions only]
    F --> G
```

---

## What Skills Are Not

- **Not a capability layer.** A capable agent in a well-equipped environment will figure out how to debug a CI pipeline, call the right tools, and adapt when results are unexpected. A skill that encodes a fixed tool-call sequence is procedural scripting dressed up as intelligence — fragile against anything outside the happy path.
- **Not truly bidirectional interoperability.** Copilot reading `.claude/skills/` and Claude Code reading `.github/skills/` is co-location agreement, not integration. The file is portable. Behaviour is not guaranteed to be.
- **Not a replacement for sub-agents.** A skill that says "call list_workflow_runs, then summarize_job_log_failures, then get_job_logs" is a script. A sub-agent with genuine debugging knowledge knows *why* it does each step and can adapt when the situation varies.

---

## The Right Mental Model

> *The agent already knows how to create a PowerPoint. The skill tells it how you like your PowerPoint.*

Skills complement agent capability — they don't extend it. The agent brings the general reasoning. The skill provides the org-specific or project-specific opinion layer on top.

| The agent brings | The skill brings |
|---|---|
| Debugging capability | What correct looks like in your system |
| Design system tooling (via MCP) | How your org uses the design system |
| CI/CD knowledge | Your pipeline architecture and conventions |
| Code generation | Your patterns, naming standards, what not to use |

---

## The Discovery Problem

Skills rely on the agent deciding they are relevant. This is probabilistic. A skill can be silently skipped even when appropriate.

**Hooks as a partial workaround:** Injecting a skills inventory at session start or at a lifecycle event makes the skill space visible to the agent without relying on cold discovery. But this doesn't guarantee invocation — it improves discovery, not execution. It also risks interrupt overhead in long agentic flows where the agent is mid-task and doesn't need a reminder about its inventory.

```mermaid
graph LR
    A[Session start hook] -->|Inject skills manifest| B[Agent briefed on available skills]
    B --> C{Agent in flow state?}
    C -->|No| D[Manifest useful — agent references it]
    C -->|Yes| E[Manifest is noise — interrupt overhead]
```

The honest ceiling: if you need guaranteed behaviour, encode it somewhere the agent cannot ignore — system prompt, direct tool definition, or a workflow that doesn't depend on the agent's judgment about what to invoke.

---

## Skills vs. Your Existing Approach

If you already think in terms of:

- Centralised instruction via `AGENTS.md`
- Document references for deeper context
- Sub-agent delegation for specialised work

...then skills are standardisation you are being asked to adopt, not innovation you were missing. The industry converged on a directory convention similar to a disciplined `.devtools` folder, added a description-based discovery layer, and called it a standard.

```mermaid
graph TD
    subgraph "Skills approach"
        S1[SKILL.md] --> S2[Relevance match]
        S2 -->|Probabilistic| S3[Loaded into context]
    end

    subgraph "Sub-agent approach"
        A1[AGENTS.md delegation] --> A2[Sub-agent with domain knowledge]
        A2 -->|Deterministic| A3[Executes with reasoning]
    end

    subgraph "What each encodes"
        S3 --> E1[Convention and preference]
        A3 --> E2[Responsibility and reasoning]
    end
```

---

## The Shared Resource Problem

Skills are self-contained by design. When multiple skills need the same script, the options are:

- Duplicate across skill directories — breaks single source of truth
- Reference a shared path outside the skill — breaks portability

A package-based approach (e.g. `npm install @org/devtools`) is more architecturally honest for enterprise. Install once, reference from anywhere, versioned properly. Skills could reference the installed package rather than bundling copies.

---

## Where Skills Genuinely Add Value

```mermaid
quadrantChart
    title Skills value by context
    x-axis Generic --> Org or project specific
    y-axis Capability --> Convention
    quadrant-1 High value — core use case
    quadrant-2 Lower value — agent already knows
    quadrant-3 Low value — wrong tool
    quadrant-4 Consider sub-agent instead
    Design system conventions: [0.8, 0.8]
    Pipeline architecture: [0.75, 0.65]
    Output templates: [0.7, 0.85]
    Debugging tool sequences: [0.4, 0.2]
    Actions debug sub-agent: [0.6, 0.1]
    Generic coding standards: [0.2, 0.7]
```

---

## Enterprise Decision Framework

**Repo or product specific context** → Skill in the repo. Your architecture, your pipeline conventions, how your design system is used here.

**Org-wide standard you actively want to push** → Central skill may be warranted. Accessibility compliance, security patterns, architectural guardrails.

**General agent capability** → Leave it to the agent. Don't encode what a capable model already knows how to do.

**Specialised reasoning or multi-step domain work** → Sub-agent, not a skill. Encode responsibility and knowledge, not tool sequences.

---

## MCP + Skills as a Pairing

Where skills genuinely complement an existing MCP investment:

```mermaid
graph LR
    A[MCP Server] -->|Capability — access and tooling| C[Agent]
    B[Skill] -->|Convention — how we use it here| C
    C --> D[Output that is both capable\nand org-compliant]
```

The MCP handles what the agent can do. The skill handles what good looks like in your context. Neither replaces the other.
