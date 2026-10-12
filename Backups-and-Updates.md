# Backups and updates



## Backups

On the **System** page, choose **Create backup now**, or set automatic backups to run every 6 hours, every day or every
week, keeping the newest 1-365. A backup is a compressed copy of everything (every day's events, users, sources,
parsers, rules, alerts and settings), made while SIEMLite keeps running and logging.

- **Restore**: SIEMLite checks the backup, saves the current database as a "Before a restore" backup, restarts, and
  comes back with the backup in place, usually within seconds. To undo, restore the "Before a restore" backup.
  Backups from older versions are upgraded as they open; backups from newer versions are refused. A saved [email](Email) password is in the backup encrypted, and the key is not, so enter it again after restoring onto a different server. Version 0.7 and
  earlier can't restore backups made by 0.8 or later.
- **Download** a backup to keep a copy off the server, and **Upload** one (a `.tar.gz`, a `.db.gz` from before version
  0.8, or a `.db` file) to move SIEMLite to
  a new server or recover after losing the old one. Uploads are checked before they're accepted.
- Old automatic backups are removed as new ones are made. Manual, uploaded and "Before a restore" backups are only
  removed when you delete them.
- Backups are kept in `<db folder>/backups` (`/data/backups` with Docker, inside the same volume as the database), or
  wherever `-backup-dir` points. Keep copies somewhere else too: download them, or point `-backup-dir` at other storage.

From the command line (works while the server runs; a restore is applied at the next start):

```sh
./siemlite backups create
./siemlite backups list
./siemlite backups restore -name siemlite-20261003-211924-manual.tar.gz
```

## Updates

The **System** page shows the version you're running and checks GitHub for a newer release (at most every six hours,
or when you choose **Check now**). When one is out, **Update and restart** downloads the build for your platform,
checks it against the release's `SHA256SUMS`, swaps it in for the running program and restarts, usually within
seconds. Nothing changes if the download or check fails. Updates are recorded in the audit log. Make a backup
first if you might want to go back: a newer version can upgrade the database in ways older versions can't read.
Pass `-update-check=false` (or `SIEMLITE_UPDATE_CHECK=false`) to stop SIEMLite contacting GitHub at all.

- **A plain program** is replaced in place. The button appears when SIEMLite can write to its own folder.
- **Docker** can't replace the program inside the image, so the update is saved in the data volume
  (`/data/bin`) and the image's program hands over to it each time it starts. It survives restarts and
  `docker compose up -d`. When you later rebuild or pull an image that is as new, the saved copy is removed
  automatically. If a saved update doesn't come up after two starts, it is removed and the image's own version runs,
  so a bad update can't stop the container from starting. This needs no access to the Docker socket.
  `docker compose exec siemlite siemlite ...` commands (and `siemlite version`) still run the image's own version
  until the image is rebuilt or pulled.
- If SIEMLite can't write where it needs to, the card says so and shows `docker compose pull && docker compose up -d`.
