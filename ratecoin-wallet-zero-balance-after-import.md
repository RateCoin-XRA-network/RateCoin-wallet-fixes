![Ratecoin Wallet zero balance article banner](assets/ratecoin-wallet-zero-balance-article-banner.png)

# Ratecoin Wallet zero balance after wallet.dat import

A correct passphrase, a readable file and an empty balance point to three causes.

## Downloads - v2.0.0.5

<p align="center"><a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`rate-coin-wallet-v2.0.0.5-win.exe`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`rate-coin-wallet-v2.0.0.5-macos.dmg`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`rate-coin-wallet-v2.0.0.5-Linux64.tar.gz`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz) |


Import the file with the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest">current Ratecoin Wallet release</a> and let the rescan finish before you judge the balance.

A Ratecoin Wallet that shows zero balance after a wallet.dat import is usually in one of three situations: the file predates the 23 July 2015 fork, the coins were held by a staking pool rather than in the file, or the passphrase belongs to another file. A rescan also takes time, so a balance that is still empty during the first pass is not yet a verdict.

<!-- ARTICLE-BODY-BEGIN -->

## First, let the rescan reach the tip

The import reads the keys from the copy and then rescans the chain to find the coins that belong to them. Use the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest">current Ratecoin Wallet release</a> for this so the rescan runs on a current client. A rescan on a synced client still walks the block data and the balance fills in as it passes the blocks that paid you. Wait until the rescan finishes and the height sits at the tip.

Only if the balance is still zero after a full rescan do the three causes below apply. The <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-recover-wallet-dat.md">Ratecoin Wallet wallet.dat recovery guide</a> shows the import sequence in order.

## Cause one: the file predates the July 2015 fork

On 23 July 2015 the chain was hard-forked: block time moved from 30 seconds to three minutes and stake age was capped at 256 days. A wallet file from before the fork belongs to a chain the current network rejects, and coins in it may exist only on that old history. A current client importing such a file produces a zero balance that looks identical to a wrong passphrase.

The <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-pre-fork-client.md">guide to the pre-fork Ratecoin client</a> explains how to date a wallet file and what is possible for one.

## Cause two: the coins were held by a pool

A share of XRA was held by a custodial staking pool rather than in holders' own wallets. If that is how you held yours, you do not have a wallet file with those coins in it; you have a deposit with a custodian. No client can turn somebody else's balance into spendable coins, and the import flow asks this question directly.

## Cause three: the passphrase belongs to another file

A wrong passphrase on a valid file produces the same empty result. Confirm that the phrase you typed is the one that protected this copy and that the copy is the file you made. The <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-forgot-passphrase.md">guide to a forgotten Ratecoin Wallet passphrase</a> covers what is possible when the phrase is lost.

## FAQ

### What if my wallet.dat predates 23 July 2015?

Then the file describes an older history, and a current client cannot find its coins on today's chain. That can happen even when the passphrase is right.

### Can a wrong passphrase look like an empty wallet?

Yes. A wrong passphrase on a readable file gives the same empty balance as a pre-fork file or pool-held coins, so confirm the phrase is the right one.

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

- [Recover a Ratecoin Wallet wallet.dat file](https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-recover-wallet-dat.md)
- [Why a pre-fork Ratecoin Wallet cannot sync](https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-pre-fork-client.md)
- [Forgot Ratecoin Wallet passphrase](https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-forgot-passphrase.md)
- [Download the Ratecoin Wallet release](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest)
