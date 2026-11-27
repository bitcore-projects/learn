![Bitcore Wallet how-to guide](https://github.com/bitcore-projects/learn/raw/HEAD/assets/bitcore-wallet-banner-free-yours.webp)

# How to restore Bitcore Wallet on a new computer

> **Short answer:** Install Bitcore Wallet on the new machine, choose Restore, type your recovery phrase and wait for the balance to sync.

## Downloads - v8.25.3

<p align="center"><a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcore-wallet-v8.25.3.exe`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcore-wallet-v8.25.3.dmg`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcore-wallet-v8.25.3.zip`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.zip) |


---

## You'll see this if
- Your old computer died or was replaced
- You moved to another operating system
- Your wallet shows zero after reinstalling

## Why it happens
Your coins live on the Bitcoin blockchain, not on the computer. The recovery phrase regenerates the same keys, so any device can bring them back. For background, read the [restore a Bitcoin wallet guide](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/restore-wallet-new-computer.md) in the Bitcore Wallet repository, or the related guide [Hot vs cold Bitcoin wallets: which do you need?](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/hot-vs-cold-wallet.md).

## How to fix it
1. Download and verify Bitcore Wallet for the new system.
2. Open it and choose to restore an existing wallet.
3. Enter the recovery phrase in the original order.
4. Let the wallet scan for your addresses and history.
5. Confirm your balance before deleting anything from the old device.

## If that didn't work
If the balance is zero, check that every word is correct and that the same passphrase (if you used one) was entered. You can also check [wallet not syncing help](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/wallet-not-syncing.md) and [What a multisig Bitcoin wallet is and when to use it](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/multisig-bitcoin-wallet.md).

## Prevention
Keep your recovery phrase backup updated whenever you create a new wallet. The [download Bitcore Wallet](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest) has more detail.

> [!WARNING]
> Never type your recovery phrase into a website, chat or form. Bitcore Wallet support will never ask for it.

## FAQ
**Does restoring cost anything?**

No. Restoring is free.

**Will my labels come back?**

Labels stored only on the old device may not.

---

## Related guides
| Guide | |
|---|---|
| [Why your Bitcoin wallet is not syncing](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/wallet-not-syncing.md) | Bitcore Wallet how-to |
| [How to handle a stuck Bitcoin transaction](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/stuck-bitcoin-transaction.md) | Bitcore Wallet how-to |
| [Bitcoin network fees explained simply](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/bitcoin-fees-explained.md) | Bitcore Wallet how-to |
| [All Bitcore Wallet guides](https://github.com/bitcore-projects/learn/blob/HEAD/README.md) | Index |
