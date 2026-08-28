# Changelog

## v1.2.5

### What's Changed

- **Same-node settlement gate restored for `StoreNdebit`** — A preimage-less `{"res":"ok"}` is again only accepted as an internal (same-node ledger) settlement when the node that answered provably matches the merchant's node. `PayInvoiceAsync` encrypts to the node pubkey embedded in the CUSTOMER-SUPPLIED nDebit, not to the merchant's noffer node — so NIP-44 there authenticates the nDebit node, not the merchant. A customer-controlled or defective node could acknowledge the request without paying the merchant. New internal helper `IsSameNodeAsMerchant(noffer, ndebit)` decodes both node pubkeys; `StoreNdebit` rejects a preimage-less `ok` from a non-matching node with `{"error":"Preimage required - the nDebit node is not the merchant node"}` and does not mark the invoice paid.
- **Receipt coverage is ACTIVE, not just queued** — `RelaySession` now tracks `_activePubs` (the keys in the currently-open subscription filter) separately from the desired `_fromPubs` set. `EnsureCoveredAsync(keys)` completes only once all keys are in the ACTIVE filter. `NotifyNewInvoiceAsync` on an existing session delegates to `EnsureCoveredAsync`, so an invoice is never returned while its receipt key is only queued for a later resubscribe.
- **Readiness resets on disconnect** — `RelaySession.RunAsync` `finally` resets `IsSubscribed=false` and clears `_activePubs` when the connection drops. A new invoice created during the reconnect window waits (via `EnsureCoveredAsync`) until a live subscription covering its key is re-established on reconnect, rather than being satisfied by a stale subscription.
- **Fail-fast on teardown** — `RelaySession.Stop()` fails any pending coverage waiters with cancellation so `CreateInvoice` surfaces teardown rather than hanging.
- **Test seam** — `ClinkReceiptMonitor` and `RelaySession` accept a `Func<NostrRelayClient>` factory; `NostrRelayClient` methods are virtual so integration tests can drive a fake relay.

### Security

- A customer-supplied nDebit that answers with a preimage-less `{"res":"ok"}` from a foreign/defective node can no longer credit the invoice — a real BOLT11 preimage is required unless the node provably matches the merchant's node.
- Subscription readiness now reflects a live, key-covering connection, and resets on disconnect, so a BOLT11 is only returned once its receipt key is in the ACTIVE filter.

### Unit Tests

- 115/115 tests passing — new `FifthReviewIntegrationTests` (5 tests: same-node gate accepts matching node / rejects foreign node / rejects null credentials; receipt coverage blocks until key enters the ACTIVE filter for both new and existing sessions).

## v1.2.4

### What's Changed

- **OrderId binding overwrite removed** — `ResolveBtcpayInvoiceAsync` removed from `CreateInvoice` entirely. OrderId-based resolution during invoice creation is eliminated — two invoices with the same OrderId from a public POS no longer overwrite each other's mandate binding. Added `PluginInvoiceId` field to `NdebitStoreRequest`; `EnsureBtcpayLinkAsync` now accepts an optional `pluginInvoiceId` for direct GUID lookup. `StoreNdebit` provides the plugin invoice GUID for direct resolution.
- **nDebit-less internal settlement accepted** — Removed nDebit same-node checks from `HandleReceiptForFromPubAsync`, `PayCore`, and `StoreNdebit` preimage-less paths. A preimage-less `{"res":"ok"}` receipt is accepted without requiring an nDebit to be bound — NIP-44 decryption with the invoice's ephemeral key already proves receipt came from the merchant node. `NdebitRegistry` dependency removed from `ClinkReceiptMonitor`.
- **Receipt coverage blocks invoice return** — `NotifyNewInvoiceAsync` now awaits relay subscription establishment via the new `IsSubscribed` property and `OnFirstSubscribe` event on `RelaySession`. `CreateInvoice` awaits `NotifyNewInvoiceAsync` before returning BOLT11 — invoice keys are covered before the payment request is exposed.

