![Bitcore Wallet how-to guide](https://github.com/bitcore-projects/learn/raw/HEAD/assets/bitcore-wallet-banner-free-yours.webp)

# How to install Bitcore Wallet on Linux

> **Short answer:** Unzip the x64 ZIP archive, make the app executable if needed, and launch Bitcore Wallet from the extracted folder.

## Downloads - v8.25.3

<p align="center"><a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcore-wallet-v8.25.3.exe`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcore-wallet-v8.25.3.dmg`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcore-wallet-v8.25.3.zip`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.zip) |


---

## You'll see this if
- The ZIP extracted but the app will not launch
- You get 'permission denied'
- You want a launcher icon

## Why it happens
ZIP archives sometimes drop the executable flag, and desktop environments need a launcher entry to show the app in menus. For background, read the [Linux download for Bitcore Wallet](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest) in the Bitcore Wallet repository, or the related guide [How to handle a stuck Bitcoin transaction](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/stuck-bitcoin-transaction.md).

## How to fix it
1. Download `bitcore-wallet-v8.25.3.zip` and run `sha256sum` on it.
2. Extract it: `unzip bitcore-wallet-v8.25.3.zip -d ~/bitcore-wallet`.
3. Enter the folder and mark the app executable with `chmod +x`.
4. Launch it and create or restore your wallet.
5. Optionally add a .desktop launcher pointing to the executable.

## If that didn't work
If a library is reported missing, install it with your distribution's package manager and launch again. You can also check [Bitcore Wallet updates](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest) and [Bitcoin network fees explained simply](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/bitcoin-fees-explained.md).

## Prevention
Keep the extracted folder in your home directory, not a shared location. The [frequently asked questions](https://github.com/bitcore-projects/learn/blob/HEAD/README.md) has more detail.

> [!WARNING]
> Never type your recovery phrase into a website, chat or form. Bitcore Wallet support will never ask for it.

## FAQ
**Which distributions work?**

64-bit desktop distributions are the target.

**Is ARM supported?**

The published archive is x64.

---

## Related guides
| Guide | |
|---|---|
| [How to back up your Bitcoin recovery phrase](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/seed-phrase-backup.md) | Bitcore Wallet how-to |
| [How to restore Bitcore Wallet on a new computer](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/restore-wallet-new-computer.md) | Bitcore Wallet how-to |
| [Why your Bitcoin wallet is not syncing](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/wallet-not-syncing.md) | Bitcore Wallet how-to |
| [All Bitcore Wallet guides](https://github.com/bitcore-projects/learn/blob/HEAD/README.md) | Index |
