<div align="center">

<img src="Logo.png" alt="TrustLedger logo" width="140">

# TrustLedger

**Checks whether a certificate is real by its SHA-256 fingerprint on the Ethereum Sepolia test network.**

</div>

## 🎬 Demo

https://github.com/user-attachments/assets/2e0ad7e2-b3a0-41a6-9428-783ef434a8d3

## 🧠 How it works

1. **Issue.** The issuer picks a certificate file. The browser works out its SHA-256 hash and saves only that hash in a smart contract. The file itself never leaves the computer.
2. **Verify.** Anyone can pick a certificate file. The app hashes it and asks the contract who issued it. If one letter in the file was changed, the hash is different and the check fails.

Only the issuer's wallet can add certificates, so nobody else can add a fake one.

## ✨ Features

- Issue a certificate from MetaMask, with a QR code and an Etherscan link afterwards
- Verify any certificate file in a few seconds
- Shows which wallet issued it
- Runs in the browser with no server

## 🛠️ Built with

Solidity, Ethers.js, MetaMask, HTML, CSS and JavaScript

**Contract on Sepolia:** [`0xc8F7e5788A3fcD6dE448f3D1c930152c9e08a1d8`](https://sepolia.etherscan.io/address/0xc8F7e5788A3fcD6dE448f3D1c930152c9e08a1d8)

## 🚀 Run it

You need [MetaMask](https://metamask.io), set to the Sepolia test network.

```bash
git clone https://github.com/Saket207/TrustLedger.git
cd TrustLedger
python -m http.server 8000
```

Open **http://localhost:8000** and connect your wallet. Verifying is free. Only the wallet that deployed the contract can issue certificates, and it needs a little Sepolia ETH.

## 🔮 Ideas for later

If someone steals the issuer's key, fake certificates would look real. The next idea is a model that watches how certificates are issued (how many, how often, at what time) and warns when something looks wrong. More than one issuer is also planned.

## 👤 Author

**Saket Kumar** · [Portfolio](https://madebysaket.xyz) · [LinkedIn](https://www.linkedin.com/in/saketkumar207/)
