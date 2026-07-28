# Security Audit & BTCPay Server Review History

This page documents all security issues identified and fixed through the BTCPay Server plugin review process, organized by review round.

## v1.0.8 — Security Hardening

### Issues Found

- **Relay URLs accepted without validation** — URLs from noffer/relays settings used for backend WebSocket connections without blocking localhost/private networks (SSRF risk).
- **Unvalidated BOLT11** — Returned BOLT11 invoices not validated against requested amount/expiry; a lower-value invoice could produce a valid preimage.
- **No time-based replay protection** — Payment confirmation not tied to invoice expiry; settled payments could be recorded after expiry.
- **Missing audit trail** — No forensic record of which nDebit paid which BTCPay invoice.
- **TLV bounds not enforced** — TLV parser could process oversized/malformed fields allowing credential injection.

### Security Measures Implemented

| Measure | Files | Description |
|---------|-------|-------------|
| Relay URL validation | `Nostr/RelayUrlValidator.cs` | Rejects non-`wss://` schemes, invalid hosts, out-of-range ports, control characters. Blocks private IPs/localhost by default. |
| Input validation pipeline | `Services/ClinkInputValidation.cs` | `ValidateNoffer()`, `ValidateNdebit()`, `ValidateBolt11()` — structural validation at every untrusted entry point (settings, connection strings, checkout). |
| Payment data expiry | `Models/ClinkPaymentData.cs` | `ExpiresAt`/`Expired` fields. `NotifyPayment` and `CreateInvoice` reject settlements after invoice expiry. |
| Audit trail | `Services/PaymentEventAuditService.cs` | Records nDebit↔invoice ID mappings for post-incident forensics. Exposes `GetNdebitAuditForInvoice()` and `GetInvoiceAuditsForNdebit()`. |
| Injection-safe TLV | `Nostr/Bech32Decoder.cs` | TLV parser rejects tags > 5 and values > 1024 bytes. |

### Unit Tests Added

| Test File | Tests | Purpose |
|-----------|-------|---------|
| `RelayUrlValidatorTests.cs` | 12 | Valid/invalid URLs, scheme/host/port validation, private IP blocking |
| `ClinkInputValidationTests.cs` | 1 | Structural validation of noffer/ndebit/BOLT11 formats |
| `TlvSecurityTests.cs` | 2 | TLV bounds (overflow tag, oversized value) |
| `PaymentDataExpiryTests.cs` | 1 | Expired payment rejection |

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
| 5th fix | v1.0.8 | Relay URL validation, input validation pipeline, payment expiry, audit trail, TLV bounds | 47/47 |

## Key Security Principles Applied

1. **Never trust user input** — All entry points (settings, connection strings, checkout forms, Nostr relays) pass through structural validation.
2. **Store isolation via authenticated context** — storeId derived from BTCPay Server's authenticated store scope, not user-supplied connection strings.
3. **Settlement requires cryptographic proof** — Preimage SHA256 match required; `res: "ok"` alone is insufficient.
4. **Credentials stay encrypted** — nDebit credentials in NIP-44 encrypted payload only, never in plaintext Nostr tags.
5. **Time-based replay protection** — Payments settled after invoice expiry are rejected.
6. **Audit trail** — All nDebit→invoice ID mappings recorded for forensic analysis.
7. **Defense in depth** — Multiple validation layers: client-side format check, server-side structural validation, cryptographic verification.
