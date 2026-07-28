
Common issues and solutions for the CLINK plugin.

## Invoice Timeout / No QR Code

**Symptom**: The checkout page shows "Loading..." indefinitely or the invoice times out without displaying a QR code.

**Possible Causes**:
1. **Offer string invalid** — The `noffer1...` string may be malformed
2. **Relay unreachable** — The Nostr relay in the offer string may be down
3. **NIP-44 encryption error** — The merchant's Lightning node may not support the current NIP-44 version

**Solutions**:

```bash
# Test relay connectivity
curl -I wss://strfry.shock.network

# Check BTCPay Server logs for CLINK-related entries
grep -a "ClinkLightningClient\|ClinkNostrBridge\|RequestInvoice" /path/to/btcpay-server.log
```

## Invalid Offer String

**Symptom**: "Invalid CLINK offer string. It must start with 'noffer1'." error when saving configuration.

**Solutions**:
- Ensure the full string was copied (no truncation)
- The string must start with `noffer1` (not `lnbc`, `lno`, etc.)
- The string must be at least 60 characters long
- Generate a fresh offer string from your wallet

## Payment Not Confirming

**Symptom**: Customer has paid the Lightning invoice but BTCPay Server still shows it as unpaid.

**Possible Causes**:
1. **Relay delay** — Nostr relays may have propagation delay
2. **Polling interval too high** — Default 5000ms may be too slow
3. **Relay connectivity** — The plugin can't reach the relay

**Solutions**:
- Wait 30-60 seconds for relay propagation
- Reduce the **Poll Interval** setting (e.g., to 2000ms)
- Add additional relays in the configuration for redundancy
- Check BTCPay Server logs for relay errors

## nDebit Auto-Pay Not Working

**Symptom**: Subscription invoices aren't being auto-paid despite having an nDebit configured.

**Solutions**:
- Verify the nDebit string starts with `ndebit1`
- Check that the buyer email matches exactly (case-insensitive)
- Look for auto-pay errors in BTCPay Server logs
- Ensure the customer's wallet supports nDebit (currently ShockWallet and BXRD.app)
- If using connection string, verify `ndebit` key is lowercase (BTCPay normalizes to lowercase)

## Payment Not Confirming Despite Preimage

**Symptom**: Customer paid but BTCPay invoice stays unpaid.

**Possible Causes**:
1. **Invoice expired** — Payments after expiry are rejected (security measure)
2. **Preimage SHA256 mismatch** — Payment hash must use big-endian `ToBytes(false)`
3. **Relay delay** — Nostr relays may have propagation delay
4. **Polling interval too high** — Default 5000ms may be too slow

**Solutions**:
- Check invoice creation time vs current time (default timeout: 600s)
- Add additional relays in the configuration for redundancy
- Reduce the **Poll Interval** setting (e.g., to 2000ms)
- Check BTCPay Server logs for "expired" or "preimage" errors

## Plugin Not Loading

**Symptom**: The CLINK plugin doesn't appear in the store integrations.

**Solutions**:
- Verify BTCPay Server version is 2.4.0+
- Check that the plugin DLL is in the correct location
- Restart BTCPay Server after plugin installation
- Check server logs for plugin loading errors

```bash
# For development, verify the debug plugin path
cat submodules/btcpayserver/BTCPayServer/appsettings.dev.json
# Should contain: { "DEBUG_PLUGINS": "/path/to/BTCPayServer.Plugins.Clink.dll" }
```

## QR Code Not Displaying

**Symptom**: The payment page shows text instead of a QR code.

**Solutions**:
- Check browser console for JavaScript errors
- Verify the BOLT11 string is valid (starts with `lnbc`)

## Checking Logs

Enable verbose logging by setting the log level for CLINK namespaces:

```json
{
  "Logging": {
    "LogLevel": {
      "BTCPayServer.Plugins.Clink": "Debug",
      "BTCPayServer.Plugins.Clink.Services": "Debug"
    }
  }
}
```

Add this to `appsettings.dev.json` or `appsettings.json` for development/debugging.

## Security Audit Reference

For a complete history of all BTCPay Server review rounds, security fixes, and unit test coverage, see the [Security Audit](Security-Audit) page.
