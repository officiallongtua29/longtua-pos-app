# Longtua POS App — Agent Instructions

Keywords: **MUST** = non-negotiable. **SHOULD** = default; deviate only with a stated reason. **VERIFY** = check in the repo or vendor docs before relying on it. **OPEN** = decision not yet made by the owner; do not decide silently.

Companion file: `plan.md` (phases, API v1 outline, migrations, decisions). This file holds the standing rules.

## 1. Objective and architecture (confirmed)
Build a commercial, offline-first POS app for shop owners who subscribe to the existing Longtua SaaS. Use **Cross-platform Architecture with Native Hardware Integration**, developed **Android first, iOS ready**. Do not replace this with separate full native apps or a WebView app.

| Layer | Technology |
|---|---|
| Shared UI and business logic | Flutter / Dart |
| State management | Riverpod |
| Navigation | GoRouter |
| Local database | Drift / SQLite |
| HTTP client | Dio |
| Native bridge | Pigeon / Flutter Platform Channels |
| Android hardware | Kotlin / Android SDK / OEM SDK |
| iOS hardware | Swift / Apple SDK / supported OEM SDK |
| Web back office + API | Existing Next.js (`longtuapos`) |
| Central database | Existing PostgreSQL |

```text
Flutter / Dart (UI + business logic + offline storage + sync)
    -> Hardware abstraction (shared Dart interfaces)
    -> Pigeon / Platform Channels
        -> Android: Kotlin -> Android/OEM SDK -> Hardware
        -> iOS: Swift -> Apple/OEM SDK -> Hardware
```

Non-goals (do not do unless asked): rewriting the web app, new frameworks beyond the table, Kotlin/Swift business logic, iOS production readiness, extra "hardening" phases.

## 2. Existing web system (verified from the uploaded repo; re-verify before relying)
The web is already a multi-tenant POS SaaS (PostgreSQL only). Treat it as the system of record.

- **Hierarchy:** tenant (store) → branches → registers (point-of-sale devices) → shifts → sales. Memberships link identities to tenants with roles and permissions. Super Admin is separate from store roles.
- **Plans:** `plan_versions` limit branches, members and registers (`max_branches`, `max_members`, `max_registers`) and gate features (`reports`, `multi_branch`, `epos_print`, `custom_roles`). Subscriptions have `trialing`, `active`, `grace`, `canceled` states; writes are refused when expired (`requireWritable`). **A register is the licensed device unit.** Reuse this; do not invent a parallel license table without approval.
- **API today:** one RPC-style endpoint, `/api/stores/{storeId}/pos` (`action` in query/body), cookie session (`longtua_session_token`), branch/register via `x-longtua-branch` / `x-longtua-register` headers, Thai-only error messages, no error codes, no API version. Login sets the token only in a cookie.
- **Sales:** `createSale` validates prices and totals on the server, needs an **open shift** for the register, and returns 409 if a price changed or an item is inactive. Dedup uses `requestId` (16–100 chars of `[a-zA-Z0-9_-]`); retrying with the same id and a different payload returns 409. `created_at`, business date and `sale_no` come from the server clock/counter. Payment methods: cash and PromptPay QR (manual confirmation; QR is not proof of payment).
- **Money:** stored as integer satang in the database; some JSON responses return baht decimals (`price/100`). The app uses integer satang only.
- **Printing:** web uses Epson ePOS over LAN; printer settings live in `registers.printer_config`. The app reads the same settings and prints through native adapters.
- **Web stack notes:** Next.js 16 with `proxy.ts`, React 19, `pg`, Vitest. The web `AGENTS.md` says this Next.js has breaking changes: before writing web code, read the guides in `node_modules/next/dist/docs/` and run `npm install` first.

## 3. Project structure
Adapt to Flutter/plugin conventions. **Inspect the repository first.** Do not overwrite existing work. If a native-only Android project exists, propose a migration plan and wait for approval.

```text
longtua-pos-app/
├── lib/
│   ├── main.dart
│   ├── app/                    # router, theme, DI/providers root
│   ├── core/
│   │   ├── network/            # Dio, auth interceptor, API client, error mapping
│   │   ├── database/           # Drift schema, DAOs, migrations
│   │   ├── sync/               # outbox, sync engine, backoff
│   │   ├── money/              # satang money type, rounding rules
│   │   └── errors/             # typed failures (no raw exceptions to UI)
│   └── features/
│       ├── auth/  pos/  products/  sales/  shifts/
│       ├── payments/  device_license/  settings/
├── packages/
│   └── longtua_hardware/
│       ├── lib/{contracts,models,generated,testing}/   # testing/ = fakes, test-only
│       ├── pigeons/  android/  ios/  test/
├── android/  ios/              # thin Flutter hosts
├── assets/  test/  integration_test/
└── pubspec.yaml
```
Features SHOULD use `data/ domain/ presentation/`; widgets contain no DB, HTTP or platform calls.

