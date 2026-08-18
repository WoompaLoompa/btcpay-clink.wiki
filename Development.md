# Development

Guide for developers working on the CLINK plugin.

## Prerequisites

- [.NET SDK 10.0+](https://dotnet.microsoft.com/download)
- [Git](https://git-scm.com/)
- [BTCPay Server source](https://github.com/btcpayserver/btcpayserver) (included as a submodule)

No Node.js or other runtime dependencies required. The plugin uses pure C# Nostr protocol.

## Repository Structure

```
btcpay-clink/
├── src/BTCPayServer.Plugins.Clink/
│   ├── Plugin.cs                          # Entry point - DI registration
│   ├── Controllers/
│   │   └── ClinkController.cs             # HTTP API endpoints
│   ├── Services/
│   │   ├── ClinkService.cs                # Settings + payment recording
│   │   ├── ClinkNostrBridge.cs            # C# Nostr protocol orchestrator
│   │   ├── ClinkLightningClient.cs        # ILightningClient implementation
│   │   ├── ClinkConnectionStringHandler.cs # Connection string parser
│   │   ├── NostrEventStore.cs             # Store-scoped invoice state
│   │   ├── NdebitRegistry.cs              # Store-scoped nDebit mapping
│   │   └── EmailNdebitStore.cs            # Email ↔ nDebit mapping
│   ├── Nostr/
│   │   ├── Secp256k1Point.cs              # Pure C# secp256k1 arithmetic
│   │   ├── Nip44.cs                       # NIP-44 v2 encrypt/decrypt
│   │   ├── NostrRelayClient.cs            # WebSocket Nostr relay client
│   │   ├── Bech32Decoder.cs               # Bech32 decode + CLINK TLV
│   │   └── ClinkProtocol.cs               # CLINK protocol operations
│   ├── Models/
│   │   ├── ClinkSettings.cs               # Store configuration model
│   │   ├── ClinkPaymentData.cs            # Payment tracking model
│   │   └── PaymentNotification.cs         # Webhook payload model
│   ├── Views/Clink/
│   │   ├── Configure.cshtml               # Admin config page
│   │   ├── ClinkStoreNav.cshtml           # Store sidebar nav
│   │   ├── ClinkCheckoutPayment.cshtml    # Checkout ndebit UI
│   │   ├── LightningSetupCustom.cshtml    # Lightning setup option
│   │   └── NdebitSetup.cshtml             # Standalone ndebit page
│   ├── Resources/
│   │   ├── js/
│   │   │   └── clink-payment.js           # Client-side checkout script
│   │   └── css/
│   │       └── clink-payment.css          # Checkout styles
│   ├── Data/
│   │   └── ClinkDbContext.cs              # EF Core DbContext
│   └── BTCPayServer.Plugins.Clink.csproj  # .NET project file
├── src/BTCPayServer.Plugins.Clink.Tests/
│   ├── NdebitIntegrationTests.cs            # TLV parsing, payload format, preimage SHA256
│   ├── Bech32DecoderTests.cs                # Bech32/CLINK format tests
│   ├── Nip44Tests.cs                        # NIP-44 crypto tests
│   └── StoreIsolationTests.cs               # Store isolation regression tests
├── plugin-env.sh                          # Dev environment setup
├── plugin-register.sh                     # Debug registration
└── submodules/btcpayserver/               # BTCPay Server source
```

## Development Environment Setup

### 1. Clone with Submodules

```bash
git clone --recurse-submodules https://github.com/WoompaLoompa/btcpay-clink.git
cd btcpay-clink
```

If already cloned:
```bash
git submodule update --init --recursive
```

### 2. Set Environment Variables

```bash
source plugin-env.sh
```

This sets:
- `BTCPAY_DEV_PLUGIN_DIR` — path to the plugin directory
- `ASPNETCORE_ENVIRONMENT=Development`

### 3. Build the Plugin

```bash
dotnet build
```

No JavaScript build step required. The plugin has zero build dependencies beyond .NET.

### 4. Register for Debugging

```bash
./plugin-register.sh
```

This builds the plugin and writes the DLL path to `submodules/btcpayserver/BTCPayServer/appsettings.dev.json` under `DEBUG_PLUGINS`.

### 5. Run BTCPay Server

```bash
cd submodules/btcpayserver/BTCPayServer
dotnet run
```

The plugin will be loaded automatically from the `DEBUG_PLUGINS` path.

## Key Dependencies

### .NET

| Reference | Purpose |
|-----------|---------|
| `BTCPayServer.csproj` | BTCPay Server core (via submodule) |
| `Npgsql` | PostgreSQL provider |
| `NBitcoin` | Bitcoin primitives (address, network) |
| `EntityFrameworkCore` | ORM |
| `Newtonsoft.Json` | JSON serialization |

All Nostr protocol components (secp256k1, NIP-44 encryption, WebSocket relay client, bech32) are implemented in pure C# with no external NuGet dependencies beyond the .NET base class library.

## Testing

### Unit Tests

The test project `BTCPayServer.Plugins.Clink.Tests` contains 101 regression tests:

| Test File | Tests | Purpose |
|-----------|-------|---------|
| `Bech32DecoderTests.cs` | 6 | Bech32 format, CLINK offer/debit TLV parsing |
| `Bolt11ValidationTests.cs` | 10 | BOLT11 validation — exact amount, wrong network, expiry boundaries, preimage verification |
| `NdebitIntegrationTests.cs` | 9 | TLV tag mapping (Tag 0/1/2/3), payload format, preimage SHA256, NdebitData optionality |
| `Nip44Tests.cs` | 8 | NIP-44 v2 encrypt/decrypt round-trip, conversation/message key derivation |
| `PayCoreTests.cs` | 3 | PayCore regression — preimage verification, same-node internal settlement |
| `RelayUrlValidatorTests.cs` | 18 | Relay URL validation — scheme, host, port, private IP blocking, DNS-resolving validation |
| `SecondReviewIntegrationTests.cs` | 13 | Delayed receipts, internal settlement, background store resolution, cross-store OrderId isolation |
| `StoreIsolationTests.cs` | 8 | Store isolation — cross-store access prevention, global vs scoped reads |
| `ThirdReviewIntegrationTests.cs` | 17 | Real-nDebit round trip, real-invoice identity/mandate, same-node settlement proof, atomic first-filter `#p`, fail-closed shared noffer |
| `FourthReviewIntegrationTests.cs` | 9 | AsyncLocal mandate binding, absent-AsyncLocal fail-closed, relay session immediate resubscribe, receipt monitor preimage-less same-node gate |

Run them with:

```bash
# Run all 101 tests
dotnet test src/BTCPayServer.Plugins.Clink.Tests

# Run specific test categories
dotnet test --filter "FullyQualifiedName~RelayUrlValidator"
dotnet test --filter "FullyQualifiedName~Bolt11"
```

### Manual Testing

1. Start BTCPay Server in development mode
2. Create a store and enable CLINK
3. Configure with a test offer string
4. Create an invoice and verify the QR code appears
5. Pay with a test wallet and verify payment confirmation

## Plugin Architecture

### Nostr Protocol (Nostr/ directory)

The entire Nostr communication stack is implemented in pure C#:

```
ClinkNostrBridge (orchestrator)
    ├── ClinkProtocol (request invoice, check payment, pay)
    │       ├── Secp256k1Point (ECDH, Schnorr signing, lift_x)
    │       ├── Nip44 (ChaCha20Poly1305 encryption)
    │       ├── Bech32Decoder (CLINK offer/debit parsing)
    │       └── NostrRelayClient (WebSocket relay communication)
    ├── NostrEventStore (invoice state)
    └── NdebitRegistry (nDebit state)
```

### Dependency Injection (Plugin.cs)

All services are registered as singletons:

```csharp
services.AddSingleton<ClinkService>();
services.AddSingleton<ClinkNostrBridge>();
services.AddSingleton<NostrEventStore>();
services.AddSingleton<NdebitRegistry>();
services.AddSingleton<EmailNdebitStore>();
```

### UI Extensions

Three BTCPay Server UI extension points are used:

| Extension Point | View | Purpose |
|-----------------|------|---------|
| `store-integrations-nav` | `ClinkStoreNav` | Add nav link to store sidebar |
| `ln-payment-method-setup-custom` | `LightningSetupCustom` | Add CLINK to Lightning setup |
| `checkout-end` | `ClinkCheckoutPayment` | Add ndebit section at checkout |

### Embedded Resources

| Resource | Embedded As |
|----------|-------------|
| `Resources/js/*` | Assembly resource |
| `Resources/css/*` | Assembly resource |

No JavaScript bundle or Node.js bridge is embedded. The Nostr protocol runs entirely in C#.

## Publishing

### Build Release

```bash
dotnet publish -c Release
```

Output: `publish/plugin/`

### Create .btcpay Package

```bash
dotnet build -c Release
# The .btcpay file packages:
# - BTCPayServer.Plugins.Clink.dll
# - BTCPayServer.Plugins.Clink.pdb
# - BTCPayServer.Plugins.Clink.deps.json
# - BTCPayServer.Plugins.Clink.json (manifest)
```

### Version Bump

Update the version in:
- `src/BTCPayServer.Plugins.Clink/BTCPayServer.Plugins.Clink.csproj` (line `<Version>`)
- `btcpay-clink.json` (line `"Version"`)

## Architecture Notes

### Pure C# Nostr Rationale

The original v1.0.1–v1.0.3 used a Node.js bridge process (`clink-bridge.bundle.mjs`) to handle Nostr communication. This was replaced in v1.0.4 with pure C# for:

1. **Zero runtime dependencies** — no Node.js required in Docker/production
2. **BTCPay Server review compliance** — Docker images must not depend on Node.js
3. **In-process performance** — no IPC overhead, no process spawning
4. **Simplified deployment** — single DLL, no extracted temp scripts

### Security Architecture

See the [Security Audit](Security-Audit) page for the complete history of all BTCPay Server review rounds.

Key principles:
- All untrusted input is validated before processing (relay URLs, offer strings, BOLT11)
- `storeId` is derived from authenticated store context, never from user-supplied connection strings
- Settlement requires cryptographic preimage verification (SHA256), not just `res: "ok"`
- nDebit credentials are inside NIP-44 encrypted payloads only, never in plaintext event tags
- `Expired` payment status prevents time-based replay attacks

### Store Isolation

All state (Nostr events, nDebit registrations, email mappings) is stored via `IStoreRepository` with per-store key prefixes. This ensures:
- No cross-store invoice access
- No cross-store nDebit usage
- Proper tenant isolation in multi-store deployments
- `storeId` bound server-side to the authenticated BTCPay store context
