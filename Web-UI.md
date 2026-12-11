# The web UI

Sign in at your SIEMLite address. Admins see every page; standard users see the Dashboard, Database and (unless limited to some sources) Alerts.

- **Dashboard**: a search field and the last 24 hours, 7 days or 30 days at a glance: events, threat intel matches,
  high-severity events, events over time, severity, busiest sources and the IPs on threat lists. Type a search and press
  Enter to open the results in the Database.
- **Database**: every event, newest first, with full-text search, a **From mm/dd/yy to mm/dd/yy** date range and filters
  for source, severity, category, IPs, user, program, country and threat matches. The **Source** filter is a checklist: tick
  one or more sources (nothing ticked means all of them) to search just those; the choice is kept in the address, as `source=3,5` (the API's parameter is `source_id`).
  Open an event for its details.
  It loads 100 events at a time: scroll to the end, or choose **Show more events**, for the next 100.
  The address bar keeps the search, so it can be bookmarked or shared. The search box completes as you type (see [Search](Search)),
  and the filters point to the search syntax in these docs. On a phone each event is a stacked card, the filters and date range wrap, and a wide table shows a shadow at the edge
  where it scrolls on.
- **Alerts**: alerts raised by the rules, listed by title. Click one to open it in full: its description and rule, how many events and
  when, and a **Handling** section with who acknowledged, closed or reopened it, when, and why. From there open the events behind it,
  acknowledge it while you look into it (a reason is optional), then close it with a note saying why (both are kept with the alert and in the audit log). The **Rules** tab lists the rules; admins add, edit and switch them off. See [Alerts](Alerts).
  Users limited to some sources don't see alerts, since a rule looks at every source.
- **Users** (admins): add people, set their role, limit what they can see, change passwords, and keep the built-in admin account to the server itself.
- **Sources** (admins): add sources (each gets an access token and ready-to-paste code), see when each source last sent logs, choose how each source's lines are read (Automatic, None or a parser), add logs by hand, and enable, disable or delete a token (Manage).
- **Intel** (admins): the threat feeds to download, your friendly address lists, and the CVE List of known exploited
  vulnerabilities. See [Threat intel](Threat-Intel) and [Known exploited vulnerabilities](CVE-List).
- **Parsers** (admins): build, upload, export and edit parsers.
- **Reports** (admins): a summary of a period (events, threats, alerts) that you preview on the page, download as a PDF, or schedule to be emailed. See [Reports](Reports).
- **Agents** (admins): the models that do work for SIEMLite (workers), the tasks they do (parser drafting, alert suggestions, explaining alerts), and budgets and scrambling. See [Agents](Agents).
- **Integrations** (admins): connect SIEMLite to other services. Each integration is a card you set up and then turn on or off: email, Slack, Microsoft Teams, sign-in with Microsoft Entra ID, and Agent access (MCP).
- **System** (admins): the version and whether a newer release is out (with an update button), the HTTPS certificate (self-signed or Let's Encrypt), how long events are kept, how long original lines are kept, the IP locations panel, the Stable or Beta update channel and automatic updates, database size and uptime, and backups: create, schedule, download, upload, restore and delete.
- **Security audit** (admins): checks SIEMLite's setup and the server it runs on, and tracks each finding until it is fixed. See [Security audit](Security-Audit).
- **Account** (everyone; select your name at the bottom of the sidebar): your role and what it lets you see, the theme (System, Light
  or Dark) and a Look (Original or an optional frosted Glass) that works with both, signing out, and how you sign in: a local password, which you can change here, or Microsoft Entra ID.

Every date and time field uses SIEMLite's own picker instead of the browser's: a calendar with month and year views and a clock with hour and minute columns. Both work with the keyboard and in the dark and glass looks, and you can still type the date or time. An IP address wherever it is shown, underlined or as plain text, has a hover tip and a right-click menu, and an underlined one can be clicked to search for it. On a touch screen, tap it for the menu (see [IP addresses in the UI](GeoIP-and-ASN#ip-addresses-in-the-ui)).

The light and dark themes can follow your system or be set from the menu. Fonts are bundled in the binary, so the UI never contacts a font service.
