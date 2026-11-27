![Bitcore Wallet guides and how-tos](assets/bitcore-wallet-banner-your-rules.webp)

# Bitcore Wallet guides and how-tos

Every task a Bitcore Wallet user meets, written as short steps you can follow on the same screen.

<p align="center"><a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v8.25.3

<p align="center"><a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcore-wallet-v8.25.3.exe`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcore-wallet-v8.25.3.dmg`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcore-wallet-v8.25.3.zip`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.zip) |


> Start with the current release, keep the recovery phrase offline, and use a guide when a screen does not behave the way you expect.

## Why these guides exist

Bitcoin wallets are simple once they are set up and confusing while they are not. The guides in this repository answer the questions that come up around a self-custody desktop wallet: where the installer comes from, what the checksum proves, how a recovery phrase is written down and tested, why a payment waits, and what to do when a balance looks wrong. Each page is a single task with the shortest path to a working wallet.

The advice assumes you hold your own keys. Nothing here asks for a recovery phrase, a private key or a remote login, and no page recommends a service that holds coins for you. Where a decision depends on your situation, the guide names the trade-off instead of hiding it.

## Download, install and check the file

- [How to download a Bitcoin desktop wallet safely](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/download-bitcoin-desktop-wallet.md) shows how to reach the release page without passing through an advert or a mirror.
- [How to verify the Bitcore Wallet SHA-256 checksum](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/verify-sha256-checksum.md) gives one command per operating system and what a mismatch means.
- [How to install Bitcore Wallet on Windows](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/install-bitcoin-wallet-windows.md) covers the installer, the SmartScreen prompt and the first launch.
- [How to install Bitcore Wallet on macOS](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/install-bitcoin-wallet-macos.md) covers the disk image, the Applications folder and the Gatekeeper approval.
- [How to install Bitcore Wallet on Linux](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/install-bitcoin-wallet-linux.md) covers extraction, the executable flag and a launcher entry.

## Back up, restore and recover

- [How to back up your Bitcoin recovery phrase](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/seed-phrase-backup.md) explains the paper backup, the order of words and the restore test that proves it works.
- [How to restore Bitcore Wallet on a new computer](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/restore-wallet-new-computer.md) walks the restore screen on a second machine.
- [What to do if you lost your recovery phrase](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/lost-recovery-phrase.md) separates the cases where coins can still be moved from the ones where they cannot.

## Send, receive and pay fees

- [How to receive bitcoin in Bitcore Wallet](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/receive-bitcoin.md) covers fresh addresses, QR codes and what a sender needs from you.
- [How to send bitcoin safely](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/send-bitcoin.md) is the checklist before a payment leaves the wallet.
- [How to move bitcoin from an exchange to your own wallet](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/move-bitcoin-off-exchange.md) covers the withdrawal form and the test payment.
- [How to handle a stuck Bitcoin transaction](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/stuck-bitcoin-transaction.md) explains waiting, fee bumps and what happens if a transaction is dropped.
- [Bitcoin network fees explained simply](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/bitcoin-fees-explained.md) connects transaction size, block space and the fee you choose.

## Safety, privacy and storage

- [Is Bitcore Wallet safe to use?](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/is-bitcore-wallet-safe.md) separates the software from the habits that decide whether coins survive.
- [How to protect your Bitcoin wallet from malware](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/protect-wallet-from-malware.md) covers clipboard hijackers, keyloggers and the clean-machine restore.
- [How to spot a fake Bitcoin wallet app](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/fake-bitcoin-wallet-apps.md) names the tricks impersonators use.
- [Bitcoin privacy basics for desktop wallet users](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/bitcoin-privacy-basics.md) explains fresh addresses and what a public ledger reveals.
- [How to store bitcoin safely at home](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/store-bitcoin-safely.md) arranges backups, devices and documents.
- [Hot vs cold Bitcoin wallets: which do you need?](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/hot-vs-cold-wallet.md) compares a desktop wallet with offline storage.

## Keys, control and long-term planning

- [What self-custody means for your bitcoin](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/self-custody-bitcoin.md) explains what changes when nobody else holds a key.
- [What a multisig Bitcoin wallet is and when to use it](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/multisig-bitcoin-wallet.md) covers shared control and the thresholds that make sense.
- [How to use a watch-only Bitcoin wallet](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/watch-only-wallet.md) shows balances on a machine without private keys.
- [How to plan Bitcoin inheritance](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/bitcoin-inheritance-plan.md) turns a phrase into instructions a family can follow.
- [Bitcoin address types explained](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/bitcoin-addresses-explained.md) covers the formats that start with bc1, 3 and 1.

## Keep the wallet running

- [How to update Bitcore Wallet](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/update-bitcore-wallet.md) installs a newer release over the old one without touching the wallet.
- [Why your Bitcoin wallet is not syncing](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/wallet-not-syncing.md) works through network, clock and version problems in that order.

## Choosing between wallets

- [Choosing a desktop Bitcoin wallet](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/best-desktop-bitcoin-wallet.md) lists the criteria that matter before brand names.
- [Bitcore Wallet and Electrum: how to choose](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/bitcore-wallet-vs-electrum.md) compares two desktop wallets with different defaults.
- [Bitcore Wallet and Sparrow: how to choose](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/bitcore-wallet-vs-sparrow.md) looks at the advanced-user workflow.
- [Bitcore Wallet and Exodus: Bitcoin-focused vs multi-asset](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/bitcore-wallet-vs-exodus.md) separates a Bitcoin wallet from a portfolio app.
- [Bitcore Wallet and BitPay Wallet: shared roots, separate products](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/bitcore-wallet-vs-bitpay-wallet.md) explains the shared code and the separate projects.
- [What happened to Copay and what to do with old wallets](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/copay-wallet-history.md) helps owners of older wallets.
- [Bitcore, Bitcoin Core and BTX: avoiding name confusion](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/bitcore-vs-bitcoin-core.md) untangles three names that look alike.

## How to install Bitcore Wallet.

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


## About these guides

The guides are maintained by bitcore-projects next to the [Bitcore Wallet application repository](https://github.com/bitcore-projects/Bitcore-Wallet), and they follow the releases published there. Each page describes the current version of the wallet and the steps that match it. If a screen has moved since you read a guide, the release notes on the application repository are the source of truth.
