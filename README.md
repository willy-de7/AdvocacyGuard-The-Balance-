# AdvocacyGuard (The Balance)

> A decentralized dispute resolution system for community-driven development

AdvocacyGuard is a smart contract-based social safety net that empowers communities to challenge unfair merges, point-padding, or maintainer misconduct in decentralized contribution systems. By combining economic staking, jury-based voting, and on-chain enforcement, it ensures accountability and fairness in open-source collaboration.

## 🎯 Objective

Ensure decentralization by giving contributors a transparent, trustless mechanism to appeal maintainer decisions and protect against abuse of power in contribution-based systems.

## ✨ Key Features

### 🔒 Staked Disputes
Contributors stake **100 Resonance tokens** to open a dispute, ensuring serious claims while preventing spam. Stakes are returned if the dispute is upheld, or forfeited if dismissed.

### ⚖️ Decentralized Jury Selection
The system pseudo-randomly selects **5 jurors** from eligible community members who:
- Hold a Merit SBT (Soul-Bound Token) of tier 1 or higher
- Did not contribute to the disputed wave/PR (ensuring impartiality)
- Are selected from an off-chain supplied pool using on-chain randomness

### 💰 Economic Enforcement
When a maintainer is found guilty:
- **Points are reallocated** from the maintainer to the appellant
- **Management fees are slashed** and redirected to the victim
- The appellant's stake is returned in full

### 📝 Evidence-Based Resolution
All disputes are backed by IPFS-stored evidence (CIDs), creating an immutable record of the dispute context, PR conversations, and supporting materials.

## 🏗️ Architecture

### System Components

```
┌─────────────────────────────────────────────────────────────┐
│                      AdvocacyGuard                          │
│                  (Dispute Resolution)                       │
└───────────────┬─────────────────────────┬───────────────────┘
                │                         │
                ▼                         ▼
    ┌───────────────────────┐ ┌─────────────────────────┐
    │    IMeritSBT          │ │   IWaveRegistry         │
    │  (Identity & Merit)   │ │  (Contribution Tracking)│
    └───────────────────────┘ └─────────────────────────┘
                │                         │
                ▼                         ▼
        ┌──────────────┐          ┌──────────────┐
        │ SBT Tiers    │          │ Wave Points  │
        │ Contributions│          │ Maintainers  │
        └──────────────┘          └──────────────┘
```

### Contract Architecture

#### **AdvocacyGuard.sol**
The core dispute resolution contract that orchestrates the entire process:
- Manages dispute lifecycle (Open → Resolved/Dismissed)
- Handles Resonance token staking and distribution
- Implements jury selection algorithm
- Enforces voting rules and tallies results
- Triggers point reallocation and fee slashing

#### **IMeritSBT.sol**
Interface for the Merit Soul-Bound Token system:
- Tracks contributor reputation tiers
- Records wave/PR contributions
- Validates juror eligibility

#### **IWaveRegistry.sol**
Interface for the contribution tracking system:
- Maps waves (PRs) to maintainers
- Manages point allocation
- Handles management fee distribution

### Data Flow

```
1. Dispute Opening
   Appellant → [Stake 100 Resonance] → AdvocacyGuard
                                      ↓
                              [Select Jury from Pool]
                                      ↓
                              [Emit DisputeOpened]

2. Jury Voting
   Juror 1-5 → [Cast Vote (For/Against)] → AdvocacyGuard
                                          ↓
                                   [Record Vote]
                                          ↓
                                   [Emit VoteCast]

3. Resolution
   Anyone → [Call resolve()] → AdvocacyGuard
                             ↓
                      [Tally Votes]
                             ↓
              ┌──────────────┴──────────────┐
              ▼                             ▼
         [Guilty]                      [Dismissed]
              │                             │
              ├─ Reallocate Points          └─ Forfeit Stake
              ├─ Slash Management Fee
              └─ Return Stake
```

## 📦 Installation

```bash
# Clone the repository
git clone <repository-url>
cd advocacy-guard

# Install dependencies
npm install

# Compile contracts
npm run compile
```

## 🚀 Usage

### Opening a Dispute

```javascript
const { ethers } = require("hardhat");

// Get contract instances
const advocacyGuard = await ethers.getContractAt("AdvocacyGuard", GUARD_ADDRESS);
const resonanceToken = await ethers.getContractAt("IERC20", TOKEN_ADDRESS);

// Approve stake amount
const stakeAmount = ethers.parseEther("100");
await resonanceToken.approve(GUARD_ADDRESS, stakeAmount);

// Prepare juror pool (must have ≥5 eligible addresses)
const jurorPool = [
  "0x1234...",
  "0x5678...",
  "0x9abc...",
  "0xdef0...",
  "0x1111..."
];

// Open dispute
const tx = await advocacyGuard.openDispute(
  waveId,                    // The wave/PR being disputed
  "ipfs://Qm...",           // IPFS CID of evidence
  jurorPool                  // Array of potential jurors
);

await tx.wait();
console.log("Dispute opened successfully!");
```

