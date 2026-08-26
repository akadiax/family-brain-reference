
# Family Brain Reference — Optional Upgrades

The core harness does not require these. Add them only when the household has a demonstrated need.

## Secret management

Move bot tokens, OAuth credentials and model keys from local protected configuration into a dedicated secret manager supported by the deployment, such as Hermes’s external secret-store support. Add rotation, access review and audit appropriate to the household.

## Backup and restore

Back up the chosen Family Brain Store and periodically test restoration. Important Drive assets follow the household’s broader Google account recovery and export plan. Backup is not useful until a restore has been exercised.

## Standby continuity

Replicate the Family Brain Store to a second trusted host. Keep automatic write failover disabled unless the deployment has explicit fencing and one-writer guarantees.

## Monitoring

Add bounded alerts for:

- Telegram gateway unavailable;
- Gmail worker repeatedly failing;
- OAuth refresh failure;
- Family Brain Store read/write failure;
- Calendar or Drive read-back mismatch;
- scheduled reminders not firing.

Remain silent when healthy.

## Local models or GPU processing

Use local language, vision or transcription models when privacy, latency or cost justify the operational burden. Keep the same tool, approval and verification contract.

## Alternative messaging

Hermes supports other messaging platforms. Change the family interface only when the household has a real preference and the replacement supports private groups, attachments, allowlists, reminders and verified delivery.
