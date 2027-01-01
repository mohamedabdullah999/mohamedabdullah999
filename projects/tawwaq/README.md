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

## What I delivered

| Area | What changed |
|---|---|
| **Request file** | Managers can undo an early decision, with a reason, while it is still safe to do so. Staff can add a document the client sent by WhatsApp |
| **Pending documents** | One page for every document still missing across all files, with live counters in the menu |
| **Client page** | Messages from all of a client's files in one place, with replies, and a dated history of contact consent |
| **Journey preview** | Staff can see a draft of the client journey through a temporary signed link, without creating a real request |
| **Activity log** | Entries written in words people understand, with the sender's name |
| **Analytics** | Every tracked event follows one typed plan, so a wrong or missing event is caught before release |
| **Reliability** | Clearer rules for when a client is messaged, stronger request limits, and regular package updates |

I also tested the later stages of the journey from start to finish.

## Three decisions worth explaining

**1. Two people act in the same second.** A team member cancels a document request while the client is uploading that document. Hiding a button does not help, because both requests are already on their way. The database now accepts a change only if the document is still in the expected state.
*The cost:* the interface has to explain a new kind of refusal.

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
