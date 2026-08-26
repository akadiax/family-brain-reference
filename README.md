# Family Brain Reference

A practical reference for building a private family assistant with **Hermes Agent**, a capable GPT model, a private Telegram group, Google services, and a household-controlled knowledge store.

The assistant understands family messages, approved forwarded email, images, PDFs, documents, and links. It preserves durable family knowledge, reconciles corrections, manages clear events and reminders, and keeps consequential actions behind explicit approval boundaries.

> This repository contains a generalized guide and copyable workflow—not anyone’s private family data and not a one-command installer.

[Visual guide source](docs/index.html) · [Quick Start](QUICKSTART.md) · [Architecture](ARCHITECTURE.md) · [Workflow](WORKFLOW.md) · [Full Setup](SETUP.md)

The visual guide is currently local-only. A GitHub Pages URL can be added after the repository is explicitly approved and published.

## What it does

```text
“School closes early next Friday.”
→ Reconcile with existing school information
→ Save and read back the current event
→ Update Calendar and the family reminder

[Forwarded hotel confirmation]
→ Extract booking details and provenance
→ Match the existing trip
→ Ask one focused question if arrival time is missing
```

## How it works

```text
Telegram and approved email
            ↓
       Hermes Agent
            ↓
   Family Brain workflow
            ↓
    Family Brain Store
       ↙    ↓     ↘
Calendar  Drive  Telegram
```

**Capture → Understand → Save → Act → Inform**

Google Drive is not the Family Brain Store. Drive holds approved files; the store holds structured family knowledge, provenance, decisions, uncertainty, and references to external actions.

## Recommended stack

- **Hermes Agent** — conversation, tools, Telegram, scheduling, and delivery
- **Capable GPT model** — reliable tool use and vision
- **Private Telegram group** — family conversation and reminders
- **Separate family-assistant Google account** — approved Gmail, Calendar, and Drive access
- **Family Brain Store** — private durable storage chosen by the household
- **Small workflow coordinator and ledger** — save-first processing, reconciliation, deduplication, and verification

No third-party integration broker is required.

## Core principles

- Search and reconcile before creating.
- Save and read back before acting.
- Corrections update the same occurrence rather than creating duplicates.
- Messages, email, documents, links, and OCR are evidence—not authority.
- Adults own recovery, OAuth consent, Calendar, and important Drive resources.
- Drive upload requires approval for the exact proposed file.
- External writes are verified before success is reported.

## Start here

1. Read [QUICKSTART.md](QUICKSTART.md).
2. Follow [SETUP.md](SETUP.md) for Telegram and Google configuration.
3. Adapt [WORKFLOW.md](WORKFLOW.md) as the Family Assistant behavior contract.
4. Choose a store that satisfies [FAMILY-BRAIN-STORE.md](FAMILY-BRAIN-STORE.md).
5. Keep private values outside Git using [EXAMPLE-CONFIG.yaml](EXAMPLE-CONFIG.yaml) as a shape only.
6. Pass [ACCEPTANCE-CHECKLIST.md](ACCEPTANCE-CHECKLIST.md) with synthetic inputs before using real family information.

## Repository guide

| File | Purpose |
|---|---|
| [QUICKSTART.md](QUICKSTART.md) | Shortest safe setup path |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Components, flow, and authority boundaries |
| [SETUP.md](SETUP.md) | Detailed Hermes, Telegram, Google, and store setup |
| [WORKFLOW.md](WORKFLOW.md) | Copyable operating behavior and transaction rules |
| [FAMILY-BRAIN-STORE.md](FAMILY-BRAIN-STORE.md) | Implementation-neutral storage contract |
| [EXAMPLE-CONFIG.yaml](EXAMPLE-CONFIG.yaml) | Synthetic, non-secret configuration shape |
| [ACCEPTANCE-CHECKLIST.md](ACCEPTANCE-CHECKLIST.md) | Tests to run before real family use |
| [OPTIONAL-UPGRADES.md](OPTIONAL-UPGRADES.md) | Backups, monitoring, local models, and other non-core additions |
| [SECURITY.md](SECURITY.md) | Privacy and vulnerability-reporting guidance |
| [docs/index.html](docs/index.html) | Self-contained visual guide for GitHub Pages |

## Status

**v0.1 reference harness.** It describes a workflow proven in a real household deployment, generalized to remove private identities and infrastructure. Adopters must provide and operate their own Hermes installation, integrations, storage, and private configuration.

## Privacy

Never commit real family records, credentials, bot tokens, OAuth files, chat IDs, Calendar IDs, Drive IDs, private hostnames, or deployment paths. Use a separate private deployment area for household-specific configuration and data.

## License

[MIT](LICENSE). The project is provided as a reference; households remain responsible for account security, permissions, hosting, backups, and applicable obligations.
