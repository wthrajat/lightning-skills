---
name: run-litd
description: "Setting up a Bitcoin Lightning node on Ubuntu using litd (Lightning Terminal). Default path: Neutrino-backed single node (fast, no bitcoind needed). Also covers bitcoind-backed routing nodes and the remote signer architecture for production."
---

# Run litd — Node Setup & Remote Signer

Reference for setting up litd (Lightning Terminal) and LND on Ubuntu, including the recommended remote signer architecture that separates key-holding from routing.

Tested on Ubuntu 24.04 LTS. Current target versions: **bitcoind v31.0**, **litd v0.16.1-alpha**, **LND v0.20.1-beta**.

Source scripts: https://github.com/HannahMR/run-litd

---

## Architecture Overview

### Standard single-node setup

litd runs in `integrated` mode with LND embedded. The wallet, private keys, and routing all live on one machine. Suitable for development and signet testing.

### Remote signer setup (recommended for production)

Two machines with distinct roles:

| Role | Software | Holds keys? | Internet-exposed? |
|------|----------|-------------|-------------------|
| **Signer node** | LND (standalone) | Yes — wallet + private keys | No — no p2p, ideally on private network |
| **Routing node** | litd (watch-only) | No — watch-only wallet | Yes — public Lightning node |

When litd needs a signature (channel open, HTLC, etc.), it calls the signer over an authenticated gRPC connection. The signer never receives inbound connections from the internet.

Three files are generated on the signer and copied to the routing node:
- `tls.cert` → renamed to `signer-tls.cert` to avoid collision with litd's own TLS cert
- `signer.macaroon` — minimum-permission macaroon (sign only, no funds movement)
- `accounts.json` — xpubs used to initialise the watch-only wallet

---

## Node Setup Options

| | Neutrino (default) | bitcoind |
|---|---|---|
| **Bitcoin backend** | Lightweight SPV, built into LND | Full node |
| **Disk required** | ~1 GB | 80 GB+ pruned / 800 GB+ full |
| **Sync time** | Minutes | Hours–days |
| **Mainnet routing** | Not recommended | ✓ |
| **Signet / dev** | ✓ Ideal | ✓ |

**Default behaviour:** unless the user explicitly asks for bitcoind or a source build, always use the Neutrino binary path.

---

## Server Requirements

- Ubuntu 24.04 LTS (also tested on 22.04)
- 2+ CPU cores, 4 GB+ RAM
- Storage: ~10 GB for Neutrino; 80 GB+ for pruned bitcoind node; 800 GB+ for full mainnet node
- For attached-disk full nodes, set `datadir=/path/to/disk` in `bitcoin.conf`

---

## Before You Begin

### Step 1 — Check sudo access

The setup scripts require root to install binaries to `/usr/local/bin/`, install packages via `apt-get`, write systemd service files to `/etc/systemd/system/`, and run `systemctl` commands. Check that passwordless sudo is working before doing anything else:

```bash
sudo -n true 2>/dev/null && echo "OK" || echo "NEEDS_SETUP"
```

If the output is `NEEDS_SETUP`, explain to the user why these permissions are needed — the setup scripts must install binaries to `/usr/local/bin/`, install packages via `apt-get`, write systemd service files to `/etc/systemd/system/`, and run `systemctl` commands, all of which require root. Claude cannot enter a password interactively, so passwordless sudo must be configured first. Then ask them to run the fix:

> "I need you to open a new SSH terminal tab and paste these two commands, then let me know when done. This is a one-time setup for this server. Note that each command pipes through `sudo tee` — the `sudo` is required to write to `/etc/sudoers.d/`, so you will be prompted for your password. Do not remove `sudo` from the commands."
>
> ```bash
> echo 'Defaults:ubuntu !use_pty' | sudo tee /etc/sudoers.d/ubuntu-nopty > /dev/null && sudo chmod 0440 /etc/sudoers.d/ubuntu-nopty && echo "Done"
> ```
> ```bash
> echo 'ubuntu ALL=(ALL) NOPASSWD: ALL' | sudo tee /etc/sudoers.d/ubuntu-nopasswd > /dev/null && sudo chmod 0440 /etc/sudoers.d/ubuntu-nopasswd && echo "Done"
> ```

Wait for the user to confirm, then re-run `sudo -n true` to verify before continuing.

### Step 2 — Gather setup details

Ask the user:
1. Which network — **signet** (testing) or **mainnet** (production)?
2. Which role is this machine — **single node**, **signer node**, or **routing node**?