## 4. Ownership and boundaries
- **Dart** owns sales, cart, pricing display, discounts, payment records, shifts, permission UI, local persistence, sync, receipt model and presentation. Never duplicate business logic in Kotlin or Swift.
- **Kotlin** owns Android discovery, runtime permissions, connection lifecycle, SDK calls and hardware I/O. **Swift** owns the iOS equivalents when implemented.
- Native code lives in the local `longtua_hardware` plugin; host apps stay thin. Screens never call vendor SDKs or platform channels directly.
- **The server is the authority** for authentication, authorization, tenant/branch/register scope, subscription/license status and final transaction validation. The app mirrors rules for speed and offline use but never overrides the server.
- **Backend changes (additive only):**
  - Add the app API as a new versioned surface, `/api/pos/v1/...`, that reuses the existing service modules (`lib/postgres/sales.ts`, `shifts.ts`, `catalog.ts`, `auth.ts`). Do not change the behavior or response shape of existing web endpoints.
  - Database changes are new additive SQL files in `database/` (nullable columns, new tables, new indexes) with comments in the existing style. No destructive migrations without approval.
  - Keep tenant isolation: every query filters by `tenant_id`; never take tenant, branch, register or role from the request body without server-side verification.
  - Web changes SHOULD stay minimal (device list, sync-origin labels). Owners already see sales, reports and shifts in the existing web pages; synced app sales must appear there without a separate reporting path.
  - Write the contract in `docs/pos-api-v1.md` in the web repo before implementing it in the app.

## 5. Hardware contract
Shared typed models and async interfaces cover discovery, capabilities, connect/disconnect, status, printing, cash drawer, scanner events.

```dart
abstract interface class PrinterService {
  Future<List<PrinterDevice>> discover();
  Future<PrinterCapabilities> getCapabilities(String deviceId);
  Future<void> connect(String deviceId);
  Future<void> disconnect();
  Future<PrintResult> printReceipt(Receipt receipt);
  Future<void> openCashDrawer();
  Future<PrinterStatus> getStatus();
  Stream<HardwareEvent> get events;
}
```

- Pigeon is the single source of truth; generate Dart/Kotlin/Swift together; never hand-edit generated files; commit the generation command. Use typed event streams (Pigeon event channel API if the pinned version supports it — VERIFY — otherwise EventChannel).
- Detect capabilities; never assume every printer supports every transport, paper width, cutter or drawer. Android targets USB, Bluetooth Classic/BLE, LAN and OEM SDKs as supported. iOS targets supported BLE, LAN and vendor SDKs; do not assume generic Bluetooth Classic or USB on iOS.
- Keep transport/vendor adapters separate from business logic. Avoid class names that clash with Android SDK classes (`UsbManager`, `BluetoothManager`).
- **Receipts:** Dart builds a structured `Receipt`; native adapters turn it into device commands. Thai text is the main risk (printer code pages such as CP874/TIS-620 vary). Support capability-based choice between native text with a verified code page and raster rendering. Do not claim Thai printing works until verified on a real printer. Existing Epson ePOS printers configured in `printer_config` are the first target (VERIFY the models).
- All hardware I/O is async, off the UI thread, with timeouts, cancellation and lifecycle cleanup.
- Errors are a closed set: `unsupported`, `permissionDenied`, `disconnected`, `timeout`, `deviceError(code)`, `notImplemented`, `unknownOutcome`, each mapped to an actionable message.
- **Never report a successful print because bytes were queued.** Report only what the device confirms, otherwise `unknownOutcome`. Never auto-retry an ambiguous print; reprint is an explicit, logged, marked-as-copy action.
- No fake successful hardware operations in production. Fakes live in `testing/`.

