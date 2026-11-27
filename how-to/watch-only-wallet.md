![Bitcore Wallet how-to guide](https://github.com/bitcore-projects/learn/raw/HEAD/assets/bitcore-wallet-banner-free-yours.webp)

# How to use a watch-only Bitcoin wallet

> **Short answer:** A watch-only wallet shows balances and creates receive addresses without holding any private keys.

## Downloads - v8.25.3

<p align="center"><a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcore-wallet-v8.25.3.exe`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcore-wallet-v8.25.3.dmg`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcore-wallet-v8.25.3.zip`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.zip) |


---

## You'll see this if
- You want to check savings without exposing keys
- You monitor a business wallet
- You use a second computer

## Why it happens
Watch-only uses public key information, so even if the computer is compromised nobody can spend. For background, read the [watch-only wallets](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/watch-only-wallet.md) in the Bitcore Wallet repository, or the related guide [What self-custody means for your bitcoin](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/self-custody-bitcoin.md).

## How to fix it
1. Export the public key from your main wallet.
2. Import it into Bitcore Wallet as watch-only.
3. Check balances and receive addresses.
4. Keep signing keys elsewhere.
5. Re-check addresses on the signing device before large deposits.

## If that didn't work
If balances differ, let both wallets finish syncing. You can also check [security](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/is-bitcore-wallet-safe.md) and [How to move bitcoin from an exchange to your own wallet](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/move-bitcoin-off-exchange.md).

## Prevention
Never import private keys into the watch-only machine. The [download](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest) has more detail.

> [!WARNING]
> Never type your recovery phrase into a website, chat or form. Bitcore Wallet support will never ask for it.

## FAQ
**Can it send?**

No, it cannot sign.

**Is it private?**

It reveals your balance to whoever uses that computer.

---

## Related guides
| Guide | |
|---|---|
| [How to spot a fake Bitcoin wallet app](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/fake-bitcoin-wallet-apps.md) | Bitcore Wallet how-to |
| [How to plan Bitcoin inheritance](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/bitcoin-inheritance-plan.md) | Bitcore Wallet how-to |
| [How to store bitcoin safely at home](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/store-bitcoin-safely.md) | Bitcore Wallet how-to |
| [All Bitcore Wallet guides](https://github.com/bitcore-projects/learn/blob/HEAD/README.md) | Index |
