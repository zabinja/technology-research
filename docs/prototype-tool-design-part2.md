# Prototype Tool — Shell App & Session Routing

> **Document status:** Concept checkpoint — Part 2.  
> **Date:** March 2026  
> **Author:** James (EY) in collaboration with Claude Sonnet 4.6  
> **Companion document:** `prototype-tool-design.md` (Part 1 — full architecture)

---

## What This Document Covers

Part 1 established the Codespace-as-complete-environment model — each user gets a Codespace provisioned from a template repo, running an Aspire AppHost with Copilot, Vite, and MCP wired up inside it.

This document covers the layer above that: the shell app that owns auth, session state, and routing. The user sees one app. The shell is the smoke and mirrors that routes them to their Codespace without exposing that complexity.

---

## Core Insight

The shell app is deliberately thin. It does not hold conversation history, prototype code, or Copilot session state. All of that lives in the Codespace. The shell's only job is to know which Codespace belongs to which user and how to get them back there.

> **Recent sessions in the UI is just a query against a metadata table.** Click resume, wake the Codespace, reconnect. The prototype is exactly where they left it because nothing moved — the Codespace persisted it.

---

## Architecture

```mermaid
flowchart TD
    subgraph Shell["Shell App (hosted once — Azure Container App or similar)"]
        Auth["Auth Layer\nGitHub OAuth App or GitHub App\nEstablishes GitHub identity"]
        SessionStore["Session Store\nuser_id → codespace_id\ncodespace_url\nlast_active\nstatus"]
        Router["Session Router\nWake Codespace if sleeping\nEstablish connection\nProxy chat + inject iframe URL"]
    end

    subgraph GitHub["GitHub"]
        Identity["GitHub Identity"]
        CodespacesAPI["Codespaces API\nCreate / wake / status"]
        TemplateRepo["Template Repo\nKnown-good session state"]
    end

    subgraph Codespace["User's Codespace (per user)"]
        AppHost["Aspire AppHost\nCopilot Service\nVite Dev Server\nDesign System MCP\nAspire Dashboard MCP"]
    end

    User --> Auth
    Auth --> Identity
    Auth --> SessionStore
    SessionStore --> Router
    Router --> CodespacesAPI
    CodespacesAPI --> TemplateRepo
    CodespacesAPI --> Codespace
    Router -- "proxy chat / SSE" --> AppHost
    Router -- "inject iframe URL" --> User
```

---

## Session Store Schema

The session store is a simple table. It does not need to be complex.

| Column | Type | Notes |
|---|---|---|
| `user_id` | string | GitHub user ID (stable, not username) |
| `codespace_id` | string | GitHub Codespace ID |
| `codespace_url` | string | Base URL for port-forwards |
| `last_active` | timestamp | Used for session list ordering and lifecycle management |
| `status` | enum | `active` / `sleeping` / `stopped` |
| `framework_target` | string | `react` / `angular` / `web-components` — set at session creation |
| `session_name` | string | Human-readable name (auto-generated or user-set) |

That is genuinely all the shell needs. The Codespace holds everything else.

---

## Session Lifecycle

```mermaid
stateDiagram-v2
    [*] --> NoSession: User authenticates (first visit)

    NoSession --> Provisioning: User starts new session\nChooses framework target

    Provisioning --> Active: Shell creates repo from template\nProvisions Codespace\nWaits for Aspire AppHost ready\nWrites session record\nRoutes user

    Active --> Sleeping: Codespace auto-sleep\n(GitHub default: 30 min idle)

    Sleeping --> Active: User resumes session\nShell calls Codespaces API wake\nWaits for ready\nReconnects

    Active --> Published: User clicks Publish\naspire do deploy → Dokploy\nStable URL returned

    Active --> Graduating: User clicks Graduate\n(see Part 1 graduation flow)

    Active --> Stopped: User ends session\nor shell lifecycle policy

    Stopped --> [*]
    Graduating --> [*]
```

---

## GitHub App vs OAuth App

Two options for the auth layer. The right choice depends on what the shell needs to do on behalf of the user.

| Concern | GitHub OAuth App | GitHub App |
|---|---|---|
| Auth flow | OAuth 2.0 — acts as user | OAuth 2.0 or installation token — acts as app |
| Codespaces API access | Yes, with `codespace` scope | Yes, with installation permissions |
| Repo creation (for template clone) | Yes, with `repo` scope | Yes, with `contents` permission |
| Billing model | Codespaces billed to user | Codespaces billed to org (if app installs into org) |
| Lifecycle control | User controls their Codespaces | App can manage Codespaces it created |
| Recommended for this use case | Simpler to set up | Better for org-managed billing and lifecycle |

**Recommendation:** GitHub App. Running Codespaces under the tool's org account keeps billing centralised and gives the shell full lifecycle control (create, wake, stop, delete). The user authenticates with GitHub OAuth to establish identity — the shell maps that identity to a Codespace it owns and manages.

