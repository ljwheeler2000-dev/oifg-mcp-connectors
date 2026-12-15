# exchange-mcp

MCP connector for a Smarsh-hosted Microsoft Exchange mailbox (EWS) — email, calendar, and contacts. 32 tools covering read/search/send/reply/forward/draft, calendar CRUD, shared calendars and free/busy, contact CRUD, and folder management.

## Requirements

- A Smarsh-hosted Exchange mailbox (username + password — this uses EWS Basic Auth, not OAuth)
- A Railway account (or any host that can run a small Python container)

## What this can't do

`exchange_create_calendar_event` will throw a type error if you pass attendees at creation time — create the event first with no attendees, then call `exchange_add_attendees` (event_id, attendees[]) right after. That two-step flow is fully working; there's no need to have anyone forward an invite manually. Beyond that, this connector covers full calendar/contact CRUD and the full email lifecycle (read, search, send, reply, forward, draft, folder/category/flag management) — there's no other known gap in what it exposes versus what EWS supports.

## Shared calendars and free/busy

- `exchange_list_calendar_events` and `exchange_get_calendar_event` take an optional `mailbox`: a colleague's address whose calendar they shared with you. Omit it for your own calendar. Needs at least "can view titles and locations" permission.
- `exchange_list_shared_calendars` lists the colleagues' calendars you can see and probes each one: `access: calendar` means the `mailbox` parameter works; `free_busy_only` means use free/busy instead. It reads Outlook's "Shared Calendars" list from the mailbox (best effort), plus any addresses in the optional `SHARED_CALENDAR_MAILBOXES` env var (comma-separated) or passed in `mailboxes`.
- `exchange_get_free_busy` checks several people at once through Exchange's availability service (the Scheduling Assistant), which works for anyone in the organization even without a share. With `duration_minutes` it also returns `common_free` windows inside working hours (default 9:00 to 17:00, weekdays, in `EWS_TIMEZONE`).

These tools only read. Booking still goes through `exchange_create_calendar_event` + `exchange_add_attendees` on your own calendar.

## Deploy

1. Fork or clone this repo, deploy to Railway with **Root Directory** set to `exchange-mcp`.
2. Copy `.env.example` to a Railway service variable set and fill it in with your own EWS credentials. Generate your own `MCP_AUTH_TOKEN` — a random secret, e.g.:
   ```
   python -c "import secrets; print(secrets.token_urlsafe(32))"
   ```
3. Deploy. Railway assigns a public URL and injects `PORT` automatically — the server detects this and serves Streamable HTTP with bearer-token auth instead of stdio.
4. Add to your Claude Desktop config:
   ```json
   "exchange": {
     "type": "http",
     "url": "https://<your-service>.up.railway.app",
     "headers": { "Authorization": "Bearer <your MCP_AUTH_TOKEN>" }
   }
   ```
   If your Claude Desktop build doesn't support the `"type": "http"` remote format natively, use the `mcp-remote` bridge instead — see the root README.
5. Restart Claude Desktop.

## Known risk to test first

EWS Basic Auth from a new IP/datacenter can trip some mail providers' security posture. Test your deployment live before relying on it — if login fails where it worked locally, check with whoever administers your Exchange/Smarsh account about IP allowlisting.

## Local dev

Run `python server.py` with no `PORT` set in your environment and it falls back to stdio, same as before this repo existed.
