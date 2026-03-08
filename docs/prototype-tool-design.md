# Prototype Tool — Design Concept Checkpoint

> **Document status:** Concept checkpoint. Decisions made in conversation, not yet validated in code.  
> **Date:** March 2026  
> **Author:** James (EY) in collaboration with Claude Sonnet 4.6

---

## For Claude Code Opus — Get Up To Speed

This section exists specifically for you. Do not skip it. The document describes a concept that depends on several recently released or newly GA technologies. Your training data may predate some of these. Read the references below before reasoning about implementation details.

### What to read before proceeding

**Aspire 13 (released November 2025 — major version, breaking changes from 9.x)**
- Overview and what changed: https://aspire.dev/whats-new/aspire-13/
- Aspire 13.1: https://aspire.dev/whats-new/aspire-13-1/
- Deployment overview (aspire do, pipeline model): https://aspire.dev/deployment/overview/
- MCP server built into the dashboard: https://aspire.dev/dashboard/mcp-server/
- Key facts to absorb:
  - Aspire is no longer ".NET Aspire" — it dropped the .NET prefix and is now a polyglot platform
  - Python and JavaScript (Vite, npm) are first-class citizens alongside .NET
  - `aspire do` replaces the old publish model with a composable pipeline
  - Aspire 13 ships a built-in MCP server on the dashboard — agents can query live resource state
  - Requires .NET 10 SDK

**GitHub Copilot CLI (GA February 2026)**
- About Copilot CLI: https://docs.github.com/en/copilot/concepts/agents/about-copilot-cli
- CLI is now GA for all Copilot subscribers
- Supports MCP servers, agent skills, custom agents, hooks, session persistence, auto-compaction
- Skills load automatically from `.github/skills/` or `~/.copilot/skills/` based on relevance

**GitHub Copilot SDK (Technical Preview, January 2026)**
- Repository and docs: https://github.com/github/copilot-sdk
- The SDK wraps the Copilot CLI in server mode via JSON-RPC
- Your app → SDK client → JSON-RPC → Copilot CLI (server mode)
- Available in Node.js, Python, Go, .NET
- Supports BYOK (Bring Your Own Key) — users can supply their own Copilot subscription or Azure AI Foundry / Anthropic keys
- Native MCP server support via `createSession({ mcpServers: { ... } })`
- Supports custom agents, skills, system messages, streaming
- Still Technical Preview — not yet production-recommended

**Dokploy**
- What it is: https://dokploy.com / https://docs.dokploy.com/docs/core
- Open source self-hostable PaaS — think self-hosted Heroku/Vercel/Netlify
- Built on Docker Swarm + Traefik
- 26k GitHub stars, actively maintained
- Relevant context: David Fowler (Aspire product lead) built `aspire-ssh-deploy` which extends Aspire's Docker Compose integration to deploy to remote Docker hosts via SSH — Dokploy is a Docker host, so this integration works against it
- aspire-ssh-deploy repo (very new, experimental): https://github.com/davidfowl/aspire-ssh-deploy

**Agent Skills**
- Creating skills: https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/create-skills
- Skills are `SKILL.md` files with YAML frontmatter — Copilot decides when to load them based on description and prompt context
- They can include scripts and supporting files alongside the markdown
- Work across Copilot CLI, Copilot coding agent, and VS Code agent mode

**Stencil (design system context)**
- The design system is built with Stencil, which compiles to web components
- Stencil now uses Vite as its build tooling
- Outputs: native web components, React wrapper library, Angular wrapper library
- This means the prototype tool supports three consumption targets from a single component set

### Key decisions already made — do not re-open without good reason

| Decision | Rationale |
|---|---|
| Copilot SDK (not Extensions API) | Full control of request/response cycle, own frontend, own context injection |
| Aspire 13 as backbone | Polyglot orchestration, built-in observability, `aspire do` pipeline, MCP server on dashboard |
| GitHub Codespaces for dev environment | Ephemeral but controllable, Aspire runs natively, port forwarding handles live preview, dev container feature built in |
| Dokploy for stakeholder sandbox (pencilled in) | Stable persistent URLs for sharing, separate from live dev environment, Azure Container Apps as alternative |
| BYOK for Copilot | Users bring their own subscription/key — session is theirs, not the tool's |
| Skills for prototype context durability | Skill SKILL.md loaded per session maintains design system and prototype conventions without brute-force context injection |
| Two-layer ownership model | Layer 1: prototype lives in tool's repo. Layer 2: code is handed to user's repo with AppHost at graduation |

