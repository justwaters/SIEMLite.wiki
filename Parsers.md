# Parsers



A parser tells SIEMLite how to read one source's lines: where the time, IPs, user and severity are, and which other
values to keep. Choose how a source's lines are read on the Sources page:

- **Automatic** (the default): SIEMLite detects syslog and JSON, addresses, users and severity, as described under
  [Log parsing](API-Reference#log-parsing).
- **None**: no detection. Each line is stored as it is, with the arrival time and Informational severity (`parser_none`
  in the API).
- **A parser** you built, as below.

Build one on the Parsers page: paste a few sample lines, describe them, and the preview shows how each line is read.

- **Text with a fixed layout**: write one line out with `{name}` where values change, e.g.
  `{src_ip} - {user} [{time}] "{method} {path} {protocol}" {status}`. Spaces match any run of spaces, `{}` skips text,
  and `{name:regex}` sets exactly what to match (`{status:\d+}`).
- **JSON objects** and **key=value pairs**: every field is picked up; nested JSON keys read as `client.ip`.
- **Fields**: values named like `time`, `src_ip`, `dst_port`, `user`, `host`, `message` or `level` fill the event
  automatically; map any other name in the Fields table. Everything else is kept as an extra field, shown in the
  event's details.
- **Syslog**: tick "Lines start with a syslog header" and the pattern only needs to describe the message.
- **Severity**: detected from the line, always the same, or decided by rules on a field (e.g. status `^5` -> High).
- **Templates** for web server access logs, JSON application logs and key=value firewall logs.
- **Upload and export** parsers as small JSON files to share them or keep them in version control.
- A line that doesn't match its source's parser is still stored, parsed as Automatic would, with a `parse_error` field.

## AI help

With a local model running in [Ollama](https://ollama.com), the editor gets a **Suggest a parser** button. SIEMLite
removes syslog headers and recognises JSON and key=value lines itself, drafts a pattern that matches every sample
line, and asks the model to name the fields and pick severity and category. It keeps the model's answer only when it
still reads every sample line. Nothing leaves your network.

With Docker, add to `.env` and run `docker compose up -d` (the model, about 2 GB, downloads once on first start):

```sh
COMPOSE_PROFILES=ai
SIEMLITE_AI_URL=http://ollama:11434
```

Without Docker, run Ollama yourself and start SIEMLite with `-ai-url http://localhost:11434`. The default model is
`qwen2.5-coder:3b`, which runs on a CPU; a suggestion takes about 10-40 seconds there. Choose another with `-ai-model`.

## Automatic parsing

`/api/v1/logs` converts each line into an OCSF event: syslog (RFC 3164 and 5424) headers give the time and hostname,
the first two IPv4 addresses become source and destination, a user is picked up from patterns like `for user alice`,
and severity comes from the syslog priority or keywords (`error`, `failed`, `warning`, ...). JSON objects that already
contain `category_uid` are stored as OCSF; other JSON uses its `message`, `level` and timestamp fields. The detection
is heuristic; use `?severity=` to override it, or give the source a parser. The message stored with an event is the
text after the syslog header (the whole line when there isn't one). A line that only starts with a timestamp, such as
`2026-10-04T13:42:07Z ERROR payment failed`, gets its time from it but no hostname.

This is the **Automatic** setting of a source. **None** skips detection: each line is stored as it is, with the line as
its message, the time it arrived, Informational severity and no addresses, user or host. `?source=` and `?severity=`
still apply, and [threat intel](Threat-Intel) still checks the line.
