# wacli Command Reference

## Global Flags

| Flag | Default | Description |
|---|---|---|
| `--store DIR` | `~/.wacli` | Store directory |
| `--json` | off | JSON output instead of human-readable |
| `--timeout DURATION` | `5m` | Command timeout (non-sync) |
| `-v, --version` | — | Print version |

## JSON Envelope

All `--json` output: `{"success":true, "data":<payload>, "error":null}`
On error: `{"success":false, "data":null, "error":"message"}`

## JID Format

- DM: `<phone>@s.whatsapp.net` (e.g., `40712345678@s.whatsapp.net`)
- Group: `<id>@g.us`
- Phone numbers: bare digits, no `+`, no spaces. wacli auto-appends `@s.whatsapp.net` for `--to`.

---

## Commands

### wacli auth

```
wacli auth [--follow] [--idle-exit 30s] [--download-media]
wacli auth status
wacli auth logout
```

Shows QR code for pairing. Only command that shows QR. Runs bootstrap sync after pairing.

| Flag | Description |
|---|---|
| `--follow` | Keep syncing after auth |
| `--idle-exit DURATION` | Exit after idle (default `30s`) |
| `--download-media` | Download media during sync |

### wacli doctor

```
wacli doctor [--connect]
```

Checks store files, auth status, FTS5 support. `--connect` tests live connection (acquires store lock).

### wacli sync

```
wacli sync [--once] [--follow] [--download-media] [--refresh-contacts] [--refresh-groups] [--idle-exit 30s]
```

Syncs messages. Never shows QR. Errors if not authenticated.

| Flag | Default | Description |
|---|---|---|
| `--follow` | true | Keep syncing until Ctrl+C |
| `--once` | false | Sync until idle, then exit |
| `--download-media` | false | Download media in background |
| `--refresh-contacts` | false | Refresh contacts from session store |
| `--refresh-groups` | false | Refresh groups (live query) |

### wacli send text

```
wacli send text --to PHONE_OR_JID --message "text"
```

### wacli send file

```
wacli send file --to PHONE_OR_JID --file PATH [--caption TEXT] [--filename NAME] [--mime TYPE]
```

| Flag | Description |
|---|---|
| `--caption` | Caption for images/videos/documents |
| `--filename` | Override display name (defaults to file basename) |
| `--mime` | Override auto-detected MIME type |

### wacli contacts search

```
wacli contacts search <query> [--limit 50]
```

Returns array of: `{JID, Phone, Name, Alias, Tags, UpdatedAt}`

### wacli chats list

```
wacli chats list [--query TEXT] [--limit 50]
```

Returns array of: `{JID, Kind, Name, LastMessageTS}`
Kind: `dm`, `group`, or `broadcast`

### wacli messages list

```
wacli messages list [--chat JID] [--limit 50] [--before TS] [--after TS]
```

Returns `{messages: [...], fts: bool}`
Each message: `{ChatJID, ChatName, MsgID, SenderJID, Timestamp, FromMe, Text, DisplayText, MediaType, Snippet}`

### wacli messages search

```
wacli messages search <query> [--chat JID] [--from JID] [--limit 50] [--before TS] [--after TS] [--type text|image|video|audio|document]
```

Same output structure as messages list. Uses FTS5, falls back to LIKE.

### wacli history backfill

```
wacli history backfill --chat JID [--requests N] [--count 50] [--wait 1m] [--idle-exit 5s]
```

Best-effort. Primary device (phone) must be online. Anchors to oldest local message.

## Storage

| Path | Contents |
|---|---|
| `~/.wacli/session.db` | WhatsApp session (keys, identity) |
| `~/.wacli/wacli.db` | Messages, chats, contacts, FTS index |
| `~/.wacli/media/` | Downloaded media |
| `~/.wacli/LOCK` | Exclusive lock (single-instance only) |

## Environment Variables

| Variable | Description |
|---|---|
| `WACLI_DEVICE_LABEL` | Linked device label shown in WhatsApp |
| `WACLI_DEVICE_PLATFORM` | Device platform override (default `CHROME`) |