---

## Problem Statement

Enterprise teams need to move faster from idea to working prototype without setting up infrastructure, configuring CI/CD, or negotiating access to shared environments. Existing tools (Replit, v0, Bolt) are consumer-grade and disconnected from enterprise design systems, coding standards, and delivery pipelines.

This tool provides a managed prototype playground backed by GitHub Copilot, an enterprise design system via MCP, and Aspire 13 — with a clear, automated graduation path to a real enterprise application delivery lifecycle.

---

## High-Level Concept

```mermaid
flowchart LR
    subgraph Prototype["Layer 1 — Prototype Playground (Tool's Repo)"]
        Chat["💬 Chat\nLeft Pane"]
        Preview["🖥️ Live Preview\nRight Pane"]
        Publish["📤 Publish to\nStakeholder Sandbox"]
    end

    subgraph Graduate["Layer 2 — Product (User's Repo)"]
        Repo["📁 Their Repo\n+ AppHost"]
        CICD["🚀 Enterprise\nCI/CD"]
        Azure["☁️ Azure"]
    end

    Chat --> Preview
    Chat --> Publish
    Publish --> Sandbox["🌐 Stable URL\nDokploy / ACA"]
    Prototype -- "Graduate" --> Graduate
    Repo --> CICD --> Azure
```

---

## Architecture

### Runtime Architecture

```mermaid
flowchart TD
    subgraph Browser["User's Browser"]
        UI["Prototype Tool UI\nLeft: Chat | Right: iframe Preview"]
    end

    subgraph Codespace["GitHub Codespace (Tool's Org)"]
        subgraph AppHost["Aspire 13 AppHost"]
            CopilotSvc["Copilot Service\n.NET / Node REST endpoint\n(wraps Copilot SDK)"]
            ViteApp["Vite Dev Server\nAddViteApp resource\nStencil + React/Angular/Web Components"]
            DesignMCP["Design System MCP Server\nExposes components, tokens, patterns"]
            AspireDash["Aspire Dashboard\nBuilt-in MCP server\nLogs, traces, resource state"]
        end
    end

    subgraph Sandbox["Sandbox Environment"]
        Dokploy["Dokploy\nor Azure Container Apps"]
    end

    UI -- "Chat messages\nREST/SSE" --> CopilotSvc
    UI -- "iframe\nPort forwarded URL" --> ViteApp
    CopilotSvc -- "Copilot SDK\nJSON-RPC" --> CopilotCLI["Copilot CLI\nserver mode"]
    CopilotCLI -- "File edits\nhot reload" --> ViteApp
    CopilotSvc -- "MCP session config" --> DesignMCP
    CopilotSvc -- "MCP session config" --> AspireDash
    CopilotSvc -- "Skill loaded\nper session" --> SkillMD["prototype-builder\nSKILL.md"]
    UI -- "Publish button" --> CopilotSvc
    CopilotSvc -- "aspire do deploy\nSSH" --> Dokploy
```

### Copilot SDK Integration Detail

```mermaid
sequenceDiagram
    participant UI as Browser UI
    participant REST as REST Endpoint
    participant SDK as Copilot SDK
    participant CLI as Copilot CLI (server mode)
    participant DMCP as Design System MCP
    participant AMCP as Aspire Dashboard MCP
    participant FS as Prototype Files

    UI->>REST: POST /chat { prompt, sessionId }
    REST->>SDK: createSession({<br/>mcpServers: { designSystem, aspireDashboard },<br/>systemMessage: prototype context,<br/>model: user's preferred model<br/>})
    SDK->>CLI: JSON-RPC session init
    CLI->>DMCP: Connect MCP server
    CLI->>AMCP: Connect MCP server
    REST->>SDK: session.send({ prompt })
    SDK->>CLI: Execute
    CLI->>DMCP: list_components / get_token / etc
    CLI->>AMCP: list_resources / list_console_logs
    CLI->>FS: Edit files (Vite picks up changes)
    CLI-->>SDK: Stream response
    SDK-->>REST: Stream chunks
    REST-->>UI: SSE stream
    UI-->>UI: Update chat + iframe reloads via HMR
```

### Session & Context Durability

The key problem in AI-assisted prototyping is context drift — the model loses track of what framework, component conventions, or state shape it established earlier. This is solved through three complementary mechanisms rather than brute-force context injection.

