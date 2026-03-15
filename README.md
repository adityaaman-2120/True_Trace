<div align="center">

# 🚀 SentinelChain / TrueTrace
### AI-Powered Product Authenticity & Supply Chain Intelligence Platform

[![Vercel](https://img.shields.io/badge/Live%20Demo-Vercel-black?logo=vercel)](https://tik-tik-boom-ftx7.vercel.app/)
[![Blockchain](https://img.shields.io/badge/Blockchain-Solidity-blue)]()
[![Frontend](https://img.shields.io/badge/Frontend-React-blue)]()
[![AI](https://img.shields.io/badge/AI-Anomaly%20Detection-green)]()
[![License](https://img.shields.io/badge/License-MIT-yellow)]()

</div>

---

# 🌐 Live Demo

🔗 **Deployed Platform**

https://tik-tik-boom-ftx7.vercel.app/

SentinelChain enables users to:

✔ Register product batches  
✔ Generate blockchain-secured QR codes  
✔ Track supply chain ownership  
✔ Verify product authenticity instantly  
✔ Detect counterfeit risks using AI  

---

# 📌 Project Overview

**SentinelChain (TrueTrace)** is a decentralized **product authenticity and supply chain intelligence platform** designed to combat counterfeit products.

Counterfeit products represent a **$500B+ global problem**, affecting industries such as:

| Industry | Risk |
|--------|--------|
| Pharmaceuticals | Fake medicines |
| Electronics | Duplicate components |
| Automotive | Unsafe spare parts |
| Luxury Goods | Brand fraud |
| Consumer Goods | Low-quality replicas |

Traditional systems rely on centralized databases and static QR codes, which can easily be manipulated.

SentinelChain solves this using:

- 🔗 **Blockchain product identity**
- 📷 **QR-based verification**
- 📦 **Supply chain tracking**
- 🤖 **AI anomaly detection**
- 📊 **Dynamic trust scoring**
- 💬 **AI chatbot intelligence**

---

# ⭐ Core Features

## 📘 Digital Product Passport

Each product generates a **Digital Product Passport** accessible through QR scanning.

The passport displays:

| Field | Description |
|------|-------------|
| Product Name | Registered item name |
| Batch ID | Unique blockchain batch identifier |
| Manufacturer | Registered creator |
| Manufacture Date | Production timestamp |
| Expiry Date | Product expiration |
| Current Owner | Current supply chain holder |
| Blockchain Status | Verification proof |
| Trust Score | AI authenticity confidence |
| Risk Level | Counterfeit detection status |

This provides **transparent authenticity verification**.

---

## ⛓ Blockchain Product Identity

Each product batch is registered using a **Solidity smart contract**, creating an immutable identity.

Stored on blockchain:

- Batch ID
- Product name
- Manufacture date
- Expiry date
- Current owner
- Recall status

Once recorded, the data becomes **tamper-proof**.

---

## 📷 QR-Based Product Verification

Each product batch generates a **unique QR code**.

Scanning the QR opens the **Digital Product Passport**, displaying:

✔ Blockchain verification  
✔ Supply chain history  
✔ AI risk analysis  

---

## 🔗 Supply Chain Tracking

SentinelChain tracks product ownership through the entire supply chain.

### Supply Chain Flow


Manufacturer → Distributor → Retailer → Consumer


Transfers are recorded as blockchain transactions.

Future stages remain **pending until ownership transfer occurs**.

---

## 🤖 AI Counterfeit Risk Engine

The platform includes an **AI anomaly detection engine**.

Every QR scan logs:

- Batch ID
- Scan Location
- Timestamp
- Scanner Role
- Device Fingerprint

### AI Detects:

- Impossible location jumps
- Excessive scan frequency
- Unauthorized distributor transfers
- Suspicious device behavior

---

## 📊 Dynamic Trust Score System

Each product receives a **dynamic trust score**.

Example:


Trust Score: 92 / 100
Risk Level: LOW


The trust score automatically decreases when anomalies occur.

This gives users an **instant authenticity confidence metric**.

---

## 📈 QR Scan Intelligence

Every QR scan generates metadata used for anomaly detection.

Logged data includes:

- Location
- Timestamp
- Device fingerprint
- Scanner role

This powers the **AI risk engine**.

---

## 💬 AI Chatbot Assistant

The platform includes an intelligent chatbot connected to real system data.

Users can ask:


Is batch MED-001 authentic?
Show supply chain of MED-001
What is the trust score?
Show suspicious activity


The chatbot retrieves **live platform data** to answer queries.

---

## 🧑‍💼 Role-Based Dashboards

SentinelChain provides dashboards for multiple stakeholders.

| Role | Capabilities |
|-----|-------------|
| Manufacturer | Register products, generate QR codes |
| Distributor | Receive and transfer ownership |
| Retailer | Verify products and manage inventory |
| Consumer | Scan QR codes and view authenticity |
| Regulator | Monitor suspicious activity and recall products |

---

## 🏗 System Architecture

```text
User Interface (React + Vite)
        │
        ▼
MetaMask Wallet Authentication
        │
        ▼
Smart Contract Layer (Solidity)
        │
        ▼
Blockchain Data Retrieval (Ethers.js)
        │
        ▼
AI Anomaly Detection Engine
        │
        ▼
Trust Score Calculation
        │
        ▼
Digital Product Passport UI
```


---

# ⚙ Technology Stack

## Frontend

- React
- Vite
- Tailwind CSS
- Ethers.js

## Blockchain

- Solidity
- Ethereum (Sepolia Testnet)
- MetaMask Wallet

## AI Engine

- Scan anomaly detection
- Trust score algorithm
- Behavioral pattern analysis

## Data Visualization

- Recharts
- Supply chain timeline UI
- analytics dashboards

## Deployment

- Vercel

---

## 📂 Project Structure

```text
TrueTrace
│
├── truetrace_frontend
│   │
│   ├── src
│   │   │
│   │   ├── ai
│   │   │   ├── anomalyDetection.js
│   │   │   ├── trustScore.js
│   │   │   └── scanLogger.js
│   │   │
│   │   ├── blockchain
│   │   │   ├── wallet.js
│   │   │   └── contract.js
│   │   │
│   │   ├── components
│   │   │   ├── QRScanner.jsx
│   │   │   ├── SupplyChainTimeline.jsx
│   │   │   └── Chatbot.jsx
│   │   │
│   │   ├── dashboards
│   │   │   ├── ManufacturerDashboard.jsx
│   │   │   ├── DistributorDashboard.jsx
│   │   │   ├── RetailerDashboard.jsx
│   │   │   ├── ConsumerDashboard.jsx
│   │   │   └── RegulatorDashboard.jsx
│   │   │
│   │   ├── pages
│   │   │   ├── Landing.jsx
│   │   │   └── ProductVerification.jsx
│   │   │
│   │   ├── App.jsx
│   │   └── main.jsx
│
└── smart-contract
    └── truetrace.sol
```
---

# 🔄 Platform Workflow

1️⃣ Manufacturer registers product batch  
2️⃣ Smart contract stores batch identity  
3️⃣ QR code generated for product  
4️⃣ Product moves across supply chain  
5️⃣ Consumer scans QR code  
6️⃣ Digital Product Passport opens  
7️⃣ Blockchain verification occurs  
8️⃣ AI anomaly detection runs  
9️⃣ Trust score and risk level displayed  

---

# 🏭 Use Cases

SentinelChain can be applied in industries vulnerable to counterfeit goods:

- Pharmaceutical supply chains
- Electronics manufacturing
- Automotive parts distribution
- Luxury product authentication
- Consumer product verification

---

# 🚀 Future Scope

- IoT integration for logistics tracking
- Machine learning fraud prediction models
- Government regulatory monitoring systems
- Mobile verification applications
- Global supply chain analytics

---

# 👨‍💻 Team

**Team Name:** TIK_TIK_BOOM

- Samar Singh  
- Aditya Aman  
- Ankit Kumar  
- Priyanshu Priyadarshi  
- Abhishek Kumar  

---

# 📜 License

This project is released under the **MIT License**.

---

<div align="center">

### ⭐ If you like this project, consider giving it a star!

</div>
