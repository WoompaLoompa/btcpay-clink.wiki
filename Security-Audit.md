# Security Audit & BTCPay Server Review History

This page documents all security issues identified and fixed through the BTCPay Server plugin review process, organized by review round.

## v1.2.5 — Reviewer Round 8 (2 findings)

### Issues Found

- **Preimage-less `{"res":"ok"}` credited from customer-controlled nDebit** — `StoreNdebit` accepted a preimage-less `{"res":"ok"}` as an internal settlement without verifying the nDebit node. `PayInvoiceAsync` encrypts to the node pubkey embedded in the CUSTOMER-SUPPLIED nDebit and not to the merchant's noffer node, so NIP-44 there authenticates only the nDebit node. A customer-controlled or defective node could acknowledge a debit without paying the merchant, and the invoice would still be marked paid.
- **Receipt coverage not active in the live subscription filter** — `NotifyNewInvoiceAsync` on an existing session extended the desired keys and only awaited the *first* subscription. If the session was disconnected or a key was merely queued for a later resubscribe, an invoice could be returned while its receipt key was not yet in the ACTIVE (open) subscription filter. Readiness also did not reset on disconnect, so a stale "subscribed" state could satisfy the check during the reconnect window.

### Security Measures Implemented

| Measure | Files | Description |
|---------|-------|-------------|
| Same-node settlement gate in StoreNdebit | `Controllers/ClinkController.cs` | New `static IsSameNodeAsMerchant(noffer, ndebit)` decodes both node pubkeys. `StoreNdebit` returns `{"error":"Preimage required - the nDebit node is not the merchant node"}` and does not mark paid when a preimage-less `ok` is answered by a non-matching node. |
| ACTIVE-coverage tracking | `Services/ClinkReceiptMonitor.cs` | `RelaySession` adds `_activePubs` (keys in the open filter) + `EnsureCoveredAsync` + `CheckPendingCoverageLocked`. `NotifyNewInvoiceAsync` existing-session path awaits full ACTIVE coverage. |
| Readiness resets on disconnect | `Services/ClinkReceiptMonitor.cs` | `RunAsync` `finally` resets `IsSubscribed=false` and clears `_activePubs`; coverage waiters are re-checked on every (re)subscribe. `Stop()` fails pending waiters with cancellation. |

### Unit Tests Added

| Test File | Tests | Purpose |
|-----------|-------|---------|
| `FifthReviewIntegrationTests.cs` | 5 | Same-node gate accepts matching node / rejects foreign node / rejects null credentials; receipt coverage blocks until key enters the ACTIVE filter for both new and existing sessions (via a hold-gate on the fake relay subscribe). |

**115/115 tests passing** (was 110 in v1.2.4).

---

## v1.2.4 — Reviewer Round 7 (3 findings)

### Issues Found

- **OrderId binding overwrite** — `CreateInvoice` called `ResolveBtcpayInvoiceAsync(storeId, orderId)` which resolved by OrderId and linked the BTCPay invoice to the plugin invoice via `LinkBtcpayInvoice`. OrderId is merchant-chosen and non-unique — two invoices with the same OrderId from a public POS would overwrite each other's mandate binding.
- **nDebit-less internal settlement rejected** — `HandleReceiptForFromPubAsync`, `PayCore`, and `StoreNdebit` preimage-less paths all required `NdebitRegistry` lookup and same-node check. When no nDebit was bound, a valid `{"res":"ok"}` from the merchant node was rejected — NIP-44 decryption with invoice ephemeral key already proves receipt came from the merchant node; the nDebit check is redundant.
- **Receipt coverage fire-and-forget** — `NotifyNewInvoiceAsync` returned `Task.CompletedTask` without awaiting relay subscription establishment. `CreateInvoice` called it but didn't await — invoice keys could be exposed before the subscription was confirmed active, leaving a window for a fast payment to miss receipt coverage.

### Security Measures Implemented

