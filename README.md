# Minecraft Server Infrastructure

Ready-to-fork infrastructure for a small private Minecraft server (Paper) on one Debian VPS.

What you get:

- Paper as a native Java process under systemd, provisioned by Ansible.
- Deploys from GitHub Actions: push config to `main`, the server updates without kicking players.
- Encrypted restic backups to Google Drive (via rclone) before every deploy and on a timer.
- Telegram and Healthchecks.io alerts.
- Java + Bedrock (Geyser/Floodgate) clients, AuthMe login, CoreProtect, DiscordSRV and a few small plugins.
- No Docker on the server, no public RCON, no secrets in Git.

## Quick Start (your own server)

You need: a Debian 13 VPS (2 vCPU / 4 GB RAM is enough for ~5 players), a domain name, and a GitHub account.

1. Fork or "Use this template" on GitHub.
2. Point a DNS record (for example `minecraft.example.com`) to the VPS IP.
3. Replace `minecraft.example.com` with your domain in:
   - `ansible/group_vars/all.yml` (`minecraft_domain`)
   - `ansible/inventory/production/hosts.example.yml`
   - `minecraft/plugins/Geyser-Spigot/config.yml` (`advertise-addresses`)
4. Adjust gameplay settings in `ansible/group_vars/all.yml` (memory, max players, difficulty) and the MOTD in `minecraft/server.properties`.
5. Create a GitHub environment named `production` and add the secrets listed in [`docs/SECRETS.md`](docs/SECRETS.md).
   - Minimum to start: `VPS_HOST`, `VPS_USER`, `VPS_SSH_KEY`, `RCON_PASSWORD`, `MANAGEMENT_SERVER_SECRET`, `AUTHME_MYSQL_PASSWORD`, `RESTIC_PASSWORD`.
   - Backups: `YANDEX_RCLONE_CONFIG` (legacy name; holds a Google Drive rclone config, see [`docs/BACKUP_RESTORE.md`](docs/BACKUP_RESTORE.md)).
   - Alerts (optional features, but the workflows expect the secrets): `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, `HEALTHCHECKS_VPS_URL`, `HEALTHCHECKS_BACKUP_URL`, `DISCORD_BOT_TOKEN`.
6. Provision the VPS: `gh workflow run provision.yml -f playbook=bootstrap`
7. Deploy: `gh workflow run deploy.yml`
8. Connect: Java `your-domain:25565`, Bedrock `your-domain:19132`. Add players with the commands in [`docs/WHITELIST.md`](docs/WHITELIST.md).

To remove a plugin you do not need, delete its entry in `minecraft/versions.yml` and its folder in `minecraft/plugins/`. See [`minecraft/plugins/README.md`](minecraft/plugins/README.md).

In-game deploy notices and some Telegram alerts are in Russian; edit them in `scripts/deploy.sh` if needed.

Firewall opens only 22/tcp, 25565/tcp and 19132/tcp+udp.

## Documents

- [`docs/OPERATIONS.md`](docs/OPERATIONS.md) - day-to-day commands and runbooks.
- [`docs/SECRETS.md`](docs/SECRETS.md) - all GitHub secrets.
- [`docs/BACKUP_RESTORE.md`](docs/BACKUP_RESTORE.md) - backup and restore.
- [`docs/DISASTER_RECOVERY.md`](docs/DISASTER_RECOVERY.md) - rebuild after full VPS loss.
- [`docs/WHITELIST.md`](docs/WHITELIST.md) - manage players.
- [`docs/CONFIGURATION.md`](docs/CONFIGURATION.md) - where each config lives.
- [`docs/LOCAL_PLUGIN_TESTING.md`](docs/LOCAL_PLUGIN_TESTING.md) - try a plugin locally before production.
- [`CONTRIBUTING.md`](CONTRIBUTING.md) - branch/PR rules and checks.
- [`SPEC.md`](SPEC.md), [`PLAN.md`](PLAN.md), [`minecraft-server-architecture.md`](minecraft-server-architecture.md) - original design notes.

## Core Constraints

- Failed pre-deploy backup blocks deployment.
- A normal deploy never kicks players; it waits until the server is empty.
- AuthMeReloaded is mandatory because `online-mode=false`.
- Rollback of a world after a Minecraft version change needs a manual restore.

## Local Validation

```bash
python3 scripts/validate-repository.py
python3 -m unittest discover -s test/config -p 'test_*.py'
shellcheck scripts/*.sh
ansible-lint ansible/
```

Full integration suite (needs Docker):

```bash
bash test/local/run-all.sh
```

## License

MIT, see [`LICENSE`](LICENSE).
