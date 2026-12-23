![Ratecoin Wallet sync stuck article banner](assets/ratecoin-wallet-sync-stuck-article-banner.png)

# Ratecoin Wallet sync stuck at the same block

The client reaches one height, resets, and reaches it again. Rebuild the block data, not the keys.

## Downloads - v2.0.0.5

<p align="center"><a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`rate-coin-wallet-v2.0.0.5-win.exe`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`rate-coin-wallet-v2.0.0.5-macos.dmg`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`rate-coin-wallet-v2.0.0.5-Linux64.tar.gz`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz) |


Keep the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest">current Ratecoin Wallet release</a> and let its client rebuild block data while your keys stay untouched.

A Ratecoin Wallet that syncs for a while and then stops at one fixed height usually has a stalled bootstrap or partially imported block data. When the client reaches the same block over and over, the local block file cannot be read or verified. The fix is to archive that bootstrap file so the client rebuilds block data from the network, and never touch wallet.dat.

<!-- ARTICLE-BODY-BEGIN -->

## Tell the two stall patterns apart

There are two ways a sync can stop on a number. If the client climbs and then stops at a height that does not move, the bootstrap is stalled and can be resumed. If the client reaches a specific height, resets and reaches it again, the local block data cannot be verified and must be rebuilt.

Both patterns show connected peers, so the fix is not the peer list; the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest">latest Ratecoin Wallet release</a> names the sync state on its main view.

The <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-not-syncing.md">five Ratecoin sync states</a> put both of these beside the other three causes.

## Resume a stalled bootstrap

For the first pattern, close the client and open it again, then let it climb past the old height. Do not delete the key store or the whole data folder to do it. If the client gets moving, the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-sync-time.md">guide to Ratecoin sync time</a> shows the pace a healthy sync keeps.

## Rebuild block data at a repeating block

For the second pattern, close the client completely. Open the data directory and find the bootstrap or block data files. Move them into an archive folder outside the data directory instead of deleting them, so nothing is lost if you need to look later.

Leave wallet.dat exactly where it is. Start the client again; it rebuilds block data from its peers and climbs past the block that stopped it. A rebuild takes longer than a resume, and the client shows progress as headers and blocks arrive again.

## Keep your keys out of every sync fix

Wallet.dat holds your keys, the pre-generated addresses and the transaction metadata. Blocks, peers and configuration rebuild from the network in a few hours; the key store cannot. If a transaction is missing while the client is behind, the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-transaction-not-showing.md">missing transaction guide</a> covers the wallet side.

<!-- ARTICLE-BODY-END -->

## How to install Ratecoin Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe">rate-coin-wallet-v2.0.0.5-win.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `98ffbaf5c60fbb0823ab3b1bf10d202eb0307c20ca76c9305783cf2280ddbe50`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg">rate-coin-wallet-v2.0.0.5-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `52946079a7155d513e57eb5caf2dc913cc2b8ee75e1bd4fd3e76591ebbf0e7be`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.tar.gz https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz && tar -xf app.tar.gz && chmod +x rate-coin-wallet && ./rate-coin-wallet
```

Manual install:
1. Download <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz">rate-coin-wallet-v2.0.0.5-Linux64.tar.gz</a>.
2. Extract the archive.
3. Run `rate-coin-wallet`.

Check the download: run the command below and compare the result with `2b8151e6b311665a83185e7e59edfad01cd3ef2fb2f6860bf461214bb800d08c`.

```bash
sha256sum app.tar.gz
```


## Related guides

- [Ratecoin Wallet not syncing: five states](https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-not-syncing.md)
- [How long a Ratecoin sync takes](https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-sync-time.md)
- [XRA transaction not showing in Ratecoin Wallet](https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-transaction-not-showing.md)
- [Download the Ratecoin Wallet release](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest)
