# Search



Sign in to the UI and search from the Dashboard or the Database. Searching is for signed-in users only; access tokens
are refused. Standard users limited to some sources only ever see events from those sources.
The search API uses the same browser session (an `HttpOnly` cookie), so it is meant for the UI rather than scripts.

`q` uses [FTS5 query syntax](https://www.sqlite.org/fts5.html#full_text_query_syntax): `failed AND ssh`,
`"invalid user"`, `admin*`.

Full-text search covers the parsed event: its message, program, host, user, source and destination addresses and the
extra fields a parser picked out. The original line is kept for 24 hours after it arrives (shown in an event's details),
then removed; the parsed event stays for the whole retention period and is what the Database page shows. Searching works
the same before and after the original goes, so search for what the parser understood rather than for a stray piece of
the raw text.

## Filters

Beyond the text query, the Database page and the search API filter by time range (`start`, `end`), `severity`, `category`, `class`, `src_ip`, `dst_ip`, `user`, `source` (program), `source_id`, `host`, `country`, `asn`, `threat=true`, `limit` (max 1000) and `offset`. Results are newest first. See the [API reference](API-Reference).
