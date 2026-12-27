# infra-orchestrator

Ansible-based orchestrator for managing home infrastructure without Docker — Raspberry Pi nodes and anything else that speaks SSH. Designed to expand to additional device types (routers, microcontrollers, etc.) as needs grow.

---

## Repository layout

```
infra-orchestrator/
├── ansible.cfg              # Global Ansible settings
├── inventory.ini            # Host groups (no IPs — resolved from vault)
├── requirements.yml         # Community roles
├── main.yml                 # Master playbook
├── tasks/
│   ├── toolchain.yml        # Build toolchain provided to pipelines
│   ├── service_slots_check.yml  # Checks every slot before any is changed
│   ├── service_slot.yml     # Everything one service needs from the host
│   ├── ssh_guard.yml        # Limits who may open SSH connections, on hosts reachable from outside
│   ├── ssh_guard_apply.yml  # Proves new SSH guard rules before keeping them
│   ├── slot_firewall.yml    # Admits only the web server to ports routed across the LAN
│   ├── service_routes.yml   # Every server's public routes, on the web server
│   ├── static_site.yml      # The files-only site on the bare domain
│   └── service_vhosts.yml   # Whole hosts (own name + certificate) proxied to a slot
├── templates/               # Toolchain manifest, service unit, sudoers, route, firewall
├── handlers/
│   └── apache.yml           # Config test, then reload
├── group_vars/
│   └── all/
│       ├── vault.example.yml  # Template for vault.yml (placeholders only)
│       ├── vault.yml        # Not in the repo: your encrypted machine details
│       └── vars.yml         # Silent bridge (safe to commit — no real data)
└── host_vars/
    ├── pi-server-1.yml      # Address, and the service slots it runs
    └── gsm-node.yml         # LAN address, reached through pi-server-1; its service slots
```

This repository uses a **zero-knowledge configuration**: the repository holds no usernames, IPs, ports or credentials. They live in `group_vars/all/vault.yml`, which is not committed: it stays on the operator's machine, encrypted with ansible-vault (keep a backup of it, e.g. in a password manager).

---

## Prerequisites

| Tool | Version |
|---|---|
| Ansible | ≥ 2.14 |
| ansible-galaxy | bundled with Ansible |
| sshpass | any |

```bash
sudo apt install ansible-core sshpass
```

---

## First-time server bootstrap (manual)

Before Ansible can connect, a dedicated `ansible` user must be created on each target Unix-like device. Do this once over direct access or any existing administrative account.

### 1 — Create the automation user

```bash
sudo useradd --create-home --shell /bin/bash --password '!' <username>
```

- `--password '!'` locks password login — SSH key is the only way in
- `/bin/bash` is required so Ansible can execute commands remotely

### 2 — Add your SSH public key

On your control machine, generate a key if you don't have one yet:

```bash
ssh-keygen -t ed25519
```

Then copy it to the target device in one command (run from your control machine):

```bash
cat ~/.ssh/id_ed25519.pub | ssh <admin-user>@<device-ip> "sudo mkdir -p /home/<username>/.ssh && sudo tee /home/<username>/.ssh/authorized_keys && sudo chmod 700 /home/<username>/.ssh && sudo chmod 600 /home/<username>/.ssh/authorized_keys && sudo chown -R <username>:<username> /home/<username>/.ssh"
```

### 3 — Grant passwordless sudo

```bash
sudo visudo -f /etc/sudoers.d/<username>
```

Add this line:

```
<username> ALL=(ALL) NOPASSWD: ALL
```

This is a full root grant. Provisioning installs packages, writes systemd units and creates users, so the automation account needs broad privileges — narrowing this list breaks plays in ways that surface as confusing sudo errors much later.

Because it is a full grant, nothing that executes untrusted code may run as this user. GitHub Actions workflows in particular run as a separate, unprivileged account — see below.

### 3b — The GitHub Actions runner account

Do **not** create this account by hand. `main.yml` creates it via the `Ensure the GitHub Actions runner user exists` pre-task, with:

