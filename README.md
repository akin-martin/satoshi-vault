# 🟧 SatoshiVault Protocol

> **Unlock Bitcoin’s dormant value through decentralized collateralized lending.**
> Borrow against your BTC without selling — maintain sovereignty and upside potential.

---

## 🧭 System Overview

**SatoshiVault** is a **trust-minimized Bitcoin-backed lending protocol** built on the **Stacks** smart contract layer.
It enables Bitcoin holders to **access instant liquidity** without giving up ownership of their BTC, using **overcollateralized loans** and **on-chain liquidation logic** to maintain system solvency and user autonomy.

### Key Features

* **Non-custodial BTC collateralization** — retain control and upside of your Bitcoin.
* **Instant stablecoin loans** — borrow liquidity while holding your BTC position.
* **Dynamic liquidation thresholds** — algorithmic risk protection for all lenders.
* **Transparent on-chain accounting** — every loan, collateral, and interest calculation is auditable.
* **Modular architecture** — extensible for multi-asset support and future DeFi integrations.

---

## ⚙️ Contract Architecture

### Core Modules

| Module                | Purpose                                                                   |
| --------------------- | ------------------------------------------------------------------------- |
| **Platform State**    | Tracks system-wide metrics and protocol parameters.                       |
| **Loan Registry**     | Maintains all active and historical loans mapped by unique loan IDs.      |
| **User Loan Index**   | Quick lookup for each user’s active loan set (up to 10 concurrent loans). |
| **Price Oracle Feed** | Stores verified BTC and STX price data for collateral ratio evaluation.   |

---

### Smart Contract Components

#### 1. **Administrative Controls**

* `initialize-platform`: One-time contract initialization by the protocol owner.
* `update-collateral-ratio`: Adjusts minimum collateralization ratio.
* `update-liquidation-threshold`: Configures liquidation sensitivity.
* `update-price-feed`: Updates oracle prices for BTC and other supported assets.

#### 2. **Collateral & Loan Operations**

* `deposit-collateral(amount)`: Locks BTC collateral into the protocol.
* `request-loan(collateral, loan-amount)`: Mints a new overcollateralized loan position.
* `repay-loan(loan-id, amount)`: Fully repays loan and releases collateral.

#### 3. **Automated Risk Management**

* `check-liquidation(loan-id)`: Evaluates whether a loan should be liquidated.
* `liquidate-position(loan-id)`: Trustless liquidation of undercollateralized positions.

#### 4. **Read-Only Interfaces**

* `get-loan-details(loan-id)`: Retrieves metadata for a specific loan.
* `get-user-loans(user)`: Lists all active loan IDs for a borrower.
* `get-platform-stats()`: Provides global system metrics for dashboard or analytics use.
* `get-valid-assets()`: Returns supported collateral asset list.

---

## 🧩 System Parameters

| Parameter                  | Description                                        | Default          |
| -------------------------- | -------------------------------------------------- | ---------------- |
| `minimum-collateral-ratio` | Minimum required collateralization (e.g., 150%)    | `u150`           |
| `liquidation-threshold`    | Ratio at which liquidation occurs                  | `u120`           |
| `platform-fee-rate`        | Protocol service fee (in %)                        | `u1`             |
| `interest-rate`            | Default loan interest rate (annualized equivalent) | `u5`             |
| `VALID-ASSETS`             | Supported collateral symbols                       | `("BTC", "STX")` |

---

## 🧮 Core Computation Logic

### Collateral Ratio Formula

```clarity
collateral-ratio = (collateral_value / loan_value) * 100
```

### Interest Accrual Formula

```clarity
interest = (principal * rate / 100 / 144) * blocks_elapsed
```

> *Note:* The `144` constant represents approximate Bitcoin blocks per day — ensuring daily compounding consistency on Stacks.

---

## 🔗 Data Flow Overview

1. **Deposit BTC** → User locks BTC collateral through a wrapping or pegged mechanism.
2. **Request Loan** → Protocol validates collateral value via price oracle and issues stablecoin.
3. **Interest Accrual** → System continuously calculates interest per block based on loan age.
4. **Repayment or Liquidation** →

   * **Repayment** returns full collateral.
   * **Liquidation** triggers auto-sell of collateral if ratio < threshold.

```text
[ User Wallet ]
      │
      ▼
[ deposit-collateral ] ───▶ [ Loan Registry ] ───▶ [ user-loans Index ]
      │
      ▼
[ request-loan ] ───▶ [ Oracle Feed ] ───▶ [ Risk Engine (collateral-ratio) ]
```

---

## 🛡️ Security & Safety Measures

* **Access Control:**
  Only the contract owner can initialize or update platform parameters.

* **Collateral Integrity Checks:**
  Every loan is verified against live BTC price data from the on-chain oracle.

* **Automatic Liquidation Protection:**
  Ensures bad debt cannot accumulate by enforcing liquidation at safe thresholds.

* **Immutable Audit Trail:**
  Each state change (loan issuance, repayment, liquidation) is stored on-chain.

---

## 🧱 Deployment & Testing

### Prerequisites

* Stacks CLI or Clarinet development environment
* Deployed mock or live BTC price oracle
* STX wallet for deployment and transaction signing

### Deploy via Clarinet

```bash
clarinet integrate
clarinet deploy
clarinet test
```

### Local Testing Commands

```bash
clarinet console
(contract-call? .satoshi-vault request-loan u10000 u5000)
(contract-call? .satoshi-vault repay-loan u1 u5500)
```

---

## 🧠 Future Extensions

* Multi-collateral support (WBTC, sBTC, STX)
* Decentralized price oracle integration (e.g., ALEX Oracle)
* Governance DAO for protocol parameter adjustments
* NFT-based collateralized positions for composability

---

## 📜 License

MIT License © 2025 — SatoshiVault Contributors
Open-source and extensible under permissive license.
