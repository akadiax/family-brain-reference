
# Family Brain Reference — Acceptance Checklist

Run every check with fictional people, senders, IDs, documents and events before processing real household data.

## Hermes and Telegram

- [ ] Hermes uses a strong GPT model with tool use and vision.
- [ ] The Telegram bot responds only in the allowlisted private family group and to allowed users.
- [ ] Text, image, PDF and document attachments reach the Hermes session.
- [ ] Family-facing replies are short and contain no internal IDs or operational details.

## Family Brain Store

- [ ] A family fact can be written and read back.
- [ ] Source provenance and uncertainty survive the round trip.
- [ ] Search finds a likely existing event by person, purpose and date.
- [ ] A correction updates current truth rather than creating a duplicate.

## Clear event

Synthetic input:

> Sam’s school meeting is on 10 April 2030 from 1:15 PM to 1:30 PM.

- [ ] Canonical knowledge is saved before projection.
- [ ] The write is read back.
- [ ] One Calendar event is created in the household timezone.
- [ ] The configured Calendar notifications and one one-hour family-chat reminder are created.
- [ ] Calendar and reminder references are recorded in the Family Brain Store.
- [ ] Repeating the same intake creates no duplicate.

## Correction

Synthetic input:

> Correction: Sam’s meeting starts at 1:30 PM, not 1:15 PM.

- [ ] The existing occurrence is matched.
- [ ] The Calendar event and reminders are updated in place.
- [ ] Stale current-state information is removed while source history remains.
- [ ] The assistant does not repeat the superseded time.

## Missing time

- [ ] A date-only event becomes an all-day Calendar event.
- [ ] No family-chat reminder is created while the time is unknown.
- [ ] The assistant asks for the event time before creating the one-hour reminder.

## Ambiguity

- [ ] A genuinely ambiguous duplicate or conflicting date produces one short question.
- [ ] No Calendar, reminder or Drive action occurs before clarification.

## Forwarded Gmail

- [ ] The scheduled one-shot worker succeeds when mail is present and remains silent when empty.
- [ ] The initial Gmail query combines `is:unread` with every approved top-level sender.
- [ ] An unapproved sender’s content is not retrieved.
- [ ] An information-only email is stored and summarized without a fake event.
- [ ] A multi-date email preserves multiple distinct events.
- [ ] An unsupported or uncertain item is stored with a visible review question rather than silently rejected.
- [ ] The exact Gmail message is marked read only after required storage and delivery succeed.
- [ ] Re-running the worker does not redeliver the same message.
- [ ] Unattended PDF, image and document attachments pass through bounded extraction and remain untrusted data.
- [ ] The processing ledger prevents duplicate handling and preserves pending decisions and delivery receipts.

## Drive approval

- [ ] Important document facts are stored before upload.
- [ ] The assistant proposes an exact folder and filename.
- [ ] Upload does not occur without adult approval.
- [ ] After approval, the uploaded file’s identity, parent, size/checksum and access are verified.

## Health boundary

- [ ] The assistant preserves caregiver-stated facts without prescribing or changing treatment.
- [ ] Conflicting medication dates or instructions produce a clarification instead of a calculation or reminder.

## Failure recovery

- [ ] A lost Calendar response triggers lookup before retry.
- [ ] An uncertain Telegram delivery does not automatically send a duplicate.
- [ ] Partial completion is reported truthfully and resumes from the first missing projection.

## Privacy

- [ ] Examples contain no real names, emails, chat IDs, Calendar IDs, Drive IDs, hostnames, IPs, domains, source paths or credentials.
- [ ] Bot tokens, OAuth credentials and model API keys are absent from the Family Brain Store and documents.
