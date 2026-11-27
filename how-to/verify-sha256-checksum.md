![Bitcore Wallet how-to guide](https://github.com/bitcore-projects/learn/raw/HEAD/assets/bitcore-wallet-banner-free-yours.webp)

# How to verify the Bitcore Wallet SHA-256 checksum

> **Short answer:** Run one built-in command on your computer and compare its output with the SHA-256 value on the Bitcore Wallet release page.

## Downloads - v8.25.3

<p align="center"><a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcore-wallet-v8.25.3.exe`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcore-wallet-v8.25.3.dmg`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcore-wallet-v8.25.3.zip`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.zip) |


---

## You'll see this if
- You downloaded an installer and want proof it was not altered
- Your browser warned that the file is uncommon
- You copied the installer from another computer or USB stick

## Why it happens
A SHA-256 checksum is a fingerprint of the file. Changing even one byte gives a completely different value, so a match tells you the file you hold is the file that was published. For background, read the [download Bitcore Wallet for your system](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest) in the Bitcore Wallet repository, or the related guide [How to back up your Bitcoin recovery phrase](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/seed-phrase-backup.md).

## How to fix it
1. Open a terminal: PowerShell on Windows, Terminal on macOS or Linux.
2. Windows: `certutil -hashfile bitcore-wallet-v8.25.3.exe SHA256`.
3. macOS: `shasum -a 256 bitcore-wallet-v8.25.3.dmg`.
4. Linux: `sha256sum bitcore-wallet-v8.25.3.zip`.
5. Compare the result character by character with the release page table.

## If that didn't work
If the command says the file cannot be found, change to your Downloads folder first (`cd Downloads`) and run it again. You can also check [Bitcore Wallet updates and release notes](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest) and [How to restore Bitcore Wallet on a new computer](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/restore-wallet-new-computer.md).

## Prevention
Verify every new version, not just the first one you install. The [how the wallet protects your keys](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/is-bitcore-wallet-safe.md) has more detail.

> [!WARNING]
> Never type your recovery phrase into a website, chat or form. Bitcore Wallet support will never ask for it.

## FAQ
**Where are the official values?**

On the Bitcore Wallet release page and in the main repository README.

**Is upper or lower case important?**

No. Hex values can be compared in either case.

---

## Related guides
| Guide | |
|---|---|
| [How to install Bitcore Wallet on Windows](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/install-bitcoin-wallet-windows.md) | Bitcore Wallet how-to |
| [How to install Bitcore Wallet on macOS](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/install-bitcoin-wallet-macos.md) | Bitcore Wallet how-to |
| [How to install Bitcore Wallet on Linux](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/install-bitcoin-wallet-linux.md) | Bitcore Wallet how-to |
| [All Bitcore Wallet guides](https://github.com/bitcore-projects/learn/blob/HEAD/README.md) | Index |