The required GitHub App permissions:
- `Codespaces` — read/write (create, wake, stop, delete)
- `Contents` — read/write (create repos from template)
- User identity (OAuth flow)

---

## Connection Model

When the shell routes a user to their active Codespace, the browser connects to two endpoints:

```
Left pane (chat)  →  Copilot REST Service port-forward
Right pane iframe →  Vite Dev Server port-forward
```

Port-forward URLs in GitHub Codespaces take the form:
```
https://<codespace-name>-<port>.preview.app.github.dev
```

These URLs are stable while the Codespace is running. When a Codespace sleeps and wakes, the name is preserved, so URLs remain the same.

**Visibility:** Port-forward URLs can be set to `public` or `private`. For the Vite iframe (browser-facing), `public` is appropriate. For the Copilot REST service (proxied through the shell), `private` is more appropriate — the shell authenticates on the user's behalf.

**Dev Tunnels alternative (Aspire 13.1):** Aspire's Dev Tunnels integration provides authenticated tunnels from within the AppHost. This is a cleaner alternative to raw port-forwards for the Copilot service, particularly for the backend-to-shell connection where you want authenticated transport rather than a public URL.

---

## Resume Flow Detail

```mermaid
sequenceDiagram
    participant User as Browser
    participant Shell as Shell App
    participant GH as GitHub Codespaces API
    participant CS as User's Codespace

    User->>Shell: Click "Resume session"
    Shell->>Shell: Look up session record (user_id → codespace_id)
    Shell->>GH: GET /codespaces/{codespace_id}
    GH-->>Shell: Status: sleeping

    Shell->>GH: POST /codespaces/{codespace_id}/start
    GH-->>Shell: 202 Accepted

    loop Poll until ready
        Shell->>GH: GET /codespaces/{codespace_id}
        GH-->>Shell: State: available
    end

    Shell->>CS: Health check (Aspire dashboard or Copilot service)
    CS-->>Shell: 200 OK

    Shell->>Shell: Update session record (status: active, last_active: now)
    Shell-->>User: Route to Codespace\nInject port-forward URLs\nLeft pane: chat\nRight pane: iframe
```

The health check step is important — Codespace "available" means the machine is running but the Aspire AppHost may still be starting. The shell should poll the Copilot REST service (or Aspire dashboard) until it responds before handing control to the user.

---

## Recent Sessions UI

The sessions list is just a query:

```sql
SELECT session_name, framework_target, last_active, status
FROM sessions
WHERE user_id = :user_id
ORDER BY last_active DESC
LIMIT 10
```

Display: session name, framework badge (React / Angular / Web Components), last active time, status indicator (active / sleeping). One button: Resume. That's the whole feature.

No conversation history is stored in the shell. The prototype state, file history, and Copilot session are all in the Codespace. "Resume" means reconnect, not restore.

---

## What the Shell Does Not Own

To be explicit about boundaries:

| Concern | Owner |
|---|---|
| Conversation history | Copilot CLI session (in Codespace) |
| Prototype file state | Codespace filesystem (git) |
| Design system MCP state | Codespace (Design System MCP server) |
| Live preview | Codespace (Vite dev server) |
| Published sandbox URL | Dokploy (see Part 1) |
| Azure deployment state | User's environment (post-graduation) |

The shell owns exactly: auth identity, session metadata, and routing. Nothing else.

---

## Open Questions (Specific to Shell / Auth Layer)

**Codespace billing ownership**
If Codespaces run under the tool's GitHub org, the org pays. If under the user's account, the user pays but the tool has less lifecycle control. This is a product/commercial decision, not a technical one.

**Codespace per user vs per session**
Discussed in Part 1 as open. Relevant here because it affects the session store cardinality. Per-user: one row per user, Codespace persists between visits. Per-session: one row per session, new Codespace each time, no state continuity. Per-user is almost certainly right for this use case — the whole value of the Codespace model is that nothing is lost between visits.

**Port-forward URL auth for chat proxy**
The shell proxying chat to the Codespace's Copilot REST service needs a way to authenticate that connection. GitHub personal access tokens or the GitHub App installation token both work. Needs validation against Codespaces port-forward auth model.

**Session timeout and cleanup policy**
What happens to sleeping Codespaces that haven't been accessed in N days? GitHub will eventually stop them. The shell needs a policy: notify user, delete session record, or offer to archive the prototype before cleanup. No decision yet.

---

## Summary

The shell app is a thin identity and routing layer. GitHub App auth establishes who the user is. A simple session store maps them to their Codespace. The router wakes it if sleeping and connects the browser to the right port-forwards. The user sees a single coherent product — the Codespace complexity is invisible.

The Codespace holds everything that matters. The shell is just the door.

---

*Checkpoint document — March 2026. Companion: `prototype-tool-design.md`. Next step: validate Codespace per-user vs per-session decision and port-forward auth model.*
