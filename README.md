# Monad SushiSwap Multi-Terminal CLI

This project automates multi-wallet, multi-terminal token swaps on the Monad Testnet using SushiSwap. It is designed for power users who want to perform high-volume, randomized swaps across many wallets, with robust error handling and interactive terminal management.

## Features
- Multi-wallet, multi-terminal automation
- Randomized token swaps using SushiSwap
- Robust error handling and retry logic
- Never skips wallets; retries with different amounts
- Supports Windows, macOS, and Linux

## Getting Started

### Prerequisites
- Node.js (v16+ recommended)
- GitHub CLI (`gh`)
- Git
- Windows, macOS, or Linux

### Installation
1. Clone the repository:
   ```powershell
   git clone https://github.com/atechwebsol01/monad-sushiswap-multiterminal.git
   cd monad-sushiswap-multiterminal
   ```
2. Install dependencies:
   ```powershell
   npm install
   ```
3. Prepare your `wallets.json` file (see below).

### Usage
Run the CLI to start the master process:
```powershell
node monad-sushi-cli.js
```
This will automatically open multiple terminals, each handling a group of wallets and performing randomized swaps.

#### Wallet File Format
Your `wallets.json` should look like:
```json
{
  "wallet1": {
    "address": "0x...",
    "privateKey": "0x..."
  },
  "wallet2": {
    "address": "0x...",
    "privateKey": "0x..."
  }
}
```
**Never commit your wallet files!**

### Security
Sensitive files are excluded via `.gitignore`. Never share your private keys or wallet files.

### License
MIT
