# Bitcoin NFT Marketplace

## Overview

A decentralized NFT marketplace specifically designed for Bitcoin-backed digital assets using Stacks smart contracts. Enables creators to mint, trade, and auction unique digital collectibles with Bitcoin as the base currency, featuring royalty distribution, fractional ownership, and cross-chain compatibility.

## Features

### 🎨 NFT Creation & Management
- **IPFS Metadata Storage**: Decentralized storage for NFT metadata and assets
- **ERC-721 Equivalent**: Full compatibility with NFT standards on Stacks
- **Collection Management**: Organize NFTs into themed collections
- **Royalty Enforcement**: Automatic creator royalty distribution
- **Batch Minting**: Efficient creation of multiple NFTs

### 🏪 Marketplace Features
- **Peer-to-Peer Trading**: Direct NFT trading between users
- **Auction System**: Dynamic bidding with time-based auctions
- **Fixed Price Sales**: Instant purchase options
- **Escrow Protection**: Secure transaction handling
- **Price Discovery**: Market-driven pricing mechanisms

### 💰 Bitcoin Integration
- **Bitcoin Payments**: Native BTC transactions via Stacks
- **Price Stability**: Bitcoin-denominated pricing
- **Security**: Leveraging Bitcoin's proven security model
- **Cross-Chain**: Bridge to other Bitcoin-compatible networks

## Smart Contracts

### nft-minting-factory
Handles NFT creation, metadata storage on IPFS, implements ERC-721 equivalent standards for Stacks, manages collection launches, and enforces creator royalty structures with automated distribution.

**Key Functions:**
- NFT creation and metadata management
- IPFS integration for decentralized storage
- Collection launch management
- Royalty structure enforcement
- Automated royalty distribution

### marketplace-exchange
Facilitates peer-to-peer NFT trading, manages auction mechanics, handles escrow for secure transactions, implements price discovery mechanisms, and supports both fixed-price and dynamic bidding systems.

**Key Functions:**
- P2P NFT trading facilitation
- Auction mechanics and bidding
- Secure escrow handling
- Price discovery mechanisms
- Fixed-price and auction support

## Technology Stack

- **Blockchain**: Stacks (Bitcoin Layer 2)
- **Smart Contract Language**: Clarity
- **Storage**: IPFS for metadata and assets
- **Base Currency**: Bitcoin (BTC)
- **Development Framework**: Clarinet

## Getting Started

### Prerequisites
- [Clarinet](https://github.com/hirosystems/clarinet) installed
- [Stacks Wallet](https://wallet.hiro.so/) for transactions
- [IPFS](https://ipfs.io/) for metadata storage

### Installation

1. Clone the repository:
```bash
git clone https://github.com/Femiamaka7/bitcoin-nft-marketplace.git
cd bitcoin-nft-marketplace
```

2. Install dependencies:
```bash
npm install
```

3. Run tests:
```bash
clarinet test
```

4. Deploy contracts:
```bash
clarinet deploy --testnet
```

## Usage

### For Creators

1. **Mint NFT**: Create unique digital assets with metadata
2. **Set Royalties**: Configure creator royalty percentages
3. **Launch Collection**: Organize NFTs into collections
4. **Track Sales**: Monitor NFT performance and earnings

### For Collectors

1. **Browse Marketplace**: Discover unique NFTs and collections
2. **Place Bids**: Participate in auctions
3. **Buy Instantly**: Purchase at fixed prices
4. **Trade NFTs**: Peer-to-peer exchanges

### For Developers

1. **Integration**: Connect with marketplace APIs
2. **Custom Features**: Build additional functionality
3. **Analytics**: Access trading data and metrics

## API Documentation

### nft-minting-factory Functions

#### `(mint-nft (metadata-uri (string-ascii 256)) (royalty-rate uint))`
Mints a new NFT with specified metadata and royalty rate.

#### `(create-collection (name (string-ascii 64)) (description (string-ascii 256)))`
Creates a new NFT collection.

#### `(set-royalty-recipient (nft-id uint) (recipient principal))`
Sets royalty recipient for an NFT.

### marketplace-exchange Functions

#### `(list-nft (nft-id uint) (price uint) (duration uint))`
Lists an NFT for sale with fixed price or auction.

#### `(place-bid (nft-id uint) (bid-amount uint))`
Places a bid on an auctioned NFT.

#### `(buy-nft (nft-id uint))`
Purchases an NFT at fixed price.

## Security Features

- **Escrow System**: Secure holding of funds during transactions
- **Royalty Enforcement**: Immutable creator compensation
- **Ownership Verification**: Cryptographic proof of ownership
- **Anti-Fraud**: Multiple layers of transaction validation

## Roadmap

### Phase 1: Core Platform
- ✅ NFT minting and trading
- ✅ Basic auction system
- ✅ IPFS integration
- ✅ Bitcoin payments

### Phase 2: Advanced Features
- 🔄 Fractional ownership
- 🔄 Cross-chain bridges
- 🔄 Advanced analytics
- 🔄 Mobile app

### Phase 3: Ecosystem Growth
- 📅 Creator tools
- 📅 Marketplace API
- 📅 Third-party integrations
- 📅 Institutional features

## Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

This project is licensed under the MIT License - see [LICENSE](LICENSE) for details.

## Support

- **Documentation**: [Full API Docs](https://docs.bitcoinnftmarketplace.com)
- **Discord**: [Community Chat](https://discord.gg/bitcoinnft)
- **Twitter**: [@BitcoinNFTMarket](https://twitter.com/BitcoinNFTMarket)
- **Email**: support@bitcoinnftmarketplace.com

---

**Built on Bitcoin. Secured by Stacks.** 🚀