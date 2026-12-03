# Longtua POS — Flutter App Plan

Status: draft v1. Based on a read of the uploaded web repo (`longtuapos`, Next.js 16 + PostgreSQL). Nothing was built, run or tested yet; web tests and builds were not executed (no `node_modules`). Standing rules are in `agent.md`.

## 1. Goal
A Flutter POS app (Android first, iOS ready) that shop owners buy as part of the existing Longtua subscription. It sells offline, syncs to the existing web system, prints receipts through native hardware adapters, and owners see everything in the existing web back office.

## 2. What the web already provides
| Area | Existing | Reuse |
|---|---|---|
| Tenancy | tenants, memberships, roles, permissions | as is |
| Locations | branches, registers (device unit), `printer_config` | register = licensed device |
| Plans | `plan_versions` limits and features; subscriptions with trial/active/grace | as is |
| Sales | `createSale` with server price validation, discounts, refunds, `requestId` idempotency | wrap in new API |
| Shifts | open/close, cash movements, one open shift per register | wrap in new API |
| Owner views | dashboard, sales history, shifts, branch reports, billing | no new reports needed |
| Printing | Epson ePOS over LAN | app reads same config |

## 3. Gaps to close
| # | Gap | Change |
|---|---|---|
| G1 | Cookie-only session, no token in JSON | App login returning a per-device token; Bearer auth |
| G2 | Server `now()` sets `created_at` and business date | Accept validated `occurredAt` for app sales |
| G3 | Sale needs a server-side open shift | Sync shift open/close before sales; define late-shift rules |
| G4 | Price change or inactive item gives 409 | Policy flag; default reject for review (OPEN) |
| G5 | Expired subscription blocks writes; no offline policy | Return expiry dates; app enforces approved offline rule (OPEN) |
| G6 | `sale_no` is server-assigned | Temporary local number on offline receipts; map after sync |
| G7 | No catalog delta, no version | `catalog?since=cursor` with tombstones |
| G8 | Thai-only errors, no codes | Add stable `code` to every v1 error |
| G9 | No device registry or revocation | `pos_devices` table, revoke tokens |
| G10 | RPC `action` endpoint, no versioning | New `/api/pos/v1` reusing service modules |

## 4. Decisions needed (see agent.md §12)
D1 price-changed policy · D2 offline license window · D3 `occurredAt` window · D4 one device per register and token lifetime · D5 market (restaurants first?) · D6 printer models and Thai receipt method.
The plan proceeds with the defaults in `agent.md`; every default sits behind a single policy interface so changing it does not change the schema.

## 5. Sync design
```text
App (Drift)                                   Server (/api/pos/v1)
  catalog cache  <------ GET catalog?since=cursor ------  products, toppings, tombstones
  shift events   ------- POST shifts/open|close|cash ---> existing shifts logic
  sales outbox   ------- POST sales (clientSaleId) -----> existing createSale via idempotent()
                 <------ accepted | duplicate | rejected{code} ----
  license state  <------ bootstrap / license ------------ plan, paidThrough, serverTime
```
- Outbox rows are written in the same SQLite transaction as the sale. Order: shift open → sales → cash movements → shift close.
- `clientSaleId` = `requestId`; retries resend the identical payload (the server hashes it).
- Backoff with jitter; `rejected` items go to a review list, never silently dropped.
- Refunds and PromptPay confirmation are online-only in the first release.

## 6. API v1 outline (to be specified in `docs/pos-api-v1.md`)
| Endpoint | Purpose |
|---|---|
| `POST /api/pos/v1/auth/login` | username, password, `installId`, device name → token, expiry, stores |
| `POST /api/pos/v1/auth/logout` | revoke this device token |
| `GET /api/pos/v1/stores/{storeId}/bootstrap` | workstations (branch/register), permissions, plan features, license dates, `serverTime`, catalog cursor, printer config |
| `GET /api/pos/v1/stores/{storeId}/catalog?since=` | products, toppings, product-toppings, categories, deletions, `nextCursor` |
| `POST /api/pos/v1/stores/{storeId}/shifts/open` / `close` / `cash` | shift lifecycle (idempotent) |
| `POST /api/pos/v1/stores/{storeId}/sales` | one sale: `clientSaleId`, `occurredAt`, shift ref, items with toppings and price snapshot, discount, payment |
| `POST /api/pos/v1/stores/{storeId}/sales/batch` | up to N sales; per-item result `accepted`/`duplicate`/`rejected{code}` |
| `GET /api/pos/v1/stores/{storeId}/license` | subscription state for the app to cache |

