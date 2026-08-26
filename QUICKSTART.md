# Quick Start

This is the shortest safe route from the public reference to a private household deployment.

## 1. Prepare a private host

Use a reliable Linux environment the household controls or trusts. The harness does not require a specific computer, cloud provider, or high-availability setup.

## 2. Install Hermes

Follow the current [Hermes Agent documentation](https://hermes-agent.nousresearch.com/docs), then run:

```bash
hermes setup
hermes doctor
```

Choose a current capable GPT model with reliable tool use and vision. Enable Telegram, files/documents, vision, web access for user-provided links, scheduling, and skills.

## 3. Create the family chat

Create a Telegram bot and one private family group. Add only intended family members, allowlist the exact users and group in Hermes, and bind family-specific behavior only to that group.

Keep the bot token and numeric IDs in private configuration.

## 4. Create a separate Google assistant account

Use a dedicated account for family-assistant operations. Adults retain recovery, 2FA, OAuth consent, and periodic permission review.

An adult—not the assistant account—should own the Family Calendar and important Drive folder, then share only the access required.

## 5. Configure Google OAuth

Enable only Gmail, Calendar, and Drive APIs. Start with the bounded scopes documented in [SETUP.md](SETUP.md). Use Hermes’s official Google Workspace path; no third-party integration broker is required.

## 6. Choose the Family Brain Store

Use private durable storage that can search, write, read back, preserve provenance, and update an existing real-world occurrence without duplication. See [FAMILY-BRAIN-STORE.md](FAMILY-BRAIN-STORE.md).

Google Drive is not this store.

## 7. Apply the workflow

Adapt [WORKFLOW.md](WORKFLOW.md) as the project instructions or reusable skill for the family-facing Hermes assistant.

The required loop is:

```text
gather → reconcile → save → read back → act → verify → inform
```

## 8. Add email automation only when ready

Begin with Telegram. Add the scheduled Gmail worker after interactive capture works. The worker should query only unread mail from approved top-level senders, handle attachments within bounded limits, and remain silent when empty.

## 9. Test with synthetic data

Complete [ACCEPTANCE-CHECKLIST.md](ACCEPTANCE-CHECKLIST.md) using fictional people, events, email, and documents. Do not connect real family information until storage, reconciliation, approval, and verification tests pass.

## 10. Keep the deployment private

The public repository is the reference. Store household configuration, credentials, OAuth files, processing state, and family records outside the public repository.
