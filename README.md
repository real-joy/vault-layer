# 🏦 VaultLayer Protocol

### Unlock Bitcoin’s Dormant Value through Verifiable Collateral Vaults

---

### **Summary**

VaultLayer is a decentralized lending protocol that enables Bitcoin holders to **access liquidity without selling their BTC**. By locking assets into **over-collateralized vaults**, users can **borrow synthetic stablecoins** while maintaining full exposure to Bitcoin’s price appreciation.
All positions are **secured by Stacks’ Bitcoin settlement finality**, ensuring transparent execution and verifiable on-chain accounting.

---

### **System Overview**

VaultLayer introduces a **trust-minimized credit layer** for Bitcoin liquidity, powered by Stacks’ smart contract capabilities.

The system operates on four core primitives:

1. **Collateral Vaults:** Users deposit BTC-pegged assets to open vaults used as loan collateral.
2. **Loan Issuance:** Borrowers generate synthetic stablecoin loans backed by their deposited collateral.
3. **Risk Management:** Automated ratio checks ensure vaults remain safely collateralized, triggering liquidation if thresholds are breached.
4. **Oracle Integration:** Collateral valuations are updated through verified price feeds maintained by the protocol operator or an oracle contract.

VaultLayer emphasizes **transparent accounting, deterministic liquidation, and predictable interest accrual** — all implemented natively in Clarity.

---

### **Contract Architecture**

#### **Core Contract Components**

| Module                     | Purpose                                                                                        |
| :------------------------- | :--------------------------------------------------------------------------------------------- |
| **Platform Configuration** | Initializes platform parameters such as collateral ratio, liquidation threshold, and fee rate. |
| **Collateral Management**  | Handles deposits, collateral accounting, and total BTC locked metrics.                         |
| **Loan Engine**            | Issues, tracks, and settles over-collateralized loans.                                         |
| **Liquidation Logic**      | Automatically evaluates and liquidates under-collateralized positions.                         |
| **Oracle Feed**            | Maintains trusted BTC and STX price data for collateral ratio calculations.                    |

#### **State Variables**

* `platform-initialized`: Boolean flag to enable protocol operations
* `minimum-collateral-ratio`: Required collateralization level (e.g., 150%)
* `liquidation-threshold`: Ratio at which a position is considered unsafe (e.g., 120%)
* `platform-fee-rate`: Base protocol fee rate (in %)
* `total-btc-locked`: Aggregate collateral locked across all vaults
* `total-loans-issued`: Global loan counter

#### **Data Maps**

| Map                 | Description                                                                            |
| :------------------ | :------------------------------------------------------------------------------------- |
| `loans`             | Stores metadata for all active and repaid loans (borrower, collateral, amount, status) |
| `user-loans`        | Index of active loan IDs per user                                                      |
| `collateral-prices` | Current price feeds for supported collateral assets (BTC, STX)                         |

---

### **Key Functional Flow**

#### 1. **Platform Initialization**

The contract owner must call `initialize-platform` before any operation.
This sets up the initial parameters and activates protocol state tracking.

#### 2. **Collateral Deposit**

```clarity
(deposit-collateral amount)
```

Users lock BTC-pegged assets into the protocol. Deposits update `total-btc-locked` and become eligible collateral for future borrowing.

#### 3. **Loan Request**

```clarity
(request-loan collateral loan-amount)
```

* Checks price feed validity and collateral sufficiency.
* Mints a new loan ID and records details in `loans` and `user-loans`.
* Updates protocol metrics.

#### 4. **Loan Repayment**

```clarity
(repay-loan loan-id amount)
```

* Calculates interest accrued based on block height.
* Validates borrower ownership and loan status.
* On repayment, the vault is closed, collateral is released, and metrics updated.

#### 5. **Liquidation**

Private routine triggered when a vault’s ratio falls below the liquidation threshold.
Executes collateral seizure and loan closure to maintain solvency guarantees.

---

### **Administrative Functions**

| Function                                      | Description                                     |
| :-------------------------------------------- | :---------------------------------------------- |
| `update-collateral-ratio(new-ratio)`          | Adjusts the required collateralization level    |
| `update-liquidation-threshold(new-threshold)` | Sets a new liquidation ratio                    |
| `update-price-feed(asset new-price)`          | Updates oracle price data for collateral assets |

All admin functions are **restricted to the contract owner**, ensuring controlled parameter governance.

---

### **Error Handling**

VaultLayer employs explicit Clarity error codes for transparency and debuggability:

| Code   | Error                         | Description                           |
| :----- | :---------------------------- | :------------------------------------ |
| `u100` | `ERR-NOT-AUTHORIZED`          | Unauthorized caller                   |
| `u101` | `ERR-INSUFFICIENT-COLLATERAL` | Collateral value too low              |
| `u102` | `ERR-BELOW-MINIMUM`           | Below minimum deposit requirement     |
| `u106` | `ERR-INVALID-LIQUIDATION`     | Liquidation attempt on valid position |
| `u108` | `ERR-LOAN-NOT-ACTIVE`         | Operation on closed or invalid loan   |
| `u111` | `ERR-INVALID-ASSET`           | Unsupported collateral asset          |

---

### **Security & Design Considerations**

* **Deterministic Execution:** All calculations (interest, collateral ratios, liquidation) are performed on-chain with no hidden state.
* **Isolation by Design:** User loans are independent; liquidation of one vault does not impact others.
* **Oracle Decoupling:** Price updates occur via admin or oracle contract, ensuring separation of logic and data.
* **Bitcoin Settlement Finality:** Stacks’ Bitcoin anchoring ensures state immutability and verifiable cross-chain consistency.

---

### **Future Extensions**

* Integration with decentralized price oracles (e.g., ALEX Oracle, Stacks Chainlink)
* Multi-collateral support (e.g., sBTC, wrapped BTC variants)
* Governance-driven parameter adjustments
* Automated liquidation pools and stability reserves

---

### **License**

This project is open-sourced under the **MIT License**.
