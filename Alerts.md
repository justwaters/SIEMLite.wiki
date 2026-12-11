# Alerts

A rule counts matching events and raises an alert when there are enough of them within a time window. Matching events
can be narrowed by a search (the same syntax as the Database, including field terms such as `action=ingest.late`), a minimum severity, threat intel matches and a source,
and counted separately for each source address, destination address, user, host or log source (shown by its name). The alert engine checks new events
every 10 seconds.

| Built-in rule | Raises an alert for |
|---|---|
| SSH brute force | 10 `"failed password"` events from one address within 5 minutes |
| Threat intel match | any event involving an address, domain or hash on a threat list |
| Critical event | any event rated Critical or Fatal, per host |
| Failed sign-ins to SIEMLite | 5 failed sign-ins to SIEMLite itself from one address within 15 minutes (the audit events with `action=signin.failed`) |
| Mass ingestion of late logs | 50 or more events more than 30 days old arriving from one source at once (High; the audit events with `action=ingest.late`; see [Keeping events](Backups-and-Updates#keeping-events)) |
| Improbable travel | the same user signing in from two places too far apart for the time between them (High; see [Improbable travel](Alerts#improbable-travel)) |
| Exploit attempt on a known exploited vulnerability | any event showing an attempt on a vulnerability in CISA's catalog, per source address (High; `cve=true`; see [Known exploited vulnerabilities](CVE-List)) |

A rule can instead watch **how much one source sends**: choose "A source sends more than a number of events" or "fewer than a
number of events" when you make a rule, then the source, the number and the time window ("fewer than 1 event in 15 minutes" is
a source that went quiet; "more than 5,000 in 10 minutes" is one flooding you). It counts the source's events in the last
window, by when the events happened, every 10 seconds, so a batch of old logs doesn't count as a burst. A "fewer than" rule
waits a whole window after it is saved or edited, or after SIEMLite starts, before it can say a source went quiet, since
SIEMLite being off looks the same. The alert's count is the highest number seen for "more than" and the lowest for "fewer than".
A source can't be deleted while a rule watches it.

No rule ever counts the audit events SIEMLite writes about alerts themselves (`alert.open`, `alert.acknowledged`, `alert.closed`
and any later `alert.*` action from the INTERNAL source), whatever its search says. Managing an alert names it in the audit
log, so a rule that matched that name would otherwise raise a new alert each time one was acknowledged or closed. The two
built-in rules that read the audit log match the event's action (`action=ingest.late`, `action=signin.failed`), not words in
its message, and a custom rule that does the same is the safest way to watch for one kind of audit event. The same holds for a
"more than" rule on the INTERNAL source. Updating from v0.28 or earlier re-words those two built-in rules if they are still as
shipped, and, once, corrects the alerts of "Mass ingestion of late logs" that the audit events had raised or inflated (unless
an admin has edited that rule): an alert with no event of its own is closed (by SIEMLite), and an inflated count is lowered to
the real one. If SIEMLite can't tell which source is its own audit log for a moment, the rules wait and look again rather than
count those events.

While an alert is open or acknowledged, more matching events add to it instead of raising a new one. Once it's closed,
the next match raises a new alert. Closing an alert needs a note saying why, from the Alerts page, the API or an AI agent; alerts SIEMLite closes by itself carry the note "Closed automatically: ...". Built-in rules can be edited or switched off but not deleted. The [log
generator](Test-Logs)'s attacks raise alerts too.

## Working an alert

The Alerts page lists alerts by title. Click a row to open the alert in a popup:

- Its description, severity, status, how many events and when it first and last saw one, and the rule that raised it.
- A **Handling** section: who acknowledged, closed or reopened the alert, when, and why, newest first.
- Buttons to **View events** (the events behind the alert, in the Database), **Acknowledge** while you look into it, **Close alert**,
  and **Reopen** a closed one. Acknowledging can carry a reason, but it is optional. Closing needs one. Everything done to an alert
  is kept with it and in the [audit log](Audit-Log).
- **Explain this alert**, when the Alert explainer task is set up on the [Agents](Agents#tasks) page. A model reads the alert,
  its rule and up to 20 of its newest events, and writes what happened, why the rule fired and what to check first. The
  explanation is kept with the alert and shown to everyone who opens it, with the model, who asked and when; **Explain again**
  replaces it. It never changes the alert. Asking is recorded in the audit log (`alert.explain`).

The same things are in the API (`GET /api/v1/alerts/{id}`, `PATCH /api/v1/alerts/{id}` and `POST /api/v1/alerts/{id}/explain`; see the
[API reference](API-Reference)).

## Improbable travel

The built-in rule **Improbable travel** raises a High alert for a user when two of their successful sign-ins came from
places too far apart to travel between in the time that passed. It is added when SIEMLite starts (once; your edits to it
are kept), and appears in the rules list like the others.

- It needs a GeoIP **City** database with coordinates: the one SIEMLite downloads by itself works (or your own, `-geoip-city`; see [GeoIP and ASN](GeoIP-and-ASN)). With a
  Country-only database, or no GeoIP, it stays quiet: sign-ins without coordinates are left out. Only events stored after
  GeoIP was switched on carry a location.
- What counts as a successful sign-in is the rule's search, which you can edit. It starts as
  `action=auth.success,vpn.login,signin,signin.sso` (SSH and VPN logins from the [log generator](Test-Logs), and sign-ins
  to SIEMLite); change it to the action your own logs use. The event must name a user.
- Each new sign-in is compared with the same user's previous sign-in (user names compared without regard to case) in the
  last 24 hours. If the two places are at least 200 km apart (closer than that is the same area, given how approximate
  GeoIP is) and the speed needed to get from one to the other is above the rule's **fastest believable travel**, the
  alert opens for that user. The default is 900 km/h; a gap under a minute counts as a minute. The same address never counts.
- An open alert for the user is updated instead of raising another, and the chat integrations announce it once, with the
  two places, addresses, distance and speed.
- It will have false positives where a user's address isn't where the user is: VPNs and proxies, mobile carriers that
  route traffic through a distant gateway, and cloud sign-ins. Raise the speed or edit the search to leave those out.
- A sign-in that arrives late is compared with the one before it in time, not the one after.

## Repeated events by one user

A rule can look for **a user involved in the same kind of event again and again**: choose "Repeated by user" when you make
a rule, say what must be the same, and give the number of events and the time window. One alert opens per user and rule.

- **Severity**: at least N events of the user, all with the same severity level (for example 10 High events in 5 minutes).
- **Keyword**: the keywords box takes a comma-separated list such as `denied, failed, blocked`, each a word or a phrase
  (`bad password`). Events are counted per keyword: 2 "denied" and 3 "failed" with a threshold of 5 does not alert, 5
  "failed" does. An event with two keywords counts for both.
- **Keyword and severity**: the same, counted per keyword and severity level together (5 "failed" events, all High).

For example, "5 events with the same keyword in 10 minutes" with `denied, failed` alerts for a user with 5 events saying
"failed" within 10 minutes. The alert says which keyword (and level) it was, how many events and over how long, and
View events shows that user's events with any of the keywords.

- The user is the event's user field. Events with no user are left out, never counted together. Users are compared as
  written, so `Alice` and `alice` are two users.
- Keywords are matched with the search index, as the Database search matches words: whole words, without regard to case,
  anywhere in the event's text. A keyword that is part of a longer word does not match, and one of only punctuation
  matches nothing. A rule takes at most 20 keywords of 100 characters each, and needs at least 2 events.
- A user with an open alert is updated while more of the same pile up, instead of getting another alert. Close the alert
  to be told again.
- Expect false positives from noisy accounts (service accounts that fail all day); choose a higher number, a shorter
  window, or a keyword that is more specific. Older events that arrive late count by when they happened.
