# Chat Host Protocol (CHP)

**An open protocol between chat clients and the agent backends that host MCP.**

[![Status](https://img.shields.io/badge/status-working%20draft-orange)](protocol/spec.md)
[![Version](https://img.shields.io/badge/version-1.0.0--draft.5-blue)](protocol/spec.md#appendix-c-change-log)
[![OpenAPI](https://img.shields.io/badge/OpenAPI-3.1-6BA539)](protocol/openapi.yml)
[![API reference](https://img.shields.io/badge/API%20reference-Scalar-1a1a1a)](https://registry.scalar.com/@default-team-v5x16/apis/chat-host-protocol-chp-rest-api@latest)
[![JSON Schema](https://img.shields.io/badge/JSON%20Schema-2020--12-005A9C)](protocol/event.schema.json)
[![License](https://img.shields.io/badge/license-MIT-lightgrey)](LICENSE)

CHP is a language-neutral, framework-neutral contract between a chat **Client** — a web, desktop, or mobile UI — and an agent **Host**: the backend that runs the model, performs retrieval, maintains Model Context Protocol (MCP) sessions, and enforces tool permissions.

> **MCP standardizes how an agent connects to tools. CHP standardizes how a chat application connects to an agent that hosts MCP.**

Any Host that conforms to CHP works with any CHP Client, whatever language or agent framework it is built on.

---

## Table of contents

- [The problem](#the-problem)
- [Where CHP sits](#where-chp-sits)
- [Status](#status)
- [Repository contents](#repository-contents)
- [Design principles](#design-principles)
- [Protocol at a glance](#protocol-at-a-glance)
- [A run, end to end](#a-run-end-to-end)
- [Human-in-the-loop consent](#human-in-the-loop-consent)
- [Permission model](#permission-model)
- [References and citations](#references-and-citations)
- [Errors](#errors)
- [Passing context and tools to the model](#passing-context-and-tools-to-the-model)
- [Conformance](#conformance)
- [Versioning and extensions](#versioning-and-extensions)
- [Security](#security)
- [Non-goals](#non-goals)
- [Open issues before 1.0](#open-issues-before-10)
- [Contributing](#contributing)
- [License](#license)

---

## The problem

Every team building an AI chat product re-implements the same contract between frontend and backend:

- a streaming format for tokens, reasoning, and tool calls;
- conversation and message management endpoints;
- a way to display what a tool did, with which arguments, and what it returned;
- a consent step before a tool with side effects runs;
- citations that link an answer back to its sources;
- cancellation, retries, and feedback.

Every implementation differs slightly. The result: frontend components cannot be reused, and each new backend becomes a bespoke integration project, whatever language it is written in.

CHP fixes the interface, not the implementation. It depends only on **HTTP, JSON, and Server-Sent Events**, and makes no assumption about your model provider, agent framework, or storage.

## Where CHP sits

```
 ┌──────────────┐   HTTPS + SSE (CHP)   ┌────────────────────────────┐   MCP    ┌──────────────┐
 │    Client    │ ────────────────────▶ │            Host            │ ───────▶ │  MCP Server  │
 │ (web, mobile,│ ◀──────────────────── │  model · retrieval · agent │ ◀─────── │   (tools)    │
 │  desktop...) │     events / JSON     │  MCP client sessions       │          └──────────────┘
 └──────────────┘                       │  permissions · checkpoints │   OAuth  ┌──────────────┐
                                        │  token store (encrypted)   │ ───────▶ │   Identity   │
                                        └────────────────────────────┘          │   Provider   │
                                                                                └──────────────┘
```

| Concern | Client | Host |
|---|---|---|
| Rendering text, tools, references, approvals | **MUST** | — |
| Choosing between direct answer, retrieval, and tool use | — | **MUST** |
| Enforcing tool permissions | MUST NOT be relied upon | **MUST** |
| Storing MCP access and refresh tokens | **MUST NOT** | **MUST** |
| Persisting conversations, messages, references | — | **MUST** |
| Cancelling in-flight work | Requests it | **MUST** perform it |

## Status

**Working Draft — `1.0.0-draft.5`.** Not yet stable; it may change in incompatible ways before 1.0.0 is published. Implementers are encouraged to build against it and open issues.

"Chat Host Protocol" is a working name.

## Repository contents

| Path | What it is |
|---|---|
| [`protocol/spec.md`](protocol/spec.md) | **The specification.** Normative for behavior: 18 sections plus worked examples. |
| [`protocol/event.schema.json`](protocol/event.schema.json) | **Normative for event payloads.** JSON Schema 2020-12 covering all 21 stream events. |
| [`protocol/openapi.yml`](protocol/openapi.yml) | **The REST surface.** OpenAPI 3.1 — 22 paths, 31 operations, with examples. Event schemas are copied in verbatim so the document is self-contained for code generators. |

**[Browse the API reference →](https://registry.scalar.com/@default-team-v5x16/apis/chat-host-protocol-chp-rest-api@latest)** — every endpoint, schema, and example rendered, no checkout required.

Where an example conflicts with the schema, the schema wins for payloads and `spec.md` wins for behavior.

## Design principles

1. **Interchangeability.** One Client works against any conforming Host.
2. **Neutrality.** HTTP, JSON, and SSE only. No framework or provider assumptions.
3. **Transparency.** Users see which tools ran, with what arguments, what came back, and which sources ground the answer.
4. **Safety by default.** Permissions and consent are enforced by the Host at execution time, never by the Client.
5. **Determinism.** Every run terminates with exactly one terminal event. Runs can be cancelled, paused for approval, and resumed.
6. **Evolvability.** Unknown events, fields, and enum values are ignored rather than fatal, so the protocol can grow without breaking deployed Clients.

## Protocol at a glance

### Transport

Streams are `text/event-stream`. Each event is framed as:

```
event: <type>
id: <seq>
data: <single-line minified JSON>

```

`event` equals the JSON `type`; `id` equals the JSON `seq`. Every event carries the same envelope:

```json
{ "v": "1.0", "type": "message.delta", "seq": 5, "runId": "run_7Q2",
  "conversationId": "conv_91A", "ts": "2026-12-19T11:58:01.350Z" }
```

Twelve ordering rules (**O1–O12**) make streams machine-checkable: `run.started` is always `seq` 1, `seq` increments by exactly 1 with no gaps, and exactly one terminal event (`run.completed` or `run.error`) ends the stream.

A dropped connection does **not** cancel a run — the Host finishes and persists it. Hosts advertising `streamResume` support replay from `Last-Event-ID`.

### Event catalog

| Category | Events |
|---|---|
| **Lifecycle** | `run.started` · `run.completed` · `run.error` |
| **Text** | `message.started` · `message.delta` · `message.completed` |
| **Reasoning** | `reasoning.started` · `reasoning.delta` · `reasoning.completed` |
| **Tools** | `tool.approval_required` · `tool.approval_resolved` · `tool.started` · `tool.progress` · `tool.completed` |
| **Grounding** | `references.added` |
| **Conversation** | `conversation.updated` |
| **MCP auth** | `auth.required` |
| **Extras** | `suggestions` · `checkpoint.saved` · `ping` · `custom` |

### REST surface

The table below is a map; the [full reference](https://registry.scalar.com/@default-team-v5x16/apis/chat-host-protocol-chp-rest-api@latest) has every parameter, schema, and example.

All paths are relative to a Host-defined base ending in the major version, e.g. `https://api.example.com/chp/v1`.

| Area | Endpoints |
|---|---|
| **Discovery** | `GET /capabilities` · `GET /models` |
| **Conversations** | `GET,POST /conversations` · `GET,PATCH,DELETE /conversations/{id}` · `GET /conversations/{id}/messages` · `GET /conversations/{id}/approvals` |
| **Runs** | `POST /conversations/{id}/messages` *(SSE)* · `GET /runs/{id}` · `POST /runs/{id}/cancel` · `POST /runs/{id}/continue` *(SSE)* · `POST /runs/{id}/approvals` *(SSE)* · `GET /runs/{id}/events` · `GET /runs/{id}/tool-calls/{tcId}/result` |
| **MCP servers** | `GET,POST /mcp/servers` · `GET,PATCH,DELETE /mcp/servers/{id}` · `POST /mcp/servers/{id}/connect` · `DELETE /mcp/servers/{id}/connection` · `POST /mcp/servers/{id}/refresh-tools` |
| **Tools & permissions** | `GET /mcp/tools` · `GET /mcp/servers/{id}/tools` · `PUT /mcp/servers/{id}/permission` · `PUT,DELETE /mcp/servers/{id}/tools/{tool}/permission` |
| **Feedback** | `PUT,DELETE /messages/{id}/feedback` |

Conventions: bearer authentication, cursor pagination, `Idempotency-Key` on creating `POST`s, W3C `traceparent` propagation, and `CHP-Version: 1.0` on every response. Cross-user access returns `404`, never `403`, so resource existence is not disclosed.

## A run, end to end

```bash
curl -N https://api.example.com/chp/v1/conversations/conv_91A/messages \
  -H 'Authorization: Bearer '"$TOKEN" \
  -H 'CHP-Version: 1.0' \
  -H 'Accept: text/event-stream' \
  -H 'Content-Type: application/json' \
  --data '{
    "message": { "parts": [ { "type": "text", "text": "What is our refund policy for EU orders?" } ] },
    "options": { "modelId": "gpt-4o", "knowledgeBaseIds": ["kb_policies"] }
  }'
```

The Host decides how to answer — directly, with retrieval, with tools, or any combination. The Client learns what happened only through events:

```
event: run.started
id: 1
data: {"v":"1.0","type":"run.started","seq":1,...,"userMessageId":"msg_u1","modelId":"gpt-4o"}

event: tool.started
id: 2
data: {"v":"1.0","type":"tool.started","seq":2,...,"toolCallId":"tc_1","server":{"id":"srv_kb","name":"Knowledge Base"},"tool":"search_documents","args":{"query":"EU refund policy","topK":5},"permission":"allow"}

event: tool.completed
id: 3
data: {"v":"1.0","type":"tool.completed","seq":3,...,"toolCallId":"tc_1","status":"success","content":[{"type":"text","text":"3 results…"}],"durationMs":760}

event: message.started
id: 4
data: {"v":"1.0","type":"message.started","seq":4,...,"messageId":"msg_a1","role":"assistant"}

event: message.delta
id: 5
data: {"v":"1.0","type":"message.delta","seq":5,...,"messageId":"msg_a1","delta":"EU customers can return goods within **30 days** [1]."}

event: message.completed
id: 6
data: {"v":"1.0","type":"message.completed","seq":6,...,"messageId":"msg_a1","finishReason":"stop"}

event: references.added
id: 7
data: {"v":"1.0","type":"references.added","seq":7,...,"messageId":"msg_a1","references":[{"id":"ref_1","index":1,"kind":"document","title":"Refund Policy 2026.pdf","location":{"page":4},"cited":true}]}

event: run.completed
id: 8
data: {"v":"1.0","type":"run.completed","seq":8,...,"finishReason":"stop","usage":{"inputTokens":3120,"outputTokens":58,"toolCalls":1}}
```

Reloading the conversation returns the same content as **message parts** — `text`, `reasoning`, `tool_call` in the order they occurred — so history renders through the same components as the live stream.

See [Appendix A](protocol/spec.md#appendix-a-complete-stream-example) for the full annotated stream.

## Human-in-the-loop consent

CHP's defining design decision: **a run pauses by ending, not by holding a connection open.**

```mermaid
sequenceDiagram
    participant C as Client
    participant H as Host
    participant M as MCP Server

    C->>H: POST /conversations/{id}/messages
    Note over H: model requests create_ticket<br/>permission = ask
    H-->>C: tool.approval_required (args, hints, scopes)
    H-->>C: checkpoint.saved
    H-->>C: run.completed (awaiting_approval) — stream closes

    Note over C: user reviews arguments, approves

    C->>H: POST /runs/{id}/approvals
    H-->>C: run.started (parentRunId)
    H-->>C: tool.approval_resolved
    H->>M: tools/call
    M-->>H: result
    H-->>C: tool.started → tool.completed
    H-->>C: message.* → run.completed (stop)
```

Because the pause is a completed HTTP response and a persisted checkpoint, consent works identically on a long-running server, in a serverless function, and behind a load balancer. There is no long-lived socket to keep alive, and the approval survives a page reload — `GET /conversations/{id}/approvals` restores the UI on any device.

The Host **re-evaluates permissions at execution time**. If a tool was denied or its definition changed while the user was deciding, it does not run.

## Permission model

Every tool resolves to one of three modes — `allow`, `ask`, `deny` — by first match:

1. **Organization policy lock** — set by an administrator; `locked: true`, and a locked `deny` can never be overridden.
2. **User's tool override**
3. **User's server default**
4. **Administrator's server default**
5. **Host default** — `ask`

**Tool change detection.** The Host fingerprints each tool (SHA-256 over canonical JSON of `{name, description, inputSchema, annotations}`). When a fingerprint changes, any user-granted `allow` reverts to `ask` and the next approval carries `reason: "tool_changed"` — so a silently redefined tool cannot inherit old trust.

MCP tool annotations such as `readOnlyHint` and `destructiveHint` come from the server and are **untrusted**: they may be displayed, but must never relax a permission.

**Redaction** is mandatory. Before arguments or results reach events, display storage, logs, or telemetry, fields matching a deny-list (`password`, `token`, `api_key`, `authorization`, `client_secret`, …) are replaced with `"[REDACTED]"` and their JSON Pointers listed in `redactedPaths`. What the MCP server receives is unaffected.

## References and citations

Grounding is first-class, not an afterthought. A `Reference` carries `index`, `kind`, `title`, `url`, `snippet`, `location` (page, section, line, or timestamp), `score`, and the `toolCallId` that produced it.

Assistant text cites with `[n]` markers matching a reference `index`. Clients render matching markers as interactive citations and leave every other bracketed number as plain text. References are persisted with the message, so `GET …/messages` returns exactly what was streamed.

## Errors

Non-streaming errors use **RFC 9457 Problem Details** with two additions, `code` and `retryable`:

```json
{
  "type": "https://code4mk.org/chat-host-protocol/errors/approvals_pending",
  "title": "Approvals pending",
  "status": 409,
  "code": "approvals_pending",
  "detail": "Resolve 1 pending tool approval or set denyPendingApprovals.",
  "retryable": false,
  "pendingApprovalIds": ["apr_31"]
}
```

Twenty standard codes are defined — `run_in_progress`, `permission_locked`, `model_not_available`, `context_length_exceeded`, `loop_detected`, `budget_exceeded`, and others. Custom codes must be namespaced.

A **tool failure is not a run error**: it surfaces as `tool.completed` with `status: "error"`, and the agent may recover.

## Passing context and tools to the model

Sections 1–17 cover what crosses the wire between Client and Host. **§18 Model Invocation** covers the other side: what the Host assembles before it calls the model.

CHP deliberately does not define any provider's request format — those differ and change, and binding to them would defeat the neutrality the protocol exists for. It defines the **invariants a Host must preserve** while translating into whatever format its provider expects. Each one is externally observable when broken.

**Grounding context.** The governing rule is the *reference key*: every passage shown to the model carries a key equal to the `index` of the `Reference` the Host will emit for it. The model writes `[n]`; the Client resolves `[n]` against that message's references. If the two ever diverge, every citation in the answer silently points at the wrong source and nothing in the stream reveals it. So keys are assigned before the call, never renumbered afterwards, never emitted for a passage that was dropped to fit a budget, and never attached to material the Host cannot attribute back to the user.

Context is presented as **data, not instruction** — separated by role, a provider channel, or a delimiter that is escaped inside the content, so a retrieved document cannot close the block and continue as the Host.

**Tool definitions.** The Host holds sessions to many MCP servers; the model sees one flat list. That reconciliation is where implementations drift, so §18.4 pins it down:

- The offered set is exactly the tools resolving to `allow` or `ask`. A `deny` tool is never offered, named, or alluded to — a tool mentioned only to say it is forbidden is still an invitation to ask the user to enable it.
- Names must be unique and map back to exactly one `(serverId, toolName)`. Two servers can both expose `search`; a flat list cannot. If a Host can't produce an unambiguous mapping, it must not offer the tool — guessing which server a call was meant for sends arguments to the wrong system.
- `inputSchema` passes through unchanged in meaning. Where a provider accepts only a subset of JSON Schema, translate losslessly or drop the tool; quietly relaxing a `required` or an `enum` produces arguments the server rejects, or worse, accepts.
- Names stay stable across a run, **including across resumption from a checkpoint** — otherwise a tool call issued before an approval pause is unresolvable after it. Stability of the name doesn't weaken re-evaluation: permission is still re-checked at execution time.
- Redaction (§10.4) should follow results to the model, and must when the model runs outside the Host's trust boundary. A deny-listed field exists because its value shouldn't travel, and a third-party provider is travel.

None of this changes the wire format. It is the part of a Host that two teams would otherwise implement differently and only discover at integration.

## Conformance

| Profile | Requires |
|---|---|
| **core** | HTTP conventions, stream protocol, conversations, run start/get/cancel, references, errors, feedback |
| **mcp-host** | core + MCP server management, tool permissions, tool execution and display |
| **consent** | mcp-host + the approval flow |
| **extended** | Any of `reasoning`, `suggestions`, `streamResume`, `continue` — advertised per capability |

Clients read `GET /capabilities` at startup and adapt:

```json
{
  "chpVersion": "1.0",
  "profiles": ["core", "mcp-host", "consent"],
  "capabilities": {
    "reasoning": true, "suggestions": true, "streamResume": false,
    "feedback": true, "continue": true,
    "approvalScopes": ["once", "conversation", "always"]
  },
  "limits": { "toolResultStreamBytes": 32768, "approvalTtlSeconds": 86400 }
}
```

A conformance suite is specified in [§17.5.2](protocol/spec.md#17-versioning-capabilities-and-conformance) — a CLI run against a live Host, validating every event against the schema, all twelve ordering rules, SSE framing and headers, cancellation mid-text and mid-tool, the full consent matrix, reference persistence, Problem Details, and cross-user isolation. **It is not yet implemented.**

## Versioning and extensions

Semantic Versioning. Within a major version, minor releases may add events, fields, enum values, endpoints, and capabilities; nothing is removed and nothing changes meaning. The envelope `v` and the `CHP-Version` header carry `MAJOR.MINOR`.

Clients must ignore unknown event types and unknown properties, and map unknown enum values to a safe default — unknown `finishReason` to `stop`, unknown tool `status` to `error`, unknown reference `kind` to `other`.

Vendors extend through namespaced `custom` events, `extensions` on any event, `metadata` on any resource, and namespaced error codes. The `chp.` prefix is reserved.

## Security

The specification makes these normative, not advisory:

- **Host-side enforcement.** Client-side permission checks are display only.
- **Token isolation.** MCP tokens are stored per `(User, Server)`, encrypted at rest with externally managed keys, never returned by any API, never written to events, logs, or traces.
- **Confused-deputy prevention.** MCP servers are called with the requesting user's credentials, not a shared privileged identity.
- **Untrusted content.** Tool results, tool descriptions, and retrieved documents can never alter permissions, approve a call, or reach tokens.
- **Rendering safety.** Clients sanitize markdown and never execute HTML or scripts from model output or tool results.
- **Audit.** Every tool call records user, conversation, run, server, tool, redacted arguments, effective permission, approval decision and approver, status, and timestamps.

## Non-goals

CHP does not define how a Host selects models, prompts, or retrieval strategies; the MCP protocol itself; agent-to-agent communication; end-user authentication between Client and Host (it requires that one exists); or the visual design of Clients.

## Open issues before 1.0

Tracked honestly, because this is a draft:

- **Name.** "Chat Host Protocol" is a working name. Settling it means updating the `CHP-Version` header, the `chp.` reserved prefix, and the identifier URIs under `code4mk.org/chat-host-protocol/`.
- **Attachments.** `message.attachmentIds` and `capabilities.attachments` exist, but upload mechanics are Host-defined — there is no CHP endpoint to upload a file.
- **Knowledge bases.** `options.knowledgeBaseIds` is accepted, but no endpoint lets a Client discover valid ids.
- **Conformance suite.** Specified in §17.5.2, not yet written.
- **Sync tooling.** The event schemas exist twice — in `event.schema.json` and mirrored into the `BEGIN GENERATED` block of `openapi.yml`. No generator is checked in, so the two copies are kept in step by hand.
- **Reference implementations.** None yet. A Host library and a client library are the obvious first targets.
- **Editors.** Listed as TBD.

## Contributing

Issues and pull requests are welcome, particularly:

- implementation reports — what was awkward to build, in which language;
- ordering rules or error cases the specification does not cover;
- conformance suite contributions.

When changing the wire format, update all three artifacts together: `spec.md` for behavior, `event.schema.json` for payloads, and the `BEGIN GENERATED` block in `openapi.yml`, which mirrors the event schema verbatim. Add a row to [Appendix C](protocol/spec.md#appendix-c-change-log).

## License

[MIT](LICENSE) © 2026 code4mk.org.
