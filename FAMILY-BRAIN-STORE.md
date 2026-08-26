
# Family Brain Reference — Family Brain Store

## Purpose

The Family Brain Store is the household’s durable structured source of truth. It is not Google Drive, Telegram, Gmail, Calendar, an LLM session or a temporary attachment cache.

The household may implement it using structured Markdown, SQLite, PostgreSQL, or another private store.

## Required behavior

The store must support:

1. Durable create, read and update operations.
2. Exact or semantically verified read-back after writes.
3. Stable record and event identity.
4. Search for likely existing people, events and entities.
5. Correction without creating duplicate current truth.
6. Source provenance and uncertainty.
7. References to Calendar events, reminders and approved Drive files.
8. Human-readable export or inspection.
9. Household-controlled access.

## Minimum record shape

```yaml
record_id: event:child-1:school-meeting:2030-04-10
kind: event
status: active
person: child-1
domain: school
title: School meeting
date: 2030-04-10
start_time: "13:15"
end_time: "13:30"
timezone: Europe/London
source:
  channel: telegram
  source_id: synthetic-message-001
  summary: Adult confirmed the school meeting time.
uncertainty: []
projections:
  calendar_event_id: synthetic-calendar-event
  reminder_ids:
    - synthetic-day-reminder
    - synthetic-hour-reminder
updated_at: 2030-04-01T10:00:00Z
```

The example is entirely synthetic.

## Suggested organization

```text
family-brain/
├── family/
├── school/<person>/
├── travel/<trip>/
├── health/<person>/
├── documents/<person-or-household>/
├── household/
├── purchases/<year>/
├── lists/
├── memories/<year>/
├── emergency/
└── sources/email/<year-month>/
```

Travel should normally use one folder or entity per trip so itinerary, bookings, actions, notes and sources remain together.

## Canon versus projections

**Canonical knowledge:** facts, provenance, current state, uncertainty, decisions and projection references.

**Projections:** Google Calendar events, Telegram reminders/summaries and approved Drive files.

If a projection is missing or stale, repair it from the Family Brain Store. Do not reconstruct family truth from a reminder title or Calendar row alone.

## Implementation examples

### Structured Markdown

Good for transparent, portable, human-readable family knowledge. Add a bounded API or library that prevents arbitrary path writes and verifies exact read-back.

### SQLite

Good for a simple single-host deployment needing transactions, search and unique constraints without running a database server.

### PostgreSQL

Useful when the household already operates it or needs concurrent clients. Usually unnecessary for a starter installation.

The harness does not require one implementation.

## Google Drive boundary

Drive is optional asset storage. A Drive file may be linked from a canonical record after an approved upload, but Drive folders and documents do not replace structured family knowledge, event reconciliation or source provenance.
