# EquityGov

A blockchain governance smart contract for shareholder proposals and board nominations, featuring token-weighted voting and multi-signature execution for corporate resolutions on the Stacks blockchain.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Technical Specifications](#technical-specifications)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Usage](#usage)
- [Contract Functions](#contract-functions)
- [Deployment](#deployment)
- [Security Considerations](#security-considerations)
- [Testing](#testing)
- [License](#license)

---

## Overview

EquityGov is a decentralized corporate governance solution built on the Stacks blockchain using the Clarity smart contract language. It enables organizations to conduct transparent, auditable governance processes including shareholder voting, proposal management, and board nominations with cryptographic verification and immutable record-keeping.

The contract leverages token-weighted voting mechanisms where voting power is proportional to token holdings, ensuring fair representation of shareholder interests. Multi-signature requirements for execution provide additional security for critical corporate resolutions.

---

## Features

### Core Governance Capabilities

- **Shareholder Proposals**: Submit, track, and vote on corporate proposals with configurable parameters
- **Board Nominations**: Nominate and elect board members through decentralized voting
- **Token-Weighted Voting**: Voting power proportional to governance token holdings
- **Multi-Signature Execution**: Require multiple authorized signatures to execute approved resolutions
- **Quorum Requirements**: Configurable minimum participation thresholds for valid votes

### Transparency and Auditability

- **On-Chain Record Keeping**: All votes and proposals stored immutably on the Stacks blockchain
- **Vote Verification**: Cryptographic proof of vote authenticity and timing
- **Public Proposal History**: Complete audit trail of all governance activities

### Access Control

- **Role-Based Permissions**: Distinct roles for shareholders, board members, and administrators
- **Delegation Support**: Allow shareholders to delegate voting power to representatives
- **Time-Locked Execution**: Configurable delay periods before resolution execution

---

## Technical Specifications

| Specification | Details |
|--------------|---------|
| Blockchain | Stacks |
| Smart Contract Language | Clarity 3 |
| Epoch | Latest |
| Development Framework | Clarinet |
| Testing Framework | Vitest |

### Dependencies

- Clarinet CLI (for development and deployment)
- Node.js (for running tests)
- Stacks Wallet (for deployment and interaction)

---

## Project Structure

```
EquityGov/
├── README.md
├── .gitignore
└── EquityGov_contract/
    ├── Clarinet.toml           # Clarinet project configuration
    ├── package.json            # Node.js dependencies for testing
    ├── tsconfig.json           # TypeScript configuration
    ├── vitest.config.js        # Test runner configuration
    ├── contracts/
    │   └── EquityGov.clar      # Main governance contract
    ├── settings/               # Network deployment settings
    └── tests/
        └── EquityGov.test.ts   # Contract test suite
```

---

## Installation

### Prerequisites

1. Install Clarinet CLI:
   ```bash
   # macOS/Linux
   curl -L https://github.com/hirosystems/clarinet/releases/download/v2.4.0/clarinet-linux-x64.tar.gz | tar xz

   # Or using Homebrew (macOS)
   brew install clarinet
   ```

2. Install Node.js (v18 or higher recommended)

### Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/your-org/EquityGov.git
   cd EquityGov
   ```

2. Navigate to the contract directory:
   ```bash
   cd EquityGov_contract
   ```

3. Install test dependencies:
   ```bash
   npm install
   ```

4. Verify installation:
   ```bash
   clarinet check
   ```

---

## Usage

### Local Development Console

Start an interactive Clarity REPL session:

```bash
cd EquityGov_contract
clarinet console
```

### Example Interactions

#### Creating a Proposal

```clarity
;; Submit a new shareholder proposal
(contract-call? .EquityGov create-proposal
    u"Increase quarterly dividend by 5%"
    u1000  ;; voting period in blocks
    u500   ;; quorum threshold
)
```

#### Casting a Vote

```clarity
;; Vote on an active proposal
(contract-call? .EquityGov cast-vote
    u1          ;; proposal ID
    true        ;; vote in favor
)
```

#### Nominating a Board Member

```clarity
;; Nominate a candidate for board election
(contract-call? .EquityGov nominate-board-member
    'SP2J6ZY48GV1EZ5V2V5RB9MP66SW86PYKKNRV9EJ7  ;; nominee principal
    u"John Smith - CFO Candidate"                ;; nomination details
)
```

#### Executing an Approved Resolution

```clarity
;; Execute a resolution after multi-sig approval
(contract-call? .EquityGov execute-resolution
    u1  ;; resolution ID
)
```

---

## Contract Functions

### Public Functions

| Function | Parameters | Description |
|----------|-----------|-------------|
| `create-proposal` | `(description (string-utf8 256)), (voting-period uint), (quorum uint)` | Creates a new governance proposal |
| `cast-vote` | `(proposal-id uint), (vote-for bool)` | Casts a token-weighted vote on a proposal |
| `nominate-board-member` | `(nominee principal), (details (string-utf8 256))` | Nominates a candidate for board election |
| `delegate-votes` | `(delegate principal)` | Delegates voting power to another address |
| `revoke-delegation` | none | Revokes previously delegated voting power |
| `approve-resolution` | `(resolution-id uint)` | Adds multi-sig approval to a resolution |
| `execute-resolution` | `(resolution-id uint)` | Executes an approved resolution |
| `set-quorum-threshold` | `(threshold uint)` | Updates the quorum requirement (admin only) |

### Read-Only Functions

| Function | Parameters | Returns | Description |
|----------|-----------|---------|-------------|
| `get-proposal` | `(proposal-id uint)` | `(optional proposal)` | Retrieves proposal details |
| `get-vote-count` | `(proposal-id uint)` | `{for: uint, against: uint}` | Returns current vote tallies |
| `get-voting-power` | `(voter principal)` | `uint` | Returns voter's token-weighted voting power |
| `is-board-member` | `(address principal)` | `bool` | Checks if address is a board member |
| `get-proposal-status` | `(proposal-id uint)` | `(string-ascii 20)` | Returns proposal status |
| `get-delegation` | `(delegator principal)` | `(optional principal)` | Returns delegate for an address |

### Error Codes

| Code | Constant | Description |
|------|----------|-------------|
| `u100` | `ERR-NOT-AUTHORIZED` | Caller lacks required permissions |
| `u101` | `ERR-PROPOSAL-NOT-FOUND` | Referenced proposal does not exist |
| `u102` | `ERR-VOTING-CLOSED` | Voting period has ended |
| `u103` | `ERR-ALREADY-VOTED` | Address has already voted on this proposal |
| `u104` | `ERR-QUORUM-NOT-MET` | Minimum participation not achieved |
| `u105` | `ERR-INSUFFICIENT-SIGNATURES` | Multi-sig threshold not met |
| `u106` | `ERR-EXECUTION-DELAY` | Time-lock period not elapsed |
| `u107` | `ERR-INVALID-NOMINEE` | Invalid board nominee |

---

## Deployment

### Testnet Deployment

1. Configure your wallet in Clarinet settings:
   ```bash
   cd EquityGov_contract/settings
   # Edit Testnet.toml with your wallet mnemonic
   ```

2. Deploy to Stacks testnet:
   ```bash
   clarinet deployments generate --testnet
   clarinet deployments apply -p deployments/default.testnet-plan.yaml
   ```

### Mainnet Deployment

1. Configure mainnet settings:
   ```bash
   # Edit Mainnet.toml with your production wallet
   ```

2. Generate and review deployment plan:
   ```bash
   clarinet deployments generate --mainnet
   ```

3. Deploy to mainnet:
   ```bash
   clarinet deployments apply -p deployments/default.mainnet-plan.yaml
   ```

### Post-Deployment

After deployment, initialize the contract:

```clarity
;; Set initial board members
(contract-call? .EquityGov initialize-board
    (list 'SP... 'SP... 'SP...)
)

;; Configure multi-sig threshold
(contract-call? .EquityGov set-multisig-threshold u3)
```

---

## Security Considerations

### Smart Contract Security

- **Reentrancy Protection**: All state changes occur before external calls
- **Integer Overflow/Underflow**: Clarity provides native overflow protection
- **Access Control Validation**: All privileged functions verify caller authorization
- **Time-Lock Mechanisms**: Critical operations include mandatory waiting periods

### Operational Security

- **Multi-Signature Requirements**: High-impact actions require multiple approvals
- **Proposal Review Period**: All proposals have mandatory review windows before voting
- **Vote Finality**: Votes cannot be changed once cast
- **Immutable Audit Trail**: All governance actions are permanently recorded

### Recommended Practices

1. **Audit Before Mainnet**: Conduct thorough security audit before production deployment
2. **Gradual Rollout**: Deploy with conservative parameters initially
3. **Monitoring**: Implement off-chain monitoring for governance events
4. **Emergency Procedures**: Establish clear procedures for handling vulnerabilities
5. **Key Management**: Use hardware wallets for multi-sig participants

### Known Limitations

- Token snapshot timing may affect vote accuracy during transfers
- Gas costs increase with number of active proposals
- Delegation chains are limited to single-level delegation

---

## Testing

### Run All Tests

```bash
cd EquityGov_contract
npm test
```

### Run Tests with Coverage

```bash
npm run test:coverage
```

### Run Specific Test File

```bash
npx vitest run tests/EquityGov.test.ts
```

### Clarinet Check

Validate contract syntax and semantics:

```bash
clarinet check
```

### Interactive Testing

Use the Clarinet console for manual testing:

```bash
clarinet console
```

---

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-governance-feature`)
3. Commit your changes (`git commit -m 'Add new governance feature'`)
4. Push to the branch (`git push origin feature/new-governance-feature`)
5. Open a Pull Request

---

## License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## Resources

- [Stacks Documentation](https://docs.stacks.co/)
- [Clarity Language Reference](https://docs.stacks.co/clarity)
- [Clarinet Documentation](https://docs.hiro.so/clarinet)
- [Stacks Explorer](https://explorer.stacks.co/)

---

## Support

For questions and support:
- Open an issue in the GitHub repository
- Join the Stacks Discord community
- Review existing documentation and FAQs
