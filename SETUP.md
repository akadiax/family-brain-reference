
# Family Brain Reference — Setup

## 1. Install and configure Hermes

Follow the current official Hermes documentation: <https://hermes-agent.nousresearch.com/docs>.

Typical setup:

```bash
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
hermes setup
hermes doctor
```

Choose a current strong GPT model that supports reliable tool calls and image input. Use medium reasoning as a practical default for family work involving dates, documents and external actions.

Enable the Hermes capabilities needed by the Family Assistant:

- Telegram gateway;
- file/document tools;
- vision;
- web access for user-provided links when needed;
- scheduler/cron;
- skills, including Google Workspace.

Tool availability is checked with:

```bash
hermes tools list
hermes skills list
```

## 2. Create the Telegram family group

1. Create a Telegram bot through the official `@BotFather` account.
2. Create one private family group.
3. Add the participating adults and the bot.
4. Configure the bot through:

```bash
hermes gateway setup
```

5. Allowlist only the intended family users and group.
6. If the bot must understand normal group conversation, disable BotFather group privacy for this dedicated group or make the bot a group administrator with only the required permissions.
7. If privacy mode changes, remove and re-add the bot so Telegram applies the new setting.
8. Start and verify the gateway.

The bot token and numeric user/chat IDs are private configuration. Never place them in the Family Brain Store or documentation.

## 3. Create a separate family-assistant Google account

Create a dedicated Google account used only for the Family Assistant. Choose a unique address; examples in this harness use `family-assistant@example.com`, which is a placeholder and not a Google account.

Adults must control:

- recovery email and phone;
- two-factor authentication;
- recovery codes;
- OAuth consent;
- periodic permission review.

Do not use the account for ordinary personal mail, shopping, browsing or unrelated services.

## 4. Create the Family Calendar

1. An adult creates and owns a dedicated Calendar, such as **Our Family**.
2. Set the household’s real IANA timezone.
3. Share it with other participating adults.
4. Share it with the family-assistant Google account at the minimum permission needed to create and update family events.
5. Record its Calendar ID in private configuration.

Children do not need Google accounts merely to be represented in family events.

## 5. Create the Family Drive folder

1. An adult creates and owns a top-level folder such as **Family**.
2. Optionally add retrieval-oriented children such as School, Travel, Health, Household, Documents and Purchases.
3. Share the intended root or selected child folders with other adults.
4. Share only the required folder scope with the family-assistant account.
5. Record the exact root folder ID in private configuration.

The assistant account should not be the sole owner of irreplaceable family files.

## 6. Configure forwarded email

Family members forward relevant messages to the dedicated assistant Gmail account.

Configure an explicit allowlist of approved top-level sender addresses. The worker must begin with a Gmail query that combines:

- `is:unread`; and
- every approved `from:` address.

Do not first retrieve every unread message and filter later; snippets and metadata may already disclose unrelated mail.

The email worker should run silently on a modest schedule such as hourly. A content-level ambiguity is accepted into the Family Brain Store and summarized or routed for a family decision; it is not silently discarded merely because no Calendar action is appropriate.

## 7. Configure Google Cloud and OAuth

Create a dedicated Google Cloud project with a generic name. Enable only:

- Gmail API;
- Google Calendar API;
- Google Drive API.

Create OAuth 2.0 Desktop application credentials and authorize the separate family-assistant Google account.

Recommended scopes:

```text
https://www.googleapis.com/auth/gmail.modify
https://www.googleapis.com/auth/calendar.events
https://www.googleapis.com/auth/drive.file
https://www.googleapis.com/auth/drive.metadata.readonly
```

Application restrictions:

- `gmail.modify` is used only to remove `UNREAD` from one exact successfully processed message.
- Calendar operations target only the configured Family Calendar.
- Drive operations target only the approved Family folder/files.
- No scope is broadened automatically after a failure.
- Outbound email, attendees, invitations, sharing changes and ambiguous writes remain approval-gated.

## 8. Connect Google to Hermes

Use Hermes’s official Google Workspace skill. Ask Hermes to set up Google Workspace, or follow:

<https://hermes-agent.nousresearch.com/docs/user-guide/skills/google-workspace>

The supported integration:

- uses OAuth 2.0 with refresh;
- prefers the Google Workspace CLI (`gws`) when available;
- falls back to Google’s Python client libraries.

Verify the authenticated account, exact granted scopes, configured Calendar ID and configured Drive root before enabling real writes.

No third-party integration broker is needed for the reference setup.

## 9. Configure the Family Brain Store

Choose a private storage implementation satisfying `FAMILY-BRAIN-STORE.md`. Configure its location or endpoint privately.

Create only the household members and domains actually needed. A simple starting structure is:

```text
family-brain/
├── family/
├── school/
├── travel/
├── health/
├── documents/
├── household/
├── purchases/
├── lists/
└── sources/email/
```

## 10. Configure the Family Assistant behavior

Apply `WORKFLOW.md` as the assistant’s project instructions or reusable Hermes skill. Keep family-chat output short, natural and free of technical IDs or operational recaps.

## 11. Run synthetic acceptance

Complete `ACCEPTANCE-CHECKLIST.md` with fictional people, senders, documents and events before connecting real family content.
