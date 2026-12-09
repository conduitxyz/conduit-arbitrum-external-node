![Conduit](logo.png)

# Conduit Node

Conduit provides fully-managed, production-grade rollups on Ethereum. We highly recommend using a managed Conduit RPC for the fastest and most reliable experience, visit the [Conduit App](https://app.conduit.xyz/nodes) to create your very own RPC.

This repository contains the relevant Docker builds to run your own node on the specific Conduit network.

Supported data availability options are AnyTrust DAS and parent-chain blobs, using the same Docker Compose configuration.

[![Website conduit.xyz](https://img.shields.io/website-up-down-green-red/https/conduit.xyz.svg)](https://conduit.xyz)
[![Status](https://img.shields.io/badge/status-up-green)](https://status.conduit.xyz/)
[![Blog](https://img.shields.io/badge/blog-up-green)](https://conduit.xyz/blog)
[![Docs](https://img.shields.io/badge/docs-up-green)](https://docs.conduit.xyz/overview)
[![Twitter Conduit](https://img.shields.io/twitter/follow/conduitxyz?style=social)](https://twitter.com/conduitxyz)

## Prerequisites

- Docker and Docker Compose
- `make`
- `jq`
- `curl` and `bc`
- Google Cloud CLI with `gcloud storage` (required when restoring snapshots)

## Software Versions

| Component | Default Version | Docker Image |
|-----------|-----------------|--------------|
| Nitro | [v3.12.1](https://github.com/OffchainLabs/nitro/releases/tag/v3.12.1) | `offchainlabs/nitro-node:v3.12.1-70fa99a` |

Leave `NITRO_IMAGE` empty in `.env` to use this default. To select another compatible Nitro version, set `NITRO_IMAGE` to its full Docker image tag.

## Hardware Requirements

| Resource | Minimum | Recommended |
|----------|---------|-------------|
| CPU | 4 cores | 8+ cores |
| RAM | 16 GB | 32 GB |
| Storage (full mode) | 250 GB SSD | 500 GB+ NVMe SSD |
| Storage (archive mode) | 1 TB SSD | 2 TB+ NVMe SSD |

Disk use grows with chain history and activity. Size the disk to at least twice the snapshot you restore from; `make setup` prints the snapshot size. Full-node data is typically 10–15x smaller than archive data for the same chain.

## Node Mode

Set `NODE_MODE` in `.env` **before** running `make setup`:

| `NODE_MODE` | Nitro flags | Keeps | Snapshot |
|-------------|-------------|-------|----------|
| `archive` (default) | `--execution.caching.archive=true`, `state-scheme=hash` | State for every historical block | `<network-slug>/latest.tar` |
| `full` | `--execution.caching.archive=false`, `state-scheme=path` | Recent state only | `<network-slug>/full/latest.tar` |

**Choose `full`** if you need to follow the chain tip and serve current-state RPC (balances, `eth_call` on `latest`, sending transactions, indexing events and receipts). Blocks, transactions, receipts and logs are kept for the whole chain in both modes.

**Choose `archive`** if you need state at old blocks: `eth_call`, `eth_getBalance`, `eth_getStorageAt` or tracing against a historical block number. A full node only keeps state for roughly the last 128 blocks; requests against older blocks fail with `historical state <state-root> is not available`.

`make setup` writes `NITRO_ARCHIVE` and `NITRO_STATE_SCHEME` to `.env` from `NODE_MODE`; don't edit them directly.

### Switching modes

Full mode uses the path state scheme and archive mode uses the hash scheme. Nitro refuses to open a database written in the other scheme (`incompatible state scheme`), so an archive snapshot cannot seed a full node and vice versa. To switch, run `make clean`, change `NODE_MODE`, and run `make setup` again. This also applies to nodes that previously ran full mode by commenting out the archive flag: those databases use the hash scheme.

### Full-node snapshots

With `NODE_MODE=full` and `SNAPSHOT_ENABLED=true`, `make setup` restores `gs://conduit-networks-snapshots/<network-slug>/full/latest.tar`. Full-node snapshots are not yet published for every network. If none exists for your network, setup stops with an error. You can then either set `SNAPSHOT_ENABLED=false` and sync the full node from genesis (slower, and it needs the parent chain RPC and DA to serve the full history), or run in archive mode.

## Required Environment Variables

Before starting, configure these in your `.env` file:

| Variable | Description |
|----------|-------------|
| `CHAIN_NAME` | Unique identifier for data directory (use network slug) |
| `NODE_MODE` | `archive` (default) or `full`; set before `make setup`. See [Node Mode](#node-mode) |
| `FORWARDING_TARGET` | Sequencer RPC URL (e.g., `https://rpc-<network-slug>.t.conduit.xyz`) |
| `SEQUENCER_FEED_RELAY` | Websocket relay URL (e.g., `wss://relay-<network-slug>.t.conduit.xyz/`) |
| `PARENT_CHAIN_RPC` | Parent chain RPC URL |
| `DAS_URL` | Data Availability Server URL for AnyTrust chains; set automatically by `make setup` |
| `PARENT_CHAIN_BEACON_URL` | Required for Ethereum mainnet/Sepolia parents; leave empty for HyperEVM/Arbitrum parents |
| `DISABLE_BLOB_READER` | Defaults to `false`; set to `true` for HyperEVM parents |
| `GCP_PROJECT` | Google Cloud billing project used by `gcloud storage` for requester-pays snapshot downloads; defaults to the active `gcloud` project when unset |

For HyperEVM parents, set `DISABLE_BLOB_READER=true` and leave `PARENT_CHAIN_BEACON_URL` empty. For Arbitrum parents, leave the beacon URL empty and keep `DISABLE_BLOB_READER=false`; Nitro automatically skips blob reading on Arbitrum parents. Nitro otherwise requires a beacon URL on non-Arbitrum parents, even for AnyTrust chains. For Ethereum mainnet/Sepolia parents, keep `DISABLE_BLOB_READER=false` and provide the beacon URL so the node can read blob batches.

**Note:** `FORWARDING_TARGET` and `SEQUENCER_FEED_RELAY` are automatically set by `make setup`. For production usage, create an API key in the [Conduit application](https://app.conduit.xyz/nodes) and append it to the URL:
```
FORWARDING_TARGET=https://rpc-<network-slug>.t.conduit.xyz/<api-key>
SEQUENCER_FEED_RELAY=wss://relay-<network-slug>.t.conduit.xyz/<api-key>
```

**Note:** Snapshot restores stream from a requester-pays Google Cloud Storage bucket into `./data/${CHAIN_NAME}`. Set `SNAPSHOT_ENABLED=true` in `.env` before running `make setup` to enable restore. Set `GCP_PROJECT` in `.env`, export it, or configure an active `gcloud` project for billing. The authenticated Google Cloud account also needs the `roles/serviceusage.serviceUsageConsumer` role on the billing project used for requester-pays requests. ([GCP docs](https://docs.cloud.google.com/storage/docs/requester-pays#requirements))

## Quick Start

### 1. Configure Environment

```bash
cp .env.example .env
```

Edit `.env` with the required variables listed above.

### 2. Setup and Run

For AnyTrust DAS or parent-chain blob chains:

```bash
make setup NETWORK=<network-slug>
make up
```

To restore the latest snapshot during setup, set `SNAPSHOT_ENABLED=true` in `.env` before running `make setup`. For a full node, also set `NODE_MODE=full`.

### 3. Monitor and Manage

```bash
make status    # Show sync progress
make logs      # Show container logs
make down      # Stop containers
make clean     # Stop and remove all data
```

## Make Commands

| Command | Description |
|---------|-------------|
| `make setup NETWORK=<slug>` | Download chain config and optionally restore a snapshot |
| `make up` | Start containers |
| `make down` | Stop containers |
| `make logs` | Show container logs |
| `make status` | Show sync progress |
| `make clean` | Stop containers and remove data |

## Configuration Files

| File | Description |
|------|-------------|
| `Makefile` | Make commands for setup and management |
| `docker-compose.yml` | Nitro configuration for AnyTrust DAS and parent-chain blobs |
| `.env.example` | Environment variable template |
| `download-config.sh` | Downloads chainInfo.json and other required info from Conduit API |
| `download-snapshot.sh` | Restores the Conduit archive or full-node snapshot (per `NODE_MODE`) into `./data/${CHAIN_NAME}` when enabled during setup |
| `sync-status.sh` | Monitors node sync progress |

## Data Storage

Node data is stored in `./data/${CHAIN_NAME}/`

## Disclaimer

THE NODE SOFTWARE AND SMART CONTRACTS CONTAINED HEREIN ARE FURNISHED AS IS, WHERE IS, WITH ALL FAULTS AND WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING ANY WARRANTY OF MERCHANTABILITY, NON- INFRINGEMENT, OR FITNESS FOR ANY PARTICULAR PURPOSE. IN PARTICULAR, THERE IS NO REPRESENTATION OR WARRANTY THAT THE NODE SOFTWARE AND SMART CONTRACTS WILL PROTECT YOUR ASSETS — OR THE ASSETS OF THE USERS OF YOUR APPLICATION — FROM THEFT, HACKING, CYBER ATTACK, OR OTHER FORM OF LOSS OR DEVALUATION.
