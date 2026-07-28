# API Reference

## HTTP Endpoints

All store-scoped endpoints are prefixed with `/plugins/{storeId}/clink`.

### Admin Endpoints

#### GET `/plugins/{storeId}/clink/configure`

Returns the admin configuration page.

- **Auth**: Store settings view permission
- **Response**: HTML (Razor view)

#### POST `/plugins/{storeId}/clink/configure`

Save CLINK configuration.

- **Auth**: Store settings modify permission
- **Request Body**: `ClinkSettings` form data
- **Response**: Redirect to configure page

**Validation**:
- `Noffer` must start with `nOffer1` or be empty

#### GET `/plugins/{storeId}/clink/validate-noffer`

Validate the current store's offer string format.

- **Auth**: Store settings view permission
- **Response**:
```json
{
  "valid": true,
  "message": "Offer string looks valid."
}
```

### Payment Endpoints

#### GET `/plugins/{storeId}/clink/payment-status`

Returns the CLINK payment status for a store.

- **Auth**: None
- **Response**:
```json
{
  "enabled": true,
  "noffer": "noffer1qyz3unz..."
}
```

#### GET `/plugins/{storeId}/clink/{invoiceId}/status`

Check if a specific invoice has been paid.

- **Auth**: None
- **Response**:
```json
{
  "paid": true
}
```

#### POST `/plugins/{storeId}/clink/{invoiceId}/notify-payment`

Record a payment notification for an invoice. Also calls `MarkPaidByBtcpayInvoice()` to settle the invoice in BTCPay Server's InvoiceWatcher.

- **Auth**: `X-Webhook-Secret` header (configured in store settings)
- **Security**: Rejects payments where invoice has expired (`ClinkPaymentData.ExpiresAt`). Requires preimage SHA256 verification (not just `res: "ok"`).
- **Request Body**:
```json
{
  "InvoiceId": "string",
  "Bolt11": "lnbc...",
  "AmountSats": 1000,
  "Paid": true
}
```
- **Response**:
```json
{
  "status": "recorded"
}
```

### Subscription Endpoints

#### POST `/clink/store-ndebit`

Store an nDebit string for a customer email. If an invoice ID is provided, attempts auto-payment.

- **Auth**: `[ValidateAntiForgeryToken]` (CSRF protection via antiforgery token). Store ownership validated via invoice lookup when `InvoiceId` is supplied.
- **Request Body**:
```json
{
  "InvoiceId": "string (optional)",
  "Ndebit": "ndebit1...",
  "BuyerEmail": "customer@example.com (optional)",
  "StoreId": "string (optional)"
}
```
- **Response**:
```json
{
  "status": "paid" | "stored",
  "autoPayError": "string (optional)"
}
```

#### GET `/clink/ndebit-setup`

Standalone nDebit setup page for customers.

- **Auth**: None
- **Query Parameters**:
  - `portalSessionId` (optional) — BTCPay portal session ID
  - `storeId` (optional) — Store ID
  - `email` (optional) — Customer email
- **Response**: HTML (Razor view)

#### GET `/clink/check-subscription-invoice`

Check if an invoice is a subscription invoice (determines whether to show nDebit UI).

- **Auth**: None
- **Query Parameters**:
  - `invoiceId` — The BTCPay invoice ID
- **Response**:
```json
{
  "isSubscription": true
}
```

## ILightningClient Interface

`ClinkLightningClient` implements BTCPay Server's `ILightningClient` interface:

| Method | Supported | Notes |
|--------|-----------|-------|
| `CreateInvoice` | ✅ | Min 10 sats, auto-pays via nDebit if configured |
| `GetInvoice` | ✅ | Polls Nostr for payment status |
| `ListInvoices` | ✅ | Returns all invoices from the event store |
| `GetPayment` | ✅ | Returns payment details if paid |
| `ListPayments` | ✅ | Returns only paid invoices |
| `Listen` | ✅ | Polls every 3 seconds |
| `GetInfo` | ✅ | Returns static info (alias: "CLINK nOffer Node") |
| `GetBalance` | ✅ | Returns empty balances |
| `Pay` | ✅ | Pays via nDebit if configured |
| `CancelInvoice` | ✅ | Removes from event store |
| `ConnectTo` | ✅ | Always returns Ok |
| `OpenChannel` | ❌ | Throws `NotSupportedException` |
| `GetDepositAddress` | ❌ | Throws `NotSupportedException` |
| `ListChannels` | ✅ | Returns empty array |

## Connection String Handler

`ClinkConnectionStringHandler` parses connection strings of the format:

```
type=clink-noffer;noffer=noffer1...;ndebit=ndebit1...;relays=...
```

| Key | Required | Description |
|-----|----------|-------------|
| `type` | Yes | Must be `clink-noffer` |
| `nOffer` | Yes | CLINK offer string |
| `nDebit` | No | nDebit string for auto-pay |
| `relays` | No | Additional Nostr relay URLs (comma-separated) |

**Note**: `storeId` is NOT read from the connection string. The store identity is
derived from the authenticated BTCPay Server store context to prevent cross-store
access. Returns `null` if the type doesn't match `clink-noffer` (allows other
handlers to process).