**Default behaviour:** use the Neutrino binary path unless the user explicitly asks for bitcoind or a source build. Neutrino is built into LND — no separate Bitcoin node or service needed. It is ideal for signet and development but not recommended for mainnet production routing nodes due to peer dependency.

### Step 3 — Cache sudo credentials

```bash
sudo -v
```

Note: writing `.claude/settings.json` to pre-approve commands is blocked in auto-mode. It is not needed — NOPASSWD sudo (configured in Step 1) is sufficient.

Once you have the answers, jump to the relevant section below.

---

## Neutrino Setup (Default)

Neutrino is a lightweight SPV Bitcoin client built into LND — no bitcoind installation required. litd still needs its own `lit.conf` and systemd service; `neutrino_setup3.sh` handles both.

**Important:** the setup scripts use interactive `read` prompts that Claude CLI cannot respond to. Generate the config files directly before running the scripts — each script checks for existing files and skips the interactive config section automatically.

### Single node (litd + Neutrino)

This path installs litd with a Neutrino backend. litd provides the web UI and integrated LND node.

**Before running the script**, ask the user for:
- A UI password (for the litd web interface)
- A node alias

Then generate the config files using the Bash tool. Read `${CLAUDE_SKILL_DIR}/neutrino/neutrino_setup_binary.sh` to see the exact config structure the script would produce, then reproduce it with the user's values substituted in:

```bash
mkdir -p ~/.lnd ~/.lit
openssl rand -hex 21 > ~/.lnd/wallet_password
chmod 600 ~/.lnd/wallet_password
# Write ~/.lit/lit.conf via heredoc — structure is in neutrino_setup_binary.sh
```

Once the config files exist, run the install script — it installs litd and skips the interactive config section:

```bash
chmod +x ${CLAUDE_SKILL_DIR}/neutrino/neutrino_setup_binary.sh ${CLAUDE_SKILL_DIR}/neutrino/neutrino_setup3.sh
sudo ${CLAUDE_SKILL_DIR}/neutrino/neutrino_setup_binary.sh
```

After the script completes, tell the user to create the wallet:

> "Open a new terminal tab and run `litd`. In another tab run `lncli --network=signet create` (or `--network=mainnet`). Use the password from `~/.lnd/wallet_password`. **Back up the seed phrase to offline storage.** Stop litd with Ctrl-C when done, then let me know."

Wait for confirmation, then enable auto-unlock and the systemd service:

```bash
sudo ${CLAUDE_SKILL_DIR}/neutrino/neutrino_setup3.sh
```

---

### Neutrino remote signer (signer node only)

This path installs LND only (no litd, no web UI) and uses Neutrino as the Bitcoin backend. The routing node runs litd with bitcoind separately.

**Before running the script**, ask the user for:
- The IP address of this signer machine (the routing node connects to it over gRPC)
- A node alias

Then generate the config files using the Bash tool. Read `${CLAUDE_SKILL_DIR}/neutrino/remote-signer-neutrino-binary.sh` to see the exact config structure the script would produce, then reproduce it with the user's values substituted in:

```bash
mkdir -p ~/.lnd
openssl rand -hex 21 > ~/.lnd/wallet_password
chmod 600 ~/.lnd/wallet_password
# Write ~/.lnd/lnd.conf via heredoc — structure is in remote-signer-neutrino-binary.sh
```

Once the config files exist, run the script:

```bash
chmod +x ${CLAUDE_SKILL_DIR}/neutrino/remote-signer-neutrino-binary.sh
sudo ${CLAUDE_SKILL_DIR}/neutrino/remote-signer-neutrino-binary.sh
```

The script installs LND, skips config generation (files already exist), creates the `lnd` systemd service, and **automatically creates and initialises the wallet via REST** — no manual `lncli create` step needed.

When the script completes, prompt the user to back up the seed:

> "Your seed phrase has been saved to `~/.lnd/seed_phrase.txt`. Back it up to offline storage now — it is your only recovery option. Then delete it: `shred -u ~/.lnd/seed_phrase.txt`"

Then follow Step 2 — Transfer Files and Step 3 — Routing Node from the Remote Signer Setup section below.

---

## Bitcoind Setup (explicit request only)

Two paths: build from source (`bitcoind_setup.sh`) or download a binary (`bitcoind_setup_binary.sh`). Both scripts are idempotent — safe to re-run if interrupted.