```mermaid
flowchart LR
    subgraph Always["Always Present"]
        SysMsg["System Message\nSet at session creation\nPrototype mode: React/Angular/Web Components\nDesign system: [name]"]
    end

    subgraph Automatic["Loaded Automatically by Copilot"]
        Skill["prototype-builder SKILL.md\nConventions for this prototype\nComponent usage patterns\nFile structure expectations\nLoaded when relevant"]
    end

    subgraph OnDemand["On Demand via MCP Tools"]
        DesignMCP["Design System MCP\nCopilot calls when it needs\ncomponent details, tokens,\nusage examples"]
        AspireMCP["Aspire Dashboard MCP\nCopilot calls to inspect\nlive resource state,\nlogs, traces"]
    end

    SysMsg --> Session["Copilot Session"]
    Skill --> Session
    DesignMCP --> Session
    AspireMCP --> Session
```

---

## Design System MCP Server

The MCP server wraps the Stencil design system and exposes it in a framework-aware way. Because Stencil compiles to web components with optional React and Angular wrappers, the MCP can serve the same component in three forms based on the session's target framework.

```mermaid
flowchart TD
    Stencil["Stencil Design System\n(compiled output on npm)"]

    subgraph MCP["Design System MCP Server"]
        Tools["Tools exposed to Copilot"]
        ListComponents["list_components\nReturns all available components"]
        GetComponent["get_component(name, target)\nReturns definition + usage example\nfor react | angular | web-components"]
        GetTokens["get_tokens(category)\nReturns design tokens\ncolours, spacing, typography"]
        GetPattern["get_pattern(name)\nReturns composite patterns\ne.g. data-table, form-layout"]
    end

    Stencil --> MCP
    Tools --> ListComponents
    Tools --> GetComponent
    Tools --> GetTokens
    Tools --> GetPattern

    GetComponent --> WC["Web Component\n<my-button>"]
    GetComponent --> React["React\n<MyButton />"]
    GetComponent --> Angular["Angular\n<my-button>"]
```

---

## Prototype Skill Structure

```
.github/skills/prototype-builder/
├── SKILL.md              # Frontmatter + instructions
├── conventions.md        # Component usage conventions
└── examples/
    ├── react-page.tsx    # Example page using design system React wrappers
    ├── angular-page.ts   # Example page using design system Angular wrappers
    └── wc-page.html      # Example page using native web components
```

**SKILL.md frontmatter:**
```yaml
---
name: prototype-builder
description: >
  Guide for building UI prototypes using the EY design system components.
  Use this skill when working on prototype files, creating new pages or components,
  or when the user is steering the visual direction of the prototype.
  Ensures consistent use of design system tokens, components, and patterns.
---
```

The skill is loaded by Copilot when relevant — it does not consume tokens on turns that don't need it. The description is the trigger signal.

---

## Prototype Lifecycle

```mermaid
stateDiagram-v2
    [*] --> NewSession: User opens tool

    NewSession --> Configuring: Choose target framework\nReact / Angular / Web Components

    Configuring --> Active: Copilot session created\nMCP servers connected\nSkill available\nVite dev server running

    Active --> Active: Chat → Copilot edits files\nHMR → iframe updates

    Active --> Published: User clicks Publish\nascpire do deploy → Dokploy\nStakeholder URL generated

    Published --> Active: Continue iterating

    Active --> Graduating: User clicks Graduate

    Graduating --> Handoff: Create / BYO repo\nCopy prototype code\nGenerate AppHost\nRun pre-setup automation\nBind user's Copilot key

    Handoff --> [*]: User owns repo + AppHost\nContinues in their IDE / Codespace\nEnterprise CI/CD takes over
```

---

## Two-Layer Ownership Model

```mermaid
flowchart TB
    subgraph L1["Layer 1 — Prototype (Tool's Control)"]
        direction LR
        ToolRepo["Tool's GitHub Org\nPrototype code lives here"]
        ToolCodespace["Managed Codespace\nAspire AppHost runs here"]
        ToolDokploy["Dokploy Sandbox\nStakeholder preview URLs"]

        ToolRepo --> ToolCodespace --> ToolDokploy
    end

    subgraph Boundary["Graduate Event (Discrete, Versioned, Timestamped)"]
        direction LR
        Snapshot["Prototype Snapshot\nCode + AppHost + resource model\nSignoff artifact"]
    end

    subgraph L2["Layer 2 — Product (User's Control)"]
        direction LR
        UserRepo["User's Repo\n(BYO or auto-created)"]
        UserCopilot["User's Copilot Key\n(BYOK or their subscription)"]
        UserAppHost["AppHost wired\nfor Azure"]
        PreSetup["Pre-setup automation\nSubscription + RG + ACR\nService principal / managed identity"]
        AzureDeploy["aspire deploy\nAzure Container Apps\nor App Service"]

        UserRepo --> UserAppHost
        UserCopilot --> UserAppHost
        PreSetup --> AzureDeploy
        UserAppHost --> AzureDeploy
    end

    L1 --> Boundary --> L2
```

