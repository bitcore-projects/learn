![Bitcore Wallet how-to guide](https://github.com/bitcore-projects/learn/raw/HEAD/assets/bitcore-wallet-banner-free-yours.webp)

# How to download a Bitcoin desktop wallet safely

> **Short answer:** Download Bitcore Wallet only from the tagged GitHub Release, check the SHA-256 value, then install.

## Downloads - v8.25.3

<p align="center"><a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcore-wallet-v8.25.3.exe`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcore-wallet-v8.25.3.dmg`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcore-wallet-v8.25.3.zip`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.zip) |


---

## You'll see this if
- You searched for a Bitcoin wallet download and got several look-alike sites
- An ad offered a 'Bitcore Wallet' installer that is not on GitHub
- You are not sure which file belongs to your operating system

## Why it happens
Wallet downloads are a favourite target for impersonators because one fake installer can empty every wallet it touches. Search ads, cloned pages and file mirrors all look convincing, so the source of the file matters more than how professional the page looks. For background, read the [official Bitcore Wallet download page](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest) in the Bitcore Wallet repository, or the related guide [How to install Bitcore Wallet on Linux](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/install-bitcoin-wallet-linux.md).

## How to fix it
1. Open the official release page directly instead of clicking a search ad.
2. Pick the file for your system: EXE for Windows, DMG for macOS, ZIP for Linux.
3. Compare the file's SHA-256 value with the value published on the release page.
4. Install or unzip the file, launch Bitcore Wallet and create a new wallet.
5. Write your recovery phrase on paper before you receive any bitcoin.

## If that didn't work
If the checksum does not match, delete the file, clear your browser downloads and fetch it again from the release page. A second mismatch means you should stop and report it on the official repository. You can also check [how to spot fake wallet apps](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/fake-bitcoin-wallet-apps.md) and [How to back up your Bitcoin recovery phrase](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/seed-phrase-backup.md).

## Prevention
Bookmark the official release page and the website download page, and always start from those bookmarks. The [Bitcore Wallet security overview](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/is-bitcore-wallet-safe.md) has more detail.

> [!WARNING]
> Never type your recovery phrase into a website, chat or form. Bitcore Wallet support will never ask for it.

## FAQ
**Is Bitcore Wallet free?**

Yes, it is free to install. You only pay normal Bitcoin network fees when you send.

**Do I need an account?**

No. The wallet runs on your computer and you hold the keys.

---

## Related guides
| Guide | |
|---|---|
| [How to verify the Bitcore Wallet SHA-256 checksum](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/verify-sha256-checksum.md) | Bitcore Wallet how-to |
| [How to install Bitcore Wallet on Windows](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/install-bitcoin-wallet-windows.md) | Bitcore Wallet how-to |
| [How to install Bitcore Wallet on macOS](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/install-bitcoin-wallet-macos.md) | Bitcore Wallet how-to |
| [All Bitcore Wallet guides](https://github.com/bitcore-projects/learn/blob/HEAD/README.md) | Index |
