# Feature 006: Standalone Axonwall UKI API, Custom Binary Bundling & Axonwall Studio

## Overview

To prepare a clean architectural split between **Axonwall Proper** (the self-contained pure-Go dataplane binary and Zero-Shell UEFI Unified Kernel Image) and the **Ecosystem OS** (the Next.js control plane, Ink TUI, `axonwallctl`, and full appliance services acting as a compliant configurator over the API), this feature defines:

- A **dual-mode mTLS REST / OpenAPI 3.1.0 API** served directly by `apps/axonwall-satellite` (`CGO_ENABLED=0`) both over an inbound TLS 1.3 HTTPS listener for standalone operation and over the existing outbound mTLS WebSocket tunnel (`UKI_API_REQUEST`) when paired to a Hub.
- A **self-contained pure-Go declarative compiler** (`UkiDesiredConfig`) translating high-level firewall, NAT/port-forward, interface, route, WireGuard, VRRP, companion daemon, and opt-in harvester declarations natively into netlink/`nftables` state with deadman rollback safety.
- **Custom static binary, config file, and companion service inspection & lifecycle management** via `/etc/axonwall/uki-manifest.json` and `CompanionSupervisor`.
- **Compliant Ecosystem OS configurator & Axonwall Studio**: pure TypeScript schemas/translators in `@axonwall/lib/uki-api`, controller dual-mode proxy (`POST /api/v1/fleet/uki-api`), CLI (`axonwallctl uki`), and unified **Axonwall Studio** UI (`/fleet/uki-builder` + `/system/kernel`).

## Functional Requirements

- **FR-001 (Dual-Mode mTLS REST / OpenAPI v1 UKI API)**:
  - `apps/axonwall-satellite` exposes an `http.Handler` serving `/openapi.json` (alias `/api/v1/openapi.json`) and `/api/v1/{status,manifest,config,config/compile,config/confirm,config/rollback,nftables,firewall/block,firewall/unblock,interfaces,routes,wireguard,vrrp,ha/promote,ha/demote,companions,harvester,harvester/drain,diagnostics,repair,kexec,slot/commit,flows}`.
  - **Inbound HTTPS mode**: enabled via `-api-listen`, kernel cmdline `axonwall.api=<host:port>`, or non-IMDS Cloud-Init `axonwall.apiListen`. `ValidateAPIListenAddr` rejects wildcard bindings (`0.0.0.0`, `::`, `[::]`, empty host) unless `-api-allow-any` is explicitly set. Standalone mode activates via `-standalone` or `axonwall.hub=standalone|none`, skipping Hub WebSocket dialing.
  - **Authentication**: every `/api/v1/*` request requires either a verified TLS client certificate (`tls.RequireAndVerifyClientCert` when CA is configured) or a constant-time Bearer token match (`subtle.ConstantTimeCompare`). Missing or invalid credentials fail closed with HTTP `401` and `{"error":"Unauthorized: valid mTLS client certificate or API bearer token required"}`.
  - **Outbound Hub tunnel mode**: when connected to a Hub over mTLS WebSocket, `UKI_API_REQUEST` envelopes dispatch through `DispatchTunnelRequest` directly against the same in-memory `http.Handler`, returning status, headers, and body inside `COMMAND_ACK`.
- **FR-002 (Self-Contained Pure-Go Declarative Compiler & Rollback Safety)**:
  - `CompileUkiFirewallNft(cfg UkiDesiredConfig, apiListenPort int)` compiles declarative filter rules, DNAT `portForwards`, IPv6 allow rules, loopback/conntrack/RFC 4890 ICMPv6 invariants, `fleet_blocked_*` sets, WAN masquerading, and LAN/management anti-lockout rules for `apiListenPort` natively in pure Go without Node.js or `/usr/sbin/nft`.
  - `PUT /api/v1/config` validates strictly before applying interfaces, routes, `nftables` (+ IP forwarding + `RestoreFleetBlocks`), WireGuard, VRRP, companions, and harvester config. When `confirmTimeoutSec > 0`, a deadman timer calls `nftEngine.Rollback()` if `POST /api/v1/config/confirm` is not received before expiry.
  - `POST /api/v1/config/compile` performs dry-run validation and returns the compiled `nftScript` without mutating live kernel state.
- **FR-003 (Custom Embedded Binaries, Config Files & Companion Lifecycle)**:
  - `CompanionSupervisor` exposes `Manifest()` and `StatusList()` returning every embedded service declared in `/etc/axonwall/uki-manifest.json` together with its live `running` state.
  - `GET /api/v1/manifest` returns the embedded manifest (SKU, arch, version, features, plugins, binaries with SHA-256, services).
  - `GET /api/v1/companions` lists live companion status; `POST /api/v1/companions` applies `{ "enable": [...], "disable": [...] }` strictly against validated zero-shell paths under `/usr/bin/` or `/usr/libexec/axonwall/`.