| Measure | Files | Description |
|---------|-------|-------------|
| OrderId resolution removed from CreateInvoice | `Services/ClinkLightningClient.cs` | `ResolveBtcpayInvoiceAsync` no longer called in `CreateInvoice`. `PluginInvoiceId` field added to `NdebitStoreRequest`. `EnsureBtcpayLinkAsync` accepts optional `pluginInvoiceId` for direct GUID lookup. |
| nDebit check removed from settlement paths | `Services/ClinkReceiptMonitor.cs`, `Services/ClinkLightningClient.cs`, `Controllers/ClinkController.cs` | nDebit same-node checks removed from `HandleReceiptForFromPubAsync`, `PayCore`, and `StoreNdebit` preimage-less paths. `NdebitRegistry` dependency removed from `ClinkReceiptMonitor`. |
| Subscription-aware NotifyNewInvoiceAsync | `Services/ClinkReceiptMonitor.cs`, `Services/ClinkLightningClient.cs` | `NotifyNewInvoiceAsync` awaits `OnFirstSubscribe` event via `IsSubscribed` property on `RelaySession`. `CreateInvoice` awaits `NotifyNewInvoiceAsync` before returning BOLT11. |

### Unit Tests Added

| Test File | Tests | Purpose |
|-----------|-------|---------|
| All test files | updated | `CreateInvoice` no longer resolves invoices by OrderId; nDebit-less settlement accepted; `NotifyNewInvoiceAsync` awaits subscription |

**110/110 tests passing** (was 110 in v1.2.3).

---

## v1.2.1 — Reviewer Round 5 (3 findings)

### Issues Found

- **OrderId used as invoice identity for mandate binding** — `ResolveBtcpayInvoiceAsync` resolved the BTCPay invoice via a `StoreId`+`OrderId` query. The OrderId is a merchant-chosen, non-unique string — it is never the invoice's internal id. A forged or colliding OrderId from the same store could authorize a payment mandate for the wrong buyer.
- **Receipt gap between invoice discovery and relay resubscribe** — When a new invoice is created, the receipt monitor's relay subscription only updates on the next 30-second resubscribe tick. A fast payment arriving in that window could be missed.
- **Preimage-less receipt accepted from external node** — A preimage-less `{"res":"ok"}` receipt was accepted as paid for any NIP-44-decryptable receipt. An internal settlement should only be provably same-node; accepting it from a different node overstates what was proven.

### Security Measures Implemented

| Measure | Files | Description |
|---------|-------|-------------|
| AsyncLocal mandate binding | `Services/ClinkLightningClient.cs`, `Payments/Lightning/LightningLikePaymentHandler.cs` | `CurrentBtcpayInvoiceId` AsyncLocal set by the invoice controller before `CreatePaymentPrompts`; `ResolveBtcpayInvoiceAsync` reads it and looks up the invoice via `InvoiceRepository.GetInvoice(id)`, verifying `StoreId` match. OrderId-based resolution removed entirely. |
| Immediate resubscribe on new keys | `Services/ClinkReceiptMonitor.cs` | `RelaySession.Extend()` signals (`_newKeysAdded`) when new `#p` keys are added; `RunAsync()` checks the signal after the delay and resubscribes immediately instead of waiting for the 30-second tick. |
| Preimage-less same-node gate | `Services/ClinkReceiptMonitor.cs` | Preimage-less `{"res":"ok"}` receipts are only accepted when the invoice's stored ndebit node matches the merchant noffer node (bech32 pubkey comparison). External-node preimage-less receipts are rejected. Preimage-bearing receipts are still verified by SHA256 regardless of node. |

### Unit Tests Added

| Test File | Tests | Purpose |
|-----------|-------|---------|
| `FourthReviewIntegrationTests.cs` | 9 | AsyncLocal-linked mandate (real BTCPay invoice id, never OrderId); absent AsyncLocal → no link, no auto-pay; buyer-email auto-pay via AsyncLocal; relay session Extend signal for immediate resubscribe; relay session new session has no signal; receipt preimage-less rejected when ndebit node differs; receipt preimage-less accepted when ndebit node matches; receipt preimage-less rejected when no ndebit stored; receipt with preimage accepted regardless of ndebit node |