### Security

- OrderId is metadata, not an invoice identifier: `CreateInvoice` no longer resolves BTCPay invoices by OrderId, eliminating the root cause of wrong mandate bindings.
- Preimage-less internal settlements no longer depend on nDebit binding state — NIP-44 decryption with invoice ephemeral key is sufficient proof.
- Receipt subscription is confirmed active before the BOLT11 is returned to the caller — no fire-and-forget.

### Unit Tests

- 110/110 tests passing: all test files updated for `CreateInvoice` no longer resolving invoices, nDebit-less settlement accepted, and `NotifyNewInvoiceAsync` awaiting subscription establishment.

## v1.2.1

### What's Changed

- **AsyncLocal mandate binding** — `ResolveBtcpayInvoiceAsync` no longer queries by OrderId. The invoice controller sets `LightningLikePaymentHandler.CurrentBtcpayInvoiceId` (an `AsyncLocal<string>`) before calling `CreatePaymentPrompts`. The resolution method reads the AsyncLocal and looks up the invoice via `InvoiceRepository.GetInvoice(id)`, verifying `StoreId` match. The OrderId is still stored in event data for the controller's lazy `BtcpayLink` binding, but mandate auto-pay never depends on it.
- **Relay session immediate resubscribe** — `RelaySession.Extend()` now signals (`_newKeysAdded`) when a genuinely new `#p` key is added to the filter. `RunAsync()` checks this signal after the delay and resubscribes immediately — a fast payment after a new invoice is discovered is captured without waiting for the 30-second tick.
- **Preimage-less same-node gate in receipt monitor** — `ClinkReceiptMonitor` now requires `NdebitRegistry` and checks `IsSameNode(noffer, storeNdebit)` before accepting a preimage-less `{"res":"ok"}` as internal settlement. A preimage-less receipt from a different node is rejected with a warning. Preimage-bearing receipts are still verified by SHA256 regardless of node.

### Security

- Mandate binding is tied to the actual BTCPay invoice via AsyncLocal server-owned context, never to the merchant OrderId.
- Receipt monitoring covers the gap between new invoice discovery and relay resubscribe via immediate resubscribe signaling.
- Preimage-less internal settlements are restricted to the merchant's own node — external nodes cannot credit invoices.

### Unit Tests

- 101/101 tests passing (was 92 in v1.2.0 — new `FourthReviewIntegrationTests` (9): AsyncLocal-linked mandate, absent AsyncLocal fail-closed, buyer-email auto-pay via AsyncLocal, relay session immediate resubscribe signal, receipt monitor preimage-less same-node gate (4 cases)).

## v1.2.0

### What's Changed

- **Real nDebit payment path** — `ClinkProtocol.ComputeRelays` decodes a credential by its own HRP (`ndebit1` → `DecodeNdebit`, otherwise → `DecodeNoffer`). A real nDebit was previously mis-decoded as a noffer, so the first nDebit payment would fail before contacting a relay. `CreateRelayClient()` and the crypto/encoding seams are overridable so integration tests exercise the production round trip.
- **Invoice identity, not OrderId** — `ClinkLightningClient` parses the merchant `OrderId` from the invoice description (`Order ID: …`) and stores it as an `OrderId` field, distinct from the invoice id. `ResolveBtcpayInvoiceAsync` looks up the **real BTCPay invoice** via a store-scoped `InvoiceQuery` (`StoreId` + `OrderId`) and returns `ResolvedBtcpayInvoice { Id, BuyerEmail }`. Auto-pay requires a resolved invoice and authorizes the nDebit mandate with the server-resolved **buyer email**; unresolved invoices fail closed. `NostrEventStore.GetByOrderId(storeId, orderId)` resolves the newest record within a single store; the `BtcpayLink` binding is resolved lazily by `OrderId` per store.
- **Same-node internal settlement proof** — A preimage-less `{"res":"ok"}` is accepted as an internal settlement only when the paying nDebit's node provably matches the merchant noffer's node (`IsSameNodeAsMerchant`). A preimage-less `ok` from any other node is rejected with a warning. Preimages, when present, are always verified against the stored invoice.
- **Atomic first-filter `#p`** — `ClinkReceiptMonitor`'s `RelaySession` is constructed with its initial fromPubs, so the first subscription filter already carries the `#p` ephemeral fromPub tags. No `#p: []` interval exists during which a fast receipt could be missed.
- **Fail-closed noffer registry** — `StoreNofferRegistry` now maps a noffer to the **set** of storeIds using it. A shared noffer no longer resolves to the last writer; background flows throw (fail closed) until the store ambiguity is resolved.