### Casting a Jury Vote

```javascript
// Juror casts their vote
const disputeId = 1;
const support = true; // true = maintainer guilty, false = maintainer innocent

const tx = await advocacyGuard.connect(juror).castJuryVote(disputeId, support);
await tx.wait();

console.log("Vote cast successfully!");
```

### Resolving a Dispute

```javascript
// Anyone can call resolve once all votes are in
const tx = await advocacyGuard.resolve(disputeId);
const receipt = await tx.wait();

// Check the result
const event = receipt.logs.find(log => log.eventName === "DisputeResolved");
const [id, guilty] = event.args;

console.log(`Dispute ${id} resolved. Maintainer guilty: ${guilty}`);
```

### Querying Dispute Status

```javascript
// Get dispute details
const dispute = await advocacyGuard.disputes(disputeId);

console.log({
  appellant: dispute.appellant,
  waveId: dispute.waveId,
  status: dispute.status, // 0=Open, 1=Resolved, 2=Dismissed
  votesFor: dispute.votesFor,
  votesAgainst: dispute.votesAgainst,
  jury: dispute.jury,
  evidenceCID: dispute.evidenceCID
});
```

## 🧪 Testing

```bash
# Run all tests
npm test

# Run with gas reporting
REPORT_GAS=true npm test

# Run with coverage
npm run coverage
```

### Test Example

```javascript
const { ethers } = require("hardhat");
const { expect } = require("chai");

describe("AdvocacyGuard", function () {
  it("resolves dispute as guilty when majority votes in favor", async function () {
    // Setup: mint tokens, approve, set juror tiers
    await mockToken.mint(appellant.address, ethers.parseEther("100"));
    await mockToken.connect(appellant).approve(guardAddress, ethers.parseEther("100"));
    
    const jurorPool = jurors.slice(0, 5).map(j => j.address);
    for (const addr of jurorPool) {
      await mockSBT.setTier(addr, 1);
    }

    // Open dispute
    await guard.connect(appellant).openDispute(1, "ipfs://evidence", jurorPool);

    // All 5 jurors vote guilty
    for (const juror of jurors.slice(0, 5)) {
      await guard.connect(juror).castJuryVote(1, true);
    }

    // Resolve and verify
    await expect(guard.resolve(1))
      .to.emit(guard, "DisputeResolved")
      .withArgs(1, true);
  });
});
```

## 🔧 Configuration

### Environment Variables

Create a `.env` file based on `.env.example`:

```bash
# RPC endpoint for deployment
RPC_URL=https://eth-mainnet.g.alchemy.com/v2/YOUR_KEY

# Deployer private key
PRIVATE_KEY=0x...

# Etherscan API key for verification
ETHERSCAN_API_KEY=YOUR_KEY
```

### Deployment

```bash
# Deploy to local network
npm run deploy:local

# Deploy to live network
npx hardhat run scripts/deploy.js --network live
```

## 📊 Constants & Parameters

| Parameter | Value | Description |
|-----------|-------|-------------|
| `STAKE_AMOUNT` | 100e18 | Resonance tokens required to open a dispute |
| `JURY_SIZE` | 5 | Number of jurors selected per dispute |
| `MIN_JURY_TIER` | 1 | Minimum SBT tier required for jury eligibility |

## 🔐 Security Considerations

- **Pseudo-randomness**: Jury selection uses `block.prevrandao` for randomness. While suitable for this use case, it's not cryptographically secure against miner manipulation.
- **Stake forfeiture**: Dismissed disputes result in stake forfeiture, which remains in the contract. Consider implementing treasury withdrawal.
- **Juror pool**: The off-chain supplied juror pool must be carefully curated to ensure sufficient eligible candidates.
- **Reentrancy**: Token transfers use low-level calls. Ensure the Resonance token is a trusted ERC-20 implementation.

## 📄 License

MIT

## 🤝 Contributing

Contributions are welcome! Please ensure all tests pass before submitting a PR.

## 📚 Additional Resources

- [Hardhat Documentation](https://hardhat.org/docs)
- [OpenZeppelin Contracts](https://docs.openzeppelin.com/contracts)
- [IPFS Documentation](https://docs.ipfs.tech/)

---

Built with love for decentralized communities
