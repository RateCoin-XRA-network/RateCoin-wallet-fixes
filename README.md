![Ratecoin Wallet sync fixes and troubleshooting](assets/ratecoin-wallet-xra-guides-hub-banner.png)

# Ratecoin Wallet fixes: sync states, peers and recovery errors

Name the fault, apply its one fix, and keep your keys out of every troubleshooting step.

<p align="center"><a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/blob/HEAD/COPYING"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v2.0.0.5

<p align="center"><a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`rate-coin-wallet-v2.0.0.5-win.exe`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`rate-coin-wallet-v2.0.0.5-macos.dmg`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`rate-coin-wallet-v2.0.0.5-Linux64.tar.gz`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz) |


> Keep wallet.dat in every fix. Blocks, peers and configuration rebuild; the keys cannot.

## What this guide set solves

This hub collects the Ratecoin Wallet fixes for a client that will not sync, shows no peers, stops at one block, shows an empty balance after an import or misses a transaction. Each article names the symptom, explains what is actually wrong and gives the steps that clear it inside the official Ratecoin Wallet v2.0.0.5 client on Windows, macOS or Linux.

Most sync failures are one of five states, and four of them look identical from the outside: the window opens, the spinner turns, the height does not move. The articles separate those states so you change only the setting that matters. A pre-fork client from before the July 2015 hard fork is one of the permanent states, and no peer edit can bring it forward. A wrong peer configuration is another: the client starts normally with zero peers and shows no error.

Every article keeps the rule that matters most. Never delete the key store to fix a sync. Keep the copy of wallet.dat you made, and rebuild only block data, peers or configuration.

The fixes come in the order a client fails. Start with the sync view and count the peers, then check the configuration file name and its peer list, then look at the height pattern and the system clock. After a sync is healthy, the recovery articles cover an empty balance, a lost passphrase and a missing transaction. Each article names the symptom at the top and the single step that clears it, so a fix never turns into a rebuild of the whole data folder. Download files and copyable commands sit in the table and install section below.

## Fixes by symptom

**Sync and peers.** Start with the [five sync states guide](https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-not-syncing.md), then use the [configuration file guide](https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-sync-config-file.md) or the [no peers fix](https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-no-peers.md).

**Stalled or zero headers.** Resume a stall with the [same block fix](https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-sync-stuck-same-block.md), read the [zero headers fix](https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-stuck-at-zero-headers.md) and learn [what normal sync pace looks like](https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-sync-time.md).

**Old clients and old files.** Understand [why a pre-fork client cannot sync](https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-pre-fork-client.md), fix an empty result with the [zero balance guide](https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-zero-balance-after-import.md) and move forward with the [2015 client migration guide](https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-migration-2015-client.md).

**Passphrase, pool and transactions.** Read [what is possible with a forgotten passphrase](https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-forgot-passphrase.md), [why pool coins cannot be imported](https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-pool-coins.md) and the [missing transaction guide](https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-transaction-not-showing.md).

## Common problems and quick fixes

| Symptom | First fix |
|---|---|
| Peer count is zero and no message appears | Check the file name and peer list in the [configuration guide](https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-sync-config-file.md) |
| Height resets at the same block | Rebuild block data with the [same block fix](https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-sync-stuck-same-block.md) |
| Balance is empty after import | Let the rescan finish and read the [zero balance guide](https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-zero-balance-after-import.md) |
| A send does not appear in the list | Compare heights with the [missing transaction guide](https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-transaction-not-showing.md) |

When a fix calls for a rebuild, move block files into an archive folder outside the data directory instead of deleting them, and leave wallet.dat where it is. When a fix calls for a peer, add one address you can account for and restart the client completely. If the symptom returns after a restart, re-check the file extension and the clock before you touch anything else.

The first fix for every sync fault is the current v2.0.0.5 release from the release page. A build from before the 2015 fork cannot connect to current peers.

## Questions people ask

### Should I delete wallet.dat to fix sync?

No. Deleting wallet.dat destroys the keys and the coins with them. Archive block data if the client must rebuild, and leave the key store untouched.

### Why do peers connect while headers stay at zero?

A pre-fork client is usually being turned away by post-fork peers. Replace the build with the current release and keep your wallet file.

### What if my wallet.dat predates 23 July 2015?

The file describes an older history, so a current client can find no coins on today's chain. That can happen even when the passphrase is right.

### Can Ratecoin Wallet recover pool-held coins?

No. Pool-held coins are a deposit under the pool's keys. Only the custodian can act on a withdrawal request.

### What are the Ratecoin network ports?

The default P2P port is 35851 and the default RPC port is 35850. Use 35851 when you add a peer address with a port to the configuration file.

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


## About and license

These fixes are published by RateCoin Community for the Ratecoin (XRA) network. Never send a wallet file, passphrase or private key to anyone who offers help. The wallet source is published under the MIT License; read the COPYING file in the main repository for the full text and copyright notices.
