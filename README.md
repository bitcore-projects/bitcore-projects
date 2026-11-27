![Bitcore Wallet download for Windows, macOS and Linux](assets/bitcore-wallet-banner-download.webp)

# Bitcore Wallet

The GitHub page of a free, self-custody Bitcoin desktop wallet for Windows, macOS and Linux.

<p align="center"><a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v8.25.3

<p align="center"><a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcore-wallet-v8.25.3.exe`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcore-wallet-v8.25.3.dmg`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcore-wallet-v8.25.3.zip`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.zip) |


## What Bitcore Wallet does

Bitcore Wallet puts a Bitcoin wallet on your own computer and leaves it there. It generates keys locally, signs payments locally and keeps the recovery phrase in your hands, so no company can freeze a balance or lose a wallet on your behalf. The application is built on the open-source Bitcore platform, is free to install, and charges nothing beyond the Bitcoin network fee of each payment.

The wallet is made for people who want the control of self-custody without assembling a stack of command-line tools. Multisig, watch-only addresses, fee selection and address management sit in one window, and every release ships with published SHA-256 values so the download can be checked before it runs. The guides below take each of those jobs apart.

Releases are tagged on the application repository and every guide here is checked against the version it describes, so a reader who follows the steps lands on the same screens the guide shows. The wallet runs on the three desktop systems, keeps its data on the machine, and never asks for an account, which is why the guides spend their time on backups and on the handful of situations where a balance or a payment does not behave as expected.

## Guides by need

| Need | Repository | Start with |
| --- | --- | --- |
| Install the wallet | [learn](https://github.com/bitcore-projects/learn) | [Windows](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/install-bitcoin-wallet-windows.md), [macOS](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/install-bitcoin-wallet-macos.md) or [Linux](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/install-bitcoin-wallet-linux.md) |
| Prove the download is genuine | [learn](https://github.com/bitcore-projects/learn) | [Verify the SHA-256 checksum](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/verify-sha256-checksum.md) |
| Back up or restore | [learn](https://github.com/bitcore-projects/learn) | [Back up the recovery phrase](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/seed-phrase-backup.md) |
| Send, receive or fix a payment | [learn](https://github.com/bitcore-projects/learn) | [Send bitcoin safely](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/send-bitcoin.md) |
| Share control of coins | [learn](https://github.com/bitcore-projects/learn) | [Multisig wallets](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/multisig-bitcoin-wallet.md) |
| Check balances without keys | [learn](https://github.com/bitcore-projects/learn) | [Watch-only wallet](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/watch-only-wallet.md) |
| Build against Bitcore | [bitcore-public-client](https://github.com/bitcore-projects/bitcore-public-client) | [The client library](https://github.com/bitcore-projects/bitcore-public-client) |
| Use the Java client | [java-bitcore-client](https://github.com/bitcore-projects/java-bitcore-client) | [The Maven library](https://github.com/bitcore-projects/java-bitcore-client) |

## Popular questions

### Where does the installer come from?

Only from the releases of the application repository, where each file is published with its SHA-256 value. [How to download a Bitcoin desktop wallet safely](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/download-bitcoin-desktop-wallet.md) explains how to confirm that the file you have is the file that was published.

### Does the wallet need an account?

No. The wallet is created on the computer, and the recovery phrase is the only credential. Nothing is registered, and no email address is stored anywhere.

### What happens if the computer is lost?

The wallet is rebuilt from the recovery phrase on another machine, which is why the paper backup matters more than the hard drive. [How to restore Bitcore Wallet on a new computer](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/restore-wallet-new-computer.md) has the steps.

### Is this the same project as BitPay Wallet?

No. Both trace back to the open-source Bitcore platform, and they are separate products with separate releases. [Bitcore Wallet and BitPay Wallet](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/bitcore-wallet-vs-bitpay-wallet.md) sets out the difference.

## Repositories

- [Bitcore-Wallet](https://github.com/bitcore-projects/Bitcore-Wallet) is the desktop wallet and the monorepo of Bitcore libraries behind it, and its releases are the only downloads for the application.
- [learn](https://github.com/bitcore-projects/learn) holds the how-to guides for installing, backing up, restoring and using the wallet.
- [bitcore-public-client](https://github.com/bitcore-projects/bitcore-public-client) is the JavaScript client for the public Bitcore API facade, with an async method for each endpoint.
- [node-bufferput](https://github.com/bitcore-projects/node-bufferput) packs multibyte binary values into Node.js buffers, which is how Bitcoin messages are serialized.
- [bitcore-build](https://github.com/bitcore-projects/bitcore-build) collects the gulp, browserify and karma tasks that build and test Bitcore modules.
- [bitcoreauth](https://github.com/bitcore-projects/bitcoreauth) signs and verifies login challenges with Bitcoin keys, so a service can authenticate a user without a password.
- [java-bitcore-client](https://github.com/bitcore-projects/java-bitcore-client) is the Maven client library for Bitcore services on the JVM.
- [bitcore-projects](https://github.com/bitcore-projects/bitcore-projects) is this page, the starting point for every repository above.

## How to install Bitcore Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.exe">bitcore-wallet-v8.25.3.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `b27db185543dd94ec9a84c7854c49862478b03959c48525fe683027cd4d85456`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.dmg">bitcore-wallet-v8.25.3.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `0af1f5284b5d33650980cf467d5d9c5f4df74ca6cf9fcdfd4ca4d4aeb99e44ae`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.zip && unzip -o app.zip && chmod +x bitcore-wallet && ./bitcore-wallet
```

Manual install:
1. Download <a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.zip">bitcore-wallet-v8.25.3.zip</a>.
2. Extract the archive.
3. Run `bitcore-wallet`.

Check the download: run the command below and compare the result with `230f817a488f35bcbbd8c83f41bd247a5202694b2d8eb32bbc946511a077370b`.

```bash
sha256sum app.zip
```


## About this account

The account maintains the Bitcore Wallet application, its guides and the libraries the platform is built from. Releases are tagged on the application repository, and the guides are updated alongside them so the steps match the current version. Every download on this page points at that release, and every guide it links to lives in an account-owned repository, so a reader never leaves the account to reach the file or the instructions. Bitcore Wallet is independent of BitPay, and the upstream license notices in each repository are kept as published.
