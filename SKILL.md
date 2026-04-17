---
name: whatsapp
description: Send WhatsApp messages and search message history using wacli. Use when the user says "send a WhatsApp", "WhatsApp message", "text someone on WhatsApp", "message someone on WhatsApp", "search WhatsApp", "find WhatsApp messages", "check WhatsApp", or invokes /whatsapp.
---

# WhatsApp Skill (via wacli)

Send messages and search WhatsApp history from Claude Code using the `wacli` CLI.

## Prerequisites

- wacli must be installed (see `README.md` for the upstream repo)
- wacli must be authenticated (linked to the user's WhatsApp via QR code)
- If unsure, run `wacli doctor` first to check status

## Safety Rules

- **ALWAYS show the user the recipient name/number AND full message text, then ask for confirmation before sending**
- Never send a message without explicit approval
- When multiple contacts match a name, present all matches and ask the user to choose
- For group messages, double-check the group name to avoid sending to the wrong group

## Sending Messages

### Text messages
```bash
wacli send text --to <PHONE_OR_JID> --message "<text>"
```

### Files (images, documents, etc.)
```bash
wacli send file --to <PHONE_OR_JID> --file <path> --caption "<text>"
```

### Phone number format
- International digits, no `+` prefix, no spaces: `40712345678` (Romania), `14155551234` (US)
- wacli auto-appends `@s.whatsapp.net` for plain numbers — no need to build JIDs manually for DMs
- Groups use `<id>@g.us` format — check `${CLAUDE_SKILL_DIR}/references/groups.yaml` for known groups, or `wacli chats list` / `wacli groups list` otherwise

## Contact Resolution

When the user says "send a WhatsApp to John", resolve in this order:

1. **Check `${CLAUDE_SKILL_DIR}/references/contacts.yaml`** — match on `name`, `aliases`, `phone`, or `email`.
2. If not found: `wacli contacts search "John" --json | jq '.data'` (searches the user's phone address book).
3. If still not found: `wacli chats list --query "John" --json | jq '.data'` (searches WhatsApp chat history).
4. If multiple matches across these sources, present them all and ask the user to pick.
5. Use the `phone` field from `contacts.yaml` or the `Phone` field from `wacli contacts`.

## Known Groups

Frequently-used groups are catalogued in `${CLAUDE_SKILL_DIR}/references/groups.yaml`, organised by community. **Consult this file first** before calling `wacli` to look up a group.

Resolution order for a group name:
1. Read `references/groups.yaml` and match on `name`, `short` code, or `community`.
2. If not found: `wacli chats list --query "<name>" --json | jq '.data'`.
3. If the local DB looks stale (group missing, or `wacli chats list` returns far fewer groups than expected): run `wacli groups refresh`, then `wacli groups list --json` and re-query.

When the user asks to save a group for future use, **append** a new entry to `groups.yaml` — never overwrite existing entries. Before assigning a `community`, verify with `wacli groups info --jid <JID> --json | jq '.data.LinkedParentJID'`.

## Known Contacts

Individual contacts are catalogued in `${CLAUDE_SKILL_DIR}/references/contacts.yaml` with `name`, `phone`, `lid`, `email`, `aliases`, and `notes` fields. This file is the source of truth for the name ↔ phone mapping — it supplements the user's phone address book (accessible via `wacli contacts`) with people the user knows from spreadsheets, event attendee exports, community rosters, or anywhere else.

### Why `lid` matters

WhatsApp uses two identifier spaces:
- **Phone JID** (`40712345678@s.whatsapp.net`) — used for DMs and for the `wacli send text --to` flag.
- **LID** (`123456789012345@lid`) — the per-account "Linked ID". One LID per WhatsApp account, stable across **every group** that account is in. The `SenderJID` field on group messages is a LID, **not** a phone JID.

To identify who sent a group message (or filter group messages by sender), Claude needs the LID. Without it, the workflow is: look up phone → call `wacli groups info` on the group → iterate participants → match phone → extract LID. Storing `lid` on the contact skips that entirely.

`lid` is optional. It is only needed for reading/searching group messages. DMs, sends, and contact search don't use it.

### Saving new contacts

When the user asks Claude to save contacts (e.g. "extract the names and numbers from this spreadsheet and add them", or "save Jane's number as 40712345678"):
1. Read the source (spreadsheet via the `xlsx` skill, CSV, text, whatever the user points to).
2. Extract `name` / `phone` / `email` triples. Normalise phones to international digits (no `+`, no spaces).
3. **Dedupe** against existing entries — if a name or phone already exists, update in place rather than appending a duplicate.
4. Append new entries at the bottom of the `contacts` list. **Never overwrite** the whole file.
5. Before saving, show the user the list of new/updated entries and ask for confirmation.

### Populating `lid` (lazy, on first group interaction)

When Claude needs a contact's LID for a group lookup and the `lid` field is empty:
1. Resolve the group JID (from `groups.yaml` or `wacli chats list`).
2. Call `wacli groups info --jid <GROUP_JID> --json` and find the participant entry where `PhoneNumber` matches the contact's phone.
3. Read the `LID` field.
4. Write it back into `contacts.yaml` for that contact before proceeding.

This way, each contact pays the lookup cost at most once.

### Bulk backfill (one-shot across all tracked groups)

When the user asks to backfill LIDs, or when `groups.yaml` gains new groups, run this across every group in `groups.yaml`:

```bash
# 1. Make sure participant lists are current
wacli groups refresh --json

# 2. Collect (phone, LID) pairs from every tracked group.
#    Replace the JIDs below with the full list from groups.yaml.
for jid in <group1@g.us> <group2@g.us> ...; do
  wacli groups info --jid "$jid" --json \
    | jq -r '.data.Participants[]? | select(.PhoneNumber != "" and .LID != "") | [.PhoneNumber, .LID] | @tsv'
done | sort -u > /tmp/phone_lid_map.tsv
```

Then, for each contact in `contacts.yaml` whose `lid` is missing or null, `grep` the TSV for the contact's phone and fill `lid` if a match exists. Contacts not present in any tracked group stay unfilled — that's fine; the lazy path will handle them later.

Notes:
- LIDs are account-wide, so any contact will have the **same** LID in every group. If the map shows multiple LIDs for one phone, something is stale — refresh and re-check.
- LIDs can occasionally rotate (re-registration, backend migrations). If a group-message lookup fails despite a stored `lid`, drop the stored value and re-resolve via the lazy path.
- The backfill is **read-only** against WhatsApp (no messages sent). Only `contacts.yaml` is edited. Show the user the diff before saving.

## Searching Messages

### Full-text search across all chats
```bash
wacli messages search "<query>" --json | jq '.data.messages'
```

### Search within a specific chat
```bash
wacli messages search "<query>" --chat <JID> --json | jq '.data.messages'
```

### List recent messages from a chat
```bash
wacli messages list --chat <JID> --limit 20 --json | jq '.data.messages'
```

### Filter by date range
```bash
wacli messages search "<query>" --after 2026-01-01 --before 2026-04-01 --json | jq '.data.messages'
```

### Filter by media type
```bash
wacli messages search "<query>" --type image --json | jq '.data.messages'
```

## JSON Output Format

All wacli `--json` output is wrapped in an envelope:
```json
{"success": true, "data": <payload>, "error": null}
```

Always pipe through `jq '.data'` or `jq '.data[]'` to extract actual content.

**Contact fields**: `JID`, `Phone`, `Name`, `Alias`, `Tags`, `UpdatedAt`
**Chat fields**: `JID`, `Kind` (dm/group/broadcast), `Name`, `LastMessageTS`
**Message fields**: `ChatJID`, `ChatName`, `MsgID`, `SenderJID`, `Timestamp`, `FromMe`, `Text`, `DisplayText`, `MediaType`, `Snippet`

## Message Composition

When the user gives a high-level instruction like "tell John the meeting is moved to 3pm":
- Write in the user's natural conversational tone
- Do not add signatures or formal closings unless asked
- Present the proposed message for approval before sending

## Full Command Reference

For detailed flags and options, read `${CLAUDE_SKILL_DIR}/references/command-reference.md`.