- **FR-004 (Compliant Ecosystem OS Configurator & Axonwall Studio)**:
  - `packages/axonwall_lib/src/uki-api/index.ts` (exported as `@axonwall/lib/uki-api`) provides Zod schemas (`UkiDesiredConfigSchema`, `UkiPortForwardRuleSchema`, `UkiFilterRuleSchema`, `UkiTunnelRequestSchema`) and `translateDesiredStateToUkiConfig(state, options)`.
  - `apps/axonwall-controller` provides `requestDirectUkiApi` (`src/uki-client.ts`), admin-authenticated `POST /api/v1/fleet/uki-api` (routing either by `satelliteId` over `UKI_API_REQUEST` or by `targetUrl` over HTTPS/mTLS), and CLI subcommand `axonwallctl uki`.
  - **Axonwall Studio** unifies `/system/kernel` (host kernel hardening) and `/fleet/uki-builder` (custom UKI builder supporting `extraBinaries`, `extraFiles`, `extraServices`, plus the live **UKI API Configurator** tab backed by RBAC-guarded `/api/fleet/uki-api`).

## Worked Input/Output Examples

### Example 1: Reject Unauthenticated UKI API Access
**Input / Command:**
```bash
curl -sk "https://10.0.0.1:8443/api/v1/status"
```
**Expected Output:**
```json
{"error":"Unauthorized: valid mTLS client certificate or API bearer token required"}
```
HTTP status `401`.

### Example 2: Dry-Run Compile Declarative UKI Firewall Configuration
**Input / Command:**
```bash
curl -sk -X POST -H "Authorization: Bearer $AXONWALL_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"wanInterface":"eth0","lanInterface":"eth1","portForwards":[{"proto":"tcp","wanPort":443,"targetIp":"10.0.0.10","targetPort":443,"comment":"web"}]}' \
  "https://10.0.0.1:8443/api/v1/config/compile"
```
**Expected Output:**
```json
{
  "valid": true,
  "nftScript": "table inet axonwall {\n...\n}"
}
```
HTTP status `200`. Invalid identifiers (for example `"wanInterface":"eth0; drop table"`) return HTTP `400` with `{"valid":false,"error":"..."}`.

### Example 3: Inspect Embedded Custom Companion Services
**Input / Command:**
```bash
curl -sk -H "Authorization: Bearer $AXONWALL_API_TOKEN" \
  "https://10.0.0.1:8443/api/v1/companions"
```
**Expected Output:**
```json
{
  "companions": [
    {
      "id": "my-metrics",
      "binary": "/usr/bin/my-metrics",
      "restart": "on-failure",
      "autoStart": true,
      "running": true
    }
  ]
}
```
HTTP status `200`.

## Edge & Error Cases

- Wildcard `-api-listen` addresses (`0.0.0.0:8443`, `[::]:8443`, `:8443`) fail startup validation unless `-api-allow-any` is explicitly passed.
- Unauthenticated Cloud-Init IMDS payloads MUST ignore `apiListen`, `standalone`, and token/cert fields.
- Management port `apiListenPort` is only auto-allowed on non-WAN interfaces (`lan`/`mgmt`) unless explicit `apiAllowCidrs` entries permit WAN source prefixes.
- Controller proxy `POST /api/v1/fleet/uki-api` rejects unauthenticated callers (`401`) and rejects paths outside `/api/v1/*` and `/openapi.json` (`400`, no `..` traversal or scheme smuggling).
- Custom companion specs referencing shells (`sh`, `bash`, `ash`, `dash`, `zsh`, `busybox`) or binaries outside `/usr/bin/` and `/usr/libexec/axonwall/` are rejected fail-closed.
- Request bodies to the UKI API are bounded to `1 MiB` (`io.LimitReader`).

## Anti-Erosion & Module Boundaries

- **Axonwall Proper (`apps/axonwall-satellite` + `packaging/edge-uki`)**: Zero Node.js/TypeScript runtime dependency, `CGO_ENABLED=0`, cohesive helpers (`<= 80` lines) across `engine/uki_config.go`, `engine/uki_openapi.go`, `engine/uki_api.go`, and `engine/companions.go`.
- **Ecosystem OS Library (`packages/axonwall_lib/src/uki-api`)**: Pure Zod schemas and `DesiredState` → `UkiDesiredConfig` translation with zero syscalls or shell execution.
- **Control Plane & UI (`apps/axonwall-controller`, `apps/axonwall`)**: Authenticated proxies and **Axonwall Studio** UI talking to the UKI exclusively through the documented API contract.