**Why this boundary matters:**

The prototype lives entirely in the tool's infrastructure until the graduate event. There is no shared ownership. If the prototype doesn't match what the user expected, that is a prompt/steering problem, not a code ownership problem. The graduate event is explicit and creates a versioned artifact — the "before" state is always inspectable. After graduation, the tool has no further involvement.

---

## Sandbox: Dokploy vs Azure Container Apps

Dokploy is pencilled in as the sandbox solution. The genuine alternative is Azure Container Apps (ACA). Both are wired through `aspire do` — the choice is pluggable.

| Concern | Dokploy | Azure Container Apps |
|---|---|---|
| **Setup complexity** | Low — one VPS, one install script | Higher — Azure subscription, ACA environment, ACR |
| **Cost model** | Fixed VPS cost, shared across sandboxes | Per-container billing, scales to zero |
| **URL stability** | Stable URL per deployment | Stable URL via ACA ingress |
| **SSL** | Auto via Traefik + Let's Encrypt | Auto via ACA |
| **Lifecycle management** | Manual or via Dokploy API | ACA revision management |
| **Enterprise compliance** | Limited — not SOC2/ISO27001 | Full Azure compliance posture |
| **Integration with Aspire** | Via `aspire-ssh-deploy` (experimental, David Fowler) | Via `AddAzureContainerAppEnvironment` (GA) |
| **Maturity for this use case** | Days old as of this writing | Stable, documented, production-ready |
| **Verdict** | Good for EY-internal experimental use | Correct answer if this becomes a product |

**Recommendation:** Use Dokploy now because it's simple and the Aspire integration exists. Design the publish step as a swappable pipeline stage so migrating to ACA later is a configuration change, not an architectural one.

---

## Graduation — Pre-setup Automation

When a user graduates from prototype to product, their Azure environment needs to be ready for `aspire deploy` to work. Aspire 13 can provision a lot itself but needs a starting context. The pre-setup step bridges that gap.

```mermaid
flowchart TD
    Graduate["User clicks Graduate"]

    subgraph Automation["Pre-setup Automation (existing tooling)"]
        CreateRepo["Create repo in user's project\nor validate BYO repo"]
        CopyCode["Copy prototype code\nRename for production conventions"]
        GenAppHost["Generate / normalise AppHost\nConfirm resource names\nSet environment targets: dev / staging / prod"]
        AzureSetup["Azure pre-setup\nValidate / create subscription\nCreate resource group\nCreate Azure Container Registry\nAssign RBAC roles\nCreate service principal or managed identity"]
        WriteConfig["Write deployment state\nSubscription, RG, location, ACR\nInto AppHost config\nAspire remembers across runs"]
        BindCopilot["Bind user's Copilot key\nBYOK into their environment"]
    end

    Graduate --> CreateRepo --> CopyCode --> GenAppHost --> AzureSetup --> WriteConfig --> BindCopilot

    BindCopilot --> Handoff["Handoff complete\nUser has: repo + AppHost + Azure config + Copilot\nRun aspire deploy and it just works"]
```

Aspire 13's deployment state management persists subscription, RG, location, and tenant selections locally (at `~/.aspire/deployments/<project-hash>/<environment>.json`). Once the pre-setup automation writes this state, subsequent `aspire deploy` runs are fire-and-forget.

---

## Stencil / Vite Integration Detail

The prototype always targets Vite because Stencil now uses Vite as its build tooling. This means `AddViteApp` is the correct Aspire resource — not a workaround.