## 6. Android First, iOS Ready
- Develop on Windows (VS Code/Codex, Android Studio SDK/emulator, Flutter CLI). Build and test Android first; do not require macOS for Android work.
- Keep the iOS host, Swift registration, shared contracts and stubs from day one. Swift stubs return explicit `notImplemented`/`unsupported`. Do not present iOS as production ready.
- iOS compile, signing, simulator and native validation need macOS/Xcode; hardware validation needs real iPhone/iPad and peripherals.
- Proposed minimum Android is API 24 (Android 7). VERIFY against the pinned Flutter version, dependencies and OEM SDKs; report conflicts, do not silently raise it. Keep a tested-hardware matrix (model, firmware, transport, result, date).
- Adaptive layouts for tablet landscape/portrait and phone; Thai text must not clip with larger text scale.

## 7. Offline-first and data integrity
**Local-first**
- Read products and compute cart totals locally; no round trip per tap.
- Complete a sale in **one SQLite transaction** that writes the sale, lines, payments, shift effects and an outbox record together.
- Money is integer satang in a dedicated type; rounding and discount allocation reuse the web rules (`lib/discount.ts`: discount allocated across lines; port with shared test vectors, VERIFY parity). Store timestamps in UTC; show them in the store timezone.

**Sync contract (to implement against the server)**
- `clientSaleId` (UUID) is sent as the server `requestId`. A retry MUST resend the identical payload, otherwise the server returns 409. Never regenerate ids on retry.
- Send `occurredAt` (device time) with each offline sale; the server validates it against an accepted window (**OPEN**) and records it, so business date and shift are right. Do not rely on server `now()` for offline sales.
- Sync order is strict: open-shift events → sales → cash movements → close-shift. Never submit a sale for a shift the server does not know.
- Receipt numbers: the server assigns the real `sale_no`. Offline receipts carry a clearly temporary local number; map it to the real number after sync.
- Sync states: `pending`, `syncing`, `synced`, `failed` (retryable), `rejected` (needs a human). Rejections show a stable error `code`, are visible and recoverable, and never silently drop a sale.
- **Price/menu changed while offline (OPEN).** The server currently rejects with 409. Until the owner chooses a policy, implement it behind one policy interface and default to *rejected for review*, never to silently re-pricing a completed sale.
- **License expiry (OPEN).** Do not invent grace periods. Proposed default pending approval: the server returns `paidThrough` / `trialEnd` / `graceUntil` on sync; the app may sell offline only until the latest server-provided date it knows, and blocks new sales after that. Guard against local clock rollback (compare with last server time and a monotonic clock).
- Never delete unsynced records on logout, app update or DB migration without an approved recovery policy. Drift migrations are versioned and tested with data from earlier schemas.
- Offline payments reflect real capability: cash may be recorded offline; PromptPay QR must stay "awaiting confirmation" unless a person confirms it; never label unverified electronic payments as paid.
- Sale completion and receipt printing are separate; a print failure never erases or duplicates a sale.

**Security**
- Use a per-device token (Bearer) from the app login endpoint, stored in platform secure storage (Keystore/Keychain). Support server-side revocation. Never put secrets or tokens in source, logs, crash reports or plain-text local DB. Do not log customer data or full receipts.
- Never read, print, commit or upload `.env*` files from the web repo.

## 8. Implementation order
1. Inspect both repos and toolchain (`flutter doctor -v`). Done for the web repo; re-check it for changes.
2. Backend first: write `docs/pos-api-v1.md`, then additive migrations and `/api/pos/v1` with tests (`plan.md` phases 1–2).
3. Flutter skeleton, `longtua_hardware` with Pigeon contracts, fakes and Swift stubs; connect to the real API.
4. Android hardware adapters; verify on real printers/scanners.
5. POS flows, local DB, sync, login, shift, license, with tests.
6. Validate responsive UI, offline/reconnect, integrity, permissions, hardware errors, performance.
7. Swift adapters and validation on macOS when iOS starts; test on real Apple devices.

Work one step at a time; report a step before starting the next unless told otherwise.

## 9. Working rules and acceptance criteria
- Read existing code before editing; preserve working behavior. Focused changes only; no unnecessary refactors or frameworks. Add a dependency only if needed; confirm it exists on pub.dev (or npm), is maintained, has an acceptable license, and pin the version. Never invent package names.
- **App checks:** `flutter analyze`, `flutter test`, `flutter build apk --debug` when the environment permits; integration tests and real-device hardware tests where relevant. Run CLIs non-interactively.
- **Web checks** (web repo): `npm run typecheck`, `npm run lint`, `npm test`. Add Vitest cases for every new API behavior: idempotent retry, duplicate payload mismatch, cross-tenant access denied, expired subscription, closed shift, price-changed rejection.
- Report exact commands and actual results; never fabricate passes. If something cannot run, say why. Label simulated hardware success separately from hardware-verified results. Never claim iOS builds or hardware tests passed on Windows without remote macOS/device evidence.
- Cover: denied permissions, lost connection, printer errors (paper out, cover open), unknown print outcome, offline sale, duplicate sync, crash mid-sale, license expiry, token revoked.
- **Ask before proceeding** when an API contract is unclear, a business rule (tax, rounding, discount, license, price policy) is unspecified, a change touches working web behavior, or a decision is irreversible (schema, data deletion).
- **Definition of done:** scope met; analyze/tests pass or failures explained; generated files untouched by hand; no secrets or PII in logs; open decisions listed.
- Final report: changed files (both repos), architecture impact, tests run with results, failures/blockers, assumptions, unresolved decisions. Stop when scope is met.

