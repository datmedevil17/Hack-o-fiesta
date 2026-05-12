# NFT Marketplace

A decentralized NFT marketplace built on Ethereum where users can mint, list, and buy NFTs. Built with React, Solidity, Hardhat, and IPFS via Pinata.

## Features

- Browse all listed NFTs on the marketplace
- Mint and list your own NFTs with custom images and metadata
- View NFT details and purchase listings
- Profile page to manage your owned NFTs
- NFT images and metadata stored on IPFS via Pinata
- Smart contract deployed on the Sepolia testnet

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18, React Router v6, Tailwind CSS |
| Blockchain | Solidity 0.8.4, Hardhat, Ethers.js v5 |
| Storage | IPFS (Pinata) |
| Network | Ethereum Sepolia Testnet |
| Wallet | MetaMask (Web3Modal) |

## Project Structure

```
├── contracts/
│   └── NFTMarketplace.sol    # ERC721 marketplace contract
├── scripts/
│   └── deploy.js             # Hardhat deployment script
├── src/
│   ├── components/
│   │   ├── Marketplace.js    # Browse all NFTs
│   │   ├── NFTTile.js        # NFT card component
│   │   ├── NFTpage.js        # Individual NFT detail/buy page
│   │   ├── Navbar.js         # Navigation bar
│   │   ├── Profile.js        # User's owned NFTs
│   │   └── SellNFT.js        # Mint and list an NFT
│   ├── pinata.js             # IPFS upload helpers
│   ├── utils.js              # Utility functions
│   └── Marketplace.json      # Deployed contract ABI + address
├── test/
│   └── sample-test.js
└── hardhat.config.js
```

## Prerequisites

- Node.js >= 16
- MetaMask browser extension
- Sepolia testnet ETH (for deploying and listing NFTs)
- Pinata account (for IPFS uploads)

## Getting Started

### 1. Install dependencies

```bash
npm install
```

### 2. Configure environment variables

Create a `.env` file in the project root:

```env
REACT_APP_PINATA_KEY=your_pinata_api_key
REACT_APP_PINATA_SECRET=your_pinata_secret_key
```

### 3. Deploy the smart contract

Deploy to the Sepolia testnet:

```bash
npx hardhat run scripts/deploy.js --network sepolia
```

This writes the contract ABI and address to `src/Marketplace.json` automatically.

To deploy to a local Hardhat node instead:

```bash
npx hardhat node
npx hardhat run scripts/deploy.js --network hardhat
```

### 4. Start the development server

```bash
npm start
```

The app will open at `http://localhost:3000`.

## Smart Contract

**NFTMarketplace.sol** — ERC721 token with a built-in marketplace.

Key functions:

| Function | Description |
|---|---|
| `createToken(tokenURI, price)` | Mint an NFT and list it for sale (costs `listPrice` = 0.01 ETH) |
| `getAllNFTs()` | Returns all listed tokens |
| `getMyNFTs()` | Returns tokens owned by the caller |
| `getListPrice()` | Returns the current listing fee |
| `updateListPrice(price)` | Owner-only: update the listing fee |

## Running Tests

```bash
npx hardhat test
```

## Listing an NFT

1. Connect MetaMask to the Sepolia network.
2. Navigate to **Sell NFT**.
3. Enter a name, description, price (in ETH), and upload an image (< 500 KB).
4. Click **List NFT** — the image and metadata are uploaded to IPFS, then the token is minted on-chain. The listing fee is 0.01 ETH.
