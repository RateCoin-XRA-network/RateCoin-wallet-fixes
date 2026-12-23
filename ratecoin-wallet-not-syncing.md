![Ratecoin Wallet not syncing article banner](assets/ratecoin-wallet-not-syncing-article-banner.png)

# Ratecoin Wallet not syncing: find the cause in five states

Name the state first, then apply the one fix that state needs.

## Downloads - v2.0.0.5

<p align="center"><a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`rate-coin-wallet-v2.0.0.5-win.exe`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`rate-coin-wallet-v2.0.0.5-macos.dmg`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`rate-coin-wallet-v2.0.0.5-Linux64.tar.gz`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz) |


Start with the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest">current Ratecoin Wallet release</a>; a build from before the 2015 fork cannot sync at all.

A Ratecoin Wallet fails to sync for one of five reasons, and each has a different fix. Four of them look identical from the outside: the window opens, the spinner turns, the height does not move. Work out which state you are in before you change a setting, because two of the five are permanent while the client stays as it is, and changing settings first is how a working key store gets deleted for nothing.

<!-- ARTICLE-BODY-BEGIN -->

## The five states and what each one needs

| State | What you see | What is wrong | What to do |
|---|---|---|---|
| No peers | Peer count at zero, or no block source | No reachable peer in the local configuration | Add peers you can account for; one connection starts the sync |
| Peers, no headers | Connections exist, headers stay at zero | Usually a pre-fork client turned away by post-fork peers | Get a client built after the July 2015 fork |
| Behind by a set number | Syncs, then stops at a fixed height | Stalled bootstrap or partial block data | Resume the bootstrap without deleting the key store |
| Stops at the same block | Reaches a height, resets, reaches it again | Local block data that cannot be read or verified | Archive the bootstrap file and let the client rebuild blocks |
| Clock disagreement | Connects and drops, or reports a time problem | System clock off by more than a couple of minutes | Fix the clock, restart the client, expect a resync |

The first row has its own guide: the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-no-peers.md">fix for Ratecoin Wallet showing no peers</a> covers the peer count and the configuration file. The fourth and fifth rows settle once the client rebuilds or the clock is right, and neither touches your keys.

## Check your position against the 2015 fork

On 23 July 2015 the chain was hard-forked. Block time moved from 30 seconds to three minutes and stake age was capped at 256 days. A client built before that date speaks a protocol the network no longer accepts, so no amount of peer tweaking brings it forward. The <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest">current Ratecoin Wallet release</a> is built after that fork and connects to current peers.

The <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-pre-fork-client.md">guide to the pre-fork Ratecoin client</a> explains how to tell and what to install.

## Do not delete the key store to fix a sync

Deleting the data folder looks like a clean reset and costs you the wallet. Keep wallet.dat and the keys inside it; blocks, peers and the bootstrap file rebuild from the network, and the key store cannot. The <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-sync-config-file.md">configuration file guide</a> covers the file you may safely edit.

The <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-sync-time.md">guide to Ratecoin sync time</a> shows what normal progress looks like with peers connected.

## Why an unsynced wallet cannot stake

A stalled client looks exactly like a staking problem because an unsynced wallet cannot stake. If height is behind the tip, fix the sync before you look at staking settings. The <a href="https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-stake-not-earning.md">stake not earning guide</a> starts with the sync row for the same reason.

## FAQ

### Should I delete wallet.dat to fix sync?

No. Deleting wallet.dat destroys the keys and the coins with them. Remove or archive block data if the client must rebuild, and keep the key store untouched.

### What should I not do when Ratecoin sync stalls?

Do not delete the key store, do not keep reinstalling the same build, and do not edit settings at random. Name the state first, then apply its one fix.

### Does Ratecoin Wallet show a final balance before sync finishes?

No. The balance and staking status are not final until the height reaches the chain tip. A balance shown early is only what the client has read so far.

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

- [Fix Ratecoin Wallet showing no peers](https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-no-peers.md)
- [Fix the Ratecoin Wallet configuration file](https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-sync-config-file.md)
- [Why a pre-fork Ratecoin Wallet cannot sync](https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-pre-fork-client.md)
- [How long a Ratecoin sync takes](https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-sync-time.md)
- [Ratecoin Wallet stake not earning](https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-stake-not-earning.md)
- [Download the Ratecoin Wallet release](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest)