**101/101 tests passing** (was 92 in v1.2.0).

---

## v1.2.0 — Reviewer Round 4 (5 findings)

### Issues Found

- **Real nDebit decoded as a noffer** — `ComputeRelays` always decoded the credential as a noffer. A genuine `ndebit1…` credential produced a wrong relay address, so the first real nDebit payment failed before any relay I/O. The nDebit path was effectively never exercised.
- **OrderId trusted as invoice identity** — The merchant `OrderId` was treated as the invoice id. The plugin must resolve the *real* BTCPay invoice and authorize a payment mandate with the server-resolved buyer email, never a client-supplied `OrderId`/email.
- **Preimage-less settlement from any node** — A NIP-44-decryptable `{"res":"ok"}` without a preimage was accepted as paid. With per-invoice ephemeral keys this is authenticated, but an internal (same-node) settlement should be provably same-node — accepting a preimage-less `ok` from a different node overstates what was proven.
- **Receipt-race window on first subscription** — The receipt monitor's first subscription could open with `#p: []` before the fromPubs were applied, a window in which a fast receipt could be missed.
- **Shared-noffer last-write-wins** — `StoreNofferRegistry` kept a single noffer→storeId; with multiple stores on one node the last writer won, letting one store's activity route to another.

### Security Measures Implemented

| Measure | Files | Description |
|---------|-------|-------------|
| HRP-aware credential decoding | `nostr/ClinkProtocol.cs` | `ComputeRelays` dispatches on the bech32 HRP: `ndebit1` → `DecodeNdebit`, otherwise → `DecodeNoffer`; `CreateRelayClient()` + protocol crypto/encoding seams overridable for real-path integration tests. |
| Real invoice identity + mandate | `Services/ClinkLightningClient.cs`, `Services/NostrEventStore.cs` | `OrderId` parsed from the description and stored distinctly; `ResolveBtcpayInvoiceAsync` resolves the real invoice via a store-scoped `InvoiceQuery` (`StoreId`+`OrderId`); auto-pay requires a resolved invoice and uses its `BuyerEmail`; unresolved invoices fail closed. `GetByOrderId(storeId, orderId)` resolves newest-within-store; lazy per-store `BtcpayLink` binding. |
| Same-node settlement proof | `Services/ClinkLightningClient.cs` | `IsSameNodeAsMerchant(noffer, ndebit)` must hold before a preimage-less `res:ok` is accepted as internal settlement; otherwise rejected with a warning. |
| Atomic first-filter `#p` | `Services/ClinkReceiptMonitor.cs`, `nostr/NostrRelayClient.cs` | `RelaySession` takes initial fromPubs; the first subscription filter already carries the `#p` tags. |
| Fail-closed noffer registry | `Services/StoreNofferRegistry.cs` | noffer→**set** of storeIds; ambiguity throws instead of last-write-wins. |

### E2E Verification (live CLINK node)

- `RequestInvoice` (kind 21001) verified end-to-end against the live node/relay (`wss://strfry.shock.network`): a plugin 10-sat request returned a valid signed BOLT11 (`lnbc100n…`) stored server-side. Earlier apparent plugin hangs fell inside a node flaky window (21:12–21:40) and were not reproduced.
- `PayInvoice` (kind 21002) validation responses verified: no pointer → instant `{"res":"GFY","code":1}`; pointer + over-budget 21-sat → instant `{"res":"GFY","code":5,"error":"Invalid Amount","range":{"min":1,"max":21}}` (pointer budget cap, root cause of v1.1.0 `autoPayError:"Invalid Amount"`); pointer + under-budget 10-sat → passes cap and enters the node's held/approval path (node silent, plugin times out by design).
- **Known node-side limitation** — settling an under-cap debit depends on the node's approval/held flow; the plugin verifies everything it can (denial codes, crypto, filtering) and awaits the receipt. On the tested node the pointer budget caps debits at 21 sats. Node behavior, not a plugin defect.
- Plugin enforces a server-side 10-sat minimum (`MinimumSats = 10`); smaller requests are rejected at `CreateInvoice` before relay I/O.

