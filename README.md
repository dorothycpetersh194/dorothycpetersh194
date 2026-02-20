# Wallet Field Notes

Field-tested notes for fixing Windows wallet sync and JSON-RPC errors - `0x80070005`, `-32603`, `-32001` - without reinstalling the wallet.

**Last reviewed: 2027-01-02**

## What lives here

| Error | What it usually is | Read next |
|:------|:-------------------|:----------|
| `0x80070005` | Windows ACL/AV blocking MetaMask files | [MetaMask error 0x80070005: what it really means](https://wallet-field-notes.hashnode.dev/metamask-error-0x80070005-access-is-denied-on-windows-what-it-really-means) |
| `-32603 / -32001` | JSON-RPC server/internal errors | [Fixing wallet sync and JSON-RPC errors without reinstalling](https://wallet-field-notes.hashnode.dev/field-notes-fixing-wallet-sync-and-json-rpc-errors-32603-32001-0x80070005-without-reinstalling-anything) |

## Field notes across the web

- Hub (Hashnode): https://wallet-field-notes.hashnode.dev/
- dev.to: https://dev.to/ethan_harrison_reid/field-notes-fixing-wallet-sync-and-json-rpc-errors-32603-32001-0x80070005-without-reinstalling-1o62
- Medium: https://medium.com/@wrennieanderson3b2jb/metamask-error-0x80070005-access-is-denied-on-windows-what-it-really-means-d40c328392f7
- Medium: https://medium.com/@wrennieanderson3b2jb/field-notes-fixing-wallet-sync-and-json-rpc-errors-32603-32001-0x80070005-without-reinstalling-d3d22dc4f429
- Tumblr: https://www.tumblr.com/qorinfieldnotes/837083535214002176/its-windows-talking-not-ethereum
- Mirror (Blogger): https://qorinwalletnotes.blogspot.com/

## Quick checks before reinstalling

1. Run the wallet app once as the same Windows user that owns `%LOCALAPPDATA%` data.
2. Exclude the wallet data folder from AV real-time scans.
3. Re-point the RPC endpoint to a healthy public node, then resync.
4. Only then consider a clean reinstall.

*Notes are refreshed automatically.*
