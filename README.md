🛡️ TrustLedger: Intelligent Decentralized Certificate Verification

Repository: https://github.com/Saket207/TrustLedger

TrustLedger is a robust Decentralized Application (DApp) designed to combat academic and professional credential fraud by leveraging the security and immutability of the Ethereum blockchain.

The platform's core principle is to provide instant, tamper-proof verification of digital documents, ensuring that credentials shared by holders are 100% authentic.

✨ Project Highlights

Feature

Technology

Benefit

Immutable Ledger

Solidity Smart Contract (Sepolia)

Permanently records the unique digital fingerprint (SHA-256 hash) of any issued certificate.

Tamper-Proof Verification

Ethers.js

Any modification to the original file instantly changes the hash, causing verification to fail.

Secure Issuance

Access Control (Contract Logic)

Only the authorized wallet address (0xa129f...) can issue new certificates, enforcing strict supply-side security.

Seamless Sharing

Embedded QR Code Generator

Generates a scannable QR code upon issuance that automatically links to the verification page with the hash pre-loaded.

Professional UI/UX

Tailwind CSS

Premium, dark-mode design with dedicated animations for success/failure results.

🧠 Future Feature: Behavioral Anomaly Detection (ML)

The project is structured for immediate scalability and includes the architecture for a critical second security layer:

Problem Solved: If a hacker steals the Issuer's private key, the current blockchain system would register all fraudulent certificates as "authentic."

ML Solution: An external Anomaly Detection Model will monitor the Issuer's transaction behavior (e.g., issuance rate, time of day, batch size). If an abnormal pattern (like 5,000 certificates issued in one hour) is detected, the verification will display a "Compromise Alert" alongside the successful hash check, adding an essential layer of behavioral trust.

🛠️ Technology Stack

Component

Technology

Purpose

Blockchain/Contract

Solidity, Ethereum Sepolia Testnet

The immutable data layer and logic.

Web3 Integration

Ethers.js (v5.7.2)

Connects the browser to MetaMask and allows the DApp to read/write to the contract.

Frontend

HTML5, Pure JavaScript

The core application logic and document hashing.

Styling

Tailwind CSS

Responsive and modern UI/UX design.

Future ML Component

Python/Flask (API)

Anomaly Scoring for advanced fraud detection.

⚙️ Setup and Deployment

This DApp is fully configured to run on the Sepolia Test Network.

Dependencies: Ensure you have MetaMask installed and configured for the Sepolia Test Network with a small balance of Sepolia ETH.

Clone the Repository:

git clone [https://github.com/Saket207/TrustLedger.git](https://github.com/Saket207/TrustLedger.git)


Run Locally: Navigate to the project directory and use the VS Code Live Server extension to serve the index.html file.

Connect: Click "Connect Wallet" to initialize the DApp.

The deployed Smart Contract address is hardcoded for convenience: 0xc8F7e5788A3fcD6dE448f3D1c930152c9e08a1d8.
