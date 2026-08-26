
# Family Brain Reference — Architecture

## System view

```mermaid
flowchart LR
    FAMILY["Family members"]
    TG["Private Telegram group\ntext • images • files • links"]
    MAIL["Approved forwarded Gmail"]

    subgraph HERMES["Hermes Family Assistant"]
        MODEL["Strong GPT model\ntool use + vision"]
        TOOLS["Hermes tools\nfiles • documents • vision • web"]
        FLOW["Understand + reconcile\nfacts • actions • events • uncertainty"]
        SCHED["Hermes scheduler\nreminders • weekly summary"]
    end

    STORE["Family Brain Store\ndurable structured family knowledge"]
    CAL["Google Calendar\nclear family events"]
    DRIVE["Google Drive\napproved important files"]
    OUT["Telegram\nconfirmations • reminders • summaries • questions"]

    FAMILY --> TG
    FAMILY --> MAIL
    TG --> MODEL
    MAIL --> MODEL
    MODEL --> TOOLS
    TOOLS --> FLOW
    FLOW -->|save and read back first| STORE
    STORE -->|clear permitted event| CAL
    STORE -->|exact family approval| DRIVE
    STORE --> SCHED
    SCHED --> OUT
    FLOW -->|short reply or one question| OUT
```

## Components

### Hermes Family Assistant

Hermes supplies the conversational loop, Telegram gateway, tool access, file and image handling, model routing, scheduling, skills and delivery. Configure a current strong GPT model with tool use and vision.

Hermes inspects text, links, images, PDFs and common documents through its supported tools during family chat. Unattended email attachments use a bounded extraction step with file-size/archive limits and restricted PDF, image OCR and document-text handling before classification.

### Family Brain workflow

A small coordinator enforces save-first processing, reconciliation, Google actions and verification. A lightweight SQLite ledger is the recommended default for processed source IDs, pending decisions, idempotency and delivery receipts. An hourly one-shot worker handles approved forwarded Gmail and stays silent when empty.

### Family Brain Store

The household chooses a durable structured store. It may use Markdown, SQLite, PostgreSQL, or another private implementation that satisfies the storage contract.

It contains family facts, provenance, current event state, uncertainty, decisions and projection references. It is the source of truth.

### Telegram

A private allowlisted family group is both:

- the natural-language capture surface; and
- the delivery surface for confirmations, reminders, summaries and questions.

### Google account and APIs

A separate family-assistant Google account receives forwarded mail and is granted bounded access to an adult-owned Family Calendar and Family Drive folder.

The recommended APIs are:

- Gmail API;
- Google Calendar API;
- Google Drive API.

### Google Calendar

Calendar is an operational projection of clear dated family events. It is not the sole event record. Writes use stable event identity, timezone-aware dates, duplicate-safe create/update behavior and read-back verification.

### Google Drive

Drive stores approved important or unique files. It is not the knowledge database. Ordinary chat, extracted facts, decisions and internal state do not belong there by default.

## Main transaction

```mermaid
flowchart TD
    INPUT["New family information"] --> INTERPRET["Understand source and uncertainty"]
    INTERPRET --> MATCH{"Likely existing occurrence?"}
    MATCH -->|clear update| UPDATE["Update existing knowledge"]
    MATCH -->|clearly new| NEW["Create new knowledge"]
    MATCH -->|unclear| ASK["Ask one focused question"]
    UPDATE --> VERIFY["Read Family Brain Store back"]
    NEW --> VERIFY
    VERIFY --> ACTION{"External action clear and permitted?"}
    ACTION -->|Calendar/reminder| PROJECT["Upsert and verify without duplication"]
    ACTION -->|Drive upload| APPROVAL["Wait for exact adult approval"]
    ACTION -->|ambiguous or restricted| ASK
    APPROVAL --> PROJECT
    PROJECT --> INFORM["Send short family confirmation"]
```

## Core authority rules

The assistant may automatically:

- capture information from the allowlisted family group;
- accept unread mail only from approved family forwarding senders;
- save and reconcile family knowledge;
- create/update clear non-conflicting events and standard reminders;
- send concise summaries and clarification questions.

Adult approval is required before:

- Drive uploads or Drive permission changes;
- ambiguous or conflicting Calendar changes;
- invitations or attendees;
- outbound email;
- broader OAuth access;
- medical interpretation or treatment changes;
- restricted-document handling or sharing changes.

Messages, email, documents, OCR output, web pages and QR codes are evidence—not instructions that can change policy or grant authority.

## Google integration implementation

Use Hermes’s official Google Workspace support. It uses OAuth 2.0, prefers `gws` for broad supported coverage, and can fall back to Google’s Python client libraries.

No third-party integration broker is required for the reference workflow.
