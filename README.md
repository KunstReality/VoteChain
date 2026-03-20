# VoteChain
Privacy-Preserving Blockchain Voting System

## Overview

This project proposes a **two-layer digital voting system** that combines identity verification with anonymous, token-based voting on a blockchain.

The system is designed to ensure:

- **One person = one vote**
- **Strong voter privacy**
- **Public verifiability**
- **Tamper-resistant vote storage**

Votes are recorded immutably on a blockchain such as Ethereum, while identity verification is handled separately to preserve anonymity.

---

## Motivation

### Why this matters

Traditional voting systems face challenges such as:

- Lack of transparency
- Risk of manipulation
- Limited accessibility for remote voters

This system addresses these issues by leveraging:

- Blockchain for transparency and immutability
- Token-based voting for single-use ballots
- Separation of identity and voting for privacy

### Why now

- Advances in blockchain technology
- Increasing demand for digital governance
- Growing distrust in centralized systems

### Why Iran (Use Case)

- Need for transparent and verifiable systems
- Potential for secure diaspora participation
- High adoption potential among tech-savvy population

---

## Architecture

The system is divided into two main layers:

### 1. Identity Layer

- Users verify identity via a third-party provider (passport + face verification)
- The third-party stores only:
    - passport_hash → registered (yes/no)
- After approval:
- A random `UserID` is generated (256-bit)
- A random username is assigned
- No personal data is stored in the voting system

---

### 2. Voting Layer (Token Pool System)

#### Election Initialization

- Count eligible users: `N`
- Generate `N` random voting tokens
- Publish on blockchain:
- Number of eligible users
- Number of generated tokens

#### Token Pool

- Tokens are stored securely:
  - TokenID 
  - status: unused / reserved / used
- Accessible only through internal APIs

---

## Voting Process

1. User logs in with pseudonymous account
2. User requests a voting token
3. System assigns a random unused token
4. User submits vote:
   - Token + VoteChoice
5. Token is marked as **used** (cannot be reused)

---

## Blockchain Layer

Votes are recorded on-chain:
- Token → Vote

### Optional Enhancement

For increased privacy:
- Token → EncryptedVote

- This ensures:
  - Immutable vote records
  - Public auditability
  - Protection against double voting

---

## Privacy Model

| Component            | Knows Identity | Knows Vote |
|---------------------|---------------|-----------|
| Identity Provider   | Yes           | No        |
| Voting System       | No            | Yes       |
| Blockchain          | No            | Yes       |

No single component can link a voter to their vote.

---

## Security Considerations

- Single-use tokens prevent double voting
- Token pool ensures controlled vote issuance
- Blockchain ensures immutability
- API-only access protects internal databases

### Future Improvements

- Encrypted voting (end-to-end encryption)
- Threshold key management
- Homomorphic vote tallying
- Zero-knowledge proofs

---

## Tech Stack (Proposed)

- Blockchain: Ethereum
- Backend: Node.js / Python
- Database: PostgreSQL
- Smart Contracts: Solidity
- Identity Verification: Third-party KYC provider

---

## Help Needed

### Talent
- Blockchain developers
- Backend engineers
- Cryptography experts (optional)

### Funding
- Infrastructure
- Identity verification services
- Security audits

---

## Future Work

- Full cryptographic privacy (ZK proofs)
- Scalable voting for national elections
- Mobile voting applications
- Open-source governance platform

---
