![Ratecoin Wallet sync time article banner](assets/ratecoin-wallet-sync-time-article-banner.png)

# How long a Ratecoin Wallet sync takes and what is normal

Watch the height and the peer count: a moving height is a healthy sync, however long it runs.

## Downloads - v2.0.0.5

<p align="center"><a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`rate-coin-wallet-v2.0.0.5-win.exe`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`rate-coin-wallet-v2.0.0.5-macos.dmg`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`rate-coin-wallet-v2.0.0.5-Linux64.tar.gz`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz) |


Sync the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest">current Ratecoin Wallet release</a> from a handful of blocks to the chain tip and check the pace as it goes.

A Ratecoin Wallet sync that catches up from the start takes hours, not minutes, because the chain runs from June 2015. A healthy sync moves in visible steps: with peers connected the height rises every few seconds while catching up, then slows to one new block every three minutes at the tip. A height that holds still for many minutes with peers connected is one of the five sync states, not slowness.

<!-- ARTICLE-BODY-BEGIN -->

## What normal progress looks like

The chain adds a block roughly every three minutes, about 480 blocks a day. While the client catches up, it downloads many blocks per second, so the height jumps quickly. As it nears the tip the gaps between blocks become the real three-minute spacing.

The sync view shows connected peers and a rising height together. If the height climbs, leave the client alone. The <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-not-syncing.md">five Ratecoin sync states</a> apply only when the height stops while peers are connected.

## What makes a sync faster or slower

- Peer count: more connected peers can serve more blocks at once.
- Disk speed: the client writes block data as it goes, so a slow drive slows the climb.
- Time online: a client closed overnight starts the next day from where it stopped.
- Distance from the tip: a first sync from the genesis block takes longest.

Start from the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest">latest Ratecoin Wallet release</a>, because a post-fork client connects to current peers and a pre-fork client never starts at all.

## What to do while it syncs

Leave the client open and let it finish before you unlock it for staking or send anything. Balance and staking status are not final until the height reaches the chain tip. Once the sync finishes, the <a href="https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-minimum-age-maturity.md">guide to maturity and staking age</a> explains why freshly received coins still wait.

Then open the staking view and follow the <a href="https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-staking-setup.md">Ratecoin Wallet staking setup guide</a> to put the synced wallet to work.

## FAQ

### What does normal Ratecoin sync progress look like?

With peers connected, the height rises every few seconds while catching up and slows to one block every three minutes at the tip. A height that does not move with peers connected is a fault state.

### What is the Ratecoin block time?

The block target is three minutes after the July 2015 hard fork, about 480 blocks a day. Before that fork it was 30 seconds.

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
- [Coinbase maturity and staking age](https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-minimum-age-maturity.md)
- [How to start staking XRA](https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-staking-setup.md)
- [Download the Ratecoin Wallet release](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest)
