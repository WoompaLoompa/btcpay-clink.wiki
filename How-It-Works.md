# How It Works

This page explains the technical architecture of the BTCPay Server CLINK plugin.

## Architecture Overview

The plugin operates entirely server-side within the .NET process. All Nostr communication is handled natively in C# — no Node.js, no JavaScript bridge, no external processes.

```
┌──────────────┐     ┌──────────────────────┐     ┌─────────────────┐
│  BTCPay       │     │  CLINK Plugin         │     │  Nostr Relays   │
│  Server       │◄───►│  (Pure C# .NET)       │◄───►│                 │
│               │     │                        │     │                 │
└──────────────┘     └──────────────────────┘     └─────────────────┘
                            │
                            │
                            ▼
                     ┌─────────────────┐
                     │  Merchant's      │
                     │  Lightning Node  │
                     │  (via Nostr)     │
                     └─────────────────┘
```

### Nostr Protocol Stack (C#)

| Component | File | Purpose |
|-----------|------|---------|
| `Secp256k1Point` | `Nostr/Secp256k1Point.cs` | Pure C# secp256k1 — lift_x, ECDH, Schnorr signing, tagged hashes |
| `Nip44` | `Nostr/Nip44.cs` | NIP-44 v2 encrypt/decrypt (ChaCha20Poly1305 + HKDF) |
| `NostrRelayClient` | `Nostr/NostrRelayClient.cs` | WebSocket client for Nostr relays |
| `Bech32Decoder` | `Nostr/Bech32Decoder.cs` | Bech32 decoding and CLINK TLV parsing |
| `ClinkProtocol` | `Nostr/ClinkProtocol.cs` | CLINK protocol operations — request invoice, check payment, pay |
| `ClinkNostrBridge` | `Services/ClinkNostrBridge.cs` | Orchestrator — manages relay connections and protocol calls |

## Payment Flow

### Step 1: Invoice Creation

When a customer creates an invoice in BTCPay Server:

1. BTCPay calls `ClinkLightningClient.CreateInvoice()`
2. `ClinkNostrBridge` delegates to `ClinkProtocol.RequestInvoice()`
3. `ClinkProtocol` generates an ephemeral Nostr keypair and encodes a **kind 21001** Nostr event (NIP-44 encrypted) containing:
   - The merchant's offer data
   - Invoice amount in sats
   - Description
   - Expiry time
4. `NostrRelayClient` publishes the event to the merchant's primary Nostr relay via WebSocket
5. The bridge subscribes for a response event (also kind 21001, tagged with the request event ID)
6. The merchant's Lightning node decrypts the request, generates a BOLT11 invoice, and sends it back as a kind 21001 response
7. The plugin receives the BOLT11 and returns it to BTCPay Server

### Step 2: Customer Payment

1. BTCPay Server displays the Lightning invoice as a QR code
2. The customer scans the QR with their Lightning wallet (ShockWallet, BXRD.app, ZEUS, etc.)
3. The customer pays the BOLT11 invoice

### Step 3: Payment Confirmation

The plugin detects payment through two mechanisms:

**Server-side polling** (primary):
- `ClinkLightningClient.GetInvoice()` is called periodically by BTCPay Server
- `ClinkProtocol.CheckPayment()` subscribes to kind 21001/21002 events from the merchant's relay, filtering by the request event ID (`#e` tag), looking for a `res: "ok"` response (NIP-44 encrypted)
- When found, the invoice is marked as paid and `MarkPaidByBtcpayInvoice()` settles it in BTCPay Server's InvoiceWatcher

**Listener** (alternative):
- `ClinkInvoiceListener.WaitInvoice()` polls every 3 seconds
- Iterates through all unpaid invoices and checks Nostr for payment receipts
- Returns immediately when a payment is detected

### Step 4: Subscription Auto-Pay

For subscription invoices with a stored nDebit:

1. `ClinkLightningClient.CreateInvoice()` checks for a stored nDebit via `EmailNdebitStore`
2. If found, `ClinkProtocol.PayInvoice()` sends a **kind 21002** Nostr event to the merchant's relay
3. The merchant's node processes the payment and returns a preimage
4. The invoice is marked as paid immediately

## Nostr Event Types

| Kind | Direction | Purpose |
|------|-----------|---------|
| **21001** | Customer → Merchant | Request a Lightning invoice |
| **21001** | Merchant → Customer | Response with BOLT11 invoice |
| **21002** | Customer → Merchant | Payment confirmation receipt |

