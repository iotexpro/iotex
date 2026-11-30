# IoTeX Network

## Decentralized AI Cloud and Web3 Blockchain Infrastructure

> **IoTeX Network** is building decentralized infrastructure for Real-World AI, connecting physical devices, real-world data, AI agents, and blockchain-based systems. Combining an EVM-compatible Layer 1 blockchain, decentralized identity, verifiable data processing, hardware integration, and AI services, IoTeX enables developers to build applications that connect intelligent systems with real-world infrastructure. Its ecosystem provides building blocks for decentralized physical infrastructure networks (DePIN), machine identity, AI-driven applications, and Web3 services, enabling machines, agents, and devices to interact within open, verifiable, and programmable ecosystems.

---

## Core Infrastructure

- **IoTeX Layer 1 Blockchain**: EVM-compatible blockchain infrastructure supporting smart contracts, decentralized applications, machine interactions, and Web3 services.
- **ioID**: Decentralized identity infrastructure for machines, devices, and AI agents, enabling verifiable identities, programmable wallets, and trusted interactions.
- **W3bstream**: Off-chain computing infrastructure designed to process real-world data and support verifiable computation for decentralized physical infrastructure networks.
- **ioConnect**: Embedded SDK and hardware integration infrastructure for connecting devices to decentralized identity and Web3 ecosystems.
- **QuickSilver Pro**: AI models and cloud development environments accessible through an OpenAI-compatible API for AI developers and agents.
- **Trio**: AI-powered services for multimodal analysis, machine decision-making, and video-based intelligence.
- **DePIN Infrastructure**: Modular infrastructure connecting physical devices, data, computing, blockchain, and decentralized networks.
- **Blockchain Incentives**: Token-based mechanisms supporting network participation, staking, payments, and rewards.

---

## Ecosystem and Development Directions

- **Real-World AI Integration**: Connecting AI systems and agents with real-world data, devices, and physical infrastructure.
- **Machine and Agent Identity**: Establishing verifiable identities for devices, machines, and AI agents through decentralized identity infrastructure.
- **Verifiable Data Processing**: Processing real-world data through off-chain computing and verification mechanisms for decentralized applications.
- **AI Agent Infrastructure**: Building AI-powered applications and agents that interact with APIs, data sources, devices, and decentralized systems.
- **Multimodal AI**: AI services for video analysis, machine decisions, and multimodal application development.
- **Smart Contract Development**: Building blockchain applications using EVM-compatible infrastructure and Solidity smart contracts.
- **Hardware Integration**: Connecting embedded systems, physical devices, and infrastructure through SDKs and identity-based protocols.
- **DePIN Development**: Building decentralized infrastructure networks involving physical devices, data, services, and incentive mechanisms.
- **Web3 Applications**: Developing decentralized applications and services that combine blockchain, real-world data, and AI-enabled functionality.


[![React](https://img.shields.io/badge/React-16.13.1-61dafb?logo=react)](#)
[![Node.js](https://img.shields.io/badge/Node.js-Express-43853d?logo=node.js)](#)
[![TypeScript](https://img.shields.io/badge/TypeScript-4.9-blue?logo=typescript)](#)
[![MongoDB](https://img.shields.io/badge/Database-MongoDB-47A248?logo=mongodb)](#)
[![Socket.IO](https://img.shields.io/badge/Socket.IO-4.8.1-black?logo=socket.io)](#)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-5.1.3-purple?logo=bootstrap)](#)
[![Styled Components](https://img.shields.io/badge/Styled_Components-5.1.1-DB7093?logo=styled-components)](#)
[![Axios](https://img.shields.io/badge/Axios-1.4.0-5A29E4?logo=axios)](#)


## Quick Start

```bash
git clone <git-repository-url>
cd <project directory name>

# Install and start backend dependencies
npm install
npm start

# Install frontend dependencies 
cd frontend
npm install

# Run both with one command from the root:
npm start
```

---

## Config

- **JWT issuance** – `POST /api/auth` in `controllers/auth.js` signs a JWT with `config.JWT_SECRET_KEY` (see `SESSION_EXPIRES_IN`). The payload only contains `user.id` so you can safely extend it.
- **Client storage** – Tokens are pushed into Axios’ default headers via `client/src/helpers/setAuthToken.js`. Persist them in `localStorage`/`sessionStorage` from your auth screen and call `setAuthToken(token)` on boot.
- **Protected routes** – `middleware/auth.js` expects the token in the `x-auth-token` header and injects `req.user`. Use the middleware on any route that needs authenticated identity.

## Contributing Guidelines

### Pre-PR Checklist

- [ ] Branch is updated with `main`  
- [ ] No linting errors
- [ ] No stray console logs or unused variables  
- [ ] UI changes tested on desktop and mobile  
- [ ] Added documentation or comments where needed  
- [ ] Any new `.env` variables are documented  

### Pull Request Rules
- Use clear PR titles:
  - `feat: add tournament lobby UI`
- PR description must include:
  - What changed  
  - Why it changed  
  - How to test  
  - Screenshots for UI updates  
- Tag related issues/tasks.

## Confidentiality
This repository is proprietary to **IoTeX Network**.