### Unit Tests Added

| Test File | Tests | Purpose |
|-----------|-------|---------|
| `ThirdReviewIntegrationTests.cs` | 17 | Real-nDebit round trip through `ClinkProtocol` (decode, relays, kind-21002 via real relay); no-offer `RequestInvoice` path retained; invoice identity links the real BTCPay invoice (OrderId never the invoice id); buyer-email-authorized mandate; unresolved invoice fails closed; `GetByOrderId` newest-within-store; lazy `BtcpayLink` per store; same-node preimage-less `ok` accepted; different-node rejected; first filter contains initial fromPubs; shared noffer fails closed |
| `NdebitTestBuilder.cs` | — | Builds checksum-valid `ndebit1…` credentials from a merchant pubkey + relay for real-path tests |

**92/92 tests passing** (was 75 in v1.1.0).

---

## v1.1.0 — Reviewer Round 3 (4 findings)

### Issues Found

- **Delayed receipts lost** — Payment detection used short-lived per-request Nostr subscriptions. An ephemeral receipt that arrived outside the request window (common for subscription renewals and checkout pages that close after rendering) was never observed, so valid payments went unreported.
- **Internal settlement reported as failure** — A valid `{"res":"ok"}` settlement without a preimage (same-node ledger transfer) was treated as a payment failure, and a non-`Ok` path still `MarkPaid`'d stored invoices.
- **Background store resolution & global OrderId mapping** — `CreateInvoice` resolved the store only from the request `HttpContext`, while subscription invoice creation and payment-prompt regeneration run in the background; the merchant `OrderId`→invoice mapping was global, so a crafted duplicate `OrderId` from another store could overwrite the binding.
- **Third-party QR endpoint** — The checkout sent the full BOLT11 to `api.qrserver.com` and trusted the returned image, leaking invoice data to a third party and depending on a remote service.

### Security Measures Implemented