```mermaid
flowchart LR
    subgraph Stencil["Stencil Design System (npm packages)"]
        Core["@ey/components\nWeb components (native)"]
        React["@ey/components-react\nReact wrappers"]
        Angular["@ey/components-angular\nAngular wrappers"]
    end

    subgraph Proto["Prototype Vite App"]
        Mode{Target mode\nchosen at session start}
        WCMode["Web components mode\nImport from @ey/components"]
        ReactMode["React mode\nImport from @ey/components-react"]
        AngularMode["Angular mode\nImport from @ey/components-angular"]
    end

    Core --> WCMode
    React --> ReactMode
    Angular --> AngularMode
    Mode --> WCMode
    Mode --> ReactMode
    Mode --> AngularMode

    WCMode --> Vite["Vite dev server\nAddViteApp resource in AppHost\nHMR → iframe updates"]
    ReactMode --> Vite
    AngularMode --> Vite
```

The target mode is set at session creation and baked into the system message and prototype skill. Copilot does not drift between frameworks mid-session.

---

## What's Not Decided Yet

These are open questions that need answers before implementation begins. Do not assume defaults.

**Codespace provisioning per user vs per session**
Does each user get their own Codespace, or is there a pool? Per-user is cleaner for session continuity but costs more. Per-session is cheaper but loses state between visits.

**Prototype skill force-loading**
The current design relies on Copilot choosing to load the skill based on relevance. If more deterministic loading is needed, the system message can instruct Copilot to always treat itself as operating in prototype mode. Evaluate during implementation.

**Dokploy sandbox lifetime**
How long does a published sandbox URL live? Indefinitely until manually cleared? Tied to the session? Needs a policy decision.

**Session export on graduation**
The Copilot SDK session history — can it be exported and continued in the user's own environment? The BYOK model suggests yes but this needs validation against the SDK's actual session persistence APIs.

**EY design system MCP — local or remote**
During prototype phase in the Codespace, the MCP server needs to resolve component definitions. Does it call the published npm registry or run locally? Local is faster and works offline, but needs to stay in sync with the published version.

**Azure pre-setup automation integration**
James has existing automation for repo creation and project setup. The graduation flow needs to integrate with that existing tooling rather than replacing it. The exact integration points are not yet defined.

---

## Reference Architecture Summary

```mermaid
flowchart TB
    subgraph User["User"]
        Browser["Browser\nPrototype Tool UI"]
    end

    subgraph ToolInfra["EY Tool Infrastructure"]
        subgraph CS["GitHub Codespace (per user/session)"]
            subgraph AH["Aspire 13 AppHost"]
                REST["Copilot REST Service\n(SDK wrapper)"]
                Vite["Vite Dev Server\n(AddViteApp)"]
                DSMCP["Design System MCP"]
                ADash["Aspire Dashboard\n+ built-in MCP server"]
            end
            CLI["Copilot CLI\nserver mode"]
            Skill["prototype-builder\nSKILL.md"]
        end
        DokployServer["Dokploy\n(sandbox publish target)"]
    end

    subgraph UserInfra["User's Infrastructure (post-graduation)"]
        UserRepo["User's Repo\n+ AppHost"]
        Azure["Azure\nContainer Apps / App Service"]
    end

    Browser -- "chat / SSE" --> REST
    Browser -- "iframe" --> Vite
    REST -- "JSON-RPC" --> CLI
    CLI -- "file edits" --> Vite
    CLI -- "MCP" --> DSMCP
    CLI -- "MCP" --> ADash
    CLI -- "skill context" --> Skill
    REST -- "aspire do deploy" --> DokployServer
    DokployServer -- "stable URL" --> Browser

    CS -- "Graduate event" --> UserRepo
    UserRepo -- "aspire deploy" --> Azure
```

---

## Technology Stack Summary

| Layer | Technology | Version / Status |
|---|---|---|
| Orchestration | Aspire | 13.x (GA, requires .NET 10) |
| AI agent runtime | GitHub Copilot SDK | Technical Preview (Jan 2026) |
| AI CLI | GitHub Copilot CLI | GA (Feb 2026) |
| Design system | Stencil | Current — outputs WC / React / Angular |
| Frontend build | Vite | Current — native Stencil build tool |
| Dev environment | GitHub Codespaces | GA |
| Sandbox publish | Dokploy | Stable open source — Aspire integration experimental |
| Sandbox alternative | Azure Container Apps | GA — Aspire integration GA |
| Graduation target | Azure (ACA or App Service) | GA |
| Context protocol | MCP | Aspire dashboard MCP (13.0), Design system MCP (custom) |

---

*Checkpoint document — March 2026. Next step: validate Codespace provisioning model and Copilot SDK session persistence before architecture is considered final.*
