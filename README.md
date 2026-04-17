# whatsapp-skill

A [Claude Code](https://claude.com/claude-code) skill that lets Claude send WhatsApp messages and search your WhatsApp history from the terminal — via [wacli](https://github.com/steipete/wacli), the WhatsApp CLI by [@steipete](https://github.com/steipete).

Claude picks it up automatically when you say things like *"send a WhatsApp to Jane"*, *"text the Friday Football group that I'm running late"*, or *"find that link Marco sent me last month"*.

---

## Why this skill exists

`wacli` gives you a terminal interface to WhatsApp (search, send, history, group listing). But dropping a CLI in front of Claude by itself isn't enough — Claude still has to *discover* who and what you mean every single time. Every conversation turn where Claude has to look up a group JID or figure out whose phone number "Jane" is burns API calls and real latency.

The skill wraps `wacli` with two persistent catalogues that Claude consults **before** falling back to live CLI queries:

### `references/groups.yaml` — known groups

WhatsApp group JIDs look like `120363222222222222@g.us`. They're unguessable and they change nothing about the human-readable name of the group. `wacli chats list --query "<name>"` searches only the local DB, misses groups that haven't been synced, and can't do much with fuzzy matching.

Pre-caching the names, short codes, and JIDs of the groups you actually use means:
- Zero API round-trips when Claude needs a JID you've already saved
- Stable short codes so you can say *"send to COMMA-CHAT"* and it just works
- Community tagging so you can run things like *"list all Example Community A groups"* without scanning everything

### `references/contacts.yaml` — known contacts

`wacli contacts search` only sees contacts already in your phone's address book. But the people you message through Claude often come from elsewhere — event attendee spreadsheets, Luma exports, community rosters, screenshots of group chats, a message someone forwarded you. Those name↔phone pairs are scattered across your filesystem.

`contacts.yaml` is the append-only source of truth for those mappings. Tell Claude *"extract the attendees from this spreadsheet and add them"* and they stick. Next time you say *"text Jane"*, Claude pulls the number directly with no lookup.

The two files together turn Claude from *"look everything up live every time"* into *"use what you've already learned."*

---

## Installation

### 1. Install `wacli` and authenticate

Follow the [wacli setup instructions](https://github.com/steipete/wacli) to install and link your WhatsApp account (scan QR code once with your phone).

Verify it works:
```bash
wacli doctor
```

### 2. Install the skill

Clone this repo and copy the skill contents into your user-level Claude Code skills folder:

```bash
git clone https://github.com/adyrugina/whatsapp-skill.git
mkdir -p ~/.claude/skills/whatsapp
cp -R whatsapp-skill/SKILL.md whatsapp-skill/references ~/.claude/skills/whatsapp/
```

### 3. Seed your reference files

The repo ships with `*.example.yaml` placeholders. Copy them to their real names (these copies are `.gitignore`d so your personal data stays out of the repo):

```bash
cp ~/.claude/skills/whatsapp/references/groups.example.yaml \
   ~/.claude/skills/whatsapp/references/groups.yaml

cp ~/.claude/skills/whatsapp/references/contacts.example.yaml \
   ~/.claude/skills/whatsapp/references/contacts.yaml
```

You can start with empty lists (`groups: []`, `contacts: []`) — Claude will populate them as you go. Or pre-fill any contacts/groups you already know.

### 4. Try it

Open Claude Code and try any of:
- *"send a WhatsApp to Jane Doe: Hey, running 10 min late"* (Claude resolves Jane from `contacts.yaml`)
- *"who's in the Community A announcements group?"*
- *"find the last 5 messages I sent to John Smith"*

Claude will **always** show you the recipient + full message text and wait for your confirmation before sending.

---

## How Claude uses the files

### When you ask Claude to *send* something

Claude walks this resolution order (from `SKILL.md`):

**For a person:**
1. Check `references/contacts.yaml` for a name/alias/phone match
2. Fall back to `wacli contacts search` (your phone's address book)
3. Fall back to `wacli chats list` (WhatsApp chat history)

**For a group:**
1. Check `references/groups.yaml` for a name/short/community match
2. Fall back to `wacli chats list --query`
3. If the local DB looks stale, `wacli groups refresh` first

### When you ask Claude to *save* a contact or group

Claude **appends** to the yaml — never overwrites. Before saving, it shows you a preview of the new/updated entries and waits for your OK. Deduping is automatic on `name` and `phone` (for contacts) or `jid` (for groups).

Example prompts:
- *"here's the attendee list for Saturday's event — add everyone to contacts"*
- *"save this group — it's the Community A Tuesday evening call — short code COMMA-TUE"*

---

## File layout

```
whatsapp-skill/
├── README.md                          ← you are here
├── LICENSE                            ← MIT
├── SKILL.md                           ← how Claude uses wacli + the reference files
├── references/
│   ├── command-reference.md           ← full wacli CLI reference
│   ├── groups.example.yaml            ← template — copy to groups.yaml
│   └── contacts.example.yaml          ← template — copy to contacts.yaml
└── .gitignore
```

After seeding, your local copy has `references/groups.yaml` and `references/contacts.yaml` too — both gitignored.

---

## Conventions worth knowing

### Short-code scheme for groups

Pick a short prefix per community and reuse it. For example, if you're in a community called "Acme Club":

```
ACME-ANNOUNCEMENT       # the main announcement channel
ACME-CHAT               # general chat
ACME-TUESDAY-CALL       # a specific recurring group
```

The prefix makes it trivial to say things like *"send the message to all ACME- groups"* and for Claude to filter the list.

### Phone number format

Always international digits, no `+`, no spaces. Examples:
- `40712345678` (Romania)
- `14155551234` (US)
- `447712345678` (UK)

`wacli` auto-appends `@s.whatsapp.net` when sending a DM, so you don't need to build the full JID for individuals. Groups always use `<id>@g.us`.

### Safety rails

`SKILL.md` instructs Claude to:
- **Always** show the recipient and full message text, then ask for confirmation before sending
- Never send without explicit approval
- Present all matches when multiple contacts resolve to the same name
- Double-check group names to avoid sending to the wrong group

You can tighten or loosen these in your copy of `SKILL.md`.

---

## Contributing

PRs welcome — especially for the SKILL.md prose (clarity, edge cases), the command reference (if wacli adds flags), or example yaml structures.

Keep personal data out of PRs. If a template file ever needs more realistic example entries, use the placeholder format already in place (phone numbers like `407XXXXXXXX`, generic names like "Jane Doe").

---

## License

MIT — see `LICENSE`.
