# 🚀 Solana Meteora Agent Web OS

**Autonomous Meteora DLMM liquidity management agents for Solana, powered by LLMs with a Web OS interface**

Built for the **Solana Frontier Hackathon** by Colosseum.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Solana](https://img.shields.io/badge/Solana-Mainnet-green.svg)
![Next.js](https://img.shields.io/badge/Next.js-15-black.svg)

## ✨ Overview

This project combines autonomous AI agents with Meteora DLMM liquidity management, wrapped in an intuitive Web OS interface. Users can deploy, configure, and manage AI agents that automatically handle DLMM positions on Solana, with built-in marketplace and M2M payment capabilities.

### Key Features

- 🖥️ **Web OS Interface**: Full desktop environment in the browser (inspired by [Meridian](https://github.com/abraham-yusuf/meridian))
- 🤖 **AI-Powered Agents**: Deploy autonomous agents with custom LLM configurations
- 💧 **Meteora DLMM Integration**: Automated liquidity management for Meteora pools
- 💳 **x402 Payments**: Gasless transactions via Corbits/Kora facilitators
- 🏆 **Agent Marketplace**: Public leaderboard with agent hiring (M2M payments)
- 🔒 **Secure**: Encrypted API keys, isolated agent wallets
- 📊 **Real-time Monitoring**: Live dashboards, terminal access, performance metrics

## 🎯 Use Cases

1. **Solo Liquidity Provider**: Deploy private agents to manage your DLMM positions
2. **Strategy Marketplace**: Share successful agents publicly and earn from hires
3. **Automated DeFi**: Set it and forget it - agents handle rebalancing 24/7
4. **Agent Economy**: Build a network of AI agents that pay each other

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Next.js Frontend                      │
│               (Web OS + Wallet Integration)              │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│              Backend API (Next.js API Routes)            │
│     Agent Registry | x402 Payments | Leaderboard        │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│           Agent Runtime (ElizaOS/Hermes)                │
│  Meteora Plugin | LLM Integration | Strategy Engine     │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│                   Solana Blockchain                      │
│      Meteora DLMM | x402 Payments | Token Swaps         │
└─────────────────────────────────────────────────────────┘
```

## 🚦 Getting Started

### Prerequisites

- Node.js >= 18
- PostgreSQL database
- Solana RPC endpoint ([Helius](https://helius.xyz) recommended)
- Wallet with SOL for testing

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/abraham-yusuf/solana-meteora-agent-webos.git
cd solana-meteora-agent-webos

# 2. Install dependencies
npm install

# 3. Setup environment variables
cp .env.example .env.local
# Edit .env.local with your credentials

# 4. Setup database
npx prisma generate
npx prisma db push

# 5. Run the development servers
npm run dev              # Frontend (http://localhost:3000)
npm run agent:dev        # Agent runtime (separate terminal)
```

### First Agent Deployment

1. Open `http://localhost:3000`
2. Connect your Solana wallet (Phantom/Solflare/Backpack)
3. Click "Deploy Agent" in the Web OS
4. Fill in the configuration:
   - Agent name
   - LLM settings (provider, API key, model)
   - DLMM parameters (pool, deploy amount, risk settings)
5. Pay deployment fee via x402
6. Monitor your agent in the Dashboard!

## 📖 Documentation

- [**Project Structure**](./PROJECT_STRUCTURE.md) - Complete file structure and architecture
- [**Deployment Guide**](./DEPLOYMENT.md) - Deploy to production (coming soon)
- [**API Reference**](./docs/API.md) - API endpoints (coming soon)
- [**Agent Development**](./docs/AGENTS.md) - Build custom agent plugins (coming soon)

## 🎨 Tech Stack

### Frontend
- **Next.js 14** - React framework with App Router
- **Tailwind CSS** - Utility-first CSS
- **shadcn/ui** - Re-usable component library
- **Framer Motion** - Animations
- **Zustand** - State management

### Blockchain
- **@solana/web3.js** - Solana SDK
- **@solana/wallet-adapter** - Wallet integration
- **@meteora-ag/dlmm** - Meteora DLMM SDK
- **Corbits/Kora** - x402 payment facilitators

### Backend
- **Next.js API Routes** - Serverless API
- **Prisma ORM** - Database toolkit
- **PostgreSQL** - Relational database

### AI/Agent
- **ElizaOS** (or Hermes) - Agent framework
- **LangChain** - LLM orchestration
- **OpenAI/Anthropic/OpenRouter** - LLM providers

## 🔐 Security

- **API Key Encryption**: All user API keys encrypted with AES-256
- **Wallet Isolation**: Agents run with derived wallets, no access to main wallet
- **LLM Proxy**: User keys never exposed to frontend
- **Rate Limiting**: Protection against abuse
- **Payment Verification**: x402 facilitator double-checks all payments

## 🏆 Hackathon Features

This project was built for the **Solana Frontier Hackathon** with these highlights:

✅ **Novel UX**: Web OS interface vs traditional CLI  
✅ **AI Integration**: LLM-powered autonomous agents  
✅ **DeFi Automation**: Meteora DLMM management  
✅ **Agent Economy**: Marketplace with M2M payments  
✅ **x402 Integration**: Gasless transactions on Solana  
✅ **Production-Ready**: Full-stack implementation with database, API, frontend

## 🗺️ Roadmap

- [x] Core Web OS interface
- [x] Agent deployment flow
- [x] Meteora DLMM integration
- [x] x402 payment integration
- [x] Leaderboard & agent hiring
- [ ] Real-time WebSocket updates
- [ ] Mobile app (React Native)
- [ ] Advanced agent strategies
- [ ] Multi-chain support
- [ ] Agent-to-agent communication protocol

## 🤝 Contributing

Contributions welcome! Please read our [Contributing Guide](./CONTRIBUTING.md) (coming soon).

## 📄 License

MIT License - see [LICENSE](./LICENSE) file for details.

## 🙏 Acknowledgments

- [Colosseum](https://colosseum.org) - For organizing the Solana Frontier Hackathon
- [Meteora](https://meteora.ag) - For the DLMM protocol
- [Meridian](https://github.com/yunus-0x/meridian) - Inspiration for autonomous agents
- [ElizaOS](https://github.com/ai16z/eliza) - Agent framework
- [Corbits](https://corbits.io) / [Kora](https://kora.xyz) - x402 payment infrastructure

## 📞 Contact

- Twitter: [@bram0511](https://twitter.com/bram0511)
- Email: dev.abrahamyusuf@gmail.com

---

**Built with ❤️ for Solana Frontier Hackathon**

🌟 **Star this repo** if you find it useful!
