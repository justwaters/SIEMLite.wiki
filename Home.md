# SIEMLite wiki

SIEMLite is a lightweight, embedded SIEM in a single Go binary. It collects logs over HTTPS or syslog, normalizes them to the [OCSF](https://schema.ocsf.io/) event model, stores them in SQLite (one file per day) and gives you full-text search through a built-in web UI and a small JSON API.

This wiki is the full documentation. The [README](https://github.com/justwaters/SIEMLite) has the short version. Current release: **[latest](https://github.com/justwaters/SIEMLite/releases/latest)**.

## Start here

- **[Installation](Installation)**: run the binary or Docker, first sign-in, upgrading from older versions.
- **[The web UI](Web-UI)**: a tour of every page.
- **[Sending logs](Sending-Logs)**: apps over HTTPS, syslog devices, and the command line.
- **[Run on the internet](Run-On-The-Internet)**: a trusted Let's Encrypt certificate for your domain, built in.

## Using SIEMLite

- [Sources and tokens](Sources-and-Tokens): who is sending, and how to disable or delete them.
- [Parsers](Parsers): teach SIEMLite how to read a source's lines, with optional AI help on this server or in the cloud ([Suggest with AI](Parsers#suggest-with-ai)).
- [Search](Search): query syntax and what is searchable.
- [Alerts](Alerts) and the [Audit log](Audit-Log).
- [GeoIP and ASN](GeoIP-and-ASN), [Threat intel](Threat-Intel) and [Known exploited vulnerabilities](CVE-List): event enrichment.
- [Users and security](Users-and-Security).
- [Integrations](Integrations): the services SIEMLite connects to.
- [Agents](Agents): the models that do work for SIEMLite (drafting parsers, suggesting and explaining alerts), on this server or in the cloud, with budgets and scrambling.
- [Agent access (MCP)](AI-Agents-MCP): let Claude Code, the Gemini CLI, OpenCode and other AI agents search logs and manage alerts, sources and parsers.
- [Security audit](Security-Audit): checks SIEMLite and the server it runs on, with the fix for each finding.
- [Sign in with Microsoft](Sign-In-With-Microsoft): let an Entra group sign in with their work accounts.
- [Slack and Teams](Slack-and-Teams): send alerts to a channel.
- [Email](Email): the mail server SIEMLite sends through.
- [Reports](Reports): a summary of a period, as a PDF or by email.
- [Backups and updates](Backups-and-Updates).
- [Test logs (loggen)](Test-Logs): realistic sample logs, attacks included.

## Reference

- [Configuration](Configuration): every flag and environment variable.
- [API reference](API-Reference)
- [Troubleshooting](Troubleshooting)
- [Architecture](Architecture), [Performance](Performance) and [Development](Development)

## License

AGPL-3.0. See the [license](https://github.com/justwaters/SIEMLite/blob/main/LICENSE).
