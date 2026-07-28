# BTCPay Server CLINK Plugin

Accept **Bitcoin Lightning** payments on your [BTCPay Server](https://github.com/btcpayserver/btcpayserver) via the **[CLINK protocol](https://clinkme.dev)**. Customers pay with [ShockWallet](https://shockwallet.app), [BXRD.app](https://bxrd.app), [ZEUS](https://zeusln.com), [Amethyst](https://amethyst.social), [Electrum](https://github.com/BareBits/electrum_clink), or any other [CLINK-aware Lightning wallets](https://clinkme.dev/apps.html). All communication flows over [Nostr](https://nostr.com) relays — no web server required for your Lightning node, **no Node.js required**.

## Quick Start

1. **Install** the plugin — [Installation Guide](Installation)
2. **Configure** your CLINK offer — [Configuration Guide](Configuration)
3. **Receive payments** — customers see "Lightning (CLINK)" at checkout

## Features

- **CLINK Offer (noffer) based** Lightning payments via Nostr
- **Pure C# Nostr protocol** — no Node.js, no JavaScript bridge, no native binaries
- **NIP-44 v2 encrypted** communication (ChaCha20Poly1305 + HKDF + secp256k1 ECDH)
- **No web server required** — your Lightning node communicates through Nostr relays
- **Server-side invoice generation** using C# CLINK protocol
- **QR code display** for easy mobile payment
- **Payment polling** and automatic status updates
- **Subscription auto-pay** via nDebit strings ([learn more](Subscription-Auto-Pay))
- **Store-isolated state** via `IStoreRepository` (no cross-store data leaks)
- **Input validation** at every untrusted entry point (relay URLs, offer strings, nDebit, BOLT11)
- **Audit trail** for forensic correlation between nDebit credentials and settled invoices
- **Configurable** invoice timeout and poll interval
- **Multiple relay support** for redundancy
- **Admin configuration page** for store-level settings
- **Unit tested** — 47 regression tests (security, validation, crypto, store isolation)

## Requirements

| Requirement | Version |
|-------------|---------|
| [BTCPay Server](https://github.com/btcpayserver/btcpayserver) | v2.4.0+ |
| .NET SDK | 10.0+ |
| CLINK-compatible wallet | ShockWallet, BXRD.app, Lightning.Pub, ZEUS, or Amethyst |

No Node.js, no native runtime dependencies. The plugin runs entirely within the .NET process.

## Supported Wallets

| Wallet | Platform | nOffer Support | nDebit Support |
|--------|----------|----------------|----------------|
| [ShockWallet](https://shockwallet.app) | Mobile + Desktop | ✅ | ✅ |
| [BXRD.app](https://bxrd.app) | Web App | ✅ | ✅ |
| [ZEUS](https://zeusln.com) | Mobile | ✅ | ❌ |
| [Amethyst](https://amethyst.social) | Mobile | ✅ | ❌ |
| [Lightning.Pub](https://github.com/nickhazward/Lightning.Pub) | Self-hosted | ✅ | ❌ |

## How It Works

1. **Merchant** generates a CLINK Offer string (`noffer1...`) from their CLINK-compatible Lightning node
2. **Customer** checks out and selects "Lightning (CLINK)" as payment method
3. The plugin requests a BOLT11 Lightning invoice from the merchant's node over Nostr using pure C# Nostr protocol
4. Customer scans the QR code and pays with any Lightning wallet
5. Payment is confirmed via CLINK protocol receipt

## Documentation

| Page | Description |
|------|-------------|
| [Installation](Installation) | Install from release or build from source |
| [Configuration](Configuration) | Store settings and options |
| [Generating a nOffer](Generating-a-noffer) | Step-by-step wallet guides |
| [How It Works](How-It-Works) | Technical architecture and Nostr flow |
| [Subscription Auto-Pay](Subscription-Auto-Pay) | nDebit feature for recurring payments |
| [Development](Development) | Build, debug, and test the plugin |
| [API Reference](API-Reference) | HTTP endpoints |
| [Troubleshooting](Troubleshooting) | Common issues and solutions |
| [Security Audit](Security-Audit) | BTCPay Server review history and security measures |
| [Changelog](Changelog) | Version history |

## License

GPL-3.0