```bash
chmod +x ${CLAUDE_SKILL_DIR}/bitcoind_setup.sh ${CLAUDE_SKILL_DIR}/bitcoind_setup_binary.sh

# Source build
sudo ${CLAUDE_SKILL_DIR}/bitcoind_setup.sh

# Binary install (faster)
sudo ${CLAUDE_SKILL_DIR}/bitcoind_setup_binary.sh
```

Both scripts prompt for mainnet or signet, generate `bitcoin.conf`, and create a systemd service. Key `bitcoin.conf` settings:

```ini
daemon=1
disablewallet=1
listen=0
server=1
txindex=0
zmqpubrawblock=tcp://127.0.0.1:28332
zmqpubrawtx=tcp://127.0.0.1:28333
rpcauth=bitcoinrpc:<hashed-password>

# Pruned node (recommended unless running a public node)
prune=50000

# Full node on attached disk
# datadir=/mnt/bitcoin

# Signet
# signet=1
```

Verify bitcoind is running:
```bash
bitcoin-cli -signet getblockchaininfo   # signet
bitcoin-cli getblockchaininfo           # mainnet
```

---

## litd Setup with bitcoind (single node, explicit request only)

Use this path when the user has specifically asked for a bitcoind-backed node. For the default path, see Neutrino Setup above.

### Binary install (recommended)

```bash
chmod +x ${CLAUDE_SKILL_DIR}/litd_setup_binary.sh ${CLAUDE_SKILL_DIR}/litd_setup3.sh
sudo ${CLAUDE_SKILL_DIR}/litd_setup_binary.sh
```

Script installs litd, generates `~/.lit/lit.conf`, `~/.lnd/wallet_password`, and pauses. Then:

```bash
# In a separate terminal — start litd manually first time
litd

# Create the LND wallet
lncli --network=signet create        # or --network=mainnet
# Use the password from ~/.lnd/wallet_password
# BACK UP THE SEED PHRASE

# Stop litd (Ctrl-C), then run the final script to enable auto-unlock and systemd
sudo ${CLAUDE_SKILL_DIR}/litd_setup3.sh
```

### Source build

Three scripts; a new shell session is required between script 1 and 2 to pick up Go/Node paths.

```bash
chmod +x ${CLAUDE_SKILL_DIR}/litd_setup.sh ${CLAUDE_SKILL_DIR}/litd_setup2.sh ${CLAUDE_SKILL_DIR}/litd_setup3.sh
sudo ${CLAUDE_SKILL_DIR}/litd_setup.sh      # installs Go, Node, Yarn
# exit and start a new shell session
sudo ${CLAUDE_SKILL_DIR}/litd_setup2.sh     # clones and builds litd
# create wallet as above
sudo ${CLAUDE_SKILL_DIR}/litd_setup3.sh     # enables auto-unlock + systemd service
```

---

## Remote Signer Setup

### Step 1 — Signer Node

Two options depending on whether bitcoind is available on the signer machine:

**Neutrino signer (default — no bitcoind needed):**
```bash
chmod +x ${CLAUDE_SKILL_DIR}/neutrino/remote-signer-neutrino-binary.sh
sudo ${CLAUDE_SKILL_DIR}/neutrino/remote-signer-neutrino-binary.sh
```

**bitcoind signer (explicit request only — bitcoind must already be installed and running):**
```bash
chmod +x ${CLAUDE_SKILL_DIR}/remote-signer/remote-signer-binary.sh
sudo ${CLAUDE_SKILL_DIR}/remote-signer/remote-signer-binary.sh
```

The script:
1. Installs LND v0.20.1-beta (GPG + SHA256 verified)
2. Creates `~/.lnd/` and generates `wallet_password`
3. Configures `lnd.conf` for signing role (no p2p, `nolisten=true`, gRPC on `0.0.0.0:10009`, `tlsextraip=<signer-ip>`)
4. Creates and starts `lnd.service` via systemd
5. Generates the wallet seed via REST (`/v1/genseed`), initialises the wallet, saves seed to `~/.lnd/seed_phrase.txt`
6. Exports xpubs: `lncli wallet accounts list > ~/.lnd/accounts.json`
7. Bakes a minimum-permission signing macaroon: `~/.lnd/signer.macaroon`

**Immediately after the script completes:**

```bash
# Verify the seed file exists
cat ~/.lnd/seed_phrase.txt

# Back up the 24-word seed to offline storage, then shred it
shred -u ~/.lnd/seed_phrase.txt
```

