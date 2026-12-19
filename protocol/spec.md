# Chat Host Protocol (CHP)

**Version:** 1.0.0-draft.4
**Status:** Working Draft
**Date:** 2026-12-19
**Editors:** _TBD_
**Event schema:** [`event.schema.json`](event.schema.json)
**REST API:** [`openapi.yml`](openapi.yml) (OpenAPI 3.1)
**License:** MIT

> "Chat Host Protocol" is a working name. Replace it consistently throughout this document, the schema `$id`, and the `CHP-Version` header when a final name is chosen.

---

## Abstract

The Chat Host Protocol (CHP) is an open, language-neutral and framework-neutral protocol for AI chat applications that act as **Model Context Protocol (MCP) hosts**. It defines the contract between a chat **Client** (typically a web or mobile UI) and an agent **Host** (the backend that runs the model, retrieval, and MCP tool calls).

CHP specifies:

- a streaming protocol over Server-Sent Events (SSE) for model output, reasoning, tool calls, approvals, and references;
- REST APIs for conversations, run control, MCP server management, tool permissions, and feedback;
- normative behavior for user consent, cancellation, checkpoints, token handling, error reporting, and observability.

Any Host that conforms to CHP can be used with any CHP Client, regardless of the Host's programming language or agent framework.

## Status of This Document