All events are **NIP-44 encrypted** using conversation keys derived from the ephemeral customer keypair and the merchant's public key.

## Cryptographic Components

### Secp256k1Point (Pure C#)

Implements secp256k1 elliptic curve operations without any native dependencies:

- **Point multiplication** — double-and-add algorithm using `System.Numerics.BigInteger`
- **Point addition** — handles point-at-infinity (`0,0`)
- **ECDH** — shared secret derivation for NIP-44 conversation keys
- **Schnorr signing** — BIP340 signature generation for Nostr events
- **Lift_x** — BIP340 point lifting from x-coordinate
- **Tagged hashes** — BIP340/Schnorr domain-separated hash functions

### NIP-44 v2 Encryption

Implements the NIP-44 v2 encryption spec:

- Conversation key derivation via secp256k1 ECDH + HKDF
- Message encryption with ChaCha20Poly1305 (96-bit nonce, 32-bit counter)
- Base64-encoded payload format with version prefix
- Authentication tag verification on decryption

### NostrRelayClient

WebSocket-based Nostr relay client:

- Connects to relays via `ClientWebSocket`
- Sends properly formatted Nostr events (kind 21001/21002)
- Subscribes to event filters and receives events
- Supports configurable timeouts and multiple relays

## Data Storage

All state is managed through BTCPay Server's `IStoreRepository`, making it store-isolated and database-backed.

### NostrEventStore

Maps BTCPay invoice IDs to Nostr event data:

- Event ID (Nostr event hash)
- BOLT11 (Lightning invoice)
- Amount (sats)
- Created/Paid timestamps
- Ephemeral keypair components (for NIP-44 decryption)

Per-store keys ensure invoices from one store cannot be accessed by another.

### NdebitRegistry

Maps BTCPay invoice IDs to nDebit strings for subscription auto-pay. Store-scoped via `IStoreRepository`.

### EmailNdebitStore

Maps buyer emails to nDebit strings per store, using BTCPay's `IStoreRepository`. Enables returning customers to auto-pay future subscription invoices.

## Minimum Invoice Amount

The plugin enforces a minimum of **10 sats** for Lightning invoices. Requests below this threshold will throw an `ArgumentOutOfRangeException`.

## Security Architecture

The plugin implements defense-in-depth across all untrusted input paths:

### Input Validation Pipeline

| Validator | Scope | Rejects |
|-----------|-------|---------|
| `RelayUrlValidator.Validate` | Nostr relay URLs (from noffer, settings, connection string) | Non-`wss://` schemes, private IPs, invalid hosts, control characters, out-of-range ports |
| `ClinkController.ValidateNoffer` | Offer strings | Malformed prefix, wrong length, invalid characters |
| `ClinkLightningClient.ValidateBolt11` | BOLT11 invoices | Malformed prefix, amount mismatch, wrong network, invalid expiry |

### Store Isolation

- `storeId` is **never** read from connection strings. It is derived from BTCPay Server's authenticated store scope (`IScopeProvider`).
- All state (`NostrEventStore`, `NdebitRegistry`, `EmailNdebitStore`) uses per-store key prefixes via `IStoreRepository`.
- A store configured for one store cannot access another store's invoice state or saved nDebit.

### Settlement Verification

- All `MarkPaid` code paths require a verified preimage with SHA256 hash match against the payment hash.
- A `res: "ok"` Nostr response alone is insufficient for settlement.
- Expired invoices cannot be settled (time-based replay protection).

### Payment Status Tracking

- Invoices have a `ClinkPaymentStatus` enum: `Pending`, `InvoiceGenerated`, `Paid`, `Expired`, `Failed`
- `Expired` status prevents settlement of payments received after invoice timeout
- `ExpiresAt` is computed from `CreatedAt + Expiry` in `ClinkLightningClient`

### Full History

See the [Security Audit](Security-Audit) page for the complete history of all BTCPay Server review rounds and fixes.

## No External Dependencies

The entire Nostr protocol stack is implemented in pure C#:

| Feature | Implementation | External Dep? |
|---------|---------------|---------------|
| Secp256k1 arithmetic | `BigInteger` + custom point math | None |
| ChaCha20Poly1305 | `System.Security.Cryptography` | None |
| HKDF | `System.Security.Cryptography` | None |
| WebSocket | `System.Net.WebSockets.ClientWebSocket` | None |
| JSON | `Newtonsoft.Json` (BTCPay Server dependency) | None |
| Nostr event format | Custom implementation | None |
