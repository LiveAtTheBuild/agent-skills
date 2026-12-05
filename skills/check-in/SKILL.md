---
name: Check-in
description: >-
  Use when the user says "check in" (or asks what's open / what's on their
  plate): build one verified list of open items from the punch list, then work
  them either by the user calling items out or by a one-at-a-time walkthrough.
---
# Check-in

Goal: one verified view of everything waiting on the user, then clear it item by item until each one has a decision, an action, or an explicit "not now" — nothing dropped, nothing re-asked.

## 1. Refresh before listing (verify, don't trust stale state)
1. Read the open items of the open-items list (a ledger or sheet).
2. Check **Sent** in every email account the user uses since each item's last update. Anything the user already sent (reply, confirmation, withdrawal, pass) closes or advances that item — update the sheet first; never present it as open.
3. Check the inbox(es) since the last check-in for new actionable mail and replies on open threads, plus any unrelayed teammate/routine reports. Add new rows for new actionable items. Do not mark anything read just for looking.
4. Note the time of this check-in in the Log tab.

## 2. Present the list (one message)
- Short numbered list, ordered: (a) needs a decision today / deadline soonest, (b) waiting on the user to do something, (c) waiting on someone else (one line each, so the user knows they're tracked).
- Each line: number, who/what, and the one decision or action needed, in plain words. No thread IDs.
- Then ask how to work it with a widget: "Walk me through them in order" (primary) / "I'll call them out" / "Just the list for now".

## 3a. Walkthrough mode
For each item in order, one message per item:
- 1–3 sentences of context (what happened last, what's at stake, deadline).
- Your recommendation.
- A widget with the real choices (e.g. Draft reply / Close it / Snooze to <date> / Skip for now), allowCustom on.
- Act on the answer immediately (drafts go out as review cards; never send without the user's go-ahead), update the sheet row (status, next action, notes, closed date), then move to the next item.

## 3b. Call-out mode
User names items by number or name in any order; handle each the same way as 3a (context, recommendation, act, update sheet). When they say "what's left", re-list only the still-open items.

## 4. Wrap-up
When the list is empty or the user stops: one short summary — what closed, what's drafted awaiting their send, what was snoozed and to when, and what's still waiting on others. Make sure every change is written to the sheet and logged.

## Rules
- Sent-mail check comes before any "open" flag, every time.
- Drafts are review cards; the user presses send.
- Mark an email read only after it's fully handled.
- Lean: no thread dumps; pull detail only for the item being worked.