This is a working draft. It is not yet stable and may change in incompatible ways before version 1.0.0 is published. Implementers are encouraged to build against it and report issues.

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Conventions and Terminology](#2-conventions-and-terminology)
3. [Architecture](#3-architecture)
4. [Data Model](#4-data-model)
5. [HTTP API Conventions](#5-http-api-conventions)
6. [Stream Protocol](#6-stream-protocol)
7. [Conversation API](#7-conversation-api)
8. [Run API](#8-run-api)
9. [MCP Host API, Permissions, and Consent](#9-mcp-host-api-permissions-and-consent)
10. [Tool Execution and Display](#10-tool-execution-and-display)
11. [References](#11-references)
12. [Errors](#12-errors)
13. [Feedback](#13-feedback)
14. [Checkpoints and Memory](#14-checkpoints-and-memory)
15. [Security Considerations](#15-security-considerations)
16. [Observability](#16-observability)
17. [Versioning, Capabilities, and Conformance](#17-versioning-capabilities-and-conformance)
- [Appendix A. Complete Stream Example](#appendix-a-complete-stream-example)
- [Appendix B. Consent Flow Example](#appendix-b-consent-flow-example)
- [Appendix C. Change Log](#appendix-c-change-log)

---

## 1. Introduction

### 1.1 Motivation

Organizations building AI chat applications repeatedly re-implement the same contract between frontend and backend: a streaming format, conversation management endpoints, tool-call display, user approval of tool calls, citation of retrieved sources, cancellation, and feedback. Each implementation differs slightly, which prevents reuse of frontend components and makes every new backend, whatever language it is written in, a new integration project.

MCP standardizes how an agent connects to tools and data. CHP standardizes how a chat application connects to an agent that hosts MCP.

### 1.2 Goals

1. **Interchangeability.** One Client works with any conforming Host.
2. **Language and framework neutrality.** CHP depends only on HTTP, JSON, and SSE. It makes no assumptions about the agent framework or model provider.
3. **Transparency.** Users see which tools ran, with what arguments, what they returned, and which sources ground an answer.
4. **Safety by default.** Tool permissions and consent are enforced by the Host, never by the Client alone.
5. **Robustness.** Every run terminates deterministically; runs can be cancelled, paused for approval, and resumed.
6. **Evolvability.** The protocol can grow without breaking existing Clients.

### 1.3 Non-Goals

CHP does not define:

- how a Host selects models, prompts, or retrieval strategies;
- the MCP protocol itself (CHP refers to MCP; it does not replace it);
- agent-to-agent communication;
- end-user authentication between Client and Host (CHP requires that it exists; see §5.3);
- visual design of Clients.

### 1.4 Relationship to MCP

A CHP Host is an MCP host: it maintains MCP client sessions to one or more MCP servers on behalf of its users. CHP reuses MCP's tool definitions, tool annotations, and tool result content blocks without modification wherever possible, so that what an MCP server returns can be shown to the user faithfully.

---

## 2. Conventions and Terminology

### 2.1 Requirements Language

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in BCP 14 [RFC 2119] [RFC 8174] when, and only when, they appear in all capitals.

### 2.2 Terminology

| Term | Definition |
|---|---|
| **Client** | The application that presents the chat to a user and consumes CHP APIs. |
| **Host** | The backend that implements CHP: runs the model, performs retrieval, maintains MCP sessions, enforces permissions, and persists conversations. |
| **MCP Server** | A server implementing the Model Context Protocol, connected to by the Host. |
| **User** | The authenticated end user on whose behalf a Host acts. |
| **Conversation** | An ordered sequence of messages between a User and the Host. |
| **Message** | A single user or assistant turn within a conversation. |
| **Run** | One execution of the agent in response to a user message, an approval decision, or a continue request. A run produces exactly one event stream. |
| **Tool Call** | A single invocation of an MCP tool during a run. |
| **Approval** | A pending request for the User to consent to a tool call. |
| **Reference** | A source used to ground an assistant answer (a document, web page, database record, or tool output). |
| **Checkpoint** | An opaque, Host-persisted snapshot of agent state from which a run can be resumed. |
| **Permission Mode** | One of `allow`, `ask`, or `deny`, governing whether a tool may run (§9.4). |

### 2.3 Notation

JSON examples are illustrative. Where an example conflicts with the JSON Schema, the schema is normative for event payloads and this document is normative for behavior.

---

## 3. Architecture

### 3.1 Roles

```
 ┌──────────────┐   HTTPS + SSE (CHP)   ┌────────────────────────────┐   MCP    ┌──────────────┐
 │    Client    │ ────────────────────▶ │            Host            │ ───────▶ │  MCP Server  │
 │ (web, mobile,│ ◀──────────────────── │  model · retrieval · agent │ ◀─────── │  (tools)     │
 │  desktop...) │      events / JSON    │  MCP client sessions       │          └──────────────┘
 └──────────────┘                       │  permissions · checkpoints │   OAuth  ┌──────────────┐
                                        │  token store (encrypted)   │ ───────▶ │  Identity    │
                                        └────────────────────────────┘          │  Provider    │
                                                                                └──────────────┘
```

### 3.2 Responsibilities

| Concern | Client | Host |
|---|---|---|
| Rendering text, tools, references, approvals | **MUST** | — |
| Deciding between direct answer, retrieval, and tool use | — | **MUST** |
| Enforcing tool permissions | MUST NOT be relied upon | **MUST** |
| Storing MCP access/refresh tokens | MUST NOT | **MUST** |
| Persisting conversations, messages, references | — | **MUST** |
| Cancelling in-flight work | Requests it | **MUST** perform it |

### 3.3 Run Lifecycle (Overview)

```
           POST /messages               POST /approvals            POST /continue
                │                             │                           │
                ▼                             ▼                           ▼
          ┌──────────┐  awaiting_approval ┌──────────┐  needs_continue ┌──────────┐
          │  Run #1  │ ─────────────────▶ │  Run #2  │ ──────────────▶ │  Run #3  │ ──▶ stop
          └──────────┘   (checkpoint)     └──────────┘   (checkpoint)  └──────────┘
```

Each arrow starts a new run with its own `runId` and event stream; `parentRunId` links them.

---

## 4. Data Model

All objects are JSON. Unknown properties MUST be ignored by receivers. Timestamps are RFC 3339 strings in UTC. Identifiers are opaque strings (§5.4).

### 4.1 Conversation

| Field | Type | Req. | Description |
|---|---|---|---|
| `id` | string | ✓ | Conversation identifier. |
| `title` | string \| null | ✓ | Display title. `null` until generated or set. |
| `titleSource` | `"generated"` \| `"user"` | | Origin of the title. |
| `createdAt` | string | ✓ | Creation time. |
| `updatedAt` | string | ✓ | Time of last message or metadata change. |
| `lastMessagePreview` | string | | Short plain-text preview, ≤ 200 characters. |
| `status` | `"idle"` \| `"running"` \| `"awaiting_approval"` | ✓ | Current activity. |
| `activeRunId` | string | | Present when `status` is `running`. |
| `modelId` | string \| null | | Model of the most recent run (§8.5), so the Client can preselect it. `null` before the first run. |
| `pendingApprovalIds` | string[] | | Present when `status` is `awaiting_approval`. |
| `metadata` | object | | Application-defined, namespaced keys. |

### 4.2 Message

A message carries an ordered list of **parts**, so that a conversation loaded from history renders identically to the live stream.

| Field | Type | Req. | Description |
|---|---|---|---|
| `id` | string | ✓ | Message identifier. |
| `conversationId` | string | ✓ | Owning conversation. |
| `role` | `"user"` \| `"assistant"` | ✓ | Author. |
| `status` | `"completed"` \| `"in_progress"` \| `"cancelled"` \| `"error"` \| `"awaiting_approval"` | ✓ | Final or current state. |
| `parts` | Part[] | ✓ | Ordered content (§4.3). |
| `references` | Reference[] | | Sources (§11). Assistant messages only. |
| `attachments` | Attachment[] | | User-provided files. |
| `context` | ContextItem[] | | Context the Client supplied with the message (§8.6.3). User messages only. |
| `runId` | string | | Run that produced the message (assistant). |
| `feedback` | Feedback | | The requesting user's feedback, if any (§13). |
| `createdAt` | string | ✓ | Creation time. |

### 4.3 Message Parts

| `type` | Fields | Description |
|---|---|---|
| `text` | `text` (markdown) | Text content. Assistant text MAY contain citation markers (§11.3). |
| `reasoning` | `text`, `redacted` | Model reasoning, if the Host exposes it. |
| `tool_call` | `toolCall` (ToolCall) | A tool call and its result, at the position it occurred. |

### 4.4 ToolCall

| Field | Type | Req. | Description |
|---|---|---|---|
| `id` | string | ✓ | Tool call identifier (`toolCallId` in events). |
| `server` | `{ id, name }` | ✓ | MCP server. |
| `tool` | string | ✓ | Tool name. |
| `title` | string | | Human-friendly title. |
| `args` | object | ✓ | Redacted arguments (§10.4). |
| `status` | `"pending_approval"` \| `"running"` \| `"success"` \| `"error"` \| `"denied"` \| `"cancelled"` \| `"timeout"` | ✓ | State. |
| `permission` | `"allow"` \| `"ask"` | | Effective permission at execution. |
| `approval` | `{ id, decision, scope, decidedBy, decidedAt }` | | Present if consent was requested. |
| `result` | `{ isError, content, structuredContent, truncated, fullResultUrl }` | | Present once completed. |
| `mayHavePartiallyRun` | boolean | | See §8.3. |
| `startedAt`, `completedAt` | string | | Timing. |
| `durationMs` | integer | | Duration. |

### 4.5 Other Objects

- **Reference** — §11.2 and schema `#/$defs/Reference`.
- **Approval** — `{ id, toolCallId, runId, conversationId, server, tool, args, reason, allowedScopes, createdAt, expiresAt }`.
- **Feedback** — §13.
- **Attachment** — `{ id, name, mimeType, size, url }`. Upload mechanics are Host-defined in this version.
- **ContextItem** — §8.6.3.
- **KnowledgeBase** — §8.6.1.

---

## 5. HTTP API Conventions

### 5.1 Base URL and Versioning

All endpoints are relative to a Host-defined base URL and prefixed with the major version, e.g. `https://api.example.com/chp/v1`. Clients SHOULD send the header `CHP-Version: 1.0`. Hosts MUST include `CHP-Version` in every response.

### 5.2 Media Types

- Request and non-streaming response bodies: `application/json; charset=utf-8`.
- Streaming responses: `text/event-stream; charset=utf-8`.
- Error responses: `application/problem+json` (§12.1).

### 5.3 Authentication

Hosts MUST authenticate every request and associate it with a User. The mechanism is out of scope; a bearer token (`Authorization: Bearer …`) is RECOMMENDED. Because browsers' `EventSource` cannot send custom headers or POST bodies, Clients SHOULD consume streams with `fetch` and a streaming body reader.

All resources are scoped to the authenticated User. A Host MUST respond `404 Not Found` — not `403` — when a User requests a resource belonging to another User, to avoid disclosing its existence.

### 5.4 Identifiers

Identifiers are opaque, case-sensitive strings of 1–256 characters. Hosts SHOULD use prefixed, sortable identifiers (e.g. `conv_01JF…`, `msg_…`, `run_…`, `tc_…`, `apr_…`, `ref_…`). Clients MUST NOT infer meaning from identifier contents.

### 5.5 Pagination

List endpoints use cursor pagination:

```
GET /v1/conversations?limit=20&cursor=eyJ0Ijoi...
```

```json
{ "data": [ ... ], "nextCursor": "eyJ0IjoiMjAyNi0xMi0x...", "hasMore": true }
```

`limit` defaults to 20 and MUST be capped by the Host (RECOMMENDED maximum 100). Cursors are opaque.

### 5.6 Idempotency

`POST` requests that create resources or start runs SHOULD carry an `Idempotency-Key` header (a Client-generated UUID). Hosts SHOULD retain keys for at least 24 hours and return the original outcome on replay. For streaming endpoints, a replayed key whose run is still active MUST return `409 Conflict` with code `run_in_progress`.

### 5.7 Trace Propagation

Clients MAY send a W3C `traceparent` header. Hosts SHOULD continue that trace (§16).

---

## 6. Stream Protocol

### 6.1 Opening a Stream

A stream is returned by every endpoint that starts a run:

| Endpoint | Purpose |
|---|---|
| `POST /v1/conversations/{conversationId}/messages` | New user message (§8.1). |
| `POST /v1/runs/{runId}/approvals` | Resume after approval decisions (§9.5). |
| `POST /v1/runs/{runId}/continue` | Continue after `needs_continue` (§8.4). |

On success the Host responds `200 OK` with `Content-Type: text/event-stream`. Validation failures detected before the run starts MUST be returned as ordinary HTTP errors (§12.1), not as a stream.

### 6.2 Event Envelope

Every event's `data` is a single JSON object containing the following envelope fields plus type-specific fields:

| Field | Type | Req. | Description |
|---|---|---|---|
| `v` | string | ✓ | Protocol version, `MAJOR.MINOR` (e.g. `"1.0"`). |
| `type` | string | ✓ | Event type (§6.4). |
| `seq` | integer | ✓ | Sequence number within the run, starting at 1, incremented by 1 for each event, without gaps. |
| `runId` | string | ✓ | Run identifier. |
| `conversationId` | string | ✓ | Conversation identifier. |
| `ts` | string | ✓ | Event time, RFC 3339 UTC, millisecond precision. |
| `traceId` | string | | W3C trace id for correlation. |
| `extensions` | object | | Namespaced vendor data (§17.4). |

### 6.3 SSE Framing

Each event MUST be framed as:

```
event: <type>
id: <seq>
data: <single-line JSON>

```

- `event` MUST equal the JSON `type`.
- `id` MUST equal the JSON `seq`.
- `data` MUST be a single line of minified JSON. Hosts MUST NOT split JSON across multiple `data:` lines.
- Each event MUST be terminated by a blank line and flushed to the network immediately.
- Hosts MAY send SSE comment lines (`: …`); Clients MUST ignore them.

### 6.4 Event Catalog

| Type | Category | Purpose |
|---|---|---|
| `run.started` | Lifecycle | First event of every run. |
| `run.completed` | Lifecycle | Terminal: run ended without error. |
| `run.error` | Lifecycle | Terminal: run ended with an error. |
| `message.started` | Text | An assistant message begins. |
| `message.delta` | Text | Incremental text for a message. |
| `message.completed` | Text | An assistant message ends. |
| `reasoning.started` | Reasoning | A reasoning block begins. |
| `reasoning.delta` | Reasoning | Incremental reasoning text. |
| `reasoning.completed` | Reasoning | A reasoning block ends. |
| `tool.approval_required` | Tools | A tool call needs User consent. |
| `tool.approval_resolved` | Tools | A consent decision was applied. |
| `tool.started` | Tools | A tool call begins executing. |
| `tool.progress` | Tools | Progress reported by the MCP server. |
| `tool.completed` | Tools | A tool call ended (any outcome). |
| `references.added` | References | Sources for an assistant message. |
| `conversation.updated` | Conversation | Conversation metadata changed (e.g. title). |
| `auth.required` | MCP Auth | The User must connect or reconnect an MCP server. |
| `suggestions` | Extras | Suggested follow-up prompts. |
| `checkpoint.saved` | State | A checkpoint was persisted. |
| `ping` | Transport | Heartbeat. |
| `custom` | Extension | Namespaced application event. |

Payload definitions are normative in the JSON Schema. The subsections below specify behavior.

#### 6.4.1 `run.started`

MUST be the first event (`seq` = 1). Carries `userMessageId` and `modelId` (the model this run uses, §8.5); resumed runs also carry `parentRunId` and `checkpointId`, and keep the parent run's model.

```json
{"v":"1.0","type":"run.started","seq":1,"runId":"run_7Q2","conversationId":"conv_91A","ts":"2026-12-19T11:58:00.010Z","userMessageId":"msg_u1","modelId":"gpt-4o"}
```

#### 6.4.2 `run.completed`

Terminal event. `finishReason` is one of:

| `finishReason` | Meaning | Client action |
|---|---|---|
| `stop` | The agent finished normally. | Enable input. |
| `cancelled` | Cancelled by the User (§8.3). | Mark message "Stopped". |
| `awaiting_approval` | Paused for consent. `pendingApprovalIds` and `checkpointId` are REQUIRED. | Show approval UI (§9.5). |
| `needs_continue` | Paused by a safety budget (§10.5). | Offer "Continue". |
| `length` | Output limit reached. | MAY offer "Continue". |
| `content_filter` | Output blocked by a safety filter. | Show notice. |
| `auth_required` | An MCP server requires (re)authorization; preceded by `auth.required`. | Show connect prompt. |

`usage` SHOULD be included.

#### 6.4.3 `run.error`

Terminal event carrying an `error` object (§12). Partial content already streamed remains valid and MUST be persisted by the Host with message status `error`.

#### 6.4.4 `message.started` / `message.delta` / `message.completed`

A run MAY produce several assistant messages — for example, text before a tool call and text after it. Hosts MAY alternatively continue the same `messageId` across tool calls; Clients MUST support both.

`message.delta.delta` is a non-empty string to append. `message.completed.finishReason` is one of `stop`, `tool_calls`, `length`, `cancelled`, `content_filter`. If `message.completed.content` is present, Clients SHOULD replace accumulated text with it.

#### 6.4.5 `reasoning.*`

Hosts MAY expose model reasoning. Reasoning is associated with a `messageId`. If the provider withholds content, the Host SHOULD emit `reasoning.started` and `reasoning.completed` with `redacted: true` and no deltas, so Clients can show a "Thinking…" indicator.

#### 6.4.6 `tool.*`

Specified in §9.5 and §10.

#### 6.4.7 `references.added`

Specified in §11.

#### 6.4.8 `conversation.updated`

Emitted when the Host changes conversation metadata during a run — typically an auto-generated title after the first exchange:

```json
{"v":"1.0","type":"conversation.updated","seq":41,"runId":"run_7Q2","conversationId":"conv_91A","ts":"2026-12-19T11:58:05.400Z","changes":{"title":"Refund policy for EU orders","titleSource":"generated"}}
```

#### 6.4.9 `auth.required`

Emitted when a tool requires an MCP server for which the User has no valid authorization and the Host cannot refresh it (§9.3). The run SHOULD then end with `run.completed` and `finishReason: "auth_required"`, or continue without that tool if the agent can.

#### 6.4.10 `suggestions`

OPTIONAL follow-up prompts for an assistant message. SHOULD be emitted after `message.completed`.

#### 6.4.11 `checkpoint.saved`

Informational. Emitted when the Host persists a checkpoint. Clients need not act on it.

#### 6.4.12 `ping`

Hosts MUST emit `ping` (or an SSE comment) when no other event has been sent for 15 seconds. This keeps intermediaries from closing idle connections. `ping` events consume a `seq` number.

#### 6.4.13 `custom`

Carries `name` (namespaced, e.g. `acme.chart`) and an arbitrary `value`. Clients MUST ignore custom events they do not recognize.

### 6.5 Ordering Rules

A conforming event stream MUST satisfy all of the following. The conformance suite (§17.5) tests each rule.

| # | Rule |
|---|---|
| O1 | The first event is `run.started` with `seq` = 1. |
| O2 | `seq` increases by exactly 1 per event. |
| O3 | Exactly one terminal event (`run.completed` or `run.error`) is emitted, and it is the last event. The Host closes the stream after it. |
| O4 | `message.delta` and `message.completed` for a `messageId` appear only after `message.started` for that `messageId`; no `message.delta` follows its `message.completed`. |
| O5 | Every `message.started` is followed by exactly one `message.completed` before the terminal event. |
| O6 | The same pairing rules (O4, O5) apply to `reasoning.*` by `reasoningId`. |
| O7 | For each `toolCallId`, `tool.started` is followed by zero or more `tool.progress` and exactly one `tool.completed` before the terminal event. |
| O8 | A `tool.completed` with `status` `denied` MAY appear without a preceding `tool.started`. All other statuses require `tool.started`. |
| O9 | If `tool.approval_required` is emitted for a `toolCallId`, `tool.started` for that id MUST NOT appear in the same run, and the run MUST end with `finishReason: "awaiting_approval"`. |
| O10 | `references.added` for a `messageId` SHOULD follow that message's `message.completed`. It MAY be emitted more than once; reference `index` values are unique per message. |
| O11 | Events for concurrent tool calls MAY interleave; Clients correlate by `toolCallId`. |
| O12 | After `run.completed` with `finishReason: "cancelled"`, every started message, reasoning block, and tool call MUST have been closed (cancelled status) before the terminal event. |

### 6.6 Forward Compatibility

- Clients MUST ignore unknown event types.
- Clients MUST ignore unknown properties in any event.
- Clients MUST treat unknown enum values as follows: unknown `finishReason` as `stop`; unknown tool `status` as `error`; unknown reference `kind` as `other`.
- Hosts MUST NOT change the meaning of an existing field within a major version.

### 6.7 Disconnection and Resumption

A dropped connection does **not** cancel a run. If the connection drops, the Host SHOULD continue the run to completion and persist the result, so that reloading the conversation shows the final state.

Hosts that advertise the `streamResume` capability (§17.3) MUST support:

```
GET /v1/runs/{runId}/events
Last-Event-ID: 57
```

returning all events with `seq` > 57 followed by live events. Hosts SHOULD retain replayable events for at least 10 minutes after the terminal event.

The same endpoint with `Accept: application/json` returns the events recorded so far as `{ "data": [ ...events ], "complete": true|false }` without waiting for the run to finish. Clients that cannot set headers MAY pass `?after=57` instead of `Last-Event-ID`.

### 6.8 Host Requirements for Streaming

Hosts MUST:

1. send `Content-Type: text/event-stream`, `Cache-Control: no-cache, no-transform`, and `X-Accel-Buffering: no`;
2. flush after every event;
3. not compress the stream unless flushing per event is guaranteed;
4. keep per-event `data` below 1 MiB (large tool results are truncated, §10.3).

---

## 7. Conversation API

### 7.1 Create Conversation

```
POST /v1/conversations
```

```json
{ "title": null, "metadata": { "acme.workspace": "support" } }
```

`201 Created` → Conversation. Both fields are OPTIONAL.

### 7.2 List Conversations

```
GET /v1/conversations?limit=20&cursor=…&q=refund&order=updated_desc
```

| Parameter | Description |
|---|---|
| `limit` | Page size (§5.5). |
| `cursor` | Pagination cursor. |
| `q` | OPTIONAL full-text search over titles (and, at Host discretion, content). |
| `order` | `updated_desc` (default) or `created_desc`. |

`200 OK`:

```json
{
  "data": [
    {
      "id": "conv_91A",
      "title": "Refund policy for EU orders",
      "titleSource": "generated",
      "createdAt": "2026-12-19T11:57:58.000Z",
      "updatedAt": "2026-12-19T11:58:06.000Z",
      "lastMessagePreview": "Refunds are accepted within 30 days…",
      "status": "idle"
    }
  ],
  "nextCursor": null,
  "hasMore": false
}
```

### 7.3 Get Conversation

```
GET /v1/conversations/{conversationId}
```

`200 OK` → Conversation (without messages).

### 7.4 List Messages

```
GET /v1/conversations/{conversationId}/messages?limit=50&cursor=…&order=asc
```

`200 OK` → paginated Message objects with `parts`, `references`, and the requesting User's `feedback`. Messages from a run that is still active MUST be returned with `status: "in_progress"` and the parts produced so far.

### 7.5 Rename Conversation

```
PATCH /v1/conversations/{conversationId}
```

```json
{ "title": "EU refund questions" }
```

`200 OK` → Conversation with `titleSource: "user"`. Once a User sets a title, the Host MUST NOT overwrite it with a generated title.

### 7.6 Delete Conversation

```
DELETE /v1/conversations/{conversationId}
```

`204 No Content`. The Host MUST:

1. cancel any active run in the conversation (§8.3);
2. expire pending approvals;
3. make the conversation, its messages, references, checkpoints, and stored tool results inaccessible to all APIs immediately.

Hosts MAY retain data internally for a bounded period for legal or audit reasons; such retention MUST be documented.

---

## 8. Run API

### 8.1 Send Message (Start Run)

```
POST /v1/conversations/{conversationId}/messages
Accept: text/event-stream
Idempotency-Key: 6f1c…
```

```json
{
  "message": {
    "clientMessageId": "c-5521",
    "parts": [ { "type": "text", "text": "What is our refund policy for EU orders?" } ],
    "attachmentIds": []
  },
  "options": {
    "modelId": "gpt-4o",
    "retrieval": { "mode": "auto", "knowledgeBaseIds": ["kb_policies"] },
    "serverIds": null,
    "tools": { "mode": "auto" },
    "reasoning": "auto"
  },
  "denyPendingApprovals": false
}
```

| Field | Req. | Description |
|---|---|---|
| `message.parts` | ✓ | User content. Version 1.0 requires support for `text` parts. |
| `message.clientMessageId` | | Client correlation id, echoed on the persisted message. |
| `message.attachmentIds` | | Previously uploaded attachments. |
| `options.modelId` | | Id of a model from `GET /v1/models` (§8.5). Absent: the conversation's last model, else the default model. |
| `options.retrieval` | | Retrieval controls for this run (§8.6.2). Absent: the Host's defaults. |
| `options.context` | | Context supplied by the Client with this message (§8.6.3). |
| `options.serverIds` | | Restrict MCP servers for this run. `null` = all connected and permitted. |
| `options.tools` | | Narrow the tools offered to the model (§9.6). Never widens what the User is permitted to run. |
| `options.reasoning` | | `"auto"`, `"on"`, or `"off"`. Hosts MAY ignore. |
| `denyPendingApprovals` | | See §9.5.4. |

The Host decides how to answer — directly, with retrieval, with tools, or any combination. The Client MUST NOT need to know which path was taken except through events.

**Errors before stream:** `404 not_found`, `409 run_in_progress` (another run active in the conversation), `409 approvals_pending`, `422 invalid_request`, `422 model_not_available`, `429 rate_limited`.

### 8.2 Get Run

```
GET /v1/runs/{runId}
```

`200 OK`:

```json
{
  "id": "run_7Q2",
  "conversationId": "conv_91A",
  "modelId": "gpt-4o",
  "parentRunId": null,
  "status": "completed",
  "finishReason": "stop",
  "usage": { "modelId": "gpt-4o", "inputTokens": 3120, "outputTokens": 412, "toolCalls": 1 },
  "startedAt": "2026-12-19T11:58:00.010Z",
  "completedAt": "2026-12-19T11:58:06.200Z"
}
```

`status` ∈ `running`, `completed`, `error`, `cancelled`, `awaiting_approval`.

### 8.3 Cancel Run

```
POST /v1/runs/{runId}/cancel
```

`202 Accepted` → Run. Cancelling a run that has already ended returns `200 OK` with the final Run and has no effect.

Clients SHOULD call this endpoint **and** abort their stream reader. Hosts MUST NOT rely on connection closure to detect cancellation.

On cancellation the Host MUST, as promptly as possible:

1. abort in-flight model requests;
2. send MCP `notifications/cancelled` for in-flight tool calls and stop awaiting their results;
3. expire pending approvals of the run (`decision: "cancelled"`);
4. persist partial assistant text with message status `cancelled`;
5. persist references collected so far;
6. mark in-flight tool calls `cancelled` with `mayHavePartiallyRun: true`;
7. save a checkpoint so the conversation can continue;
8. if the stream is still open, emit the closing events required by rule O12 and then `run.completed` with `finishReason: "cancelled"`.

Hosts running multiple instances MUST propagate cancellation to the instance executing the run (e.g. through a shared store or pub/sub channel).

Tool calls that completed before cancellation are not undone. Their records remain in the conversation so the model does not repeat them.

### 8.4 Continue Run

```
POST /v1/runs/{runId}/continue
Accept: text/event-stream
```

Valid only when the run ended with `finishReason` `needs_continue` or `length`. Starts a new run from the run's checkpoint; `run.started.parentRunId` = `{runId}`. Otherwise `409 invalid_state`.

### 8.5 Models

A Host offers one or more models. The Client shows them in a model picker and passes the chosen model's `id` with each message.

```
GET /v1/models
```

`200 OK`:

```json
{
  "data": [
    { "id": "gpt-4o", "name": "GPT-4o", "provider": "OpenAI", "default": true, "available": true,
      "contextWindow": 128000, "supports": { "tools": true, "vision": true, "reasoning": false } },
    { "id": "claude-sonnet-4-5", "name": "Claude Sonnet 4.5", "provider": "Anthropic", "default": false, "available": true,
      "supports": { "tools": true, "vision": true, "reasoning": true } },
    { "id": "llama-3-3-70b", "name": "Llama 3.3 70B", "provider": "Meta · self-hosted", "default": false, "available": false }
  ]
}
```

| Field | Type | Req. | Description |
|---|---|---|---|
| `id` | string | ✓ | Stable identifier to send as `options.modelId`. Host-defined and opaque. |
| `name` | string | ✓ | Display name for the picker. |
| `provider` | string | ✓ | Who provides or hosts the model, for display. |
| `default` | boolean | ✓ | `true` for exactly one model. |
| `available` | boolean | ✓ | `false` when listed but not usable now (outage, quota). Clients SHOULD show it disabled. |
| `description` | string | | Short text, ≤ 200 characters. |
| `contextWindow` | integer | | Maximum input tokens. |
| `supports` | object | | `tools`, `vision`, `reasoning` booleans. Absent members mean unknown. |

Requirements:

1. The list MUST contain only models the authenticated User may use. Hosts MAY return different lists to different Users.
2. Model ids MUST stay stable across releases of the Host. A retired id MUST fail with `422 model_not_available`, not silently map to another model.
3. **Selection.** For `POST …/messages`, the Host uses `options.modelId` if present; otherwise the conversation's `modelId` (the model of its most recent run); otherwise the default model. An unknown or unavailable id MUST fail before the stream starts with `422 model_not_available`.
4. **Resumed runs** (§8.4, §9.5) MUST use the parent run's model; those endpoints take no model parameter.
5. The Host MUST report the model in `run.started.modelId`, in `Run.modelId`, and in `usage.modelId`, and MUST set the conversation's `modelId` when a run starts.
6. A conversation MAY switch models between messages. Each run records its own model.

### 8.6 Context and Retrieval

A Host grounds an answer in three kinds of material: the conversation itself, sources the Host retrieves on the User's behalf, and context the Client supplies with the message. This section defines how a Client selects the second and supplies the third.

How a Host embeds, ranks, reranks, or chunks is out of scope (§1.3). CHP specifies only what the Client may ask for and what the User gets to see.

#### 8.6.1 Knowledge Bases

A **knowledge base** is a Host-managed collection the Host can retrieve from — a document set, a wiki space, a web index, a table. Clients discover them so that a User can choose what a question is asked against.

```
GET /v1/knowledge-bases
```

`200 OK`:

```json
{
  "data": [
    { "id": "kb_policies", "name": "Company policies", "description": "HR and customer-facing policies.",
      "default": true, "documentCount": 412, "updatedAt": "2026-12-18T22:10:00.000Z" },
    { "id": "kb_tickets", "name": "Support tickets", "default": false, "documentCount": 91244 }
  ]
}
```

| Field | Type | Req. | Description |
|---|---|---|---|
| `id` | string | ✓ | Stable identifier to send in `options.retrieval.knowledgeBaseIds`. Host-defined and opaque. |
| `name` | string | ✓ | Display name. |
| `default` | boolean | ✓ | Whether the Host searches this collection when the Client selects none. |
| `description` | string | | Short text, ≤ 200 characters. |
| `documentCount` | integer | | Approximate size, for display only. |
| `updatedAt` | string | | When the collection last changed. |
| `metadata` | object | | Application-defined, namespaced keys. |

Requirements:

1. The list MUST contain only knowledge bases the authenticated User may read. Hosts MAY return different lists to different Users.
2. Ids MUST stay stable across releases. A retired id MUST fail with `422 knowledge_base_not_available` rather than being silently ignored or mapped to another collection.
3. A Host that does not retrieve MUST return an empty `data` array and SHOULD omit `retrieval` from its capabilities (§17.3).

#### 8.6.2 Selecting Retrieval for a Run

`options.retrieval` controls retrieval for one message:

```json
"options": {
  "retrieval": {
    "mode": "auto",
    "knowledgeBaseIds": ["kb_policies"],
    "topK": 8,
    "filters": { "language": "en", "region": ["eu", "global"] }
  }
}
```

| Field | Type | Description |
|---|---|---|
| `mode` | `"auto"` \| `"always"` \| `"off"` | `auto` (absent means `auto`): the Host decides whether retrieval would help. `always`: retrieve before answering. `off`: do not retrieve; answer from the conversation and `options.context` alone. |
| `knowledgeBaseIds` | string[] \| null | Restrict retrieval to these collections. `null` or absent: every collection marked `default`. An empty array MUST be treated as `mode: "off"`. |
| `topK` | integer ≥ 1 | Hint for how many passages to ground the answer in. Hosts MAY clamp it to `limits.topKMax`. |
| `filters` | object | Metadata constraints. Keys are Host-defined; a value is a string, number, boolean, or an array meaning "any of". |

Requirements:

1. An unknown id in `knowledgeBaseIds` MUST fail before the stream starts with `422 knowledge_base_not_available`. Searching a different corpus than the User asked for is worse than refusing.
2. An unknown key in `filters` MUST fail with `422 invalid_request`. A filter is a narrowing constraint, so silently ignoring one would widen the search beyond what the Client requested.
3. `mode: "off"` MUST suppress retrieval entirely. It does not disable tools; use §9.6 for that.
4. Hosts MAY ignore `topK`, but MUST NOT treat it as a limit on how many references they emit.

#### 8.6.3 Client-Supplied Context

A Client often holds material the Host cannot retrieve: the record on screen, the User's current selection, a document the User just opened. `options.context` carries that material with the message.

```json
"options": {
  "context": [
    { "id": "ctx_1", "kind": "record", "title": "Order #4411",
      "text": "Order 4411 — placed 2026-12-02, destination DE, status delivered." },
    { "id": "ctx_2", "kind": "selection", "title": "Selected paragraph",
      "text": "Refunds for sale items are limited to store credit.", "citable": true }
  ]
}
```

| Field | Type | Req. | Description |
|---|---|---|---|
| `id` | string | ✓ | Client-assigned, unique within the request. Echoed as `Reference.contextId`. |
| `kind` | `"document"` \| `"selection"` \| `"record"` \| `"url"` \| `"other"` | ✓ | What the item is, for display and prompting. |
| `title` | string | ✓ | Short label, shown to the User. |
| `text` | string | | Inline content. REQUIRED unless `uri` is present. |
| `uri` | string | | Location for the Host to resolve instead of inline text. |
| `mimeType` | string | | Media type of `text`, or of the resolved `uri`. Absent means `text/plain`. |
| `citable` | boolean | | Absent means `true`. When `true`, the item MAY be cited like any other source (§11). |
| `metadata` | object | | Application-defined, namespaced keys. |

Requirements:

1. **Context is untrusted input** (§15.2). A Host MUST NOT let it change a permission, approve a tool call, alter retrieval filters, or reach credentials, and SHOULD apply the prompt-injection mitigations it applies to tool results. A Client can supply anything; the User may have pasted it from anywhere.
2. A Host MUST enforce the limits it advertises in `capabilities.limits` and MUST fail with `422 context_too_large` when they are exceeded. Silently dropping an item would produce an answer the User cannot account for.
3. A `uri` a Host cannot or will not resolve MUST fail with `422 invalid_request` naming the item, before the stream starts.
4. Hosts MUST persist context items with the user message and return them from `GET …/messages` as `Message.context`, so that history shows what an answer was based on. A Host MAY omit `text` and `uri` from the returned items when the content exceeds its display limits, keeping `id`, `kind`, and `title`.
5. When a context item grounds the answer, the Host SHOULD emit it in `references.added` with `contextId` set, exactly as for a retrieved source.

#### 8.6.4 How Grounding Material Surfaces

Whatever the source — a knowledge base, a client-supplied item, or a tool result — material that grounds an answer reaches the Client the same way: as `references.added` with `[n]` markers in the text (§11). A Client needs no per-source handling, and a Host may change its retrieval strategy without any Client change.

Where retrieval runs through an MCP server, it is also visible as an ordinary tool call (§10). Where it is internal to the Host, only its references are visible. Both are conforming.

---

## 9. MCP Host API, Permissions, and Consent

### 9.1 MCP Server Object

```json
{
  "id": "srv_crm",
  "name": "CRM",
  "description": "Customer and order data",
  "url": "https://mcp.crm.example.com/mcp",
  "transport": "streamable_http",
  "auth": {
    "type": "oauth",
    "status": "connected",
    "scopes": ["orders:read"],
    "expiresAt": "2026-12-19T12:58:00Z"
  },
  "health": "online",
  "defaultPermission": "ask",
  "permissionLocked": false,
  "toolCount": 12,
  "scope": "organization"
}
```

| Field | Values |
|---|---|
| `transport` | `streamable_http`, `stdio`, or a namespaced value. |
| `auth.type` | `none`, `oauth`, `api_key` (Host-held key). |
| `auth.status` | `connected`, `not_connected`, `expired`, `error`. For `none`, always `connected`. |
| `health` | `online`, `offline`, `error`, `unknown`. |
| `scope` | `organization` (configured by administrators) or `user` (added by the User). |

`auth.expiresAt` is informational. Hosts MUST NOT expose tokens through any API.

### 9.2 Server Endpoints

| Method & Path | Description |
|---|---|
| `GET /v1/mcp/servers` | List servers visible to the User. |
| `POST /v1/mcp/servers` | Register a server. Hosts MAY restrict to administrators. |
| `GET /v1/mcp/servers/{serverId}` | Get one server. |
| `PATCH /v1/mcp/servers/{serverId}` | Update name, description, or `defaultPermission`. |
| `DELETE /v1/mcp/servers/{serverId}` | Remove server; revokes stored tokens. |
| `POST /v1/mcp/servers/{serverId}/connect` | Start authorization (§9.3). |
| `DELETE /v1/mcp/servers/{serverId}/connection` | Disconnect: delete (and where supported revoke) the User's tokens. |
| `POST /v1/mcp/servers/{serverId}/refresh-tools` | Re-fetch the tool list from the server. |

### 9.3 Authorization and Token Management

#### 9.3.1 Connect Flow

```
POST /v1/mcp/servers/{serverId}/connect
```

```json
{ "returnUrl": "https://app.example.com/settings/connections" }
```

`200 OK`:

```json
{ "authorizationUrl": "https://idp.example.com/authorize?client_id=…&code_challenge=…&state=…" }
```

The Client navigates (or opens a popup) to `authorizationUrl`. The Identity Provider redirects to the Host's callback; the Host exchanges the code, stores tokens, and redirects to `returnUrl`. `returnUrl` MUST be validated against a Host allow-list.

Hosts MUST follow the MCP authorization specification for servers that require it, including OAuth 2.1 with PKCE. Hosts MAY use OpenID Connect providers that satisfy those requirements.

#### 9.3.2 Token Storage Requirements

Hosts MUST:

1. store tokens per **(User, Server)** pair — never share one User's token with another User;
2. encrypt tokens at rest (AES-256-GCM or equivalent) with keys managed outside the data store;
3. never send access or refresh tokens to the Client, in events, logs, or traces;
4. set storage expiry no later than the refresh token's expiry.

A Redis key layout such as `chp:mcp:token:{userId}:{serverId}` holding an encrypted blob is RECOMMENDED but not required.

#### 9.3.3 Refresh

Hosts MUST refresh access tokens automatically using the refresh token when the access token is expired or will expire within 60 seconds. Hosts MUST serialize concurrent refreshes for the same (User, Server) pair — e.g. with a distributed lock — so that rotating refresh tokens are not invalidated by a race.

If refresh fails (revoked, expired refresh token, `invalid_grant`), the Host MUST mark `auth.status` as `expired` and, during a run, emit `auth.required` with `reason: "refresh_failed"` (or `revoked`) and a `connectUrl`.

### 9.4 Tool Permissions

#### 9.4.1 Tool Object

```
GET /v1/mcp/tools?serverId=srv_crm
GET /v1/mcp/servers/{serverId}/tools
```

```json
{
  "server": { "id": "srv_crm", "name": "CRM" },
  "name": "get_orders",
  "title": "Get orders",
  "description": "Return orders for a customer.",
  "inputSchema": { "type": "object", "properties": { "customerId": { "type": "string" } } },
  "annotations": { "readOnlyHint": true },
  "permission": { "mode": "allow", "source": "tool_override", "locked": false },
  "fingerprint": "sha256:5b1f…",
  "changedSinceApproval": false
}
```

#### 9.4.2 Permission Modes

| Mode | Behavior |
|---|---|
| `allow` | The tool runs without asking. |
| `ask` | The Host MUST obtain User consent before each call, subject to remembered decisions (§9.5.3). |
| `deny` | The tool MUST NOT run. The Host MUST NOT offer it to the model. |

#### 9.4.3 Resolution Order

The effective mode for a (User, Tool) is resolved as follows; the first rule that applies wins:

1. **Organization policy lock.** If an administrator locks a server or tool, that mode applies and `permission.locked` is `true`.
2. **Tool override** set by the User for this tool.
3. **Server default** set by the User for this server.
4. **Server default** configured by the administrator.
5. **Host default:** `ask`.

A `deny` from an organization lock MUST NOT be overridden by any User setting.

#### 9.4.4 Permission Endpoints

| Method & Path | Body | Effect |
|---|---|---|
| `PUT /v1/mcp/servers/{serverId}/permission` | `{ "mode": "ask" }` | Set User's server default (applies to all tools without override). |
| `PUT /v1/mcp/servers/{serverId}/tools/{toolName}/permission` | `{ "mode": "allow" }` | Set User's tool override. |
| `DELETE /v1/mcp/servers/{serverId}/tools/{toolName}/permission` | — | Remove override; fall back to server default. |

Tools are addressed by server id and MCP tool name, so no combined identifier has to be URL-encoded. `toolName` matches `^[A-Za-z0-9_.-]{1,128}$`.

Returns the updated object. Attempts to change a locked permission return `403 permission_locked`.

#### 9.4.5 Tool Change Detection

The Host MUST compute a fingerprint for each tool — RECOMMENDED: SHA-256 of the canonical JSON (RFC 8785) of `{name, description, inputSchema, annotations}`. When a tool's fingerprint changes:

- any User-granted `allow` for that tool MUST revert to `ask`;
- the next approval request MUST use `reason: "tool_changed"`;
- `changedSinceApproval` MUST be `true` until the User decides again.

New tools that appear on a server MUST start under the server default, and SHOULD use `reason: "new_tool"` on their first approval.

MCP tool annotations (`readOnlyHint`, `destructiveHint`, …) are supplied by the server and are untrusted. Hosts MAY show them to Users but MUST NOT relax permissions based on them.

### 9.5 Consent Flow

#### 9.5.1 Sequence

```
Client                         Host                          MCP Server
  │ POST /messages (SSE)        │                               │
  │────────────────────────────▶│ model requests crm/create_ticket (mode = ask)
  │◀── tool.approval_required ──│                               │
  │◀── checkpoint.saved ────────│                               │
  │◀── run.completed (awaiting_approval) ─ stream closes        │
  │                             │                               │
  │  user reviews args, approves│                               │
  │ POST /runs/{id}/approvals (SSE)                             │
  │────────────────────────────▶│                               │
  │◀── run.started (parentRunId)│                               │
  │◀── tool.approval_resolved ──│                               │
  │◀── tool.started ────────────│── tools/call ────────────────▶│
  │◀── tool.completed ──────────│◀──────────────────────────────│
  │◀── message.* … run.completed (stop)                          │
```

The run pauses by **ending**; it does not hold a connection open while the User decides. This allows any Host language and deployment model to implement consent reliably.

#### 9.5.2 Submitting Decisions

```
POST /v1/runs/{runId}/approvals
Accept: text/event-stream
```

```json
{
  "decisions": [
    { "approvalId": "apr_31", "decision": "approve", "scope": "once" },
    { "approvalId": "apr_32", "decision": "deny" }
  ]
}
```

Requirements:

1. `decisions` MUST address every pending approval of the run; otherwise `422 incomplete_decisions`.
2. `decision` is `approve` or `deny`. `scope` (approve only) is one of the `allowedScopes` of that approval; default `once`.
3. The Host MUST re-evaluate permissions at execution time. If the tool has since become `deny` or its fingerprint has changed, the Host MUST NOT execute it and MUST report `tool.completed` with `status: "denied"` (or request a new approval).
4. The Host MUST verify that the authenticated User owns the conversation.
5. On success, the Host starts a new run from the checkpoint and returns its stream. For each decision it MUST emit `tool.approval_resolved`; for denied calls it MUST emit `tool.completed` with `status: "denied"` and inform the model that the User declined.

#### 9.5.3 Scopes

| Scope | Effect |
|---|---|
| `once` | Applies to this tool call only. |
| `conversation` | Same tool runs without asking for the rest of this conversation. |
| `always` | Sets the User's tool override to `allow` (§9.4.4). |

Hosts SHOULD NOT offer `always` for tools whose annotations indicate `destructiveHint: true`, or for tools under an organization lock of `ask`.

#### 9.5.4 Pending Approvals and New Messages

While a conversation has pending approvals, `POST /messages` MUST fail with `409 approvals_pending` unless the request sets `denyPendingApprovals: true`, in which case the Host denies all pending approvals and then processes the new message.

#### 9.5.5 Expiry

Approvals SHOULD expire (RECOMMENDED: 24 hours). Expired approvals resolve as `decision: "expired"` and are treated as denied.

#### 9.5.6 Listing Approvals

```
GET /v1/conversations/{conversationId}/approvals?status=pending
```

Returns the conversation's approvals (by default only pending ones) with the same details as `tool.approval_required`, plus `status`, `createdAt`, and `expiresAt`. Clients use it to restore the approval UI after a page reload or on another device. `status=all` includes resolved approvals.

### 9.6 Tool Selection

#### 9.6.1 Purpose

Permissions (§9.4) decide what a User is *allowed* to run; they are policy, they persist, and only the Host and an administrator set them. **Tool selection** decides which of those tools the Host offers the model *for one run*; it is a per-message input from the Client.

The two never conflict, because selection can only narrow:

> A Client MAY exclude a tool the User is permitted to run. A Client MUST NOT, by any selection, cause a tool to run that the User is not permitted to run, or cause a tool with mode `ask` to skip consent.

A Client discovers what it may select from with `GET /v1/mcp/tools` (§9.4.1), which reports each tool's effective permission for the User.

#### 9.6.2 Selecting Tools for a Run

```json
"options": {
  "serverIds": ["srv_crm", "srv_kb"],
  "tools": {
    "mode": "auto",
    "include": [ { "serverId": "srv_crm", "name": "get_orders" } ],
    "exclude": [ { "serverId": "srv_kb", "name": "delete_document" } ]
  }
}
```

| Field | Type | Description |
|---|---|---|
| `mode` | `"auto"` \| `"none"` | `auto` (absent means `auto`): the model may call the selected tools. `none`: no tools at all this run. |
| `include` | ToolRef[] \| null | `null` or absent: every permitted tool of the selected servers. Present: only the tools listed. |
| `exclude` | ToolRef[] | Removed after `include` is applied. |

A **ToolRef** is `{ "serverId": string, "name": string }`. Tools are addressed by server id and MCP tool name, as everywhere else in CHP (§9.4.4), so nothing has to be URL-encoded or parsed out of a combined identifier.

`options.serverIds` (§8.1) and `options.tools` compose: the first chooses servers, the second chooses tools within them.

#### 9.6.3 Resolution

The Host MUST compute the effective tool set for a run as follows, in order:

| Step | Operation |
|---|---|
| 1 | Start with every tool of every MCP server visible to the User. |
| 2 | If `options.serverIds` is a non-empty array, keep only tools belonging to those servers. |
| 3 | Drop every tool whose effective permission (§9.4.3) is `deny`. |
| 4 | If `tools.include` is present, keep only the tools it names. |
| 5 | Remove every tool named by `tools.exclude`. |
| 6 | If `tools.mode` is `none`, the set is empty. |

The result is what the Host offers the model. Steps 3 and 4 are not interchangeable: permissions are applied **before** the Client's selection, so no selection can reintroduce a denied tool.

Tools whose effective permission is `ask` remain in the set. Selecting a tool is not consent — it still pauses the run for approval (§9.5).

#### 9.6.4 Stale and Unknown Entries

A Client's tool catalog is always a little out of date: servers are removed, tools are renamed, an administrator tightens a permission between the Client's last `GET /v1/mcp/tools` and the User's next message. Rejecting the run would turn routine drift into a visible failure, so:

1. A ToolRef naming an unknown server or an unknown tool MUST be ignored, not rejected.
2. A ToolRef in `include` naming a tool whose effective permission is `deny` MUST be ignored.
3. An unknown id in `options.serverIds` MUST be ignored.
4. **An `include` list that resolves to no tools MUST be treated as `mode: "none"`.** It MUST NOT fall back to offering every tool.

Rule 4 is the one that matters: a selection that has gone stale fails closed. A Client that meant "only `get_orders`" never silently receives "every tool the User has".

#### 9.6.5 Reporting

Hosts SHOULD record the resolved tool names on the run span as `chp.run.tools` (§16.2), so that operators can see what the model was offered without reconstructing it from permissions and request options. The wire format is unchanged: a Client learns which tools ran from `tool.started` as usual.

---

## 10. Tool Execution and Display

### 10.1 Lifecycle

```
             (permission = ask)
model ──▶ tool.approval_required ──▶ [run ends: awaiting_approval]
   │                                         │ approve
   │ (permission = allow)                    ▼
   └──────────────────────────▶ tool.started ──▶ tool.progress* ──▶ tool.completed
                                                                   status ∈ success | error |
                                                                            cancelled | timeout
                                denied ──────────────────────────▶ tool.completed (denied)
```

### 10.2 Result Content

`tool.completed.content` carries the MCP tool result content blocks **unchanged in meaning**: `text`, `image`, `audio`, `resource_link`, and `resource`. `structuredContent` and `isError` are carried as returned by the server.

Hosts MAY replace large inline binary `data` in `image`/`audio` blocks with a Host-served `url` (a CHP extension to the MCP block). Clients MUST support both forms.

Clients SHOULD render tool calls collapsed by default, showing server, tool, status, and duration, and expandable to show arguments and result. Recommended rendering:

| Block | Rendering |
|---|---|
| `text` | Monospace or markdown block. |
| `image` | Inline image. |
| `audio` | Audio player. |
| `resource_link` | Link with name and title. |
| `resource` | Text preview or download link. |
| `structuredContent` | Collapsible JSON viewer. |

### 10.3 Truncation

Hosts MUST truncate the streamed result when its serialized size exceeds a Host limit (RECOMMENDED: 32 KiB), set `truncated: true` and `originalSizeBytes`, and provide `fullResultUrl` returning the complete redacted result:

```
GET /v1/runs/{runId}/tool-calls/{toolCallId}/result
```

`fullResultUrl` MUST require the same authentication as other endpoints. Truncation applies to what is sent to the Client; the amount passed to the model is a separate Host decision.

### 10.4 Redaction

Before emitting arguments or results in events, persisting them for display, or recording them in telemetry, Hosts MUST redact values of fields whose names match a configurable deny-list, which MUST include at least (case-insensitive): `password`, `passwd`, `secret`, `token`, `access_token`, `refresh_token`, `api_key`, `apikey`, `authorization`, `cookie`, `private_key`, `client_secret`.

Redacted values are replaced with the string `"[REDACTED]"`, and their JSON Pointers are listed in `redactedPaths`. Redaction MUST NOT change what is sent to the MCP server.

### 10.5 Run Budgets and Loop Protection

CHP does not impose a maximum number of tool calls per run. To prevent runaway runs, Hosts MUST implement all of the following:

1. **Cancellation** (§8.3).
2. **Repetition detection:** if the same tool is called with identical canonical arguments N consecutive times (RECOMMENDED N = 3), the Host MUST stop the loop — by informing the model, by pausing with `needs_continue`, or by ending with `run.error` code `loop_detected`.
3. **Budgets:** a per-run wall-clock limit and a per-run token or cost budget, configured by the Host operator. When exceeded, the Host SHOULD end with `finishReason: "needs_continue"` (saving a checkpoint) rather than an error.

Hosts MAY additionally pause after a configurable number of tool calls with `needs_continue`. Per-call tool timeouts SHOULD be enforced and reported as `status: "timeout"`.

---

## 11. References

### 11.1 Purpose

References ground an assistant answer in sources the User can inspect. They are first-class in CHP: streamed as events, persisted with the message, and returned identically from history.

### 11.2 Reference Object

| Field | Type | Req. | Description |
|---|---|---|---|
| `id` | string | ✓ | Reference identifier. |
| `index` | integer ≥ 1 | ✓ | Citation number, unique within the message. |
| `kind` | `document` \| `web` \| `database` \| `tool` \| `other` | ✓ | Source kind. |
| `title` | string | ✓ | Display title. |
| `url` | string | | Link to open the source. Hosts SHOULD provide an authenticated viewer URL for private documents. |
| `snippet` | string | | Relevant excerpt, ≤ 4000 characters. |
| `mimeType` | string | | Source media type. |
| `location` | object | | `page`, `pageEnd`, `section`, `lineStart`, `lineEnd`, `timestampMs`. |
| `score` | number 0–1 | | Retrieval relevance. |
| `sourceId` | string | | Knowledge base or collection. |
| `toolCallId` | string | | Tool call that produced it, if any. |
| `contextId` | string | | `options.context` item this reference came from, if any (§8.6.3). |
| `cited` | boolean | | Whether the text contains its marker. |
| `metadata` | object | | Additional data. |

### 11.3 Citation Markers

Assistant text cites references with markers of the form `[n]`, where `n` is a reference `index`; multiple citations are written `[1][3]`. Clients SHOULD render markers that match a reference of the same message as interactive citations, and render all other bracketed numbers as plain text.

Hosts SHOULD instruct the model to emit markers and SHOULD verify that emitted markers correspond to references.

### 11.4 Emission

1. Hosts SHOULD emit `references.added` for a message **after** its `message.completed`.
2. Hosts SHOULD include only references that are cited in the final text, setting `cited: true`. Hosts MAY include uncited references with `cited: false`; Clients MAY display them separately (e.g. "Also searched").
3. Hosts MUST persist emitted references with the message, so `GET …/messages` returns the same `references` array.
4. On cancellation, references gathered so far SHOULD still be emitted (if the stream is open) and persisted.

Example:

```json
{"v":"1.0","type":"references.added","seq":39,"runId":"run_7Q2","conversationId":"conv_91A","ts":"2026-12-19T11:58:05.300Z","messageId":"msg_a1","references":[{"id":"ref_1","index":1,"kind":"document","title":"Refund Policy 2026.pdf","url":"https://app.example.com/docs/d_88?page=4","snippet":"Customers in the EU may return goods within 30 days…","location":{"page":4},"score":0.91,"sourceId":"kb_policies","cited":true}]}
```

---

## 12. Errors

### 12.1 HTTP Errors

Non-streaming errors, and errors detected before a stream starts, use RFC 9457 Problem Details with an added `code` and `retryable`:

```http
HTTP/1.1 409 Conflict
Content-Type: application/problem+json
CHP-Version: 1.0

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

### 12.2 Standard Error Codes

| Code | HTTP | In stream | Retryable | Meaning |
|---|---|---|---|---|
| `invalid_request` | 400/422 | | no | Malformed or invalid request. |
| `unauthenticated` | 401 | | no | Missing or invalid credentials. |
| `forbidden` | 403 | | no | Not permitted. |
| `permission_locked` | 403 | | no | Permission is locked by policy. |
| `not_found` | 404 | | no | Resource does not exist for this User. |
| `run_in_progress` | 409 | | yes | Another run is active in the conversation. |
| `approvals_pending` | 409 | | no | Pending approvals must be resolved. |
| `invalid_state` | 409 | | no | Operation not valid in the current state. |
| `incomplete_decisions` | 422 | | no | Not all pending approvals addressed. |
| `model_not_available` | 422 | | no | `options.modelId` is unknown, retired, or unavailable for this User (§8.5). |
| `knowledge_base_not_available` | 422 | | no | A `knowledgeBaseIds` entry is unknown, retired, or unreadable by this User (§8.6.2). |
| `context_too_large` | 422 | | no | `options.context` exceeds the Host's advertised limits (§8.6.3). |
| `rate_limited` | 429 | ✓ | yes | Rate limit; see `retryAfterMs`. |
| `model_error` | | ✓ | maybe | Upstream model failure. |
| `model_overloaded` | | ✓ | yes | Upstream model overloaded. |
| `context_length_exceeded` | | ✓ | no | Conversation too long for the model. |
| `content_filtered` | | ✓ | no | Blocked by safety filtering. |
| `mcp_server_unavailable` | | ✓ | yes | MCP server unreachable. |
| `auth_required` | | ✓ | no | MCP authorization needed (§9.3). |
| `loop_detected` | | ✓ | no | Repetitive tool loop stopped (§10.5). |
| `budget_exceeded` | | ✓ | no | Run budget exhausted. |
| `internal_error` | 500 | ✓ | maybe | Unexpected Host failure. |

Custom codes MUST be namespaced (e.g. `acme.quota_exceeded`). Error `message` values MUST be safe to show to Users and MUST NOT include stack traces, internal hostnames, or secrets.

Tool failures are **not** run errors: they are reported as `tool.completed` with `status: "error"`, and the agent may recover.

---

## 13. Feedback

### 13.1 Submit or Replace Feedback

```
PUT /v1/messages/{messageId}/feedback
```

```json
{
  "rating": "down",
  "reasons": ["incorrect", "missing_citation"],
  "comment": "The policy changed in November."
}
```

| Field | Req. | Description |
|---|---|---|
| `rating` | ✓ | `up` or `down`. |
| `reasons` | | Zero or more of `incorrect`, `incomplete`, `not_helpful`, `harmful`, `missing_citation`, `wrong_tool`, `too_slow`, `other`, or namespaced values. |
| `comment` | | Free text, ≤ 4000 characters. |

Applies only to assistant messages. One feedback per (User, message); `PUT` replaces it. `200 OK` → Feedback object `{ messageId, rating, reasons, comment, createdAt, updatedAt }`.

### 13.2 Delete Feedback

```
DELETE /v1/messages/{messageId}/feedback
```

`204 No Content`.

### 13.3 Host Requirements

Hosts SHOULD store feedback linked to `runId`, model, tool calls, and references used, and SHOULD record the feedback as an event on the run's trace (§16), to enable evaluation.

---

## 14. Checkpoints and Memory

### 14.1 Definitions

- **Message history** is the User-visible record (§4.2).
- A **checkpoint** is the agent's internal state at a point in a run — model context, pending tool calls, framework state — sufficient to resume.

They are distinct. Clients MUST NOT depend on checkpoint contents; only `checkpointId` is exposed.

### 14.2 Requirements

Hosts MUST persist a checkpoint when a run ends with `awaiting_approval`, `needs_continue`, or `cancelled`, and SHOULD persist one at the end of every run. Checkpoints MUST be scoped to the conversation and deleted with it.

### 14.3 Long Conversations

Hosts MAY summarize or compact earlier context to fit model limits. Compaction MUST NOT alter the message history returned to Clients.

---

## 15. Security Considerations

1. **Host-side enforcement.** Every permission and consent decision is enforced by the Host at execution time. Client-side checks are for display only.
2. **Untrusted content.** Tool results, MCP tool descriptions, retrieved documents, web content, and context supplied by the Client (§8.6.3) are untrusted. Hosts MUST NOT allow such content to change permissions, approve tool calls, or access tokens. Hosts SHOULD apply prompt-injection mitigations.
3. **Tool poisoning.** Fingerprinting (§9.4.5) ensures a changed tool definition is re-approved.
4. **Token isolation.** Tokens are per (User, Server), encrypted, never exposed (§9.3.2).
5. **Confused deputy.** Hosts MUST call MCP servers with the requesting User's credentials, not a shared privileged identity, unless the server is explicitly configured for service credentials by an administrator.
6. **Redaction** in events, storage for display, logs, and telemetry (§10.4).
7. **Resource isolation.** Cross-User access returns `404` (§5.3).
8. **Rendering safety.** Clients MUST sanitize markdown and MUST NOT execute HTML or scripts from model output or tool results. Links from untrusted content SHOULD open with `rel="noopener noreferrer"`.
9. **Audit.** Hosts MUST record an audit entry for every tool call: User, conversation, run, server, tool, redacted arguments, effective permission, approval decision and approver, status, timestamps.
10. **Redirect validation.** OAuth `returnUrl` values MUST be validated against an allow-list.

---

## 16. Observability

Hosts SHOULD instrument with OpenTelemetry and SHOULD follow the OpenTelemetry Semantic Conventions for Generative AI for model spans.

### 16.1 Span Structure

```
chp.run                                  (one per run)
├── gen_ai chat {model}                  (each model call)
├── chp.retrieval                        (each retrieval)
├── chp.tool_call {server}/{tool}        (each tool call)
│   └── mcp client span                  (MCP request; context propagated to server)
└── chp.approval.wait                    (OPTIONAL, recorded on resume)
```

### 16.2 Attributes

| Attribute | Span | Description |
|---|---|---|
| `chp.run.id` | run | Run id. |
| `chp.run.parent_id` | run | Parent run id. |
| `chp.conversation.id` | run | Conversation id. |
| `chp.run.finish_reason` | run | Final `finishReason`. |
| `chp.run.tools` | run | Names of the tools offered to the model, after selection (§9.6.5). |
| `chp.tool_call.id` | tool_call | Tool call id. |
| `chp.mcp.server.id` | tool_call | Server id. |
| `chp.mcp.tool.name` | tool_call | Tool name. |
| `chp.tool_call.permission` | tool_call | `allow` / `ask`. |
| `chp.tool_call.status` | tool_call | Final status. |
| `chp.retrieval.source_ids` | retrieval | Knowledge bases queried. |
| `chp.retrieval.result_count` | retrieval | Results returned. |

User-identifying attributes and message or argument content SHOULD NOT be recorded by default; when enabled, they MUST be redacted (§10.4).

### 16.3 Status

Cancellation (`finishReason: "cancelled"`) MUST NOT be recorded as span status `ERROR`. Tool failures from which the run recovered SHOULD be recorded on the tool span only.

### 16.4 Correlation

Hosts SHOULD include `traceId` in the event envelope so that Clients can attach it to bug reports and feedback.

---

## 17. Versioning, Capabilities, and Conformance

### 17.1 Specification Versioning

The specification uses Semantic Versioning. Within a major version:

- **Minor** versions MAY add event types, fields, enum values, endpoints, and capabilities.
- **Patch** versions clarify text without behavioral change.
- Nothing is removed or changes meaning.

The envelope `v` and the `CHP-Version` header carry `MAJOR.MINOR`.

### 17.2 Deprecation

Deprecated features remain functional for the rest of the major version and are marked in the specification and schema.

### 17.3 Capabilities

```
GET /v1/capabilities
```

```json
{
  "chpVersion": "1.0",
  "host": { "name": "acme-assistant", "version": "4.2.0" },
  "profiles": ["core", "mcp-host", "consent"],
  "capabilities": {
    "reasoning": true,
    "suggestions": true,
    "streamResume": false,
    "feedback": true,
    "continue": true,
    "approvalScopes": ["once", "conversation", "always"],
    "attachments": { "maxBytes": 20971520, "mimeTypes": ["application/pdf", "image/png"] },
    "retrieval": { "knowledgeBases": true, "clientContext": true, "filters": false },
    "toolSelection": true
  },
  "limits": {
    "toolResultStreamBytes": 32768,
    "approvalTtlSeconds": 86400,
    "contextItems": 20,
    "contextCharsPerItem": 100000,
    "contextCharsTotal": 400000,
    "topKMax": 50
  }
}
```

Clients SHOULD read capabilities at startup and adapt their UI.

### 17.4 Extensions

Vendors extend CHP through:

- `custom` events with namespaced `name`;
- `extensions` objects with namespaced keys in events;
- `metadata` objects with namespaced keys in resources;
- namespaced error codes and enum values where this specification permits.

A namespace is a lowercase reverse-DNS-like prefix followed by a dot (e.g. `acme.`, `com.example.`). The `chp.` prefix is reserved.

### 17.5 Conformance

#### 17.5.1 Profiles

| Profile | Requirements |
|---|---|
| **core** | §5, §6 (all MUST rules), §7, §8.1–8.3, §11, §12, §13. |
| **mcp-host** | core + §9.1–9.4, §10. |
| **consent** | mcp-host + §9.5. |
| **extended** | Any of: `reasoning`, `suggestions`, `streamResume`, `retrieval` (§8.6), `toolSelection` (§9.6), §8.4. Advertised per capability. |

A Host claims conformance to a profile only if it passes the corresponding tests of the CHP conformance suite.

#### 17.5.2 Conformance Suite

The conformance suite is a command-line tool run against a live Host. It MUST at minimum verify:

1. every event validates against `event.schema.json`;
2. ordering rules O1–O12;
3. SSE framing (§6.3) and headers (§6.8);
4. cancellation mid-text and mid-tool (§8.3, O12);
5. consent: pause, approve, deny, incomplete decisions, `approvals_pending`;
6. references persisted and returned identically from history;
7. Problem Details format for HTTP errors;
8. cross-User isolation (`404`);
9. tool selection narrows but never widens: a denied tool named in `include` does not run, and an `include` that resolves to nothing yields no tools rather than all of them (§9.6.3–9.6.4);
10. client-supplied context is persisted with the message and returned from history, and references citing it carry `contextId` (§8.6.3).

#### 17.5.3 Client Conformance

A conforming Client MUST: ignore unknown events and fields (§6.6); render tool calls with arguments and results; render approvals with arguments before submitting decisions; render citation markers and references; support cancellation via §8.3; and handle every `finishReason`.

---

## Appendix A. Complete Stream Example

A user asks a policy question; the Host retrieves documents through an MCP tool (`allow`), answers with a citation, generates a title, and suggests follow-ups.

```
event: run.started
id: 1
data: {"v":"1.0","type":"run.started","seq":1,"runId":"run_7Q2","conversationId":"conv_91A","ts":"2026-12-19T11:58:00.010Z","userMessageId":"msg_u1","modelId":"gpt-4o","traceId":"4bf92f3577b34da6a3ce929d0e0e4736"}

event: tool.started
id: 2
data: {"v":"1.0","type":"tool.started","seq":2,"runId":"run_7Q2","conversationId":"conv_91A","ts":"2026-12-19T11:58:00.420Z","toolCallId":"tc_1","server":{"id":"srv_kb","name":"Knowledge Base"},"tool":"search_documents","title":"Search documents","args":{"query":"EU refund policy","topK":5},"permission":"allow"}

event: tool.completed
id: 3
data: {"v":"1.0","type":"tool.completed","seq":3,"runId":"run_7Q2","conversationId":"conv_91A","ts":"2026-12-19T11:58:01.180Z","toolCallId":"tc_1","status":"success","isError":false,"content":[{"type":"text","text":"3 results: Refund Policy 2026.pdf (p.4), Returns FAQ, EU Consumer Terms"}],"structuredContent":{"results":[{"docId":"d_88","page":4,"score":0.91}]},"truncated":false,"durationMs":760}

event: message.started
id: 4
data: {"v":"1.0","type":"message.started","seq":4,"runId":"run_7Q2","conversationId":"conv_91A","ts":"2026-12-19T11:58:01.300Z","messageId":"msg_a1","role":"assistant","format":"markdown"}

event: message.delta
id: 5
data: {"v":"1.0","type":"message.delta","seq":5,"runId":"run_7Q2","conversationId":"conv_91A","ts":"2026-12-19T11:58:01.350Z","messageId":"msg_a1","delta":"EU customers can return goods within "}

event: message.delta
id: 6
data: {"v":"1.0","type":"message.delta","seq":6,"runId":"run_7Q2","conversationId":"conv_91A","ts":"2026-12-19T11:58:01.410Z","messageId":"msg_a1","delta":"**30 days** of delivery for a full refund [1]."}

event: message.completed
id: 7
data: {"v":"1.0","type":"message.completed","seq":7,"runId":"run_7Q2","conversationId":"conv_91A","ts":"2026-12-19T11:58:01.900Z","messageId":"msg_a1","finishReason":"stop"}

event: references.added
id: 8
data: {"v":"1.0","type":"references.added","seq":8,"runId":"run_7Q2","conversationId":"conv_91A","ts":"2026-12-19T11:58:01.920Z","messageId":"msg_a1","references":[{"id":"ref_1","index":1,"kind":"document","title":"Refund Policy 2026.pdf","url":"https://app.example.com/docs/d_88?page=4","snippet":"Customers in the EU may return goods within 30 days of delivery…","location":{"page":4},"score":0.91,"sourceId":"kb_policies","toolCallId":"tc_1","cited":true}]}

event: conversation.updated
id: 9
data: {"v":"1.0","type":"conversation.updated","seq":9,"runId":"run_7Q2","conversationId":"conv_91A","ts":"2026-12-19T11:58:02.300Z","changes":{"title":"EU refund policy","titleSource":"generated"}}

event: suggestions
id: 10
data: {"v":"1.0","type":"suggestions","seq":10,"runId":"run_7Q2","conversationId":"conv_91A","ts":"2026-12-19T11:58:02.310Z","messageId":"msg_a1","items":["Does this apply to sale items?","How are refunds paid out?"]}

event: run.completed
id: 11
data: {"v":"1.0","type":"run.completed","seq":11,"runId":"run_7Q2","conversationId":"conv_91A","ts":"2026-12-19T11:58:02.320Z","finishReason":"stop","usage":{"modelId":"gpt-4o","inputTokens":3120,"outputTokens":58,"totalTokens":3178,"toolCalls":1,"durationMs":2310},"checkpointId":"cp_7Q2_end"}

```

---

## Appendix B. Consent Flow Example

**Run 1** — the model wants to create a ticket; the tool's mode is `ask`.

```
event: run.started
id: 1
data: {"v":"1.0","type":"run.started","seq":1,"runId":"run_A","conversationId":"conv_91A","ts":"2026-12-19T12:05:00.000Z","userMessageId":"msg_u2","modelId":"gpt-4o"}

event: tool.approval_required
id: 2
data: {"v":"1.0","type":"tool.approval_required","seq":2,"runId":"run_A","conversationId":"conv_91A","ts":"2026-12-19T12:05:01.200Z","approvalId":"apr_31","toolCallId":"tc_9","server":{"id":"srv_crm","name":"CRM"},"tool":"create_ticket","title":"Create support ticket","description":"Creates a ticket in the CRM.","args":{"customerId":"C-102","subject":"Refund request","priority":"high","apiKey":"[REDACTED]"},"redactedPaths":["/apiKey"],"hints":{"readOnlyHint":false,"destructiveHint":false},"reason":"policy_ask","allowedScopes":["once","conversation","always"],"expiresAt":"2026-12-20T12:05:01.200Z"}

event: checkpoint.saved
id: 3
data: {"v":"1.0","type":"checkpoint.saved","seq":3,"runId":"run_A","conversationId":"conv_91A","ts":"2026-12-19T12:05:01.250Z","checkpointId":"cp_A1"}

event: run.completed
id: 4
data: {"v":"1.0","type":"run.completed","seq":4,"runId":"run_A","conversationId":"conv_91A","ts":"2026-12-19T12:05:01.260Z","finishReason":"awaiting_approval","pendingApprovalIds":["apr_31"],"checkpointId":"cp_A1"}

```

**Decision:**

```
POST /v1/runs/run_A/approvals
{"decisions":[{"approvalId":"apr_31","decision":"approve","scope":"once"}]}
```

**Run 2** — resumes from the checkpoint.

```
event: run.started
id: 1
data: {"v":"1.0","type":"run.started","seq":1,"runId":"run_B","conversationId":"conv_91A","ts":"2026-12-19T12:05:20.000Z","userMessageId":"msg_u2","modelId":"gpt-4o","parentRunId":"run_A","checkpointId":"cp_A1"}

event: tool.approval_resolved
id: 2
data: {"v":"1.0","type":"tool.approval_resolved","seq":2,"runId":"run_B","conversationId":"conv_91A","ts":"2026-12-19T12:05:20.010Z","approvalId":"apr_31","toolCallId":"tc_9","decision":"approved","scope":"once","decidedBy":"user_42"}

event: tool.started
id: 3
data: {"v":"1.0","type":"tool.started","seq":3,"runId":"run_B","conversationId":"conv_91A","ts":"2026-12-19T12:05:20.020Z","toolCallId":"tc_9","server":{"id":"srv_crm","name":"CRM"},"tool":"create_ticket","args":{"customerId":"C-102","subject":"Refund request","priority":"high","apiKey":"[REDACTED]"},"redactedPaths":["/apiKey"],"permission":"ask","approvalId":"apr_31"}

event: tool.completed
id: 4
data: {"v":"1.0","type":"tool.completed","seq":4,"runId":"run_B","conversationId":"conv_91A","ts":"2026-12-19T12:05:21.100Z","toolCallId":"tc_9","status":"success","isError":false,"content":[{"type":"text","text":"Ticket T-5531 created."},{"type":"resource_link","uri":"crm://tickets/T-5531","name":"T-5531","title":"Refund request"}],"truncated":false,"durationMs":1080}

event: message.started
id: 5
data: {"v":"1.0","type":"message.started","seq":5,"runId":"run_B","conversationId":"conv_91A","ts":"2026-12-19T12:05:21.200Z","messageId":"msg_a2","role":"assistant"}

event: message.delta
id: 6
data: {"v":"1.0","type":"message.delta","seq":6,"runId":"run_B","conversationId":"conv_91A","ts":"2026-12-19T12:05:21.250Z","messageId":"msg_a2","delta":"I created ticket **T-5531** for the refund request."}

event: message.completed
id: 7
data: {"v":"1.0","type":"message.completed","seq":7,"runId":"run_B","conversationId":"conv_91A","ts":"2026-12-19T12:05:21.600Z","messageId":"msg_a2","finishReason":"stop"}

event: run.completed
id: 8
data: {"v":"1.0","type":"run.completed","seq":8,"runId":"run_B","conversationId":"conv_91A","ts":"2026-12-19T12:05:21.610Z","finishReason":"stop"}

```

**Cancellation variant** — the User presses Stop while a tool is running:

```
event: tool.completed
id: 9
data: {"v":"1.0","type":"tool.completed","seq":9,"runId":"run_C","conversationId":"conv_91A","ts":"2026-12-19T12:09:03.000Z","toolCallId":"tc_12","status":"cancelled","mayHavePartiallyRun":true,"durationMs":2400}

event: run.completed
id: 10
data: {"v":"1.0","type":"run.completed","seq":10,"runId":"run_C","conversationId":"conv_91A","ts":"2026-12-19T12:09:03.010Z","finishReason":"cancelled","checkpointId":"cp_C9"}

```

---

## Appendix C. Change Log

| Version | Date | Changes |
|---|---|---|
| 1.0.0-draft.1 | 2026-12-19 | Initial working draft. Added OpenAPI document; tool permission endpoints addressed by `{serverId}/tools/{toolName}`; added §9.5.6 listing approvals; added `continue` capability. |
| 1.0.0-draft.2 | 2026-12-19 | OpenAPI made self-contained (event schemas copied in from the event schema document); events restructured as envelope + own fields for code generators; schema defaults moved to descriptions; `GET /runs/{runId}/events` gains a JSON form and `?after=`; 500 responses on every operation. No wire-format changes. |
| 1.0.0-draft.4 | 2026-12-19 | Added §8.6 Context and Retrieval (`GET /v1/knowledge-bases`, `options.retrieval`, `options.context`) and §9.6 Tool Selection (`options.tools`); `options.knowledgeBaseIds` replaced by `options.retrieval.knowledgeBaseIds`; `Reference.contextId` and `Message.context` added; error codes `knowledge_base_not_available` and `context_too_large`; span attribute `chp.run.tools`. |
| 1.0.0-draft.3 | 2026-12-19 | Added §8.5 Models and `GET /v1/models`; send-message takes `options.modelId` (replaces `options.model`); `run.started` requires `modelId`; `usage.model` renamed `usage.modelId`; `Run.modelId` and `Conversation.modelId`; error code `model_not_available`. |

---

## Normative References

- **[RFC 2119]** Key words for use in RFCs to Indicate Requirement Levels.
- **[RFC 8174]** Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words.
- **[RFC 3339]** Date and Time on the Internet: Timestamps.
- **[RFC 6901]** JavaScript Object Notation (JSON) Pointer.
- **[RFC 8785]** JSON Canonicalization Scheme (JCS).
- **[RFC 9457]** Problem Details for HTTP APIs.
- **[WHATWG HTML]** Server-sent events.
- **[MCP]** Model Context Protocol Specification, including Authorization.
- **[JSON Schema 2020-12]** JSON Schema: A Media Type for Describing JSON Documents.

## Informative References

- **[W3C Trace Context]** Trace Context.
- **[OTel GenAI]** OpenTelemetry Semantic Conventions for Generative AI Systems.
- **[OAuth 2.1]** The OAuth 2.1 Authorization Framework (draft).