## 10. Language and tooling rules

**Dart / Flutter**
- Use Dart 3 features (sealed classes, patterns, records); prefer `final`. Business logic lives in notifiers/use cases/repositories behind interfaces.
- Expose async data as `AsyncValue`/streams with explicit loading, error and empty states.
- Code generation runs through `build_runner`; never hand-edit generated files; decide once whether they are committed.
- Drift: inspect the schema first; multi-table writes in transactions; version schemas with migration tests; validate generated code after every change.

**Kotlin (Android plugin)**
- Structured concurrency; no `GlobalScope`. The plugin owns a `CoroutineScope` created on engine attach and cancelled on detach. Inject dispatchers; hardware I/O on an IO dispatcher.
- Wrap SDK/USB/Bluetooth callbacks as Flows (`callbackFlow` with `awaitClose` to unregister), then forward to Dart on the main thread.
- Do not swallow `CancellationException`; release connections and receivers on cancel, detach and background. No leaked Activity context.
- Runtime permissions depend on API level (Bluetooth scan/connect on newer Android, USB permission via intent). VERIFY per target API; surface `permissionDenied`.
- Test with test dispatchers and fake adapters; one adapter interface per transport/vendor.

**Swift (iOS plugin)**
- Prefer Swift 6 language mode with strict concurrency where the toolchain allows (VERIFY). Actors for connection state, `Sendable` across boundaries; `@preconcurrency` only for third-party SDKs, with a note to remove it.
- Return to the main thread before calling Flutter. Declare `Info.plist` usage strings (Bluetooth, local network); VERIFY whether target printers need an accessory-program approval.
- Stubs return `notImplemented`/`unsupported` and never simulate success.

**TypeScript (web repo changes)**
- Match existing style (Prettier, ESLint, Thai user-facing messages, comments in the SQL files). Reuse `idempotent()`, `requirePermission`, `requireWritable`, `resolveContext`; do not bypass them. Keep `tenant_id` filters on every query.
- New API errors carry a stable machine `code` in addition to the Thai message.

## 11. Keeping this file effective
- Codex and similar agents read `AGENTS.md`; Claude Code reads `CLAUDE.md`. In the app repo keep this as `AGENTS.md` (with `CLAUDE.md` pointing to it). The web repo already has its own `AGENTS.md`; do not overwrite it, add a short section instead.
- Keep this file short. Move long task procedures into on-demand skills (`.agents/skills/<name>/SKILL.md`): `pigeon-hardware-bridge`, `drift-offline-sales`, `sync-outbox`, `printer-adapter`, `pos-api-v1`, `swift-ios-stub`, `release-checklist`.
- Community skills are instructions the agent will follow. Read each one and check its license before adopting; copy only the rules that fit, and never let a generic skill override sections 4, 5 and 7.

## 12. Open decisions (resolve before production)
| Decision | Status |
|---|---|
| Price/menu changed while offline: reject for review vs honor the price at sale time | OPEN (default: reject for review) |
| License expiry while offline: allowed window | OPEN (proposed: sell only until last server-provided expiry date) |
| Accepted window for device `occurredAt` | OPEN |
| One active device per register, and token lifetime/revocation rules | OPEN |
| Target market: restaurants first (toppings, per current web) vs all shop types | OPEN |
| Exact printer/OEM models and transports (existing Epson ePOS first) | OPEN — verify on real printers |
| Thai receipt rendering (code page vs raster) | OPEN — verify on real printers |
| Minimum Android/iOS versions; iOS release schedule | proposed API 24; verify |
| Payment integration beyond cash and manual PromptPay confirmation | OPEN |
| Tax/receipt legal format | OPEN — do not assume |

The folder layout and Riverpod/Drift/Dio/GoRouter choices are recommended defaults, not evidence that anything is installed or implemented.
