# Quantum Vault Protocol

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Clarity](https://img.shields.io/badge/Clarity-v2.0-blue.svg)](https://clarity-lang.org/)
[![Stacks](https://img.shields.io/badge/Stacks-Bitcoin-orange.svg)](https://www.stacks.co/)

> Next-generation Bitcoin-secured stablecoin ecosystem leveraging advanced collateralization mechanics and quantum-resistant oracle infrastructure for unparalleled DeFi stability on Stacks.

## 🔮 Overview

Quantum Vault Protocol represents the evolution of decentralized finance on Bitcoin, introducing a sophisticated multi-collateral CDP (Collateralized Debt Position) system that transcends traditional stablecoin limitations. By harnessing STX and xBTC as collateral assets, the protocol generates **QSD (Quantum Stable Dollar)** tokens through an innovative over-collateralization framework.

### Key Features

- 🔒 **Multi-Collateral Support**: STX and xBTC collateral assets
- 🎯 **Over-Collateralization**: 200% minimum collateral ratio for new positions
- ⚡ **Autonomous Liquidation**: 150% liquidation threshold with 10% penalty
- 🛡️ **Quantum-Resistant Oracles**: Confidence-based price feed validation
- 📊 **Dynamic Risk Assessment**: Real-time health factor calculations
- 🏛️ **Institutional-Grade**: Built for enterprise DeFi applications

## 📈 Protocol Metrics

| Parameter | Value | Description |
|-----------|--------|-------------|
| **Minimum Collateral Ratio** | 200% | Required for new vault creation |
| **Liquidation Threshold** | 150% | Health factor below triggers liquidation |
| **Liquidation Penalty** | 10% | Penalty applied during liquidation |
| **Stability Fee** | 2% annually | Fee for minting QSD tokens |
| **Max Price Age** | 1 hour | Maximum oracle price staleness |

## 🏗️ Architecture

### Core Components

```text
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Vault System  │    │  Oracle Network  │    │ Liquidation     │
│                 │    │                  │    │ Engine          │
│ • Create Vaults │    │ • Price Feeds    │    │ • Health Check  │
│ • Add Collateral│◄──►│ • Confidence     │◄──►│ • Auto Liquidate│
│ • Mint QSD      │    │ • Staleness      │    │ • Risk Mgmt     │
│ • Burn QSD      │    │   Validation     │    │                 │
└─────────────────┘    └──────────────────┘    └─────────────────┘
           │                                            │
           ▼                                            ▼
┌─────────────────┐                        ┌─────────────────┐
│ QSD Stablecoin  │                        │   Governance    │
│                 │                        │                 │
│ • SIP-010       │                        │ • Emergency     │
│ • Fungible      │                        │   Shutdown      │
│ • Transferable  │                        │ • Parameter     │
│ • Burnable      │                        │   Updates       │
└─────────────────┘                        └─────────────────┘
```

## 🚀 Getting Started

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) >= 2.0
- [Node.js](https://nodejs.org/) >= 18.0
- [Stacks CLI](https://docs.stacks.co/stacks-cli)

### Installation

```bash
# Clone the repository
git clone https://github.com/your-org/quantum-vault.git
cd quantum-vault

# Install dependencies
npm install

# Check contract syntax
clarinet check

# Run tests
npm test
```

### Project Structure

```text
quantum-vault/
├── contracts/
│   └── quantum-vault.clar        # Main protocol contract
├── tests/
│   └── quantum-vault.test.ts     # Comprehensive test suite
├── settings/
│   ├── Devnet.toml              # Development network config
│   ├── Testnet.toml             # Testnet configuration
│   └── Mainnet.toml             # Production configuration
├── Clarinet.toml                # Clarinet project config
├── package.json                 # Node.js dependencies
└── README.md                    # This file
```

## 📋 Smart Contract API

### Vault Management

#### `create-vault`

Creates a new collateralized debt position.

```clarity
(create-vault (stx-amount uint) (xbtc-amount uint))
```

**Parameters:**

- `stx-amount`: Amount of STX to deposit as collateral
- `xbtc-amount`: Amount of xBTC to deposit as collateral

**Returns:** `(response uint uint)` - Vault ID on success

#### `mint-usdx`

Mints QSD stablecoins against vault collateral.

```clarity
(mint-usdx (vault-id uint) (amount uint))
```

**Parameters:**

- `vault-id`: ID of the vault to mint against
- `amount`: Amount of QSD to mint

#### `add-collateral`

Adds additional collateral to an existing vault.

```clarity
(add-collateral (vault-id uint) (stx-amount uint) (xbtc-amount uint))
```

#### `burn-usdx`

Burns QSD tokens to reduce vault debt.

```clarity
(burn-usdx (vault-id uint) (amount uint))
```

#### `withdraw-collateral`

Withdraws collateral from vault (maintains minimum ratio).

```clarity
(withdraw-collateral (vault-id uint) (stx-amount uint))
```

### Oracle Management

#### `update-price`

Updates asset price feeds (oracle operators only).

```clarity
(update-price (asset (string-ascii 10)) (price uint) (confidence uint))
```

#### `get-price`

Retrieves current asset price with staleness validation.

```clarity
(get-price (asset (string-ascii 10)))
```

### Liquidation System

#### `liquidate-vault`

Liquidates undercollateralized vaults.

```clarity
(liquidate-vault (vault-id uint))
```

#### `calculate-health-factor`

Calculates vault's health factor (collateral ratio).

```clarity
(calculate-health-factor (vault-id uint))
```

### Query Functions

#### `get-vault`

Retrieves comprehensive vault information.

```clarity
(get-vault (vault-id uint))
```

#### `get-protocol-stats`

Returns protocol-wide statistics and metrics.

```clarity
(get-protocol-stats)
```

#### `is-vault-safe`

Checks if vault is safe from liquidation.

```clarity
(is-vault-safe (vault-id uint))
```

## 🧪 Testing

The protocol includes comprehensive test coverage:

```bash
# Run all tests
npm test

# Run specific test file
npx vitest tests/quantum-vault.test.ts

# Check contract syntax
clarinet check

# Format code
clarinet fmt --in-place
```

### Test Coverage

- ✅ Vault creation and management
- ✅ Collateral addition and withdrawal
- ✅ QSD minting and burning
- ✅ Oracle price feed management
- ✅ Liquidation scenarios
- ✅ Access control mechanisms
- ✅ Error handling and edge cases

## 🛡️ Security Considerations

### Access Control

- **Contract Owner**: Emergency functions and governance
- **Oracle Operators**: Price feed updates with confidence scoring
- **Authorized Liquidators**: Liquidation execution privileges

### Risk Parameters

- **Minimum Collateral Ratio**: 200% for new positions
- **Liquidation Threshold**: 150% health factor
- **Price Feed Staleness**: Maximum 1 hour age
- **Liquidation Penalty**: 10% incentive for liquidators

### Safety Mechanisms

- Price feed confidence validation
- Staleness checks for oracle data
- Comprehensive error handling
- Emergency shutdown capability

## 📊 Economic Model

### Collateralization

The protocol maintains stability through over-collateralization:

```text
Health Factor = (Collateral Value × 100) / Debt
Safe Vault: Health Factor ≥ 150%
New Vault: Health Factor ≥ 200%
```

### Liquidation Mechanics

When a vault falls below 150% collateral ratio:

1. Authorized liquidators can trigger liquidation
2. Liquidator pays vault's debt in QSD
3. Liquidator receives 110% of debt value in collateral
4. 10% penalty compensates liquidator for risk

## 🚦 Deployment

### Development Network

```bash
# Start local devnet
clarinet integrate

# Deploy contract
clarinet deploy --devnet
```

### Testnet Deployment

```bash
# Configure testnet settings
clarinet deploy --testnet
```

### Mainnet Deployment

```bash
# Configure mainnet settings (production ready)
clarinet deploy --mainnet
```

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Development Guidelines

- Follow Clarity best practices
- Include comprehensive tests
- Document all public functions
- Maintain code formatting with `clarinet fmt`

## 🗺️ Roadmap

- [x] Core vault and liquidation system
- [x] Oracle infrastructure with confidence scoring
- [x] SIP-010 compliant QSD stablecoin
- [ ] Multi-signature governance
- [ ] Advanced risk assessment algorithms
- [ ] Cross-chain collateral support
- [ ] Yield farming mechanisms
- [ ] Insurance fund implementation
