# Users and security

People sign in with a username and password. Manage them on the Users page or from the command line. There are two roles:

- **Admin**: everything, including the Users, Sources, Parsers and System pages.
- **Standard**: the Dashboard and Database. A standard user can be limited to the events from chosen sources; they then
  see only those sources' events, in search and on the dashboard.

There must always be at least one admin, and admins can't delete themselves.

```sh
./siemlite users create -username alice -role standard  # prompts for a password (min 12 characters)
./siemlite users list
./siemlite users passwd -username alice                 # also signs alice out everywhere
./siemlite users delete -username alice
```

Accounts that sign in with Microsoft (see [Sign in with Microsoft](Sign-In-With-Microsoft)) are marked **Microsoft** on the
Users page. They have no password, so **Change password** isn't offered for them. An admin can still change their role and which sources
they see.

Passwords are stored as bcrypt hashes. Sessions last 12 hours, use an `HttpOnly`, `Secure`, `SameSite=Strict` cookie,
and end on sign-out. After 10 failed sign-ins in 15 minutes a client address is locked out for the rest of the window.

## Transport and tokens

- HTTPS only for the web UI: a self-signed certificate is generated on first start, or bring your own with `-tls-cert` / `-tls-key`. On the internet, Caddy serves it with a Let's Encrypt certificate; see [Run on the internet](Run-On-The-Internet).
- Behind Caddy, SIEMLite believes visitors' addresses only from Caddy (`-trusted-proxies`), so sign-in lockouts and the audit log apply to the real visitor and can't be fooled by a forged `X-Forwarded-For`.
- Access tokens can only send logs. Only a SHA-256 hash is stored.
- Syslog has no authentication, so only [allowed senders](Sending-Logs#syslog) are accepted.
- Secrets SIEMLite keeps (the email password, the Entra client secret) are encrypted with `siemlite-secret.key`, which isn't in backups.
- Client-certificate (mTLS) verification and per-key rate limiting are not implemented yet.
- Sign-ins, changes and backups are recorded in the [audit log](Audit-Log).
