# Feature 005: Opt-In Edge UKI Threat Harvester Plugin (`ebpf-threat-harvester`)

## Overview

The **Axonwall Blackbox** (`ebpf-threat-harvester`) captures correlated Ring-0 wire flows (`TCX`) and process lineage events to build threat-detection datasets. Because **Zero-Shell Hosted Edge UKIs** (`zeus`, `suzuki`, `kabuki`, `sukiyaki`) terminate public WAN traffic while running in bounded RAM without a data disk, this feature makes `ebpf-threat-harvester` a **first-class opt-in UKI plugin** using a **Sensor-on-UKI → Storage/Correlation-on-Host** split:

- Operators choose at build time whether to include `ebpf-threat-harvester` in a UKI image (default slim UKIs pay zero RAM/disk overhead when omitted).
- When included, `axonwall-satellite` attaches pure-Go `cilium/ebpf` TCX probes (no CGO, no TLS uprobes needed on Zero-Shell UKIs) and streams bounded event batches over the existing mTLS WebSocket (`:2966`) to the pairing host's `axonwalld` `ThreatHarvester` engine for correlation, scrubbing, and ZFS/Btrfs persistence.

## Functional Requirements

- **FR-001 (First-Class Plugin Registration & Opt-In Build Composition)**:
  - `ebpf-threat-harvester` in `packages/axonwall_lib/src/plugins/index.ts` declares UKI compatibility (`edgeUkiSupported: true`, kernel feature fragment `threat-harvester.config`, Go build tag `threat_harvester`).
  - `packaging/edge-uki/build-edge-uki.sh` accepts `ebpf-threat-harvester` via `--recipe-json` (`pluginIds: ["ebpf-threat-harvester"]`) or `--with-plugin ebpf-threat-harvester`, merges `packaging/edge-uki/profiles/features/threat-harvester.config` (`CONFIG_NET_CLS_ACT=y`, `CONFIG_NET_SCHED=y`), compiles `axonwall-satellite` with `CGO_ENABLED=0` and `-tags threat_harvester`, and records `"ebpf-threat-harvester"` in `/etc/axonwall/uki-manifest.json`.
  - When omitted from the recipe, `axonwall-satellite` compiles without `-tags threat_harvester` and embeds zero harvester eBPF bytecode (`0` extra runtime memory).
- **FR-002 (Capability Advertisement & mTLS Config Sync)**:
  - `axonwall-satellite` advertises `"threat-harvester"` in its mTLS `REGISTER` / `TELEMETRY` `capabilities` array only when built with `-tags threat_harvester`.
  - Host `axonwall-controller` pushes `SYNC_HARVESTER_CONFIG` (driven by `DesiredState` `threatHarvester.enabled` / `hostedEdge.plugins`) over mTLS.
- **FR-003 (Ring-0 TCX Capture & Bounded RAM Streaming)**:
  - On opted-in UKIs, `axonwall-satellite` attaches the pure-Go `cilium/ebpf` TCX wire-flow (and optional `execve`/`memfd_create` tracepoint) probes, buffering ringbuf events in a bounded drop-oldest ring (`maxBufferedEvents`, default `4096`) so burst traffic or hub disconnects cannot OOM the initramfs.
  - Batched events ship over the existing mTLS WebSocket as `HARVESTER_EVENTS` messages; zero JSONL/Parquet corpora are written to UKI local storage.
- **FR-004 (Host Ingestion, Attribution & UI/CLI Parity)**:
  - `axonwall-controller` validates `HARVESTER_EVENTS` against the mTLS-authenticated `satelliteId` (enforcing payload size and rate caps) and forwards them to `axonwalld` (`POST /v1/security/threat-harvester/ingest-satellite`), tagging every episode with `satelliteId` and `site`.
  - `axonwalld` runs causal episode correlation, PII scrubbing, ZFS/Btrfs JSONL + Parquet persistence, `axonwallctl harvester`, and `/security/threat-harvester` in the Web UI.
- **FR-005 (Graceful Degradation on Slim UKIs)**:
  - Enabling `threatHarvester` for a UKI built *without* `ebpf-threat-harvester` surfaces `harvesterSupported: false` in `/api/v1/fleet/subordinate/diagnose` without affecting `SYNC_NFTABLES` or `healthy` dataplane status.

## Worked Input/Output Examples

### Example 1: Build an Edge UKI With the Opt-In Harvester Plugin
**Input / Command:**
```bash
./packaging/edge-uki/build-edge-uki.sh --sku sku-vm-virtio --mode full-uki --with-plugin ebpf-threat-harvester
```
**Expected Output:**
`/etc/axonwall/uki-manifest.json` inside the built UKI includes:
```json
{
  "sku": "sku-vm-virtio",
  "plugins": ["ebpf-threat-harvester"]
}
```
Exit code: `0`.

### Example 2: Diagnose Harvester Capability on Enabled vs. Slim UKIs
**Input / Command:**
```bash
curl -sk --cert /etc/axonwall/certs/ui-client.crt \
  --key /etc/axonwall/certs/ui-client.key \
  -H "Authorization: Bearer $AXONWALL_FLEET_ADMIN_TOKEN" \
  "https://127.0.0.1:2966/api/v1/fleet/subordinate/diagnose?satelliteId=zeus"
```
**Expected Output (UKI built with plugin):**
```json
{
  "success": true,
  "satelliteId": "zeus",
  "harvesterSupported": true,
  "harvesterActive": true,
  "diagnostics": { "nftActive": true, "nftConfirmed": true, "healthy": true }
}
```
On a slim UKI built without the plugin, `harvesterSupported` is `false` while `nftActive`, `nftConfirmed`, and `healthy` remain `true`. HTTP status `200`.

### Example 3: Reject Unauthenticated or Oversized `HARVESTER_EVENTS` Ingestion
**Input / Command:**
```bash
curl -sk -X POST -H "Content-Type: application/json" \
  -d '{"events":[]}' \
  "https://127.0.0.1:2966/api/v1/fleet/harvester/ingest"
```
**Expected Output:**
```json
{"error":"Unauthorized: valid fleet mTLS client certificate required"}
```
HTTP status `401`.

## Edge & Error Cases

- Missing `CONFIG_NET_CLS_ACT=y` or kernel attach failure disables only the harvester sensor on the UKI, reports `harvesterError` in telemetry, and never interrupts `nftables` forwarding or mTLS reconnects.
- Hub disconnection fills the bounded `4096`-event ring buffer and drops oldest events with an incremented `eventsDropped` counter instead of exhausting RAM.
- Malformed or spoofed `satelliteId` fields inside `HARVESTER_EVENTS` are ignored; attribution always uses the mTLS client certificate identity.

## Anti-Erosion & Module Boundaries

- Plugin metadata & UKI manifest schema live in `packages/axonwall_lib/src/plugins/index.ts` and `packages/axonwall_lib/src/schemas/index.ts`.
- Optional sensor build lives behind Go build tag `threat_harvester` in `apps/axonwall-satellite/engine/` (reusing the embedded `cilium/ebpf` bytecode from `apps/axonwalld/ebpf/threat_harvester.c`).
- Hub routing lives in `apps/axonwall-controller/src/index.ts`; correlation, scrubbing, and storage remain exclusively in `apps/axonwalld/engine/threat_harvester.go` (target `<= 80` lines per helper).
