![Ratecoin Wallet pool recovery article banner](assets/ratecoin-wallet-pool-recovery-article-banner.png)

# Coins held by a staking pool: Ratecoin Wallet recovery limits

A pool balance is a deposit with a custodian, not a wallet.dat you can import.

## Downloads - v2.0.0.5

<p align="center"><a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`rate-coin-wallet-v2.0.0.5-win.exe`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`rate-coin-wallet-v2.0.0.5-macos.dmg`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`rate-coin-wallet-v2.0.0.5-Linux64.tar.gz`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz) |


Check your own coins in the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest">current Ratecoin Wallet release</a>; pool-held coins never appear from an import.

If a staking pool held your coins, you do not have a wallet file to recover. You have a deposit with a custodian, and the problem is a withdrawal from that custodian rather than a key problem. No client can turn somebody else's balance into spendable coins. Ratecoin Wallet v2.0.0.5 states this limit plainly and asks the question during the recovery flow.

<!-- ARTICLE-BODY-BEGIN -->

## Why an import cannot show pool coins

An import reads keys from wallet.dat and rescans the chain for outputs those keys control. Coins held by a pool sit under the pool's keys, not yours, so the rescan finds nothing to add to your balance. The import finishes correctly and the balance stays at zero.

That is the same empty result a pre-fork file produces. The <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-zero-balance-after-import.md">guide to zero balance after wallet.dat import</a> separates the causes so you do not mistake one for another.

## Where the fix really sits

Go back to the custodian you used. A pool withdrawal is a request to that service on the terms you agreed with it. Ratecoin Wallet cannot sign for a balance it does not hold, and no support process in this project can release pool coins.

If you have your own wallet file as well, the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-recover-wallet-dat.md">Ratecoin Wallet wallet.dat recovery guide</a> covers the coins that file controls. Coins you hold yourself are the ones the current client can show and spend.

## Stake from your own machine next

The reason to hold coins in your own wallet is that staking on this chain works without a pool. A synced, unlocked and online wallet stakes its own outputs, and the coins stay in your wallet the whole time. The <a href="https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-staking-setup.md">Ratecoin Wallet staking setup guide</a> lists the four conditions a stake needs.

Keep the key store on a machine you control and back the file up to a second device. The <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest">current Ratecoin Wallet release</a> has the per-output view you need to see what each piece of your own balance is doing.

## FAQ

### Can Ratecoin Wallet recover pool-held coins?

No. Pool-held coins are a deposit under the pool's keys. Only the custodian can act on a withdrawal request.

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
- [Zero balance after wallet.dat import](https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-zero-balance-after-import.md)
- [How to start staking XRA](https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-staking-setup.md)
- [Download the Ratecoin Wallet release](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest)
