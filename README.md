# stellar-offline-payments
Offline-first Stellar payment system — transact without internet, sync when back online
 Send and receive payments without internet — transactions are stored locally and automatically synced to the Stellar network when connectivity is restored.

![Stellar](https://img.shields.io/badge/Stellar-Network-blue?logo=stellar)
![License](https://img.shields.io/badge/license-MIT-green)

---

## 📌 Overview

In regions with unreliable internet connectivity, digital payments fail exactly when people need them most — in markets, rural communities, during outages. This system enables Stellar payments to work fully offline using signed transaction queuing, local ledger caching, and smart sync conflict resolution.

### Key Features
- **Fully Offline Transactions** — Create & sign payments with zero internet
- **Local Transaction Queue** — Signed transactions stored securely on-device
- **Smart Sync Engine** — Batch-submits queued txns when internet returns
- **Conflict Resolution** — Handles double-spends and sequence conflicts gracefully
- **QR Code Payments** — Exchange payment data via QR even without internet
- **Bluetooth/NFC Mode** — Peer-to-peer payment via proximity protocols
- **Offline Balance Cache** — Last-known balance with pending transaction overlay
- **Fraud Detection** — Server-side validation on sync to prevent abuse

---

## 📁 Folder Structure

```
stellar-offline-payments/
├── backend/
│   ├── src/
│   │   ├── routes/
│   │   │   ├── sync.js             # Batch transaction submission
│   │   │   ├── validate.js         # Pre-submission validation
│   │   │   ├── accounts.js         # Account state cache
│   │   │   └── conflicts.js        # Conflict resolution API
│   │   ├── services/
│   │   │   ├── stellarService.js   # Horizon submission
│   │   │   ├── syncService.js      # Batch sync orchestration
│   │   │   ├── conflictResolver.js # Sequence & double-spend resolution
│   │   │   ├── fraudDetection.js   # Anomaly detection on sync
│   │   │   └── cacheService.js     # Account state caching (Redis)
│   │   ├── models/
│   │   │   ├── QueuedTransaction.js
│   │   │   ├── SyncBatch.js
│   │   │   ├── ConflictLog.js
│   │   │   └── AccountCache.js
│   │   └── middleware/
│   │       ├── deviceAuth.js       # Device-level authentication
│   │       └── rateLimiter.js
│   └── config/
│
├── frontend/                        # Progressive Web App (PWA)
│   └── src/
│       ├── components/
│       │   ├── OfflineBanner/       # "You're offline" indicator
│       │   ├── QRPayment/           # QR code scanner & generator
│       │   ├── PendingQueue/        # Pending transactions list
│       │   ├── SyncStatus/          # Sync progress indicator
│       │   └── BalanceDisplay/      # Cached balance with pending overlay
│       ├── pages/
│       │   ├── Send.jsx
│       │   ├── Receive.jsx
│       │   ├── Queue.jsx            # Pending transactions
│       │   └── History.jsx
│       ├── hooks/
│       │   ├── useOfflineStatus.js  # Network detection
│       │   ├── useTransactionQueue.js
│       │   └── useSync.js
│       └── utils/
│           ├── offlineStellar.js    # Offline tx builder & signer
│           ├── qrCodeUtils.js
│           └── indexedDB.js         # Local transaction storage
│
├── mobile/                          # React Native mobile app
│   └── src/
│       ├── screens/
│       │   ├── HomeScreen.js
│       │   ├── SendScreen.js
│       │   ├── ReceiveScreen.js
│       │   └── QueueScreen.js
│       ├── components/
│       │   ├── NFCPayment/          # NFC tap-to-pay
│       │   └── BluetoothPay/        # BLE proximity payment
│       ├── services/
│       │   ├── nfcService.js
│       │   ├── bluetoothService.js
│       │   └── localStorageService.js
│       └── offline/
│           ├── transactionQueue.js  # SQLite-backed tx queue
│           └── balanceCache.js
│
├── sync/
│   ├── engine/
│   │   ├── SyncEngine.js           # Core sync orchestration
│   │   └── BatchBuilder.js         # Build optimal Stellar batches
│   ├── queue/
│   │   ├── TransactionQueue.js     # Priority queue management
│   │   └── RetryPolicy.js          # Exponential backoff logic
│   └── conflict-resolution/
│       ├── SequenceConflict.js     # Handle sequence number conflicts
│       └── DoubleSpendDetector.js  # Detect & handle double spends
│
├── docs/
│   ├── OFFLINE_ARCHITECTURE.md     # How offline mode works technically
│   ├── SYNC_PROTOCOL.md            # Sync algorithm specification
│   ├── SECURITY_MODEL.md           # Threat model & mitigations
│   └── DEPLOYMENT.md
│
└── tests/
    ├── unit/
    └── integration/
        └── offlineSimulation/      # Tests with simulated network outages
```

---

## 🚀 Getting Started

```bash
git clone https://github.com/your-org/stellar-offline-payments.git
cd stellar-offline-payments && npm install
cp .env.example .env && npm run dev
```

---

## 🔄 How Offline Sync Works

```
User creates payment (offline)
        │
        ▼
Transaction signed locally with private key
        │
        ▼
Stored in encrypted IndexedDB / SQLite queue
        │
        ▼
Internet detected → SyncEngine activates
        │
        ▼
Transactions validated → Submitted to Stellar Horizon
        │
        ▼
Success: Queue cleared | Fail: Conflict resolution triggered
```

---

## 🔐 Security Considerations

- Private keys **never leave the device**
- All queued transactions are **pre-signed** — server never holds signing authority
- Sync endpoint validates sequence numbers and account balances before submission
- Anti-fraud layer detects impossible transaction patterns

---

## 📄 License

MIT © 2025 — Built on the Stellar Network
