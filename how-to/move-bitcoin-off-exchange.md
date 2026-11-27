![Bitcore Wallet how-to guide](https://github.com/bitcore-projects/learn/raw/HEAD/assets/bitcore-wallet-banner-free-yours.webp)

# How to move bitcoin from an exchange to your own wallet

> **Short answer:** Copy a receive address from Bitcore Wallet, paste it into the exchange withdrawal form, and send a small test first.

## Downloads - v8.25.3

<p align="center"><a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcore-wallet-v8.25.3.exe`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcore-wallet-v8.25.3.dmg`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcore-wallet-v8.25.3.zip`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.zip) |


---

## You'll see this if
- You keep coins on an exchange
- You fear account freezes
- You want self-custody

## Why it happens
Withdrawing gives you direct control of the keys; a test payment confirms the address works. For background, read the [self-custody](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/self-custody-bitcoin.md) in the Bitcore Wallet repository, or the related guide [Bitcore Wallet and Electrum: how to choose](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/bitcore-wallet-vs-electrum.md).

## How to fix it
1. Open Bitcore Wallet and copy a receive address.
2. Paste it into the exchange's Bitcoin withdrawal.
3. Check the first and last characters.
4. Send a small test amount.
5. Send the rest after it confirms.

## If that didn't work
If the exchange rejects the address, check that you chose the Bitcoin network. You can also check [fees](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/bitcoin-fees-explained.md) and [Bitcore Wallet and Sparrow: how to choose](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/bitcore-wallet-vs-sparrow.md).

## Prevention
Always verify the pasted address to beat clipboard malware. The [download](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest) has more detail.

> [!WARNING]
> Never type your recovery phrase into a website, chat or form. Bitcore Wallet support will never ask for it.

## FAQ
**How long does it take?**

Usually minutes to an hour.

**Are there fees?**

The exchange and network may charge.

---

## Related guides
| Guide | |
|---|---|
| [How to receive bitcoin in Bitcore Wallet](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/receive-bitcoin.md) | Bitcore Wallet how-to |
| [How to send bitcoin safely](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/send-bitcoin.md) | Bitcore Wallet how-to |
| [Choosing a desktop Bitcoin wallet](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/best-desktop-bitcoin-wallet.md) | Bitcore Wallet how-to |
| [All Bitcore Wallet guides](https://github.com/bitcore-projects/learn/blob/HEAD/README.md) | Index |