The signing macaroon permissions (no more than these):
```bash
lncli bakemacaroon \
  signer:generate signer:read signer:write \
  uri:/walletrpc.WalletKit/DeriveNextKey \
  uri:/walletrpc.WalletKit/DeriveKey \
  uri:/walletrpc.WalletKit/SignPsbt \
  uri:/walletrpc.WalletKit/FinalizePsbt \
  --save_to ~/.lnd/signer.macaroon
```

**Signer `lnd.conf` (generated by script):**
```ini
[Application Options]
nolisten=true
rpclisten=0.0.0.0:10009
restlisten=0.0.0.0:8080
tlsextraip=<signer-ip>
wallet-unlock-password-file=/home/ubuntu/.lnd/wallet_password
wallet-unlock-allow-create=true
debuglevel=info
alias=<node-alias>

[Bitcoin]
bitcoin.active=1
bitcoin.signet=1        # or bitcoin.mainnet=1
bitcoin.node=bitcoind

[Bitcoind]
bitcoind.rpchost=127.0.0.1
bitcoind.rpcuser=bitcoinrpc
bitcoind.rpcpass=<password>
bitcoind.zmqpubrawblock=tcp://127.0.0.1:28332
bitcoind.zmqpubrawtx=tcp://127.0.0.1:28333
```

---

### Step 2 — Transfer Files to Routing Node

Copy three files from the signer to the routing node. The signer's TLS cert **must** be renamed to avoid collision with litd's own cert.

```bash
# Run from routing node (or adjust source/destination)
scp ubuntu@<signer-ip>:~/.lnd/tls.cert        ~/.lnd/signer-tls.cert
scp ubuntu@<signer-ip>:~/.lnd/signer.macaroon ~/.lnd/signer.macaroon
scp ubuntu@<signer-ip>:~/.lnd/accounts.json   ~/.lnd/accounts.json
```

Verify all three files are present before running the routing node script:
```bash
ls -la ~/.lnd/signer-tls.cert ~/.lnd/signer.macaroon ~/.lnd/accounts.json
```

---

### Step 3 — Routing Node

Run on the routing node machine. Bitcoind must already be installed and running. All three signer files must be in `~/.lnd/` before running.

**Binary install:**
```bash
chmod +x ${CLAUDE_SKILL_DIR}/remote-signer/routing-node-binary.sh ${CLAUDE_SKILL_DIR}/remote-signer/routing-node3.sh
sudo ${CLAUDE_SKILL_DIR}/remote-signer/routing-node-binary.sh
```

The script:
1. Installs litd v0.16.1-alpha (GPG + SHA256 verified)
2. Checks for the three signer files — exits with `scp` instructions if any are missing
3. Generates `~/.lit/lit.conf` with `remotesigner.*` settings pointing at the signer
4. Pauses — you must create the watch-only wallet before continuing

**Create the watch-only wallet (manual step between scripts):**
```bash
# Start litd without systemd for first-time wallet setup
litd

# In a new terminal — initialise watch-only wallet from signer's xpubs
lncli --network=signet createwatchonly ~/.lnd/accounts.json
# Use the password from ~/.lnd/wallet_password

# Stop litd (Ctrl-C)
```

**Enable auto-unlock and systemd service:**
```bash
sudo ${CLAUDE_SKILL_DIR}/remote-signer/routing-node3.sh
```

`routing-node3.sh` uncomments the wallet unlock lines in `lit.conf` and creates `litd.service`.

**Source build** (two extra scripts for Go/Node/Yarn and the build itself):
```bash
sudo ${CLAUDE_SKILL_DIR}/remote-signer/routing-node.sh    # install Go, Node, Yarn
# exit and start new shell
sudo ${CLAUDE_SKILL_DIR}/remote-signer/routing-node2.sh   # build litd
# create watch-only wallet as above
sudo ${CLAUDE_SKILL_DIR}/remote-signer/routing-node3.sh   # enable systemd
```

---

## lit.conf Reference (Routing Node with Remote Signer)