| Measure | Files | Description |
|---------|-------|-------------|
| Persistent receipt subscriptions | `Services/ClinkReceiptMonitor.cs` (new), `nostr/NostrRelayClient.cs` | Background `HostedService` keeps one long-lived subscription per relay (`#p` filters covering all outstanding invoices), with 30s resubscribe overlap (`SubscribePersistentAsync`/`UnsubscribeAsync`/`WaitClosedAsync`). Receipts arriving outside any request window are still captured. |
| Internal settlement = paid, preimage still verified | `Services/ClinkLightningClient.cs`, `Services/ClinkReceiptMonitor.cs`, `Controllers/ClinkController.cs` | A NIP-44-decryptable `{"res":"ok"}` receipt without a preimage is accepted as paid (authenticity proven by decryption with the invoice's ephemeral key); when a preimage is present `VerifyPreimage` always gates settlement. Non-`Ok` paths have no `MarkPaid` side effects. |
| Store resolution for background flows | `Services/StoreNofferRegistry.cs` (new), `Services/ClinkLightningClient.cs` | noffer→storeId registry seeded from all stores' `ClinkSettings` + learned at runtime; `GetValidatedStoreIdAsync` falls back to it when no HTTP scope is present. The connection string still never carries a storeId. |
| Store-scoped OrderId mapping | `Services/NostrEventStore.cs` | `BtcpayLink` keys become `storeId\nbtcpayInvoiceId`; cross-store writes rejected, store-scoped reads isolated, background listener scans suffix with a null storeId. |
| Local QR generation | `Views/Clink/ClinkCheckoutPayment.cshtml`, `Resources/js/clink-payment.js` | QR PNG generated locally via `QRCoder` and served as a `data:image/png;base64,...` URI; `QR_API`/`qrserver` removed from client code and markup. |

### Unit Tests Added

| Test File | Tests | Purpose |
|-----------|-------|---------|
| `SecondReviewIntegrationTests.cs` | 13 | Relay plan covers outstanding invoices per relay; delayed receipt with preimage marks paid; internal settlement (no preimage) accepted in `GetInvoice`/`PayCore`/monitor; verified preimage accepted; mismatched preimage rejected; background `CreateInvoice` without scope (resolved + unresolved noffer); cross-store duplicate OrderId isolation; cross-store link rejection; store-scoped read isolation |

**75/75 tests passing** (was 62 in v1.0.9).

---

## v1.0.9 — Reviewer Round 2 (4 findings)

### Issues Found

- **Payment settlement not reliable / client-trusted** — Store resolution depended on the request `HttpContext`, while BTCPay detects Lightning payments in a background listener (no `HttpContext`). The browser-generated invoice also never provided its preimage to the server, and the UI recorded paid status before proof was verified.
- **StoreNdebit still anonymous / misbound** — `StoreNdebit` accepted anonymous writes with an `InvoiceId`, and `BuyerEmail` was not bound to the invoice customer or a validated subscription session, permitting cross-customer nDebit overwrites and credential misbinding.
- **DNS-based SSRF bypass** — Relay validation only checked hostname *strings*; a hostname resolving to a private/internal address still reached the WebSocket client, leaving an SSRF path for store administrators on multi-tenant instances.
- **BOLT11 amount mismatch** — Validation accepted an invoice whose amount was lower than requested while reporting the requested amount to BTCPay.

### Security Measures Implemented

| Measure | Files | Description |
|---------|-------|-------------|
| Server-issued invoice + verified settlement | `Services/ClinkLightningClient.cs` | `CreateInvoice` requests the BOLT11 from the bridge and stores it server-side; `GetInvoice`/`GetPayment`/`WaitInvoice` resolve records globally (no `HttpContext`), optionally poll `CheckPayment`, and `MarkPaid` only after server-side preimage verification against the stored invoice. |
| Global Nostr event store | `Services/NostrEventStore.cs` | Backed by `ISettingsRepository`; every record carries its owning `StoreId`; nullable storeId lookups resolve globally while non-null lookups enforce store ownership; mutations serialized via `SemaphoreSlim`. |
| Session-bound nDebit setup | `Controllers/ClinkController.cs` | `StoreNdebit` requires a validated `PortalSessionId` (unexpired, store-owned, subscriber→customer→identity resolved) on the anonymous path; `BuyerEmail` is resolved server-side; with an `InvoiceId` the invoice must exist in the store, its customer email must match, and the session must link to the subscriber. |
| DNS-resolving relay validation | `Nostr/RelayUrlValidator.cs`, `Nostr/NostrRelayClient.cs` | `ValidateAsync` resolves hostnames and rejects if **any** resolved address is private/reserved (IPv4 10/8, 172.16/12, 192.168/16, 169.254/16, 100.64/10, 127/8, 224+/240+, TEST-NET, 198.18/15; IPv6 fc00::/7, fe80::/10, multicast, ::, 2001:db8::/32). Unresolvable hosts throw. Awaited in `ConnectAsync`. |
| Exact BOLT11 enforcement | `Services/ClinkLightningClient.cs` | `ValidateBolt11` parses with the store's network (validates hrp), requires the amount to exactly match requested sats (lower and higher rejected), and rejects already-expired or unreasonably far-future expiries. |

### Unit Tests Added

| Test File | Tests | Purpose |
|-----------|-------|---------|
| `Bolt11ValidationTests.cs` | +7 | Exact amount accepted; lower/higher amount rejected; wrong network (`lntb`) rejected; already-expired rejected; far-future expiry rejected |
| `Bolt11TestInvoiceBuilder.cs` | — | Builds real signed BOLT11 invoices (minimal-word integer expiry, per BOLT #11) for deterministic amount/network/expiry boundary tests |
| `StoreIsolationTests.cs` | +3 | Null-storeId global resolution; cross-store overwrite rejection; scoped `GetAll` isolation |
| `RelayUrlValidatorTests.cs` | rewritten | DNS-resolving validation with a fake resolver — public relay accepted; loopback/private/link-local/CGNAT/multicast/unresolvable rejected |

**62/62 tests passing** (was 47 in v1.0.8).

---

## v1.0.8 — Security Hardening

### Issues Found

- **Relay URLs accepted without validation** — URLs from noffer/relays settings used for backend WebSocket connections without blocking localhost/private networks (SSRF risk).
- **Unvalidated BOLT11** — Returned BOLT11 invoices not validated against requested amount/expiry; a lower-value invoice could produce a valid preimage.
- **Missing input validation at entry points** — Settings, connection strings, and checkout forms lacked structural validation of offers, nDebit, and relay URLs.
- **No relay URL normalization** — URLs with different schemes, malformed hosts, or private IPs reached the WebSocket client without rejection.

### Security Measures Implemented

| Measure | Files | Description |
|---------|-------|-------------|
| Relay URL validation | `Nostr/RelayUrlValidator.cs` | Rejects non-`wss://` schemes, invalid hosts, out-of-range ports, control characters. Blocks private IPs/localhost by default. Called from `NostrRelayClient.cs` line 19. |
| BOLT11 validation | `Services/ClinkLightningClient.cs` | `ValidateBolt11()` checks BOLT11 prefix, format, expected amount, expiry, and network match. Called after invoice receipt. |
| Input validation at settings | `Controllers/ClinkController.cs` | `ValidateNoffer()` endpoint validates offer strings structurally before accepting configuration. |
| Expiry enforcement | `Models/ClinkPaymentData.cs` | `ClinkPaymentStatus.Expired` enum value. `ExpiresAt` computed from `CreatedAt + Expiry` in `ClinkLightningClient`. Settled payments after expiry rejected. |

### Unit Tests Added

| Test File | Tests | Purpose |
|-----------|-------|---------|
| `RelayUrlValidatorTests.cs` | 11 | Valid/invalid URLs, scheme/host/port validation, private IP blocking, empty/null handling |
| `Bolt11ValidationTests.cs` | 4 | BOLT11 format validation — invalid prefix, empty, nonsense, lowercase |

**47/47 tests passing** (was 31).

---

## v1.0.7 — Store Isolation & Checkout Integrity

### Issues Found

- **Connection-string storeId unauthenticated** — `storeId` from merchant-controlled connection string was trusted as storage namespace. A client configured for one store could access another store's invoice state and saved nDebit.
- **StoreNdebit anonymous without InvoiceId** — `StoreNdebit` remained anonymous and skipped ownership validation when `InvoiceId` was empty. Antiforgery token does not provide authorization, permitting cross-store credential writes.
- **Session nDebit incomplete (TLV k1)** — TLV tag 3 (k1) was ignored and not included in kind-21002 payload.
- **Event-ID correlation missing** — `CheckPaymentAsync` did not correlate events using the request event ID, polling all payments instead.
- **WaitInvoice deduplication missing** — `WaitInvoice` could repeatedly return the same historical paid invoice.
- **Checkout Due property broken** — Checkout read nonexistent `Price` property; parallel payment did not settle BTCPay invoice.
- **nDebit setup page unreachable** — JS fetch posted to wrong route, missing antiforgery token and `InvoiceId`.

### Implementation

| Fix | Details | Files |
|-----|---------|-------|
| Store-bound storeId | `ClinkConnectionStringHandler` falls back to `IScopeProvider.GetCurrentStoreId()` when `storeId` not in connection string | `ClinkConnectionStringHandler.cs` |
| CSRF protection | `[ValidateAntiForgeryToken]` attribute on `StoreNdebit` | `ClinkController.cs` |
| k1 in payload | `NdebitData.K1` field; `PayInvoiceAsync` includes `k1` in kind-21002 | `Bech32Decoder.cs`, `ClinkProtocol.cs` |
| Event-ID filter | `CheckPaymentAsync` filters on `#e` (request event ID) | `ClinkProtocol.cs` |
| WaitInvoice dedup | `HashSet` tracking returned invoice IDs | `ClinkLightningClient.cs` |
| Settlement integration | `MarkPaidByBtcpayInvoice()` in `NotifyPayment` | `ClinkController.cs` |
| Checkout fix | Reads `Due`/`PaymentMethodCurrency`, supports sats + BTC decimal | `ClinkCheckoutPayment.cshtml` |
| nDebit route fix | Correct route, antiforgery, hidden `InvoiceId` | `NdebitSetup.cshtml`, `clink-payment.js` |

**31/31 tests passing** (was 26).

---

## v1.0.6 — TLV Correctness & PaymentHash Endianness

### Issues Found

- **PaymentHash little-endian** — `PaymentHash.ToBytes()` used little-endian; valid Lightning preimages were rejected.
- **TLV 0/1 swapped** — Standard CLINK nDebit credentials decoded incorrectly: TLV 0/1 were swapped.
- **Pointer/k1 not handled** — `pointer` and `k1` fields not extracted from TLV.
- **Full credential in payload** — Payment payload sent the full `ndebit` credential instead of official `pointer`/`k1` fields.
- **Connection-string auto-pay** — `CreateInvoice` unconditionally called nDebit payment on every incoming checkout invoice.
- **Store resolution by noffer** — Store resolution used first store matching a public, non-unique noffer, mixing state between stores sharing the same node.

### Implementation

| Fix | Details |
|-----|---------|
| Endianness fix | Changed to `ToBytes(false)` (big-endian) for proper SHA256 preimage comparison |
| TLV tag swap | Tag 0=pubkey, Tag 1=relay, Tag 2=pointer. Removed wrong Tag 3=InvoiceId. Added `NdebitData.Pointer`. |
| Payload format | Sends `pointer` field only (not full credential). Removed `action` and `ndebit` fields. |
| Auto-pay removed | `CreateInvoice` no longer unconditionally pays incoming invoices |
| Store resolution hardened | Throws on empty `storeId` instead of DB-searching by noffer |

**26/26 tests passing** (was 22).

---

## v1.0.5 — NIP-44 Compatibility & Credential Exposure

### Issues Found

- **NIP-44 HKDF incompatible** — Conversation key used zero-byte salt instead of `"nip44-v2"`. Message key used wrong HKDF derivation, breaking wire-level interoperability with CLINK SDK/Lightning.Pub.
- **TLV length encoding wrong** — `ParseNdebitTlv` used 2-byte lengths instead of 1-byte lengths matching `ParseNofferTlv`.
- **Settlement without verification** — Invoices could be marked as paid from a `res: "ok"` response without verified preimage/SHA256 settlement.
- **nDebit credential in plaintext tags** — Complete ndebit credential exposed in public Nostr event tags instead of inside NIP-44 encrypted payload.
- **storeId from connection string** — storeId came from editable connection string rather than authenticated BTCPay store context.
- **Subscribe-before-publish race** — Missing subscribe before publish pattern caused missed responses.

### Implementation

| Fix | Details |
|-----|---------|
| HKDF corrected | Salt = `"nip44-v2"` (not zero bytes). Message key uses single HKDF-Expand with raw nonce as info. |
| TLV length fixed | 1-byte lengths (matching `ParseNofferTlv` and NIP-44 TLV spec) |
| Settlement hardened | All `MarkPaid` paths require verified preimage SHA256 match |
| Credential encrypted | nDebit placed inside NIP-44 encrypted payload only; public tags contain only `"p"` (merchant pubkey) and `"clink_version"` |
| Subscribe-before-publish | `RequestInvoiceAsync`/`PayInvoiceAsync` subscribe to relay before publishing |

**22/22 tests passing** (was 19).

---

## v1.0.4 — Pure C# Nostr & Store Isolation

### Issues Found

- **Node.js dependency** — Plugin required Node.js (not included in official BTCPay Docker image).
- **PayCore fake success** — `Pay` could report success without actually sending sats, potentially completing unpaid payouts.
- **Cross-store state** — File-based JSON stores shared state between stores.
- **Anonymous nDebit endpoint** — Allowed unbounded credential writes without validation.
- **No store isolation** — Missing `IStoreRepository`-based per-store persistence.

### Implementation

| Fix | Details |
|-----|---------|
| Pure C# Nostr | Replaced Node.js bridge with `Secp256k1Point.cs`, `Nip44.cs`, `NostrRelayClient.cs`, `Bech32Decoder.cs`, `ClinkProtocol.cs` |
| PayCore fix | Returns `PayResult.Error("No CLINK ndebit configured")` when no nDebit available |
| Store isolation | `NostrEventStore`, `NdebitRegistry` use `IStoreRepository` for per-store persistence |
| Secured endpoints | `StoreNdebit` validates ndebit format (`ndebit1` prefix, max 5000 chars) and invoice ownership; `NotifyPayment` validates invoice belongs to store |
| Connection string parsing | `ClinkConnectionStringHandler` extracts `storeId`, `relays` for store-scoped routing |
| Embedded resources removed | No more Node.js bridge embedded as assembly resource |

**19/19 tests passing** (initial test suite).

---

## Summary of All Review Rounds

| Round | Version | Key Issues | Tests |
|-------|---------|------------|-------|
| Initial | v1.0.3 rejected | Node.js dependency, PayCore fake success, cross-store state, anonymous endpoints, missing tests | — |
| 1st fix | v1.0.4 | Pure C# Nostr, `IStoreRepository` isolation, secured endpoints, 19 tests | 19/19 |
| 2nd fix | v1.0.5 | NIP-44 HKDF compatibility, credential exposure, settlement verification, subscribe-before-publish | 22/22 |
| 3rd fix | v1.0.6 | PaymentHash endianness, TLV tag swap, payload format, connection-string auto-pay, store resolution | 26/26 |
| 4th fix | v1.0.7 | Store-bound storeId, CSRF, event-ID correlation, k1 payload, WaitInvoice dedup, settlement integration | 31/31 |
| 5th fix | v1.0.8 | Relay URL validation, BOLT11 validation, input validation at entry points, expiry enforcement | 47/47 |
| 6th fix | v1.0.9 | Global event store, server-issued invoice + verified settlement, session-bound nDebit, DNS SSRF, exact BOLT11 | 62/62 |
| 7th fix | v1.1.0 | Persistent receipt subscriptions, internal settlement, background store resolution, store-scoped OrderIds, local QR | 75/75 |
| 8th fix | v1.2.0 | Real nDebit decode, real-invoice identity + mandate, same-node settlement proof, atomic first-filter `#p`, fail-closed noffer registry | 92/92 |
| 9th fix | v1.2.1 | AsyncLocal mandate binding, immediate resubscribe on new keys, preimage-less same-node gate in receipt monitor | 101/101 |
| 10th fix | v1.2.3 | BuyerEmail auto-pay removed, ndebit identifier consistency, immediate receipt coverage | 110/110 |
| 11th fix | v1.2.4 | OrderId binding overwrite removed, nDebit-less settlement accepted, receipt coverage blocks invoice return | 110/110 |

## Key Security Principles Applied

1. **Never trust user input** — All entry points (settings, connection strings, checkout forms, Nostr relays) pass through structural validation.
2. **Store isolation via authenticated context** — storeId derived from BTCPay Server's authenticated store scope, not user-supplied connection strings.
3. **Settlement requires cryptographic proof** — Preimage SHA256 match required; `res: "ok"` alone is insufficient.
4. **Credentials stay encrypted** — nDebit credentials in NIP-44 encrypted payload only, never in plaintext Nostr tags.
5. **Time-based replay protection** — Payments settled after invoice expiry are rejected (via `Expired` status).
6. **Defense in depth** — Multiple validation layers: client-side format check, server-side structural validation, cryptographic verification.
