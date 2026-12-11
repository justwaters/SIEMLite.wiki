# Search

Sign in to the UI and search from the Dashboard or the Database. Searching is for signed-in users only; access tokens
are refused. Standard users limited to some sources only ever see events from those sources.
The search API uses the same browser session (an `HttpOnly` cookie), so it is meant for the UI rather than scripts.

`q` uses [FTS5 query syntax](https://www.sqlite.org/fts5.html#full_text_query_syntax): `failed AND ssh`,
`"invalid user"`, `admin*`.

The search box completes as you type, in the Database and on the Dashboard: the start of a field name (`so`) offers `source=`, and after
the equals sign (`source=`) it offers values, five at most. Move through them with the arrow keys; Enter or Tab takes the chosen one, Escape
closes the list, and with nothing chosen Enter searches and Tab moves on as usual. Sources come from the sources you may
see; addresses, users, hosts, programs and countries come from the last 14 days of events in those same sources, so a user limited to some
sources is never offered a value found only in others. Values are offered for `source`, `ip`, `src_ip`, `dst_ip`, `user`, `host`, `program`,
`country`, `severity` and `threat`. The API behind it is `GET /api/v1/suggest`.

Beside the words, `q` takes **field terms**, written `field=value`. A comma means "any of these", a space between terms
means all of them apply, and quotes hold a value with spaces:

| Term | Matches events where |
|---|---|
| `src_ip=10.0.0.1,10.0.0.2` | the source address is one of those |
| `dst_ip=...` | the destination address is one of those |
| `ip=192.168.48.21` | either address is |
| `user="Jonathan Martinez",bob` | the user is one of those (single quotes work too: `user='Jonathan Martinez'`) |
| `host=web1` · `program=sshd` | the reporting host, or the program that wrote it |
| `source=Firewall,Syslog` | the log source (its name, or id) is one of those |
| `severity=high,critical` | the severity is (1-6, or info, low, medium, high, critical, fatal) |
| `category=3` · `country=NL,DE` · `asn=AS15169` | the category, a country on either address, or an autonomous system on either address |
| `threat=true` | it matched a threat intel list |
| `cve=true` · `cve=CVE-2021-44228` | it shows an attempt on a [known exploited vulnerability](CVE-List), any or one of those |
| `action=login` | a field the parser picked out, named `action`, has that value (or, for a list, has it among its items) |

So `failed src_ip=192.168.48.20,192.168.48.21 severity=high` finds the failed events from either address that are rated
High. They work in the API's `q` too, and add to the filter boxes (both apply). OR and NOT can't be used with a term; the
words beside them can use AND, OR and NOT as usual. Searching by a parser's field scans events, so add a date range when
the database is large.

Full-text search covers the parsed event: its message, program, host, user, source and destination addresses and the
**values** of the extra fields a parser picked out, not their names (so `failed` doesn't find an event that merely has a
field called `failed`; use `failed=...` to ask about that field). The original line is kept for 24 hours after it arrives, unless you change that on the System page (**Keep original lines**: any number of hours, or 0 to keep it as long as the event). It is shown in an event's details,
then removed; the parsed event stays for the whole retention period and is what the Database page shows. Searching works
the same before and after the original goes, so search for what the parser understood rather than for a stray piece of
the raw text.

A JSON line sent without a custom parser keeps every value, not only the message, time and level: the rest are stored as extra fields
(nested objects as dotted names such as `meta.reason`), up to 100 values per event, each cut at 2,048 characters. An OCSF-style line
keeps what the event has no column for, such as ports and the activity. A syslog line's header (priority, process id, message id,
structured data) is not kept: if you need it, give that source a custom parser.

## Filters

On the Database page the **Source** filter is a checklist: tick one or more sources to search just those (nothing ticked means all of them). The choice is kept in the page address, as `source=3,5`, so links and reloads keep it. (That is the page address only: the API takes `source_id=3,5`, and its `source` is the program name.) The date range uses SIEMLite's own date and time pickers.

Beyond the text query, the Database page and the search API filter by time range (`start`, `end`), `severity`, `category`, `class`, `src_ip`, `dst_ip`, `user`, `source` (program), `source_id` (a source id; repeat it or give a comma-separated list, `source_id=3,5`, for events from any of those sources, up to 200; users limited to some sources get only the overlap), `host`, `country`, `asn`, `threat=true`, `limit` (max 1000) and `offset`. Results are newest first. See the [API reference](API-Reference).
