# 🔧 Peer Network Backend

This page explains the architecture, responsibilities, and integration points of the **peer_backend** service — the core backend powering the Peer Network ecosystem.

---

## 🛠️ Tech Stack

| Layer         | Tech                            |
|---------------|---------------------------------|
| Language      | PHP 8.3                         |
| Framework     | Custom GraphQL Resolver Stack   |
| DB            | PostgreSQL                      |
| Auth          | JWT-based token authentication  |
| Realtime      | WebSockets (for chat/messages)  |
| Blockchain    | Solana (via solana_client repo) |

---

## 📦 Responsibilities

The backend provides a **GraphQL API** that enables all user-facing operations:

### ✅ User & Auth
- Registration, login, logout, token refresh
- Email verification and password reset
- Profile management and updates

### 📝 Content Management
- Post creation, editing, deletion
- Comment threading
- Reporting, boosting, and moderation
- Referral tracking (`referralUuid`)

### 💬 Messaging
- Private and group chat management
- Real-time messaging via WebSockets
- Participant and chatroom control

### 🪙 Wallet & Rewards
- Balance tracking and token transfers
- Reward logic based on interactions
- Daily reward tracking and conversion
- Referral-based earnings

---

## 🔁 Integration Points

| Integration        | Description                                         |
|--------------------|-----------------------------------------------------|
| **Mobile/Web Clients** | Consume the GraphQL API for all actions         |
| **Blockchain (Solana)** | Used for token minting/burning and balances   |
| **Referral System**    | Tracked through registration and user profile  |
| **GraphQL Clients**    | Compatible with **Postman** (suggested), Altair, GraphiQL |

---

## 🧪 Testing, CI & Development

Peer Network backend uses **automated testing** integrated with CI on every pull request.

### ✅ Continuous Integration
- CI is triggered automatically for each PR
- Runs test suites and ensures no regression before merging
- Postman-based API tests are included in the pipeline

### ✅ API Testing
- Core GraphQL API is tested using **JavaScript + Postman**
- Covers key flows like registration, login, post actions, etc.

### 🧪 Unit Testing
- ✅ The **entire wallet logic** is covered by unit tests end-to-end
- All components that could be isolated and mocked were tested thoroughly, thanks to how the wallet module was architected
- Other modules (posts, transfers, referrals, etc.) currently have **some logic tests**, but they are not isolated and do not follow full unit test principles yet
- Improving test coverage across the backend is a **work in progress** 😅

---

## 📁 File Structure (Simplified)

```bash
/src
  ├── schema.graphl             # Authenticated schema
  ├── schemaguest.graphl        # Guest schema
  ├── admin_schema.graphl       # Admin-only schema
  ├── Resolver/                 # All GraphQL queries/mutations
  ├── Models/                   # User, Post, Wallet models
  ├── Services/                 # Business logic (WalletService, etc.)
  ├── Helpers/                  # Shared logic: validation, tokens