- `/usr/sbin/nologin` shell and a locked password — no interactive login
- no SSH key — unreachable from outside
- no general sudo — the only entries in `/etc/sudoers.d/` are the ones each [service slot](#service-slots) creates, each allowing exactly `systemctl restart <service>`

Its username comes from `vault_github_runner_user`. Workflow jobs execute as this account, so it should only ever own the specific deployment directory a project needs. If a deploy has to restart a service, add a sudoers entry naming that exact command — never a general grant.

### 4 — Verify access from your control machine

```bash
ssh -i ~/.ssh/id_ed25519 <username>@<device-ip>
```

A device with no public SSH entry of its own (see `ssh_jump_host` under [Adding new devices](#adding-new-devices)) is reached through the jump host, for the bootstrap as well:

```bash
ssh -J <username>@<jump-host>:<port> <admin-user>@<device-lan-ip>
```

Should connect without a password prompt. Once confirmed, Ansible is ready to use.

---

## First-time setup

### 1 — Install required roles

```bash
ansible-galaxy install -r requirements.yml
ansible-galaxy collection install -r requirements.yml
```

### 2 — Populate and encrypt secrets

Variables are split across two files:

- **`group_vars/all/vault.yml`** — sensitive values (credentials, IPs, ports). Every variable here uses a `vault_` prefix. It is ignored by git and never committed; start from the template, fill in every value, then encrypt it:

```bash
cp group_vars/all/vault.example.yml group_vars/all/vault.yml
ansible-vault encrypt group_vars/all/vault.yml
```

To edit it later:

```bash
ansible-vault edit group_vars/all/vault.yml
```

- **`group_vars/all/vars.yml`** — non-sensitive values (repo name, timezone, etc.) committed in plain text, plus a bridge mapping each `vault_*` variable to the name Ansible and roles expect. Safe to commit as-is.

---

## Running playbooks

### Full provisioning

```bash
ansible-playbook main.yml
```

> Ansible will prompt for your vault password on each run.

If the Ansible SSH key has a passphrase, unlock it first with `ssh-add <key>`. Otherwise a host behind `ssh_jump_host` fails as unreachable with `Connection closed by UNKNOWN port 65535`.

### Target a specific host

```bash
ansible-playbook main.yml --limit pi-server-1
```

### Dry-run (check mode)

```bash
ansible-playbook main.yml --check --diff
```

---

## Security notes

* **`group_vars/all/vault.yml` is never committed** (git ignores it) and stays encrypted at rest — see step 2 above. Until 2026-12-19 it was committed encrypted, so earlier history holds those values: change the vault password and the values that can change over time.
* Ansible prompts for the vault password on each run — no plaintext password file is used or needed.
* `group_vars/all/vars.yml` contains only non-sensitive values and `{{ vault_* }}` references — it is safe to commit as-is.
* No secrets, IPs, usernames, or ports appear anywhere in the repository, encrypted or not.
* **`vault_github_runner_access_token`** is a personal access token, not the registration token from GitHub's "New runner" page: the playbook uses it to ask GitHub for a registration token. Only needed when provisioning or reinstalling a runner — make it short-lived (e.g. 1 day; fine-grained, resource owner the organization, organization permission *Self-hosted runners: Read and write*; or classic with `admin:org`) and revoke it once provisioning is done.

---

## Build toolchain

Infra owns the toolchain on every host. Pipelines build on the host that runs the service, using exactly what this repository installs, and never install toolchains of their own. One version of each serves every service on a host.

A host provides the toolchains its `toolchains` lists (default `[python, uv, rust]`; gsm-node only `[rust]`), and its manifest names only those.

| Toolchain | Source | Pinned in `vars.yml` |
|---|---|---|
| Python | the distribution's `python3.11` and `python3.11-venv` — what piwheels builds against | `python_version` |
| uv | official release binary, checksum-verified | `uv_version` |
| Rust | `rustup`, system-wide in `/opt/rust` — the distribution's `rustc` is too old for edition 2024 | `rustup_version`, `rust_version` |

The toolchain is owned by root and read-only to everyone else; build caches live in the runner account's home.

What a host provides is declared in `/etc/kolumbs/toolchain.env`, which pipelines source:

```sh
TARGET=armv7-unknown-linux-gnueabihf
PYTHON=/usr/bin/python3.11
UV=/usr/local/bin/uv
UV_PYTHON_DOWNLOADS=never       # uv uses PYTHON, never downloads one
RUSTUP_HOME=/opt/rust/rustup
CARGO=/opt/rust/cargo/bin/cargo
```

The target comes from the userland architecture (`dpkg --print-architecture`), not the kernel — a 32-bit Raspberry Pi OS often runs on a 64-bit kernel.

To change a version, change it in `vars.yml` and run the playbook; the sections are tagged, so `--tags rust` (or `python`, `uv`, `manifest`) runs one alone.

---

## Service slots

A service slot is everything a service needs from the host so that its own pipeline can build and deploy it with no further infra changes. Every slot is one entry in its host's `service_slots` (`host_vars/<host>.yml`); `main.yml` checks the slots of all servers, runs `tasks/service_slot.yml` for each on its host, and writes every public route on the web server.

Every server gets its own GitHub Actions runner, named and labelled after its inventory name, so a service's workflow picks its host with `runs-on: [self-hosted, <host>]`.

The runner updates itself: GitHub refuses versions a few releases old, and a refused runner stops for good. The playbook installs the newest release and never puts an older one back.

GitHub makes no 32-bit ARM runner any more. A host with a 32-bit userland on a 64-bit kernel gets the 64-bit runner; everything a job starts there is still the host's own 32-bit programs, so builds come out 32-bit too. The runner needs arm64 libraries, which `tasks/runner_arm64_libs.yml` takes from Debian and keeps in `/opt/arm64`, outside the system's packages. `apt upgrade` does not update them; each playbook run does. To remove them, delete `/opt/arm64` and the links `/usr/lib/aarch64-linux-gnu` and `/lib/ld-linux-aarch64.so.1`.

A runner that GitHub shows as offline has to be registered again, which a plain run cannot do (`config.sh` refuses while the old registration is there). It needs a fresh `vault_github_runner_access_token`:

```bash
ansible-playbook main.yml --limit <host> -e '{"reinstall_runner": true}'
```

The JSON form matters: `-e reinstall_runner=true` passes text, which Ansible 2.19 and newer refuse as a condition.

The contract between infra and a service's pipeline:

- the runner account owns `/opt/<service>`; the pipeline puts a release there and points `/opt/<service>/current` at it
- the service runs `/opt/<service>/current/start` as its own `<service>` account (no login), with each of its ports in the environment variable its slot names for it
- anything else the service needs — configuration, secrets — is its pipeline's business, kept with the service's repository (e.g. GitHub Actions secrets); the pipeline writes it under `/opt/<service>`
- anything it keeps goes in `$STATE_DIRECTORY` (`/var/lib/<service>`); everything else on the system is read-only to it
- the runner may run exactly `sudo systemctl restart <service>`, and nothing else as root

What a slot provides:

| | |
|---|---|
| `<service>` account | runs the service; no login, no sudo |
| `/opt/<service>` | owned by the runner, group-owned by the service, setgid `2750`: releases and anything the pipeline writes are readable by the service, and nobody else can enter |
| `<service>.service` | systemd unit running `current/start` with one variable per port and the slot's supplementary `groups`, `Restart=on-failure`, hardened with `ProtectSystem=strict`; enabled, and starts on the first deploy |
| sudoers entry | `systemctl restart <service>` for the runner |
| public routes (optional) | one file per slot in `/etc/apache2/kolumbs.net.d/` on the web server, proxying a path on the TLS vhost to each routed port, as a websocket (`ws`), plain HTTP (`http`) or both on one path (`http+ws`, Apache's `upgrade=websocket`): to localhost, or across the LAN when the slot runs on another host |
| own host (optional) | a site `000-slot-<service>` on the web server (sorted first, so a wildcard alias in another site cannot catch the name) for a host name of its own (e.g. a subdomain): plain http answers only Let's Encrypt and redirects to https; the playbook installs certbot and gets a certificate (`certbot certonly --webroot`, an account without email, renewed by certbot's timer, after which a deploy hook reloads Apache) and then serves https with HSTS, proxying everything, websockets included, to the port: on localhost, or across the LAN when the slot runs on another host. The DNS record is the owner's: the playbook stops until the name resolves |
| slot firewall (routes and own hosts on another host only) | its own nftables table on the slot's host that drops traffic to the proxied ports from anything but the web server and the host itself; any other firewall is left as it is |

The TLS vhost itself — certificates and the routes that predate this — is still managed by hand. The playbook adds one `IncludeOptional /etc/apache2/kolumbs.net.d/*.conf` line to it, and every route it owns is a file in that directory. Apache's configuration is tested before every reload.

Before it writes a unit, the playbook checks that each port the current unit does not already declare is free, for its protocol (TCP or UDP) — so a port added to an existing slot is checked too.

### Ports

A slot has a `name`, optional `groups` (supplementary groups the service runs with, e.g. `dialout` to open a serial modem; each must exist on the host) and its `ports`. Each entry under `ports` is one port:

| Field | Meaning |
|---|---|
| `env` | the environment variable the service already reads (`^[A-Z][A-Z0-9_]*$`, unique in the slot); infra never renames it |
| `port` | the number, from the vault |
| `protocol` | `tcp` or `udp` — one port per purpose, so a number is never shared by both |
| `exposure` | `internal` (LAN only, never forwarded) or `external` (public) |
| `route` | optional, external TCP ports only: a public path on the TLS vhost |
| `route_scheme` | `ws` (default), `http`, or `http+ws` (one path that serves both); an `http` or `http+ws` route ends with `/` (e.g. `/api/name/`), otherwise the service would see `//path` |
| `vhost` | optional, external TCP ports only, instead of `route`: a host name of its own, from the vault |

A TCP service listens on localhost only, except a port with a route or vhost on a host other than the web server: Apache reaches it across the LAN, so the service listens there and the slot firewall admits only the web server. A UDP service may listen on the LAN, since its port is never forwarded.

Each host's LAN address is in the vault (`vault_lan_addresses`, keyed by inventory name); the web server proxies to it and the slot firewall admits the web server's.

Before anything changes, the playbook checks every slot of every server: each vault value it uses is defined (the message names the missing `vault_…` key), names and `env`s are valid, no two slots on any host share a name and no two entries share a port or a route, a route sits only on an external TCP port, and each port lies in the range for its exposure (`vault_internal_port_range`, `vault_external_port_range`, each `[first, last]`). Messages name the slot and the variable, never the number.

### Current slots

| Host | Service | Ports (`env` · protocol · exposure) | Vault entries |
|---|---|---|---|
| pi-server-1 | botforge | `PORT` · tcp · external, own host (`vhost`) | `vault_botforge_port`, `vault_botforge_vhost` |
| pi-server-1 | telemetry | `PORT` · udp · internal; `TELEMETRY_API_PORT` · tcp · external, routed (`http`) | `vault_telemetry_port`, `vault_telemetry_api_port`, `vault_telemetry_api_route` |
| pi-server-1 | authd | `AUTHD_PORT` · tcp · external, own host (`vhost`) | `vault_authd_port`, `vault_authd_vhost` |
| gsm-node | voiceapi (groups `dialout`) | `VOICEAPI_PORT` · tcp · external, own host (`vhost`) across the LAN | `vault_voiceapi_port`, `vault_voiceapi_vhost` |

A slot's ports and routes, like the port ranges and the SSH port, are internal details of the machine, so they live only in the vault. Infra holds nothing else about a service: its configuration and secrets belong to its own repository.

### Adding a slot

1. Add its ports and routes to the vault (`ansible-vault edit group_vars/all/vault.yml`), each port from the range for its exposure.
2. Add one entry to `service_slots` in `host_vars/<host>.yml`, with the service's `name`, its `ports` and any `groups`. No task code is needed.
3. Run the playbook; then the service's pipeline can deploy it.

A port is added to an existing slot the same way: one more entry under its `ports`.

---

## SSH guard

A host whose SSH port is reachable from the internet sets `ssh_guard: true` in its `host_vars`. It gets its own nftables table, `inet kolumbs_ssh`, which only ever drops new connections to the SSH port:

| Who | What happens |
|---|---|
| the host's LAN and `vault_ssh_allowlist` | always let in, even an address that was banned before |
| an address with more than `ssh_guard_attempts_per_minute` attempts | banned for `ssh_guard_ban` |
| all other addresses together | share `ssh_guard_strangers_per_week`, a few at once and then one every few hours; past it they are refused, not banned |

To change who is let in, edit the list and run only this part:

```bash
ansible-vault edit group_vars/all/vault.yml
ansible-playbook main.yml --limit <host> --tags ssh_guard
```

**It is hard to lock yourself out.** The playbook refuses rules that do not let in the address you are connected from. It then puts the rules in force, opens a new connection, and only keeps them if that works; otherwise the host restores the previous rules by itself after `ssh_guard_undo_seconds`. Nothing read at boot changes before that, so a reboot restores them too.

Bans survive a change of rules but not a reboot. To list them, or to lift one, on the host:

```bash
sudo nft list set inet kolumbs_ssh denylist
sudo nft delete element inet kolumbs_ssh denylist { <address> }
```

The first run replaces a hand-made guard in `table inet filter` (recognised by its sets `watchlist` and `denylist`) and empties `/etc/nftables.conf`, keeping a dated copy beside it. Its bans are not carried over.

---

## Static site

The site on the bare domain is files only, so it needs no service slot: no account, port or systemd unit. The web server's `static_site` (`host_vars/<host>.yml`) names it, and it gets:

- `/opt/<static_site>`, owned by the runner and readable by Apache (setgid `2750`); its pipeline puts a release there and points `/opt/<static_site>/current` at it
- a file in `/etc/apache2/kolumbs.net.d/` that makes `current` the TLS vhost's document root; later deploys need no reload and no root

The host has no Node.js, so a site that needs a build is built on a GitHub-hosted runner, and only the deploy job runs on the host.

A new site takes two runs. The first creates the directory; until a release exists, the vhost keeps the document root set in it by hand. Deploy, then run the playbook again to switch. To go back to the old one, delete the site's file in `/etc/apache2/kolumbs.net.d/`, unset `static_site` and reload Apache.

---

## Removing things from managed hosts

Ansible does not automatically remove anything when you delete a task or role from a playbook. If you remove a package, service, or user from the playbook, it will keep running on the host untouched.

To actually remove something, you must explicitly add a task with `state: absent` first, run the playbook, then remove the task:

```yaml
- name: Remove package
  ansible.builtin.apt:
    name: somepackage
    state: absent

- name: Remove user
  ansible.builtin.user:
    name: someuser
    state: absent
```

For roles (e.g. GitHub Actions runner), check the role's documentation for a removal state — most support `state: absent` or similar.

---

## Adding new devices

1. Bootstrap the automation user on it (see [First-time server bootstrap](#first-time-server-bootstrap-manual)).
2. Add the host to `inventory.ini` under the appropriate group (or a new one), with a neutral name: it becomes the runner's name and label.
3. Add its LAN address to `vault_lan_addresses` in `group_vars/all/vault.yml`, and any other new secrets (with `vault_` prefix) with a corresponding bridge entry in `group_vars/all/vars.yml`; add each new key, with a placeholder, to `vault.example.yml`.
4. Create `host_vars/<hostname>.yml` for device-specific variables (`ansible_host`, its `service_slots`). A device on the LAN gets no public SSH entry of its own: set `ssh_jump_host` to a host that has one, and Ansible reaches it through that host (with the jump host's user, key and port) at its LAN address and `ansible_port`. Deploys need no inbound access at all — the runner connects out to GitHub.
5. A host in `servers` gets the common packages, the toolchain, a runner and its slots from the existing plays; other device types need a new play in `main.yml`.
