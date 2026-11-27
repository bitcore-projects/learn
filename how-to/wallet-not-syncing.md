![Bitcore Wallet how-to guide](https://github.com/bitcore-projects/learn/raw/HEAD/assets/bitcore-wallet-banner-free-yours.webp)

# Why your Bitcoin wallet is not syncing

> **Short answer:** Most sync problems come from network blocks, a wrong system clock or an outdated version; check those three first.

## Downloads - v8.25.3

<p align="center"><a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcore-wallet-v8.25.3.exe`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcore-wallet-v8.25.3.dmg`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcore-wallet-v8.25.3.zip`](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest/download/bitcore-wallet-v8.25.3.zip) |


---

## You'll see this if
- The balance stays at zero or an old value
- A spinner never finishes
- Recent transactions do not appear

## Why it happens
A desktop wallet needs to talk to the network to fetch history. Firewalls, VPNs and clock errors quietly break that connection. For background, read the [wallet not syncing guide](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/wallet-not-syncing.md) in the Bitcore Wallet repository, or the related guide [What a multisig Bitcoin wallet is and when to use it](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/multisig-bitcoin-wallet.md).

## How to fix it
1. Confirm your internet works and pause any VPN.
2. Set your system clock to automatic time.
3. Allow Bitcore Wallet through the firewall.
4. Update to the latest release.
5. Restart the wallet and wait a few minutes.

## If that didn't work
If nothing changes, restore the wallet from your recovery phrase on the same machine to rebuild its data. You can also check [latest updates](https://github.com/bitcore-projects/Bitcore-Wallet/releases/latest) and [How to use a watch-only Bitcoin wallet](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/watch-only-wallet.md).

## Prevention
Install updates when they appear on the official release page. The [Bitcore Wallet FAQ](https://github.com/bitcore-projects/learn/blob/HEAD/README.md) has more detail.

> [!WARNING]
> Never type your recovery phrase into a website, chat or form. Bitcore Wallet support will never ask for it.

## FAQ
**Are my coins lost?**

No. Sync issues affect display, not the blockchain.

**Should I reinstall?**

Only after the steps above, and only with your phrase backed up.

---

## Related guides
| Guide | |
|---|---|
| [How to handle a stuck Bitcoin transaction](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/stuck-bitcoin-transaction.md) | Bitcore Wallet how-to |
| [Bitcoin network fees explained simply](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/bitcoin-fees-explained.md) | Bitcore Wallet how-to |
| [Hot vs cold Bitcoin wallets: which do you need?](https://github.com/bitcore-projects/learn/blob/HEAD/how-to/hot-vs-cold-wallet.md) | Bitcore Wallet how-to |
| [All Bitcore Wallet guides](https://github.com/bitcore-projects/learn/blob/HEAD/README.md) | Index |
