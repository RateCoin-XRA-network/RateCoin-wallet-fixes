![Ratecoin Wallet zero headers article banner](assets/ratecoin-wallet-zero-headers-article-banner.png)

# Ratecoin Wallet peers connected but headers stay at zero

Peers connect and nothing advances because the client is usually a pre-fork build.

## Downloads - v2.0.0.5

<p align="center"><a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`rate-coin-wallet-v2.0.0.5-win.exe`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`rate-coin-wallet-v2.0.0.5-macos.dmg`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`rate-coin-wallet-v2.0.0.5-Linux64.tar.gz`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz) |


Install the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest">current Ratecoin Wallet release</a> and a build after July 2015 is the fix for zero headers.

When peers connect but headers stay at zero and nothing advances, the usual cause is a client built before the July 2015 fork being turned away by post-fork peers. The connections exist, the requests go out, and the network rejects the protocol. Waiting does not help, and no peer setting brings a pre-fork build forward. The fix is a client built after the fork.

<!-- ARTICLE-BODY-BEGIN -->

## What you see in this state

The peer count sits above zero. Headers stay at zero, the height does not move, and the sync view never changes. The <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest">current Ratecoin Wallet release</a> reports both counts on the same screen. That pattern separates this state from the no-peer state, where the count itself is zero.

The <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-not-syncing.md">five Ratecoin sync states</a> list both patterns side by side with their fixes.

If the peer count is zero instead, the client has no reachable peer. The <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-no-peers.md">fix for Ratecoin Wallet showing no peers</a> covers that case.

## Why post-fork peers turn the client away

On 23 July 2015 the chain was hard-forked. Block time changed from 30 seconds to three minutes, stake age was capped at 256 days, and the protocol version was bumped. Outdated clients are rejected after the fork. A 2015 client is not speaking a dialect the network still accepts, so it connects and then gets nothing.

The <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-pre-fork-client.md">guide to the pre-fork Ratecoin client</a> explains how to tell whether a build is from before or after the fork.

## Replace the build and keep the wallet file

Download the v2.0.0.5 build for your system from the release page, install it, and open it. Keep your existing wallet.dat where it is; the current client reads it and starts the headers from the tip. If the old install has a data folder you want to carry over, copy wallet.dat into the new data directory while both clients are closed.

After the headers begin to climb, let the sync finish before you unlock for staking. A client with zero headers cannot sign a block, so the sync has to clear first.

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

- [Why a pre-fork Ratecoin Wallet cannot sync](https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-pre-fork-client.md)
- [Fix Ratecoin Wallet showing no peers](https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-no-peers.md)
- [Ratecoin Wallet not syncing: five states](https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-not-syncing.md)
- [Download the Ratecoin Wallet release](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest)
