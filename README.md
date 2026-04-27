````md
# Offline UPI Payment using Mesh Network

A Spring Boot backend that demonstrates how UPI-style payments can work without internet connectivity using a mesh-based routing system.

Transactions are encrypted and propagated across multiple devices. Once any device gets internet access, the transaction is uploaded to the backend where it is securely processed and settled.

---

## What This Project Demonstrates

- Secure transmission through untrusted intermediaries (Hybrid RSA + AES-GCM encryption)
- Exactly-once transaction processing using idempotency
- Protection against tampered or replayed packets

---

## How to Run

### Prerequisites
- JDK 17+

### Run the application

#### Windows
```bash
mvnw.cmd spring-boot:run
````

#### Mac/Linux

```bash
./mvnw spring-boot:run
```

Server runs on:

```
http://localhost:8080
```

---

## Testing via Postman

### 1. Send Payment (Inject into Mesh)

POST `/api/demo/send`

```json
{
  "senderVpa": "alice@demo",
  "receiverVpa": "bob@demo",
  "amount": 500,
  "pin": "1234"
}
```

---

### 2. Run Gossip

POST `/api/mesh/gossip`

Run this 1–2 times.

---

### 3. Flush to Backend

POST `/api/mesh/flush`

---

### 4. Verify Transactions

GET `/api/transactions`

---

### 5. Check Accounts

GET `/api/accounts`

---

## Core Architecture

Flow:

Sender → Encrypt → Mesh Propagation → Bridge Upload → Backend Processing → Settlement

Backend Pipeline:

1. Hash ciphertext (SHA-256)
2. Idempotency check (atomic compare-and-set)
3. Decrypt (RSA-OAEP + AES-GCM)
4. Validate timestamp
5. Perform transaction (debit/credit)

---

## Problem 1: Untrusted Intermediaries

Transactions pass through unknown devices.

Solution:

* Hybrid Encryption (RSA + AES-GCM)
* Only backend can decrypt
* Tampering detected via authentication tag

---

## Problem 2: Duplicate Storm (Idempotency)

Same transaction may reach backend multiple times.

Solution:

* SHA-256 hash of ciphertext as unique identifier
* Atomic `putIfAbsent` ensures only one request is processed
* Duplicates are dropped

---

## Problem 3: Replay Attacks

Old transactions can be resent.

Solution:

* Timestamp validation
* Unique nonce per transaction
* Prevents reuse of packets

---

## API Reference

| Method | Endpoint           | Description             |
| ------ | ------------------ | ----------------------- |
| POST   | /api/demo/send     | Create & inject payment |
| POST   | /api/mesh/gossip   | Simulate propagation    |
| POST   | /api/mesh/flush    | Upload to backend       |
| POST   | /api/mesh/reset    | Reset mesh              |
| GET    | /api/accounts      | Fetch accounts          |
| GET    | /api/transactions  | Fetch transactions      |
| GET    | /api/mesh/state    | Mesh state              |
| POST   | /api/bridge/ingest | Ingestion endpoint      |

---

## Tests

```bash
mvnw.cmd test
```

Key test:

* IdempotencyConcurrencyTest → ensures transaction settles exactly once

---

## Limitations

* Receiver cannot verify sender balance offline
* Double-spending possible before settlement
* Mesh is simulated (not real Bluetooth)
* No authentication on ingestion endpoint

---


```
```