### Security

- Settlement authenticity is tied to the real BTCPay invoice: only a store-scoped `StoreId`+`OrderId` lookup can authorize a payment, and the buyer email is server-resolved — a client-supplied email or OrderId alone cannot authorize a mandate.
- Preimage-less internal settlements are restricted to provably same-node ledger moves.
- A shared noffer cannot cause cross-store mis-routing of receipts or payments; ambiguity fails closed instead of last-write-wins.
- The first relay subscription is atomic with its `#p` filters, so receipts cannot be lost to a subscription-setup race.

### E2E Verification (live CLINK node)

- `RequestInvoice` (kind 21001) verified end-to-end against the live node/relay (`wss://strfry.shock.network`): plugin requested 10 sats and received a valid signed BOLT11 (`lnbc100n…`) stored server-side. Earlier apparent plugin hangs fell inside a node flaky window (21:12–21:40) and were not reproduced.
- `PayInvoice` (kind 21002) validation responses verified:
  - no pointer → instant denial `{"res":"GFY","code":1}` (unauthorized, by design);
  - pointer + over-budget 21-sat invoice → instant denial `{"res":"GFY","code":5,"error":"Invalid Amount","range":{"min":1,"max":21}}` (pointer budget cap — root cause of the v1.1.0 `autoPayError:"Invalid Amount"`);
  - pointer + under-budget 10-sat invoice → passes the cap and enters the node's held/approval path (node stays silent; plugin times out by design).
- **Known node-side limitation** — settlement of an under-cap debit depends on the node's approval/held flow; the plugin verifies everything it can (denial codes, crypto, filtering) and awaits the receipt. On the tested node, the pointer budget caps debits at 21 sats. This is node behavior, not a plugin defect.
- Plugin enforces a server-side 10-sat minimum (`MinimumSats = 10`); smaller requests are rejected at `CreateInvoice` before any relay I/O.

### Unit Tests

- 92/92 tests passing (was 75 in v1.1.0 — new `ThirdReviewIntegrationTests` (17) + `NdebitTestBuilder`: real-nDebit round trip through `ClinkProtocol`, real-invoice identity/mandate, same-node internal-settlement proof, atomic first-filter `#p`, fail-closed shared-noffer resolution).

## v1.1.0

### What's Changed

- **Persistent receipt subscriptions** — A new background `ClinkReceiptMonitor` keeps one long-lived Nostr subscription per relay (keyed by `#p` ephemeral fromPub filters for all outstanding invoices) instead of relying on short-lived per-request subscriptions. A receipt that arrives after the request that issued the BOLT11 has completed is still captured. Subscriptions are re-opened every 30s with overlap (subscribe-before-unsubscribe), so no window is ever unsubscribed.
- **Internal settlements treated as paid** — A NIP-44-decryptable `{"res":"ok"}` receipt without a preimage is now accepted as paid: a debit and the merchant on the same CLINK node settle as a ledger transfer with no Lightning preimage. The preimage, when present, is always verified against the stored invoice via `VerifyPreimage`. Applied in `GetInvoice`, `WaitInvoice`, `PayCore`, `ClinkReceiptMonitor`, and the `StoreNdebit` auto-pay branch.
- **Background store resolution** — Invoice creation from background services (subscription renewals, payment-prompt regeneration) now resolves the store without an HTTP request scope. A new `StoreNofferRegistry` maps noffer→storeId, seeded from all stores' `ClinkSettings` and learned at runtime from authenticated `Configure`/`CreateInvoice` flows. The connection string still never carries a storeId.
- **Store-scoped OrderId→invoice mapping** — The merchant `OrderId`→invoice binding is keyed per store (`storeId\nbtcpayInvoiceId`). A duplicate or crafted `OrderId` from another store can no longer overwrite this store's mapping; store-scoped reads never resolve another store's binding, while the background listener still scans across stores.
- **Local QR generation** — The checkout no longer sends the BOLT11 to `api.qrserver.com` or trusts a remote image. The QR code (PNG) is generated locally in the checkout view with `QRCoder` and served as a `data:image/png;base64,...` URI via `data-qr-src`. The third-party `QR_API` dependency and its CSP/network exposure are gone.

