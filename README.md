# Local Omnichain Asset Bridge with Governance Recovery

## Project Overview

This project demonstrates a local implementation of a two-chain asset bridge using smart contracts and a Node.js relayer service. The bridge follows a **Lock–Mint / Burn–Unlock model**, where tokens locked on one blockchain are represented as wrapped tokens on another blockchain.

The goal of the project is to simulate how modern cross-chain bridges work while also including important reliability and security features such as replay protection, confirmation delays, governance-based emergency control, and relayer crash recovery.

The entire system runs locally using Docker with two independent blockchain nodes and an off-chain relayer.

Main capabilities included in the system:

* Lock and mint token bridging
* Reverse burn and unlock transfers
* Protection against replay attacks
* Block confirmation delay handling
* Persistent storage for relayer state
* Governance-based emergency pause
* Relayer recovery after failure
* Docker-based environment for easy deployment

---

## System Architecture

### Chain A – Settlement Chain

Chain A holds the original asset and manages locked funds.

Contracts on this chain:

* **VaultToken (ERC20)**
  The original token used in the bridge.

* **BridgeLock**
  Locks tokens when users initiate a transfer and unlocks them when assets return from the other chain.

* **GovernanceEmergency**
  Allows the bridge to be paused in emergency situations.

---

### Chain B – Execution Chain

Chain B manages the wrapped representation of the token.

Contracts on this chain:

* **WrappedVaultToken (ERC20)**
  A wrapped version of the token locked on Chain A.

* **BridgeMint**
  Mints wrapped tokens when assets are locked and burns them when users transfer tokens back.

* **GovernanceVoting**
  Allows token holders to vote on proposals that can trigger emergency actions.

---

### Relayer Service

The relayer is an off-chain Node.js application that connects both chains.

Responsibilities of the relayer include:

* Listening to events from both chains
* Waiting for required block confirmations
* Executing mint and unlock transactions
* Preventing duplicate processing
* Storing processed transactions in SQLite
* Recovering missed events after restart
* Retrying failed RPC operations

---

## Project Structure

```id="v0h5sg"
omnichain-bridge/
│
├── contracts/
│   ├── VaultToken.sol
│   ├── BridgeLock.sol
│   ├── GovernanceEmergency.sol
│   ├── WrappedVaultToken.sol
│   ├── BridgeMint.sol
│   └── GovernanceVoting.sol
│
├── scripts/
│   ├── deployChainA.js
│   └── deployChainB.js
│
├── tests/
│   ├── lock-mint.test.js
│   ├── burn-unlock.test.js
│   ├── replay-protection.test.js
│   ├── governance.test.js
│   └── relayer-recovery.test.js
│
├── relayer/
│   ├── index.js
│   ├── db.js
│   ├── Dockerfile
│   └── package.json
│
├── docker-compose.yml
├── .env.example
└── README.md
```

---

## Requirements

The following tools are required to run the project:

* Docker Desktop
* Node.js
* npm
* Hardhat

---

## Running the System

Clone the repository:

```id="hrd5by"
git clone <repository-url>
cd omnichain-bridge
```

Create the environment file:

```id="40z5t7"
cp .env.example .env
```

Start the system:

```id="o9ewgs"
docker-compose up --build
```

This command starts:

* Chain A node
  RPC: `http://localhost:8545`
  Chain ID: `1111`

* Chain B node
  RPC: `http://localhost:9545`
  Chain ID: `2222`

* Relayer service

---

## Environment Variables

The `.env.example` file contains all required configuration values.

Example configuration:

```id="jrxwyj"
CHAIN_A_RPC_URL=http://chain-a:8545
CHAIN_B_RPC_URL=http://chain-b:9545
DEPLOYER_PRIVATE_KEY=0xac0974...
CONFIRMATION_DEPTH=3
DB_PATH=./data/bridge.db
```

---

## Bridge Process

### Lock to Mint

1. The user approves the bridge contract to use tokens.
2. The user calls `lock()` on Chain A.
3. A `Locked` event is emitted.
4. The relayer waits for the required confirmations.
5. The relayer calls `mintWrapped()` on Chain B.
6. Wrapped tokens are minted for the user.

---

### Burn to Unlock

1. The user calls `burn()` on Chain B.
2. A `Burned` event is emitted.
3. The relayer waits for confirmations.
4. The relayer calls `unlock()` on Chain A.
5. The original tokens are returned to the user.

---

## Supply Consistency

The bridge ensures that the number of wrapped tokens never exceeds the tokens locked in the bridge contract.

This keeps the total token supply consistent across both chains.

---

## Replay Protection

Both bridge contracts store processed transaction identifiers using a mapping:

```id="8fkn7x"
mapping(uint256 => bool) processed;
```

If the same nonce is used again, the transaction fails.
This prevents replay attacks and duplicate token transfers.

---

## Governance Emergency Control

Governance proposals are created on Chain B.

When a proposal passes:

1. A `ProposalPassed` event is emitted.
2. The relayer detects the event.
3. The relayer triggers `pauseBridge()` on Chain A.

When the bridge is paused, new lock operations are blocked until governance resolves the situation.

---

## Relayer Recovery

If the relayer stops unexpectedly:

1. The service can be restarted.
2. It loads stored nonces from the SQLite database.
3. It scans recent blocks for missed events.
4. It safely processes those events.

This ensures the bridge continues operating correctly even after failures.

---

## Tests

The repository includes tests that verify the core bridge functionality:

* Lock to mint transfer
* Burn to unlock transfer
* Replay protection
* Governance pause behavior
* Relayer crash recovery
* Access control validation

Run the tests using:

```id="kvf2zz"
npx hardhat test
```

---

## Docker Services

### chain-a

Local blockchain node

* Chain ID: 1111
* Port: 8545

### chain-b

Local blockchain node

* Chain ID: 2222
* Port: 9545

### relayer

Node.js service that processes cross-chain events and stores state in SQLite.

---
### Concluison

This project demonstrates how a cross-chain asset bridge can be implemented using smart contracts and an off-chain relayer. It highlights important concepts such as secure token transfers, replay protection, governance-based emergency control, and reliable relayer recovery. The Docker-based setup allows the entire system to run locally, making it useful for learning and experimenting with cross-chain infrastructure.


