# tadserver cPanel backup agent

Signed release kit for `tadbackup-agent`, the source-side agent that runs on
cPanel/WHM hosts and backs accounts and databases up to a tadserver backup
repository.

The kit installs and verifies the agent on the host. It **does not enroll** the
agent and **does not enable or start** the systemd service — both stay explicit
operator steps (see the panel's Agent tab and the operations guide).

## Requirements

- cPanel/WHM major version 110–139, Linux, x86_64 or aarch64.
- Root access (`sudo bash ...`).
- `curl` on the host, unless you copy the kit there yourself.
- The agent needs `whmapi1`, `uapi`, `pkgacct`, `restorepkg`, `rsync` ≥ 3.1.0,
  `zstd`, `mysql` and `mysqldump` in `PATH`; no inbound ports.

## Quick install

```sh
curl -fsSLO https://github.com/sinask/tadserver-cpanel-agent/releases/latest/download/bootstrap.sh
sudo bash bootstrap.sh
```

The bootstrap downloads the newest kit, verifies `SHA256SUMS` and the agent
signature, prints the release-key SHA-256 fingerprint, and then runs the kit's
`install.sh` in offline mode.

Verify a kit without installing anything (no root needed):

```sh
sh bootstrap.sh --verify-only
```

Pin a release:

```sh
sudo bash bootstrap.sh --version agent-20261202-101500-a1b2c3d
```

Pass installer flags after `--`:

```sh
sudo bash bootstrap.sh -- --prefix /usr/local/bin
```

## Manual install

Download every asset from the release into one directory, then:

```sh
sudo sh install.sh \
  --binary      ./tadbackup-agent-linux-amd64 \
  --signature   ./tadbackup-agent-linux-amd64.sig.json \
  --public-key  ./tadbackup-sign.pub \
  --signer      ./tadbackup-sign-linux-amd64 \
  --version     "$(cat VERSION)"
```

Use `tadbackup-agent-linux-arm64` and `tadbackup-sign-linux-arm64` on aarch64.
`install.sh` verifies the signature and that the binary's `version` command
reports the same version, then installs:

| Path | Purpose |
| --- | --- |
| `/usr/local/bin/tadbackup-agent` | agent binary (root 0755) |
| `/etc/tadbackup` | config directory (root 0700) |
| `/var/lib/tadbackup/journal` | job journal (root 0700) |
| `/etc/systemd/system/tadbackup-agent.service` | unit, daemon-reloaded but not enabled |

## Release assets

| Asset | Purpose |
| --- | --- |
| `bootstrap.sh` | download, verify and install wrapper |
| `install.sh` | offline installer used by the bootstrap |
| `tadbackup-agent-linux-{amd64,arm64}` | signed agent binaries |
| `tadbackup-agent-linux-*.sig.json` | detached Ed25519 signature (schema 1) |
| `tadbackup-sign-linux-{amd64,arm64}` | signature verifier shipped for the host |
| `tadbackup-sign.pub` | release public key that matches this build |
| `VERSION` | signed agent version |
| `SHA256SUMS` | checksums for every asset |
| `tadbackup-agent.service` | systemd unit |
| `README.md` | this file |

## Trust model

Each release is signed with the tadserver release key. The matching public key
is published inside the kit, so the kit is internally consistent, but a
download alone cannot prove it came from the expected key: HTTPS authenticates
the GitHub release, and the signature proves the agent has not been modified
inside the kit.

Compare the release-key SHA-256 printed by `bootstrap.sh` with the fingerprint
published out of band once per key rotation. Treat a mismatch as a compromised
release.

## After installing

The installer never enrolls the agent. Enroll it from the panel's server Agent
tab and paste the one-time token at a hidden prompt, not in argv:

```sh
/usr/local/bin/tadbackup-agent enroll \
  --endpoint    https://<panel-host>/api/agent/backup \
  --token-file  /root/enroll-token \
  --config      /etc/tadbackup/agent.json \
  --journal-dir /var/lib/tadbackup/journal
systemctl enable --now tadbackup-agent
```

Delete the token file immediately after enrollment. See
`docs/backup-operations-guide.md` §2 for the full runbook.

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| `cannot download ...` | The host cannot reach GitHub. Download the assets elsewhere and use `--from-dir`. |
| `kit checksum verification failed` | Re-download the kit; do not bypass this check. |
| `release signature verification failed` | The agent binary does not match its signature. Do not install it; fetch the release again. |
| `unsupported architecture` | Only x86_64/amd64 and aarch64/arm64 builds are published. |
| `must run as root` | Re-run the final install with `sudo`; `--verify-only` works unprivileged. |
| `binary version ... does not match` | `VERSION` and the binary disagree; the kit is mixed. Re-download all assets. |
