# Tawwaq

**A platform that takes a real-estate project in Saudi Arabia from a first request to a file that is ready for financing.**

| | |
|---|---|
| **Company** | ZAT |
| **My role** | Software engineer on a team |
| **Period** | November to December 2026 |
| **My contribution** | 30 merged pull requests across the API, the admin and the website |
| **Done by others on the team** | Overall architecture, the later stages of the journey, and the UI design |
| **Stack** | TypeScript, NestJS 11, Next.js 15, React 19, PostgreSQL 17, Redis, Docker |

<sub>The source code belongs to ZAT and is private. This page covers only my part, in general terms, with no client data or internal details.</sub>

## The problem

A landowner or developer who wants financing needs a complete file: documents, studies, approvals and decisions. If something is missing, the request stalls.

Tawwaq guides the client through each stage on the website, while the team reviews, decides and follows up from an admin panel. Every important step is recorded.

## How it works

The client works from the website, and the team works from the admin. The highlighted steps are the ones I worked on.

```mermaid
flowchart TD
    A[Client opens a request<br>for a land or a project] --> B[Team screens the request]
    B --> C{Suitable?}
    C -- no --> X[Closed with a reason]
    C -- yes --> D[Client and team<br>collect the documents]
    C -. decision needs a second look .-> U[Manager undoes it<br>with a reason]
    U -.-> B
    D --> E[Pending documents page<br>shows what is missing]
    E --> F[Team reviews<br>each document]
    F -- needs a fix --> D
    F -- complete --> G[File ready<br>for financing]

    classDef mine fill:#1f6feb,stroke:#58a6ff,color:#ffffff
    class U,D,E mine
```

Around every step, the same things happen in the background:

```mermaid
flowchart LR
    S[Any step in the journey] --> L[Activity log<br>in clear words]
    S --> N{Should the client<br>get a message?}
    N -- yes --> W[Message sent]
    N -- no --> K[Skipped,<br>and the reason is recorded]
    S --> T[Analytics event<br>checked against one plan]
    W --> R[Client page<br>all messages and replies]

    classDef mine fill:#1f6feb,stroke:#58a6ff,color:#ffffff
    class L,N,K,T,R mine
```

<sub>Blue: parts I worked on. This is a simplified view, and the detailed stages belong to the company.</sub>

## How the team works: AI-first engineering

The team worked AI-first on this project. Claude Code wrote the code, and the engineer was responsible for everything around it.

```mermaid
flowchart LR
    A[Understand<br>the issue] --> B[Decide the rules<br>and the edge cases]
    B --> C[Direct the AI<br>to write the change]
    C --> D[Review the result<br>and its tests]
    D -- not right --> B
    D -- right --> E[Pull request<br>reviewed by the tech lead]
    E --> F[Merged]
```

My work was the thinking and the judgement: what the system should do, what could go wrong, and whether the result was good enough to merge.

## The problems I worked on

| The problem | The solution |
|---|---|
| A decision made by mistake had no clean way back | A manager can undo it with a reason, only while nothing later depends on it |
| Missing documents were spread across many files | One page lists them all, and the menu shows the count |
| A client with several files had messages in several places | One conversation view for all of them, with replies |
| Activity records were hard for staff to read | Each entry became a sentence with a name and an action |
| Checking the client journey meant creating a real request | A temporary preview link shows the draft and saves nothing |
| Clients often send a document by WhatsApp | Staff can add it to the file themselves, and it goes through the same review |
| Analytics events could be missing or wrong without anyone noticing | Every event follows one typed plan, so a mistake shows up before release |
| Two people could act on one document at the same moment | The database accepts a change only if the document is still in the expected state |

I also tested the later stages of the journey from start to finish.

## Three decisions worth explaining

**1. Two people act in the same second.** A team member cancels a document request while the client is uploading that document. Hiding a button does not help, because both requests are already on their way. The database now accepts a change only if the document is still in the expected state.
*The cost:* the interface has to explain a new kind of refusal.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as System
    participant T as Team member
    T->>S: Cancel this document request
    C->>S: Upload the document
    Note over S: Both arrive in the same second
    S->>S: Upload arrives first and is saved
    S-->>C: Document received
    S->>S: Is the document still only requested? No
    S-->>T: Not cancelled, the client has just uploaded it
```

**2. Editing something the client has already seen.** Files with history are never deleted here. So a visible note is hidden with a reason, the team keeps the original, and the log shows who changed what.
*The cost:* older notes had to be linked to the messages they came from.

**3. One door for outgoing messages.** A suspended client should not hear about their file. Adding that check in every place that sends a message would miss one sooner or later. All file messages now pass through one point that checks the account first and records what was skipped.
*The cost:* every part of the system that sends messages had to use it.

## How it is built

- One repository holds the API, the website, the admin and the shared packages
- The API is split into modules, and each one owns its own data
- The website and the admin use a client generated from the API contract, so they stay in step
- Messages and analytics are sent by a background worker that retries
- Formatting, types, tests and a security audit run on every pull request
- The API tests run on a real PostgreSQL database, not a stand-in

---

[← All projects](../../README.md)
