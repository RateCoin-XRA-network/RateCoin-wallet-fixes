![Ratecoin Wallet 2015 client migration article banner](assets/ratecoin-wallet-2015-article-banner.png)

# How to move from the 2015 Ratecoin client to Ratecoin Wallet

Copy the old wallet file, import the copy into v2.0.0.5, and retire the old client.

## Downloads - v2.0.0.5

<p align="center"><a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`rate-coin-wallet-v2.0.0.5-win.exe`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`rate-coin-wallet-v2.0.0.5-macos.dmg`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`rate-coin-wallet-v2.0.0.5-Linux64.tar.gz`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz) |


Take the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest">current Ratecoin Wallet release</a> as the new wallet; the 2015 client cannot sync today.

Moving from a 2015 Ratecoin client to Ratecoin Wallet means three things: copy the old wallet.dat to a safe place, install v2.0.0.5 and import the copy, then leave the old client closed for good. The keys and addresses carry over in the file, and the current client rescans the chain to find their coins. The old client itself is not needed and cannot connect to current peers.

<!-- ARTICLE-BODY-BEGIN -->

## Copy the old wallet before you install

Open the old data folder and copy wallet.dat to a second device. Make two copies if you have two drives. Do not launch the 2015 client again from this point; it is the step most likely to cost you the file, and the new client reads the file without it.

If you are unsure which file in the folder is the wallet, copy the whole folder and keep the small file named wallet.dat inside it. The <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-backup-wallet-dat.md">Ratecoin Wallet wallet.dat backup guide</a> names the data directory for each system.

## Install v2.0.0.5 and import the copy

1. Download the v2.0.0.5 build for your system and start the client.
2. Wait until the height reaches the chain tip.
3. Choose the import action and select the wallet.dat copy.
4. Enter the old passphrase if the file had one, then let the rescan run.

The import reads keys from the copy and never writes to the old file. The <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-recover-wallet-dat.md">Ratecoin Wallet wallet.dat recovery guide</a> walks through the same sequence in more detail.

## Know what a 2015 file can and cannot bring

The file was written before the 23 July 2015 hard fork, and a pre-fork history is not the chain current peers accept. A balance may appear once the rescan passes the blocks that paid you, or stay at zero. The <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-pre-fork-client.md">guide to the pre-fork Ratecoin client</a> explains the fork and how to date your file.

Once the coins are visible, they still follow the current rules: 50 blocks of maturity before spending and four hours before staking. Start with the staking setup only after the rescan and the sync have finished.

## Retire the old client

Uninstall the 2015 client or leave it closed. Nothing else in its data folder is worth keeping; blocks, peers and configuration rebuild from the network in a few hours. Keep your two wallet.dat copies until you have sent a small test amount from the new client. The <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest">latest Ratecoin Wallet release</a> is the build to keep installed once the old client is gone.

## FAQ

### Is Ratecoin Wallet the official wallet for XRA?

Yes. Ratecoin Wallet is the official desktop wallet for Ratecoin (XRA), published from the RateCoin-XRA-network account on GitHub.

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
- [Back up Ratecoin Wallet wallet.dat](https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-backup-wallet-dat.md)
- [Download the Ratecoin Wallet release](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest)