### Security

- Receipt authenticity for internal settlements is proven by successful NIP-44 decryption with the invoice's ephemeral key (only the merchant node can produce it); preimages, when present, are always checked server-side.
- The Nostr relay, ephemeral keys, and plaintext are never routed through a third-party QR/imaging endpoint; QR rendering is fully local.
- Cross-store `OrderId` collisions are impossible; store isolation is enforced on every write and read that has a store context.

### Unit Tests

- 75/75 tests passing (was 62 in v1.0.9 — new `SecondReviewIntegrationTests`: delayed receipts via the monitor's relay plan, internal-settlement accepted in `GetInvoice`/`PayCore`/monitor, verified-preimage accepted, mismatched preimage rejected, background `CreateInvoice` without scope, cross-store duplicate OrderId isolation).

## v1.0.9

### What's Changed

- **Server-issued invoice & verified settlement** — The browser no longer generates the Lightning invoice. `ClinkLightningClient.CreateInvoice` requests the BOLT11 from the bridge and stores it server-side; paid status is recorded only after the preimage is verified against the stored invoice (or a server-side `CheckPayment` poll in `GetInvoice`/`WaitInvoice`). Settlement works from BTCPay's background `LightningListener` with no request `HttpContext`.
- **Global Nostr event store** — `NostrEventStore` is now backed by `ISettingsRepository` and every record carries its owning `StoreId`, so payment detection and settlement resolve invoices across stores without an HTTP scope, while store-isolation checks remain enforced wherever a store is known.
- **Session-bound nDebit setup** — `StoreNdebit` no longer trusts a client-supplied `BuyerEmail`. The anonymous path requires a validated `PortalSessionId` (unexpired, store-owned, subscriber→customer→identity resolved); the email is resolved server-side from the subscription customer. With an `InvoiceId`, the invoice must exist in the store, its customer email must match, and the session must link to the subscriber.
- **DNS-resolving relay SSRF validation** — `RelayUrlValidator.ValidateAsync` resolves relay hostnames and rejects the URL if **any** resolved address is private, loopback, link-local, CGNAT, multicast, or reserved (IPv4 and IPv6). Literal private IPs and loopback hosts are also rejected. `NostrRelayClient.ConnectAsync` awaits validation.
- **Exact BOLT11 enforcement** — `ValidateBolt11` parses with the store's network (validates the hrp prefix), requires the invoice amount to **exactly** match the requested sats (lower *and* higher amounts are rejected), and rejects invoices that are already expired or that expire unreasonably far in the future.
- **Checkout view hardened** — `ClinkCheckoutPayment.cshtml` renders a server-issued BOLT11 (from `CheckoutModel.Address`) and polls the server-verified invoice status endpoint; it no longer contains inline payment runtime or client-trusted paid state.

### Security

- Payment settlement no longer depends on the request `HttpContext` or on client-reported status; the preimage must prove payment server-side.
- nDebit credential binding requires a validated subscription session; `BuyerEmail` is server-resolved and cross-customer invoice overwrites are blocked.
- Relay hostnames are resolved and every resolved address is checked, closing the DNS-rebinding/private-address SSRF path for multi-tenant instances.
- Invoices presented or credited to BTCPay must carry the exact requested amount, the correct network, and a usable expiry.

### Unit Tests

- 62/62 tests passing (was 47 in v1.0.8 — new BOLT11 boundary tests: exact amount accepted, lower/higher amount rejected, wrong-network rejected, already-expired and far-future expiry rejected, plus store-isolation and DNS-relay regression tests).

## v1.0.8

### What's Changed

- **Relay URL validation** — New `RelayUrlValidator` rejects malformed/invalid Nostr relay URLs before they reach `NostrRelayClient`. Validates scheme (`wss://`), host format, port range, and `.onion`/localhost allowances. Blocks private IPs/localhost for SSRF prevention.
- **BOLT11 validation** — `ClinkLightningClient.ValidateBolt11()` validates received BOLT11 invoices against expected amount, network, and expiry before settlement.
- **Input validation at entry points** — `ClinkController.ValidateNoffer()` validates offer strings structurally at the settings endpoint. Relay URLs validated in `NostrRelayClient` before WebSocket connection.
- **Expiry enforcement** — `ClinkPaymentStatus.Expired` prevents settlement of payments received after invoice timeout.
- **Validation tests** — 15 new tests (RelayUrlValidatorTests: 11, Bolt11ValidationTests: 4). 47/47 total.

### Security

- All untrusted input paths validated before processing (relay URLs, offer strings, BOLT11).
- Expired payments rejected via `ClinkPaymentStatus.Expired`.
- Relay URLs pre-validated for scheme, host, port, private IPs, and character safety before WebSocket connection.

### Unit Tests

- 47/47 tests passing (was 31 in v1.0.7 — 15 new security + validation tests in RelayUrlValidatorTests and Bolt11ValidationTests)

## v1.0.7

### What's Changed

- **TLV tag 3 (k1) support** — `ParseNdebitTlv` handles Tag 3 (`k1` auth token). `NdebitData.K1` field added. `PayInvoiceAsync` includes `k1` in kind-21002 payload when present.
- **Event-ID correlation** — `CheckPaymentAsync` filters on `#e` (request event ID), matching CLINK SDK behavior.
- **WaitInvoice deduplication** — Tracks returned invoice IDs to prevent duplicates.
- **BTCPay settlement integration** — `NotifyPayment` calls `MarkPaidByBtcpayInvoice()` so `InvoiceWatcher` settles invoices.
- **Checkout Due property fix** — Reads `Due`/`PaymentMethodCurrency` (not nonexistent `Price`). Supports sats and BTC decimal.
- **Connection-string storeId normalization** — `"storeId"` → `"storeid"` (BTCPay lowercases keys). Falls back to `IScopeProvider`.
- **nDebit setup page fixed** — Correct route, antiforgery token, InvoiceId passed through hidden input.
- **StoreNdebit CSRF protection** — `[ValidateAntiForgeryToken]` attribute added.
- **Test suite rewrite** — 31/31 tests exercising production code paths.

### Fixes

- All 6 BTCPay Server review issues (v1.0.6 rejection) addressed:
  1. Connection-string key normalization + storeId from authenticated context
  2. nDebit setup page: wrong route, missing antiforgery, missing InvoiceId
  3. Session nDebit: TLV tag 3 (k1) ignored, not in kind-21002 payload
  4. CheckPaymentAsync missing event-ID correlation; WaitInvoice returns duplicates
  5. Checkout: nonexistent `Price` property; parallel payment doesn't settle BTCPay
  6. Tests duplicate parser logic; missing preimage SHA256 regression test

### Unit Tests

- 31/31 tests passing (was 26 in v1.0.6 — rewrote NdebitIntegrationTests to test production code paths)

## v1.0.6

### What's Changed

- **nDebit TLV decoding corrected** — Swapped TLV tags to match CLINK SDK: Tag 0=pubkey (32-byte hex), Tag 1=relay (UTF-8), Tag 2=pointer (UTF-8). Added `NdebitData.Pointer` field. Removed wrong Tag 3=InvoiceId.
- **Payment payload matches SDK** — `ClinkProtocol` now sends `pointer` field from nDebit TLV. Removed `action` and `ndebit` fields.
- **Connection-string auto-pay removed** — `CreateInvoice` no longer unconditionally pays incoming invoices.
- **PaymentHash.ToBytes(false)** — Changed to big-endian for proper SHA256 comparison.
- **Store resolution hardened** — Throws on empty `storeId`.
- **Integration tests added** — 3 new tests: TLV tag mapping, payment payload format, preimage endianness.

### Fixes

- All 6 BTCPay Server review issues (v1.0.5 rejection) addressed:
  1. PaymentHash little-endian → `ToBytes(false)`
  2. nDebit TLV 0/1 swapped, pointer/k1 handled
  3. Connection-string ndebit unconditional → removed
  4. Store resolution first-match → requires storeId
  5. Payment payload sends credential → now sends pointer only
  6. Missing integration tests → added NdebitIntegrationTests

### Unit Tests

- 26/26 tests passing (was 22 in v1.0.5 — added 4 new NdebitIntegrationTests)

## v1.0.5

### What's Changed

- **NIP-44 v2 spec-compliant HKDF** — Fixed two critical HKDF incompatibilities that prevented wire-level interoperability with the official CLINK SDK and Lightning.Pub. Conversation key derivation now uses the correct `"nip44-v2"` salt (was zero bytes). Message key derivation now uses a single HKDF-Expand with raw nonce as info (was HKDF-Extract + Expand with `"nip44-v2-message-key"` string).
- **TLV decoder consistency** — Fixed `ParseNdebitTlv` to use 1-byte TLV lengths matching `ParseNofferTlv` and the NIP-44 TLV spec.
- **Settlement verification hardened** — All `MarkPaid` code paths now require a verified preimage with SHA256 hash match.
- **storeId validation** — DB lookup to match stores by noffer. Throws on no match instead of silently defaulting.
- **ndebit credential exposure eliminated** — ndebit credentials are placed inside the NIP-44 encrypted payload only, never in plaintext Nostr event tags.
- **Subscribe-before-publish pattern** — Eliminates race condition where responses were missed.
- **Debug logging removed** — All `Console.Error.WriteLine` debug statements removed from production code.

### Fixes

- All 4 BTCPay Server review issues addressed:
  1. NIP-44/TLV/SDK compatibility — HKDF parameters now match nostr-tools v2.15.1
  2. ndebit credential exposure — moved to encrypted payload only
  3. Settlement verification — preimage required for all MarkPaid paths
  4. storeId validation — DB lookup, throws on no match

### Unit Tests

- 22/22 tests passing (was 19 in v1.0.4 — added 3 new Bech32Decoder tests)

## v1.0.4

### What's Changed

- **Pure C# Nostr protocol** — Replaced the Node.js Nostr bridge (`clink-bridge.bundle.mjs`) with a native C# implementation. All Nostr communication now runs in-process via `ClientWebSocket`, `ChaCha20Poly1305`, and pure C# secp256k1 arithmetic. **No Node.js required at runtime.**
- **Pure C# secp256k1** — Implemented `Secp256k1Point.cs` with lift_x, ECDH, tagged hashes (BIP340), and Schnorr signing using `System.Numerics.BigInteger` — no `NBitcoin.Secp256k1` native assembly dependency.
- **NIP-44 v2 encryption** — New `Nip44.cs` implements the NIP-44 v2 spec (ChaCha20Poly1305 + HKDF + secp256k1 ECDH conversation keys).
- **CLINK protocol in C#** — `ClinkProtocol.cs` handles invoice requests, payment checks, and invoice payments over Nostr kind 21001/21002 events.
- **Store-isolated state** — `NostrEventStore` and `NdebitRegistry` now use `IStoreRepository` for per-store persistence instead of file-based JSON stores.
- **PayCore fix** — `ClinkLightningClient.Pay()` now returns `PayResult.Error("No CLINK ndebit configured")` when no nDebit is available, instead of falsely marking invoices as paid.
- **Secured endpoints** — `StoreNdebit` validates ndebit format (`ndebit1` prefix, max 5000 chars) and invoice ownership; `NotifyPayment` validates invoice belongs to the store before recording payment.
- **Connection string store isolation** — `ClinkConnectionStringHandler` now extracts `storeId` and `relays` from the connection string for proper store-scoped routing.
- **Checkout UI improvements** — `ClinkCheckoutPayment.cshtml` now includes the missing `data-bolt11`, `data-payment-hash`, and `data-store-id` attributes for frontend integration.
- **Unit test project** — New `BTCPayServer.Plugins.Clink.Tests` project with 19 tests covering store isolation (5), PayCore regression (3), NIP-44 crypto (5), and bech32/CLINK format (5).
- **Plugin package (.btcpay)** — Created release package (329 KB) for direct upload to BTCPay Server.

### Breaking Changes

- **Node.js 22+ is no longer required.** The plugin now has zero runtime dependencies beyond .NET and BTCPay Server.
- **File-based persistence removed.** `clink-nostr-store.json` and `clink-ndebit-registry.json` no longer exist. State is stored via `IStoreRepository`.
- **Embedded resource removed.** `nostr/clink-bridge.bundle.mjs` is no longer embedded. The `nostr/` directory, `package.json`, and `build.mjs` have been removed.

### Fixes

- All 5 BTCPay Server review issues addressed (PayCore fake success, cross-store state, anonymous nDebit endpoint, Node.js dependency, missing test coverage)
- `BTCPayServer.Lightning.Common` package reference added for `PayResult` type resolution
- `StaticWebAssetsEnabled=false` in test project to fix MSB3030 build errors

## v1.0.3

### What's Changed

- **Lightning setup accordion integration** — CLINK now appears as an accordion item in the **Custom** tab of the Lightning setup page, alongside Core Lightning, Eclair, Phoenixd, and Lightning Charge. Shows the connection string format (`type=clink-noffer`) for easy reference.
- **`FixedBtcRate` removed** — Removed the deprecated fixed BTC rate setting. BTCPay Server's rate engine handles fiat conversion; use that instead.
- **Store nav active state fix** — The CLINK sidebar nav item now properly highlights only when on the CLINK configure page, instead of staying active on all pages.
- **`_ViewImports.cshtml` added** — Plugin views now properly register MVC tag helpers, fixing the sidebar nav link being non-clickable.

### Fixes

- **CSP compliance for inline scripts** — The Lightning setup accordion script uses `Csp.AllowInline()` with a SHA256 hash instead of relying on a nonce-based tag helper, ensuring it works with BTCPay Server's Content Security Policy on all page loads.
- **`@section Scripts` → `@section PageFootContent`** — The configure view now uses the correct section name for the BTCPay Server layout.

## v1.0.2

### What's Changed

- **Lightning setup accordion integration** — CLINK now appears as an accordion item in the **Custom** tab of the Lightning setup page (`/stores/{storeId}/lightning/BTC/setup`), alongside Core Lightning, Eclair, Phoenixd, and Lightning Charge. Shows the connection string format (`type=clink-noffer`) for easy reference.
- **`FixedBtcRate` removed** — Removed the deprecated fixed BTC rate setting. BTCPay Server's rate engine handles fiat conversion; use that instead.
- **Store nav active state fix** — The CLINK sidebar nav item now properly highlights only when on the CLINK configure page, instead of staying active on all pages.

### Fixes

- **CSP nonce compliance** — Inline scripts in plugin views were blocked by Content Security Policy. Added `_ViewImports.cshtml` with `@addTagHelper *, BTCPayServer.Abstractions` so the `CSPInlineScriptTagHelper` correctly adds nonces to inline `<script>` tags.
- **`@section Scripts` → `@section PageFootContent`** — The configure view now uses the correct section name for the BTCPay Server layout.

## v1.0.1

### New Features

- **nDebit Subscription Auto-Pay** — Customers can enter an `ndebit1...` string at checkout to enable automatic payment for subscription invoices. The plugin stores the nDebit linked to the buyer's email and auto-pays future subscription invoices without manual intervention.
- **Server-Side Nostr Bridge** — New `ClinkNostrBridge` service spawns a Node.js process to handle all Nostr communication (NIP-44 encrypted kind 21001/21002 events) server-side, replacing the previous client-side browser approach.
- **Full `ILightningClient` Implementation** — `ClinkLightningClient` now implements BTCPay Server's `ILightningClient` interface, making CLINK a first-class Lightning backend with native invoice creation, payment polling, and listener support.
- **Lightning Connection String Support** — CLINK can now be configured as a Lightning node connection string: `type=clink-noffer;noffer=noffer1...;ndebit=ndebit1...`
- **Lightning Node Setup UI** — CLINK nOffer appears as an option in the store's Lightning node configuration page.
- **Standalone nDebit Setup Page** — Customers can set up auto-pay via `/clink/ndebit-setup`, linkable from subscription confirmation emails or the customer portal.
- **New API Endpoints**:
  - `POST /clink/store-ndebit` — Store nDebit for a customer email and auto-pay
  - `GET /clink/ndebit-setup` — Standalone nDebit setup page
  - `GET /clink/check-subscription-invoice` — Check if invoice is a subscription

### Improvements

- **Plugin DI Overhaul** — `Plugin.cs` now registers `ClinkNostrBridge`, `NostrEventStore`, `NdebitRegistry`, `EmailNdebitStore`, `ILightningConnectionStringHandler`, and three UI extension points.
- **Simplified ClinkService** — Removed CoinGecko API integration and BTC exchange rate conversion logic. Sats conversion now handled natively by BTCPay Server's Lightning infrastructure.
- **Razor SDK** — Project migrated from `Microsoft.NET.Sdk` to `Microsoft.NET.Sdk.Razor` with nullable and implicit usings enabled.
- **Nostr Bridge** — `clink-bridge.mjs` now supports `pay-invoice` command for nDebit payments, in addition to `request-invoice` and `check-payment`.

### Removed

- **Fixed/Live BTC Exchange Rate** — The `FixedBtcRate` setting and CoinGecko API integration (`ConvertToSats`, `FetchBtcPrice`) have been removed. Stores relying on fixed BTC rates will now use BTCPay Server's native Lightning exchange rate handling.
- **Client-Side CLINK SDK Checkout** — The checkout view no longer loads `@shocknet/clink-sdk` via import maps in the browser. Invoice generation is now entirely server-side.

### Breaking Changes

- `ClinkSettings.FixedBtcRate` property removed. Existing store configurations with a fixed rate will silently ignore the value after upgrade.
- The checkout view behavior changed from client-side SDK integration to server-side invoice generation with nDebit injection for subscription invoices.
- **Node.js 22+** is now required at runtime (for the Nostr bridge). v1.0.0 handled Nostr communication in-browser.

## v1.0.0

Initial release.

### Features

- CLINK Offer (noffer) based Lightning payments via Nostr
- Admin configuration page for store-level settings
- Client-side invoice generation using the CLINK SDK
- QR code display for mobile payment
- Payment polling via Nostr kind 21001/21002 events
- NIP-44 encrypted communication
- Configurable invoice timeout and poll interval
- Multiple Nostr relay support for redundancy
- Fixed or live (CoinGecko) BTC exchange rate support

### Supported Wallets

- ShockWallet (mobile + desktop) — nOffer
- BXRD.app (web app) — nOffer
- ZEUS (mobile) — nOffer
- Amethyst (mobile) — nOffer
- Lightning.Pub (self-hosted) — nOffer

### Requirements

- BTCPay Server v2.4.0+
- .NET SDK 10.0+
