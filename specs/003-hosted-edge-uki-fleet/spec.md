# Feature 003: Zero-Shell Hosted Edge UKI, Fleet mTLS & Signed `kexec` Updates

## Overview

Axonwall Edge appliances (e.g., `edge-01`, `edge-02`) run as **Zero-Shell Unified Kernel Images (UKIs)** powered by `axonwall-satellite`. They expose no SSH daemon and accept zero direct shell configuration; instead, they connect outbound over mutual TLS (mTLS) to the host `axonwall-controller` (`:2966`) for `DesiredState` synchronization, `nftables` updates, diagnostics, and cryptographically verified A/B ESP `kexec_file_load` upgrades.

## Functional Requirements

- **FR-001 (Zero-Shell mTLS Control Plane)**: All satellite control endpoints (`/api/v1/fleet/sync`, `/api/v1/fleet/subordinate/diagnose`, `/api/v1/fleet/kexec`) require valid mTLS client certificates and `AXONWALL_FLEET_ADMIN_TOKEN`.
- **FR-002 (Explicit `SYNC_NFTABLES` Failure Reporting)**: When a satellite reports a `SYNC_NFTABLES` failure, `axonwall-controller` records `lastNftSyncError` and reports `healthy: false` in `/api/v1/fleet/subordinate/diagnose`.
- **FR-003 (DNS-Independent UKI Image Proxy)**: `GET /api/v1/fleet/kexec/image?sha256=<64-hex>` serves cached `.efi` binaries from `/var/lib/axonwall/kexec-cache/<sha256>.efi` over mTLS/HTTPS (`:2966`) so air-gapped or DNS-less satellites never require direct egress to `github.com`.
- **FR-004 (Dual Signature Verification for `kexec_file_load`)**:
  - Release workflows publish direct `.efi.sig` signatures over raw `.efi` bytes (alongside `.efi.sha256.sig`), verified by `axonwall-satellite` against `/etc/axonwall/certs/release-signing.pub`.
  - Release UKI builds pass `--kexec-sign-cert` and `--kexec-sign-key` (`AXONWALL_UKI_SIGNING_CERT` / `AXONWALL_UKI_SIGNING_KEY`) into `packaging/edge-uki/build-edge-uki.sh` so `CONFIG_SYSTEM_TRUSTED_KEYS` trusts the `sbsign` PE/COFF Authenticode signature under `CONFIG_KEXEC_SIG_FORCE=y`.
- **FR-005 (Atomic A/B ESP Slot Commit)**: `persistEsp: true` stages the replacement UKI on the inactive ESP slot without overwriting `BOOTX64.EFI` until the new kernel reconnects over mTLS and receives `COMMIT_UKI_SLOT`.

## Worked Input/Output Examples

### Example 1: Trigger Fleet Sync to Connected Edge UKIs
**Input / Command:**
```bash
curl -sk -X POST --cert /etc/axonwall/certs/ui-client.crt \
  --key /etc/axonwall/certs/ui-client.key \
  -H "Authorization: Bearer $AXONWALL_FLEET_ADMIN_TOKEN" \
  https://127.0.0.1:2966/api/v1/fleet/sync
```
**Expected Output:**
```json
{"success":true,"syncedSatellites":1,"rejectedStaleSatellites":0}
```
HTTP status `200`.

### Example 2: Reject Invalid `sha256` Query on UKI Image Proxy
**Input / Command:**
```bash
curl -sk --cert /etc/axonwall/certs/ui-client.crt \
  --key /etc/axonwall/certs/ui-client.key \
  -H "Authorization: Bearer $AXONWALL_FLEET_ADMIN_TOKEN" \
  "https://127.0.0.1:2966/api/v1/fleet/kexec/image?sha256=../../etc/passwd"
```
**Expected Output:**
```json
{"error":"Valid 64-char hex sha256 query parameter is required"}
```
HTTP status `400`.

## Edge & Error Cases

- Requests to `/api/v1/fleet/kexec/image` with path-traversal or non-hex `sha256` parameters MUST return HTTP `400` without touching the filesystem.
- Unsigned or mismatched `.efi` binaries MUST be rejected by `axonwall-satellite` (`RSA release signature verification failed`) and by the running kernel (`kexec_file_load failed: no data available`).
- Missing `.efi` files in `/var/lib/axonwall/kexec-cache/` return HTTP `404`.

## Anti-Erosion & Module Boundaries

- Hub orchestration and proxy endpoints live in `apps/axonwall-controller/src/index.ts`.
- Satellite signature verification, ESP A/B staging, and `kexec_file_load` live in `apps/axonwall-satellite/engine/{kexec.go,esp_slot.go,subordinate_heal.go}`.
- Release signing lives in `.github/workflows/build-iso.yml` and `packaging/edge-uki/build-edge-uki.sh`.
