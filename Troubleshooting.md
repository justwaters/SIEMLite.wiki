# Troubleshooting

## I lost the admin password

The first start prints it once. With Docker the first container's logs hold it (`docker compose logs siemlite | grep -A1 'username: admin'`), but rebuilding replaces them. Set a new one:

```sh
docker compose exec siemlite siemlite users passwd -username admin    # Docker
./siemlite users passwd -username admin                               # plain binary
```

Pass `-db` if your database is not `./siemlite.db`. This also signs the user out everywhere.

## The browser warns about the certificate

SIEMLite generates a self-signed certificate on first start. Trust `siemlite.crt` on your machine, or supply your own with `-tls-cert` and `-tls-key`. With Docker, copy the certificate out with `docker compose cp siemlite:/data/siemlite.crt .`.

## The certificate doesn't match the name I use

The certificate is generated once. Set `-tls-hosts` (Docker: `SIEMLITE_TLS_HOSTS`) to every name or IP people use **before the first start**. To regenerate later, delete the certificate and key and restart; see [Installation](Installation#run-with-docker) for the Docker command.

## Sending a log returns an error

| Status | Meaning |
|---|---|
| `202` | Accepted. |
| `401` | The token is wrong, the source is disabled, or its source was deleted. Check the Sources page. |
| `403` | The token was used for something other than sending logs. Tokens can only post to `/api/v1/logs` and `/api/v1/events`. |
| `503` | SIEMLite is busy. Wait for the `Retry-After` seconds and send again. |
| `405` on a preflight | Browsers can't call SIEMLite directly (no cross-origin calls). Send from your own backend instead; see [Sending logs](Sending-Logs). |

Events dated before the retention period, or more than a day ahead, are refused and counted as rejected with the reason.

## Syslog isn't arriving

- Each listener is off until its flag is set (`-syslog-udp`, `-syslog-tcp`, `-syslog-tls`).
- Only loopback and private networks may send by default. Widen it with `-syslog-allow`. Refused senders are counted and logged once a minute.
- Ports below 1024 need root, or `sudo setcap cap_net_bind_service=+ep ./siemlite`.
- UDP drops messages when the ingest queue is full and has no way to push back. Keep its rate below what storage sustains, or use TCP.
- Under Docker, a sender on the Docker host itself appears as the network's gateway address.

## My lines aren't parsed the way I expect

Look at the source's setting on the Sources page: **Automatic**, **None** or a [parser](Parsers). A line that doesn't match the source's parser is still stored, parsed as Automatic would, with a `parse_error` field. Use the parser editor's preview with sample lines.

## Search doesn't find part of the original line

Search covers the parsed event (message, program, host, user, addresses and parsed fields). The original line is removed 24 hours after the event arrives, so search for what the parser understood. See [Search](Search).

## An update or restore didn't work

- The **Update and restart** button appears for a plain-binary install that can write to its own folder, and for Docker (the update is saved in the data volume). If SIEMLite can't write where it needs to, the card says so and shows the command to pull the new image. See [Backups and updates](Backups-and-Updates#updates).
- Failed downloads or checksum mismatches change nothing.
- Backups from newer versions are refused by older ones. Make a backup before updating if you may want to go back. See [Backups and updates](Backups-and-Updates).

## The test email fails

The message is the mail server's own answer. The usual causes:

- **Couldn't connect**: the server name or port is wrong, or a firewall blocks it. Use 587 with STARTTLS, 465 with TLS, or 25 with no encryption.
- **The server doesn't offer STARTTLS**: choose TLS or no encryption, or check the port.
- **The secure connection failed**: the certificate doesn't verify. Fix the name or certificate, or tick **Accept any certificate** for a self-signed one.
- **The server rejected the login**: check the username and password. Many providers need an app password, or a login that is allowed to send mail.
- **The server refused the sender**: the **Send from** address must be one the server lets that login send as.
- **"Enter the password again"** appears after changing the server or login, or after restoring a backup onto another server. See [Email](Email).

## Caddy doesn't get a certificate

`docker compose logs caddy` says why. The usual causes:

- **The name doesn't point here**: its DNS (an A or AAAA record) must point at this server's public address. The System page's **Web address** section shows what the name resolves to.
- **Ports 80 or 443 aren't reachable from the internet**: Let's Encrypt connects to one of them. Check the firewall and any port forwarding.
- **It isn't the domain SIEMLite is set to**: Caddy only gets certificates for the domain on the System page (or `SIEMLITE_DOMAIN`), and refuses others.
- **Too many attempts**: Let's Encrypt limits how often it issues for one name. Keep the `caddy-data` volume, so rebuilds reuse the certificate.

See [Run on the internet](Run-On-The-Internet).

## Sign in with Microsoft doesn't work

The sign-in page shows a short reason, and the server log has the detail.

- **"Isn't in the group"**: add the person to the Entra access group (nested groups count).
- **"An account with your name already exists"**: a local account has the same name. SIEMLite won't link them; rename or delete the local account.
- **Test connection says Graph refused the request**: give the app the `GroupMember.Read.All` application permission and grant admin consent.
- **Microsoft says the redirect URI doesn't match**: copy the Redirect URL from the card into the app registration exactly; the SIEMLite address on the card must be the address people use.

See [Sign in with Microsoft](Sign-In-With-Microsoft).

## Still stuck

Check the server log, `GET /health` (details when signed in), and the [audit log](Audit-Log), then [open an issue](https://github.com/justwaters/SIEMLite/issues).
