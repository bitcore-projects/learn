![Bitcore Wallet how-to guide](https://github.com/bitcore-projects/learn/raw/HEAD/assets/bitcore-wallet-banner-free-yours.webp)

# How to install Bitcore Wallet on Windows

> **Short answer:** Run the 64-bit EXE installer from the official release, allow it through SmartScreen only after the checksum matches, then launch Bitcore Wallet.

## Downloads - v8.25.3

<p align="center"><a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcore-wallet-v8.25.3.exe`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcore-wallet-v8.25.3.dmg`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcore-wallet-v8.25.3.zip`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.zip) |


---

## You'll see this if
- Windows SmartScreen shows 'Windows protected your PC'
- The installer does nothing when double-clicked
- You are unsure where the wallet was installed

## Why it happens
New releases of any small open-source app often lack the download reputation Windows uses for SmartScreen, so a warning on its own does not mean the file is bad. The checksum is your real test. For background, read the [Windows download for Bitcore Wallet](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest) in the Bitcore Wallet repository, or the related guide [How to restore Bitcore Wallet on a new computer](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/restore-wallet-new-computer.md).

## How to fix it
1. Download `bitcore-wallet-v8.25.3.exe` from the release page.
2. Verify the SHA-256 value with `certutil`.
3. Double-click the installer; if SmartScreen appears choose More info, then Run anyway.
4. Follow the installer and open Bitcore Wallet from the Start menu.
5. Create a wallet and back up the recovery phrase on paper.

## If that didn't work
If the installer will not start, right-click it, open Properties and tick Unblock, then try again. You can also check [restore a Bitcoin wallet on a new PC](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/restore-wallet-new-computer.md) and [Why your Bitcoin wallet is not syncing](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/wallet-not-syncing.md).

## Prevention
Keep Windows updated and run a reputable antivirus before handling any wallet. The [Bitcore Wallet FAQ](https://github.com/bitcore-projects/learn/blob/HEAD/README.md) has more detail.

> [!WARNING]
> Never type your recovery phrase into a website, chat or form. Bitcore Wallet support will never ask for it.

## FAQ
**Does it run on 32-bit Windows?**

The published package is 64-bit.

**Can I move the wallet to a new PC later?**

Yes, restore it with your recovery phrase.

---

## Related guides
| Guide | |
|---|---|
| [How to install Bitcore Wallet on macOS](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/install-bitcoin-wallet-macos.md) | Bitcore Wallet how-to |
| [How to install Bitcore Wallet on Linux](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/install-bitcoin-wallet-linux.md) | Bitcore Wallet how-to |
| [How to back up your Bitcoin recovery phrase](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/seed-phrase-backup.md) | Bitcore Wallet how-to |
| [All Bitcore Wallet guides](https://github.com/bitcore-projects/learn/blob/HEAD/README.md) | Index |