Common rules: Bearer token; tenant/branch/register verified server-side from the token's device binding; money in integer satang only; every error has `code` + Thai `message`; same permission checks as the web (`sales.create`, `sales.discount`, `shifts.open`, ...).

## 7. Database migrations (additive, outline)
VERIFY column names against `database/postgres-schema.sql` before writing SQL.
- `pos_devices`: tenant_id, register_id, install_id, name, app_version, last_seen_at, revoked_at.
- `sessions`: add nullable `client_type` and `device_id`.
- `sales`: add nullable `occurred_at`, `origin` (`web`/`app`), `synced_at`, `local_receipt_no`, `review_flag` / `price_source`.
- `shifts`: nullable client-side open/close timestamps if the window is accepted (D3).
- Catalog change cursor: confirm `updated_at` or a version column exists on products/toppings/product_toppings (the products table shown has none) and add it with a trigger if missing.
- Update `docs/database-design.md` and the comment SQL in the existing style.

## 8. Phases
| Phase | Scope | Exit criteria |
|---|---|---|
| 0 | Read web repo and findings | Done (this document) |
| 1 | Write `docs/pos-api-v1.md`; owner answers D1–D6 or accepts defaults | Contract reviewed and approved |
| 2 | Web: migrations + `/api/pos/v1` + Vitest cases + device list/sync-origin label in web | `npm run typecheck`, `lint`, `test` pass; cross-tenant, replay, expired-subscription and closed-shift cases covered |
| 3 | Flutter skeleton: structure, Riverpod/GoRouter/Drift/Dio, auth against real API; `longtua_hardware` with Pigeon contracts, fakes, Swift stubs | `flutter analyze` and `flutter test` pass; debug APK builds; login and bootstrap work on emulator |
| 4 | Android printer adapter (Kotlin): discover, connect, print test receipt, cash drawer, status | Test receipt printed on a real printer; Thai output verified; errors typed |
| 5 | POS flows: catalog cache, cart, checkout, shifts, outbox sync, license handling | Offline sale then reconnect creates exactly one server sale; duplicate and rejection paths tested |
| 6 | Validation: tablet/phone layouts, permissions, lost connection, printer faults, performance | Checklist passed on at least one tablet and one phone |
| 7 | Pilot with one real shop | Issues triaged; go/no-go |
| 8 | iOS: Swift adapters on macOS, real devices | Separate approval; not required for the Android release |

Phase 2 (backend) comes before the app so the app is built against a real contract rather than guessed behavior.

## 9. Test plan
- **Server:** idempotent retry returns the same sale; same `requestId` with a different payload gives 409; cross-tenant and cross-register access denied; expired subscription blocked; sale on closed shift rejected with a code; offline sale keeps `occurredAt` and the correct business date; price-changed sale follows the chosen policy.
- **App:** money arithmetic and discount allocation against shared test vectors from the web (`lib/discount.ts`); outbox atomicity (kill the app mid-sale); resume after crash; duplicate sync; token revoked; clock rollback; license expiry.
- **Hardware:** fakes for contract tests (labelled simulated); real-device matrix for printers: success, paper out, cover open, disconnect mid-print, unknown outcome.
- **Integration:** emulator against a staging copy of the web API; never against production data.

## 10. Risks
| Risk | Mitigation |
|---|---|
| Offline sale rejected on sync (price, expired plan, closed shift) | Policy decisions D1–D3; review queue; clear UI |
| Thai text prints wrongly | Raster fallback; verify on real printers early (Phase 4) |
| Two clocks (device vs server) | Server time on every sync; monotonic clock; reject implausible `occurredAt` |
| Breaking the existing web | Additive `/api/pos/v1`; no change to current endpoints; Vitest regression |
| Secrets leaked in uploads | Never read or upload `.env*`; rotate any values that were shared |
| Vendor SDK limits on iOS | Treat iOS hardware as a separate validated phase |

## 11. Out of scope (first release)
Offline refunds, automatic bank confirmation of QR payments, inventory/recipes, loyalty/CRM, multi-currency, kitchen display, iOS production release.

## 12. Inputs still needed from the owner
1. Answers (or approval of defaults) for D1–D6.
2. Printer models and connection types in use.
3. A staging database and API URL for the app to test against.
4. Which shop types are first (restaurants only, or all).