```ini
# litd Settings
enablerest=true
httpslisten=0.0.0.0:8443
uipassword=<ui-password>
network=signet                  # or mainnet
lnd-mode=integrated
pool-mode=disable               # signet only; remove for mainnet
loop-mode=disable               # signet only; remove for mainnet
autopilot.disable=true          # signet only; remove for mainnet

# Bitcoin
lnd.bitcoin.active=1
lnd.bitcoin.node=bitcoind
lnd.bitcoind.rpchost=127.0.0.1
lnd.bitcoind.rpcuser=bitcoinrpc
lnd.bitcoind.rpcpass=<rpc-password>
lnd.bitcoind.zmqpubrawblock=tcp://127.0.0.1:28332
lnd.bitcoind.zmqpubrawtx=tcp://127.0.0.1:28333

# LND — wallet unlock (commented out until after createwatchonly)
lnd.wallet-unlock-password-file=/home/ubuntu/.lnd/wallet_password
lnd.wallet-unlock-allow-create=true

# LND — general
lnd.debuglevel=debug
lnd.alias=<node-alias>
lnd.maxpendingchannels=3
lnd.accept-keysend=true
lnd.accept-amp=true
lnd.rpcmiddleware.enable=true
lnd.autopilot.active=0

# LND — protocol
lnd.protocol.simple-taproot-chans=true
lnd.protocol.simple-taproot-overlay-chans=true
lnd.protocol.option-scid-alias=true
lnd.protocol.zero-conf=true
lnd.protocol.custom-message=17

# Remote Signer
lnd.remotesigner.enable=true
lnd.remotesigner.rpchost=<signer-ip>:10009
lnd.remotesigner.tlscertpath=/home/ubuntu/.lnd/signer-tls.cert
lnd.remotesigner.macaroonpath=/home/ubuntu/.lnd/signer.macaroon

# Taproot Assets (optional — uncomment to enable)
#taproot-assets.rpclisten=0.0.0.0:10029
#taproot-assets.allow-public-uni-proof-courier=true
#taproot-assets.allow-public-stats=true
#taproot-assets.universe.public-access=rw
```

---

## Verification Commands

```bash
# Node info (shows synced_to_chain, synced_to_graph, pubkey)
lncli --network=signet getinfo

# Check wallet balance
lncli --network=signet walletbalance

# List peers
lncli --network=signet listpeers

# Connect to a peer (required before synced_to_graph=true)
lncli --network=signet connect <pubkey>@<host>:<port>

# Check service status
systemctl status litd
systemctl status lnd        # signer node only
systemctl status bitcoind

# Tail logs
journalctl -fu litd
journalctl -fu lnd

# Verify signer connectivity from routing node
lncli --network=signet --macaroonpath=~/.lnd/signer.macaroon \
  --tlscertpath=~/.lnd/signer-tls.cert \
  --rpcserver=<signer-ip>:10009 \
  getinfo
```

---

## Common Pitfalls

| Pitfall | Fix |
|---------|-----|
| `synced_to_graph: false` on routing node | Connect to at least one peer: `lncli connect <pubkey>@<host>:<port>` |
| Script exits "Missing required signer file" | Run `scp` to copy all three files from signer — see Step 2 above. Don't forget to rename `tls.cert` → `signer-tls.cert`. |
| `tls.cert` and `signer-tls.cert` confusion | The routing node generates its own `~/.lit/tls.cert`. The signer's cert must live at `~/.lnd/signer-tls.cert`. `lit.conf` must point `remotesigner.tlscertpath` to the signer cert, not the local one. |
| Watch-only wallet creation fails | `createwatchonly` must be run while litd is running but *before* auto-unlock lines are uncommented in `lit.conf`. Run `routing-node3.sh` only after the wallet exists. |
| `wallet-unlock-allow-create=true` causes issues | This flag is intentionally commented out in the initial config. `routing-node3.sh` uncomments it. Do not uncomment manually before the watch-only wallet is created. |
| Signer not reachable from routing node | Check that port 10009 is open between the two machines. The signer's `lnd.conf` must have `tlsextraip=<signer-ip>` set before the wallet was initialised (TLS cert bakes the IP in). If the IP was wrong, delete `~/.lnd/tls.cert` and `~/.lnd/tls.key` and restart lnd to regenerate. |
| Scripts fail on re-run after interruption | All scripts check existing state and skip completed steps — safe to re-run. |
| Seed phrase not backed up | `remote-signer-binary.sh` saves the seed to `~/.lnd/seed_phrase.txt`. Back it up to offline storage and then `shred -u ~/.lnd/seed_phrase.txt` immediately. |
| `lncli` uses wrong macaroon/network | Always pass `--network=<mainnet|signet>` and confirm `--macaroonpath` points to the correct node's macaroon. Omitting `--network` defaults to mainnet. |
| litd binary not found in PATH after install | Scripts install to `/usr/local/bin`. If `which litd` fails in a new shell, check that `/usr/local/bin` is in `$PATH`. Source build requires `GOPATH` to be set in `~/.profile` — start a new shell session after `routing-node.sh`. |
