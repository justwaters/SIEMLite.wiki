# Alerts

A rule counts matching events and raises an alert when there are enough of them within a time window. Matching events
can be narrowed by a search (the same syntax as the Database), a minimum severity, threat intel matches and a source,
and counted separately for each source address, destination address, user or host. The alert engine checks new events
every 10 seconds.

| Built-in rule | Raises an alert for |
|---|---|
| SSH brute force | 10 `"failed password"` events from one address within 5 minutes |
| Threat intel match | any event involving an address, domain or hash on a threat list |
| Critical event | any event rated Critical or Fatal, per host |
| Failed sign-ins to SIEMLite | 5 failed sign-ins to SIEMLite itself from one address within 15 minutes |
| Mass ingestion of late logs | 50 or more events more than 30 days old arriving from one source at once (High; see [Keeping events](Backups-and-Updates#keeping-events)) |

A rule can instead watch **how much one source sends**: choose "A source sends more than a number of events" or "fewer than a
number of events" when you make a rule, then the source, the number and the time window ("fewer than 1 event in 15 minutes" is
a source that went quiet; "more than 5,000 in 10 minutes" is one flooding you). It counts the source's events in the last
window, by when the events happened, every 10 seconds, so a batch of old logs doesn't count as a burst. A "fewer than" rule
waits a whole window after it is saved or edited, or after SIEMLite starts, before it can say a source went quiet, since
SIEMLite being off looks the same. The alert's count is the highest number seen for "more than" and the lowest for "fewer than".
A source can't be deleted while a rule watches it.

While an alert is open or acknowledged, more matching events add to it instead of raising a new one. Once it's closed,
the next match raises a new alert. Built-in rules can be edited or switched off but not deleted. The [log
generator](Test-Logs)'s attacks raise alerts too.
