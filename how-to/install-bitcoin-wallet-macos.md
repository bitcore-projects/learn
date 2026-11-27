![Bitcore Wallet how-to guide](https://github.com/bitcore-projects/learn/raw/HEAD/assets/bitcore-wallet-banner-free-yours.webp)

# How to install Bitcore Wallet on macOS

> **Short answer:** Open the DMG, drag Bitcore Wallet into Applications, and approve it in Privacy & Security if Gatekeeper asks.

## Downloads - v8.25.3

<p align="center"><a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcore-wallet-v8.25.3.exe`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcore-wallet-v8.25.3.dmg`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcore-wallet-v8.25.3.zip`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.zip) |


---

## You'll see this if
- macOS says the app 'cannot be opened'
- The DMG opens but nothing installs
- You see a message about an unidentified developer

## Why it happens
Gatekeeper blocks apps it has not seen before until you approve them. Checking the SHA-256 value first lets you approve with confidence. For background, read the [macOS download for Bitcore Wallet](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest) in the Bitcore Wallet repository, or the related guide [Why your Bitcoin wallet is not syncing](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/wallet-not-syncing.md).

## How to fix it
1. Download `bitcore-wallet-v8.25.3.dmg` from the release page.
2. Run `shasum -a 256` on it and compare the value.
3. Open the DMG and drag Bitcore Wallet to Applications.
4. If blocked, open System Settings > Privacy & Security and choose Open Anyway.
5. Launch the wallet and write down your recovery phrase.

## If that didn't work
If it still will not open, eject the DMG, delete the app from Applications and repeat the steps with a fresh download. You can also check [Bitcore Wallet security](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/is-bitcore-wallet-safe.md) and [How to handle a stuck Bitcoin transaction](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/stuck-bitcoin-transaction.md).

## Prevention
Never run wallet apps straight from the DMG window; always copy them to Applications. The [keeping bitcoin safe on a laptop](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/store-bitcoin-safely.md) has more detail.

> [!WARNING]
> Never type your recovery phrase into a website, chat or form. Bitcore Wallet support will never ask for it.

## FAQ
**Do I need admin rights?**

Only to copy into Applications.

**Is there an App Store version?**

Use only the official release or website download.

---

## Related guides
| Guide | |
|---|---|
| [How to install Bitcore Wallet on Linux](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/install-bitcoin-wallet-linux.md) | Bitcore Wallet how-to |
| [How to back up your Bitcoin recovery phrase](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/seed-phrase-backup.md) | Bitcore Wallet how-to |
| [How to restore Bitcore Wallet on a new computer](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/restore-wallet-new-computer.md) | Bitcore Wallet how-to |
| [All Bitcore Wallet guides](https://github.com/bitcore-projects/learn/blob/HEAD/README.md) | Index |
