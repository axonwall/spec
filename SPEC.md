# Axonwall — System Specification

> **Governance Notice:** This specification lives in the tamper-isolated [`axonwall/spec`](https://github.com/axonwall/spec) repository mounted at `.spec-repo`. In Code Mode, AI coding agents MUST treat this file as an immutable contract. To propose changes, switch to Spec Mode (`repospec mode spec --branch spec/<feature>`).

## 1. System Overview & Monorepo Architecture

Axonwall is a declarative Linux Next-Generation Firewall (NGFW), virtualization, identity, K3s distributed storage, and fleet orchestration appliance built around a single typed `DesiredState` contract synchronized bidirectionally between `/etc/axonwall/*.yaml`, the Web Operations Console, the Ink TUI, `axonwallctl`, and privileged Go/Node daemons.

| Package / App | Responsibility |
| :--- | :--- |
| `packages/axonwall_lib` (`@axonwall/lib`) | Pure Zod schemas (`DesiredState`), plugin registry, and deterministic compilers (`nftables`, K3s, HA, OpenEBS, FRR, DNS/DHCP). |
| `apps/axonwall-controller` | Fleet Hub mTLS/WebSocket server (`:2966`), `axonwallctl` CLI, MCP server, Ink TUI, and UKI `kexec` image proxy. |
| `apps/axonwall` (`axonwall-ui`) | Next.js web console, RBAC/OIDC auth gateway, Headscale self-service invites, and OpenEBS ZFS/RWX storage management. |
| `apps/axonwalld` | Privileged Go daemon managing netlink/nftables, eBPF/BPF-LSM guards, OpenLDAP (`cn=svc-axonwalld`), HA, and K3s/LDAPS auto-heal. |
| `apps/axonwall-satellite` | Zero-Shell Hosted Edge UKI agent implementing mTLS `SYNC_NFTABLES`, A/B ESP slots, and signed `kexec_file_load` updates. |
| `apps/axonwall-console` | Terminal/appliance console UI for headless provisioning and diagnostics. |
| `packaging/*` | Debian 13/Alpine ISOs, `.deb` editions, cloud QCOW2 images, and `sbsign`-signed Edge UKI builds. |

## 2. Core Contracts & Invariants

1. **Declarative Configuration (`specs/001-baseline/spec.md`)**: Every mutation validates against `@axonwall/lib` Zod schemas before persisting to `/etc/axonwall/*.yaml` or applying live runtime state.
2. **Firewall & Dataplane (`specs/002-firewall-dataplane/spec.md`)**: Deterministic `nftables` compilation preserves anti-lockout rules, compiles WAN/LAN/DNAT/port-forward policies, and enforces `tcp/636` LDAPS reachability when `slapd` and `k3s` are active.
3. **Hosted Edge UKI Fleet (`specs/003-hosted-edge-uki-fleet/spec.md`)**: Zero-Shell Edge UKIs receive compiled `DesiredState` and `nftables` over mTLS from the host controller (`POST /api/v1/fleet/sync`), fetch cached `.efi` images via `GET /api/v1/fleet/kexec/image?sha256=<hex>`, and verify both `.efi.sig` and PE/COFF Authenticode signatures before `kexec_file_load`.
4. **Identity, HA & K3s Storage (`specs/004-identity-ha-k3s-storage/spec.md`)**: Runtime OpenLDAP CRUD binds as `cn=svc-axonwalld,ou=services,<baseDN>` using newline-free `0600` `daemon.pw`, HA standby nodes remain read-only for directory mutations, and K3s supports `axonwall-zfs-local` (`RWO`), `axonwall-replicated-ha`, and `axonwall-zfs-rwx` (`RWX` NFS Ganesha).
5. **Opt-In Edge UKI Threat Harvester (`specs/005-uki-threat-harvester/spec.md`)**: `ebpf-threat-harvester` is a first-class opt-in UKI plugin (`-tags threat_harvester`, `--with-plugin ebpf-threat-harvester`) capturing bounded-RAM Ring-0 TCX events on the UKI and streaming `HARVESTER_EVENTS` over mTLS to the host `axonwalld` correlator and storage engine.

## 3. Worked Input/Output Examples

```repospec-example
id: ci-preflight-static
title: Axonwall CI and packaging preflight passes static syntax and parity checks
command: bash
args: ["scripts/ci-preflight.sh"]
expectedExitCode: 0
expectedStdoutContains: "All CI & Packaging Preflight checks passed!"
```

```repospec-example
id: ci-preflight-reject-unknown-flag
title: Axonwall CI preflight rejects unknown flags fail-closed with exit code 2
command: bash
args: ["scripts/ci-preflight.sh", "--unknown-flag"]
expectedExitCode: 2
```

### Example 1: Static CI & Packaging Preflight
**Input / Command:**
```bash
bash scripts/ci-preflight.sh
```
**Expected Output:**
```text
=== Axonwall CI & Packaging Preflight ===
...
[✓] All CI & Packaging Preflight checks passed!
```
Exit code: `0`.

### Example 2: Unknown Flag Rejection in Preflight Script
**Input / Command:**
```bash
bash scripts/ci-preflight.sh --unknown-flag
```
**Expected Output:**
```text
Unknown argument: --unknown-flag
```
Exit code: `2` (non-zero).

### Example 3: Hosted Edge UKI Subordinate Health Check
**Input / Command:**
```bash
curl -sk --cert /etc/axonwall/certs/ui-client.crt \
  --key /etc/axonwall/certs/ui-client.key \
  -H "Authorization: Bearer $AXONWALL_FLEET_ADMIN_TOKEN" \
  "https://127.0.0.1:2966/api/v1/fleet/subordinate/diagnose?satelliteId=edge-01"
```
**Expected Output:**
```json
{
  "success": true,
  "connected": true,
  "satelliteId": "edge-01",
  "mtlsVerified": true,
  "lastNftSyncError": null,
  "diagnostics": { "nftActive": true, "nftConfirmed": true, "healthy": true }
}
```
HTTP status `200`.

## 4. Edge & Error Cases

- Missing or invalid `DesiredState` fields (for example non-UUID `rules[0].id` or invalid ports) fail closed in `axonwallctl validate` and `save-json` without mutating live `nftables` or `/etc/axonwall/*.yaml`.
- Unauthenticated or missing-mTLS requests to `/api/v1/fleet/*` return HTTP `401` (`Unauthorized`).
- `kexec_file_load` rejects unsigned `.efi` images under `CONFIG_KEXEC_SIG_FORCE=y` with `-ENODATA` (`no data available`), and `axonwall-satellite` rejects missing or mismatched `.efi.sig` signatures fail-closed.
- `axonwall-ui` ignores `X-Forwarded-Host` on `/api/auth/gateway` unless `AXONWALL_TRUST_PROXY` is `1` or `true`.

## 5. Anti-Erosion & Module Boundaries

- **Pure Schemas & Compilers (`packages/axonwall_lib`)**: Side-effect-free validation and config compilation; no privileged syscalls or shell execution.
- **Control Plane (`apps/axonwall-controller`, `apps/axonwall`)**: Authenticated HTTP/WebSocket/UI adapters delegating host mutations to `axonwalld`.
- **Privileged Dataplane (`apps/axonwalld`, `apps/axonwall-satellite`)**: Enforce fail-closed startup guards (`EnsureLdapsK3sNftRule`, `EnsureDaemonLDAPBind`) and keep helper functions cohesive (target `<= 80` lines per new/refactored function).
