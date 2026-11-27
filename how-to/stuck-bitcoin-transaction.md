![Bitcore Wallet how-to guide](https://github.com/bitcore-projects/learn/raw/HEAD/assets/bitcore-wallet-banner-free-yours.webp)

# How to handle a stuck Bitcoin transaction

> **Short answer:** A transaction usually sticks because its fee was too low; wait, or use fee bumping if your transaction supports it.

## Downloads - v8.25.3

<p align="center"><a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcore-wallet-v8.25.3.exe`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcore-wallet-v8.25.3.dmg`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcore-wallet-v8.25.3.zip`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.zip) |


---

## You'll see this if
- A payment shows unconfirmed for hours
- The recipient says they have not received it
- Network fees rose after you sent

## Why it happens
Miners pick transactions paying higher fees first. When the network is busy, low-fee transactions wait in line. For background, read the [stuck transaction guide](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/stuck-bitcoin-transaction.md) in the Bitcore Wallet repository, or the related guide [How to use a watch-only Bitcoin wallet](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/watch-only-wallet.md).

## How to fix it
1. Look up the transaction ID in a block explorer.
2. Check current fee levels.
3. If replace-by-fee is available, bump the fee.
4. Otherwise wait; many low-fee transactions confirm when traffic drops.
5. Avoid sending the same payment again until the first one resolves.

## If that didn't work
If it is dropped from the network after a long wait, the coins reappear in your wallet and you can resend with a higher fee. You can also check [how fees work in Bitcore Wallet](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/bitcoin-fees-explained.md) and [How to spot a fake Bitcoin wallet app](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/fake-bitcoin-wallet-apps.md).

## Prevention
Choose a fee level suited to how fast you need confirmation. The [download the latest wallet](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest) has more detail.

> [!WARNING]
> Never type your recovery phrase into a website, chat or form. Bitcore Wallet support will never ask for it.

## FAQ
**Can it be cancelled?**

Only by replacing it with a higher-fee transaction, if supported.

**Will I lose the coins?**

No, unconfirmed coins are not lost.

---

## Related guides
| Guide | |
|---|---|
| [Bitcoin network fees explained simply](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/bitcoin-fees-explained.md) | Bitcore Wallet how-to |
| [Hot vs cold Bitcoin wallets: which do you need?](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/hot-vs-cold-wallet.md) | Bitcore Wallet how-to |
| [What a multisig Bitcoin wallet is and when to use it](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/multisig-bitcoin-wallet.md) | Bitcore Wallet how-to |
| [All Bitcore Wallet guides](https://github.com/bitcore-projects/learn/blob/HEAD/README.md) | Index |
