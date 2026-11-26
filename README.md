# Theta Network

## Decentralized AI Cloud and Web3 Blockchain Infrastructure

> **Theta Network** is a decentralized cloud infrastructure network for AI, media, and Web3 applications. Its ecosystem combines Theta EdgeCloud, a hybrid cloud-edge computing platform providing GPU resources for AI and other computational workloads, with Theta Blockchain, an EVM-compatible blockchain supporting smart contracts, decentralized applications, payments, and network incentives. Theta focuses on making distributed GPU computing more accessible while providing blockchain infrastructure for decentralized applications and digital ecosystems.

---

## Core Infrastructure

- **Theta EdgeCloud**: Hybrid cloud-edge computing platform providing GPU resources for AI, machine learning, inference, model training, rendering, and containerized workloads.
- **Theta Blockchain**: EVM-compatible blockchain infrastructure supporting smart contracts, decentralized applications, transactions, and Web3 services.
- **Theta Edge Network**: Distributed network of computing and infrastructure resources supporting workloads across the Theta ecosystem.
- **Decentralized AI Computing**: GPU infrastructure for AI model inference, model training, generative AI, and other compute-intensive applications.
- **Web3 Infrastructure**: Blockchain infrastructure for developers building smart contracts, decentralized applications, token-based systems, and digital services.
- **DePIN Ecosystem**: Distributed infrastructure network that enables hardware and compute-resource providers to participate in the ecosystem.
- **AI Model Development and Training**: Enable AI researchers and developers to leverage collectively contributed datasets to build more diverse, personalized, and human-grounded AI models.
- **Blockchain Incentives**: Token-based mechanisms supporting network participation, staking, payments, and rewards.

---

## Ecosystem and Development Directions

- **Decentralized AI Ecosystem**: Expanding decentralized infrastructure for AI development, deployment, inference, and distributed computing.
- **AI Agent Infrastructure**: Supporting AI agents, agentic applications, and AI-powered services through decentralized compute infrastructure.
- **AI-Powered Web3 Applications**: Enabling developers to build AI-driven applications that leverage blockchain infrastructure, smart contracts, and decentralized services.
- **Scalable Decentralized GPU Computing**: Expanding distributed GPU infrastructure to support growing demand for AI training, inference, and generative AI.
- **AI and Blockchain Integration**: Connecting decentralized computing, blockchain-based coordination, smart contracts, and AI workloads.
- **Web3 Infrastructure Expansion**: Supporting decentralized applications, blockchain ecosystems, digital ownership, and Web3 services.
- **Decentralized AI Infrastructure for Enterprises**: Providing flexible computing infrastructure for AI startups, enterprises, research teams, and developers.
- **AI Agent Economy**: Exploring infrastructure and incentive mechanisms supporting AI agents, decentralized applications, and emerging AI-driven digital economies.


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
This repository is proprietary to **Theta Network**.

