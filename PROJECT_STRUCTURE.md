# Solana Meteora Agent Web OS - Project Structure

## 🏗️ Complete Architecture

```
solana-meteora-agent-webos/
├── prisma/
│   └── schema.prisma                 # Database schema (User, Agent, Position, Payment, etc.)
├── public/
│   ├── icons/                        # App icons for Web OS
│   └── assets/                       # Static assets
├── src/
│   ├── app/                          # Next.js 14 App Router
│   │   ├── api/                      # API Routes
│   │   │   ├── agents/               # Agent CRUD operations
│   │   │   │   ├── route.ts          # GET/POST agents
│   │   │   │   ├── [id]/
│   │   │   │   │   ├── route.ts      # GET/PUT/DELETE specific agent
│   │   │   │   │   ├── start/route.ts
│   │   │   │   │   ├── stop/route.ts
│   │   │   │   │   └── logs/route.ts
│   │   │   ├── positions/
│   │   │   │   ├── route.ts          # GET positions
│   │   │   │   └── [id]/route.ts     # Position details
│   │   │   ├── payments/
│   │   │   │   ├── create/route.ts   # Create x402 payment
│   │   │   │   ├── verify/route.ts   # Verify payment
│   │   │   │   └── webhook/route.ts  # Facilitator webhook
│   │   │   ├── leaderboard/
│   │   │   │   └── route.ts          # Get leaderboard data
│   │   │   ├── meteora/
│   │   │   │   ├── pools/route.ts    # Get DLMM pools
│   │   │   │   ├── pool/[address]/route.ts
│   │   │   │   └── deploy/route.ts   # Deploy to pool
│   │   │   └── llm/
│   │   │       └── proxy/route.ts    # LLM API proxy (encrypted)
│   │   ├── dashboard/                # Dashboard page
│   │   ├── deploy/                   # Deploy agent page
│   │   ├── leaderboard/              # Leaderboard page
│   │   ├── agents/                   # Manage agents page
│   │   ├── layout.tsx                # Root layout with providers
│   │   ├── page.tsx                  # Home page (Web OS or wallet connect)
│   │   └── globals.css               # Global styles + Web OS theme
│   │
│   ├── components/
│   │   ├── ui/                       # shadcn/ui components
│   │   │   ├── button.tsx
│   │   │   ├── card.tsx
│   │   │   ├── dialog.tsx
│   │   │   ├── input.tsx
│   │   │   ├── select.tsx
│   │   │   ├── table.tsx
│   │   │   ├── tabs.tsx
│   │   │   ├── toast.tsx
│   │   │   ├── progress.tsx
│   │   │   ├── slider.tsx
│   │   │   ├── switch.tsx
│   │   │   ├── separator.tsx
│   │   │   ├── scroll-area.tsx
│   │   │   └── ...
│   │   ├── webos/                    # Web OS specific components
│   │   │   ├── desktop.tsx           # Main Web OS component
│   │   │   ├── desktop-background.tsx
│   │   │   ├── taskbar.tsx           # Bottom taskbar
│   │   │   ├── window.tsx            # Draggable/resizable window
│   │   │   ├── window-controls.tsx   # Minimize/maximize/close buttons
│   │   │   ├── start-menu.tsx        # App launcher
│   │   │   └── system-tray.tsx       # Clock, notifications, wallet
│   │   ├── apps/                     # Web OS Applications
│   │   │   ├── dashboard.tsx         # Dashboard app
│   │   │   ├── deploy-agent.tsx      # Deploy agent wizard
│   │   │   ├── agent-manager.tsx     # Manage existing agents
│   │   │   ├── leaderboard.tsx       # Agent leaderboard
│   │   │   ├── terminal.tsx          # Terminal emulator
│   │   │   └── settings.tsx          # Settings app
│   │   ├── agent/                    # Agent-specific components
│   │   │   ├── agent-card.tsx        # Agent display card
│   │   │   ├── agent-config-form.tsx # Configuration form
│   │   │   ├── llm-config.tsx        # LLM settings
│   │   │   ├── dlmm-config.tsx       # DLMM settings
│   │   │   ├── agent-status.tsx      # Status indicator
│   │   │   ├── agent-metrics.tsx     # Performance metrics
│   │   │   └── position-list.tsx     # Agent's positions
│   │   ├── terminal/                 # Terminal components
│   │   │   ├── terminal.tsx          # Main terminal component
│   │   │   ├── command-input.tsx     # Command input
│   │   │   ├── output-line.tsx       # Output renderer
│   │   │   └── command-history.tsx   # History management
│   │   ├── leaderboard/
│   │   │   ├── leaderboard-table.tsx # Main table
│   │   │   ├── agent-row.tsx         # Row component
│   │   │   └── hire-dialog.tsx       # Hire agent dialog
│   │   ├── payment/
│   │   │   ├── payment-dialog.tsx    # x402 payment UI
│   │   │   ├── payment-status.tsx    # Payment verification
│   │   │   └── facilitator-select.tsx # Choose Corbits/Kora
│   │   └── providers.tsx             # App providers (Wallet, Theme, Query)
│   │
│   ├── lib/
│   │   ├── db/
│   │   │   └── prisma.ts             # Prisma client singleton
│   │   ├── solana/
│   │   │   ├── connection.ts         # Solana connection helper
│   │   │   ├── wallet.ts             # Wallet utilities
│   │   │   └── transaction.ts        # Transaction helpers
│   │   ├── meteora/
│   │   │   ├── client.ts             # Meteora DLMM SDK wrapper
│   │   │   ├── pools.ts              # Pool fetching/filtering
│   │   │   ├── positions.ts          # Position management
│   │   │   └── strategies.ts         # LP strategies
│   │   ├── x402/
│   │   │   ├── corbits.ts            # Corbits integration
│   │   │   ├── kora.ts               # Kora integration
│   │   │   ├── facilitator.ts        # Facilitator abstraction
│   │   │   └── verifier.ts           # Payment verification
│   │   ├── llm/
│   │   │   ├── providers.ts          # LLM provider configs
│   │   │   ├── anthropic.ts          # Anthropic Claude
│   │   │   ├── openai.ts             # OpenAI
│   │   │   ├── openrouter.ts         # OpenRouter
│   │   │   └── proxy.ts              # LLM proxy for security
│   │   ├── encryption/
│   │   │   └── crypto.ts             # Encrypt/decrypt API keys
│   │   ├── store/
│   │   │   ├── window-store.ts       # Zustand store for windows
│   │   │   ├── agent-store.ts        # Agent state management
│   │   │   └── payment-store.ts      # Payment state
│   │   └── utils.ts                  # Utility functions
│   │
│   ├── agent/                        # Agent Runtime (ElizaOS/Hermes)
│   │   ├── runtime/
│   │   │   ├── index.ts              # Main agent runtime
│   │   │   ├── agent-manager.ts      # Manages multiple agents
│   │   │   └── scheduler.ts          # Cron scheduling
│   │   ├── plugins/
│   │   │   ├── meteora-dlmm/         # Meteora DLMM plugin
│   │   │   │   ├── index.ts
│   │   │   │   ├── actions.ts        # Deploy/close/manage
│   │   │   │   ├── evaluators.ts     # Position evaluation
│   │   │   │   └── providers.ts      # Data providers
│   │   │   └── x402-payments/        # x402 M2M payments
│   │   │       ├── index.ts
│   │   │       └── actions.ts
│   │   ├── strategies/
│   │   │   ├── screener.ts           # Pool screening logic
│   │   │   ├── manager.ts            # Position management
│   │   │   └── rebalancer.ts         # Auto-rebalancing
│   │   └── config/
│   │       └── agent-config.ts       # Agent configuration schema
│   │
│   ├── hooks/                        # React hooks
│   │   ├── use-agent.ts              # Agent data fetching
│   │   ├── use-positions.ts          # Positions data
│   │   ├── use-leaderboard.ts        # Leaderboard data
│   │   ├── use-payment.ts            # Payment handling
│   │   ├── use-wallet-balance.ts     # Wallet balance
│   │   └── use-meteora-pools.ts      # Meteora pools
│   │
│   ├── types/                        # TypeScript types
│   │   ├── agent.ts                  # Agent types
│   │   ├── position.ts               # Position types
│   │   ├── payment.ts                # Payment types
│   │   ├── meteora.ts                # Meteora types
│   │   ├── window.ts                 # Web OS window types
│   │   └── index.ts                  # Export all types
│   │
│   └── utils/                        # Utilities
│       ├── format.ts                 # Formatting helpers
│       ├── validation.ts             # Validation schemas
│       └── constants.ts              # App constants
│
├── .env.example                      # Environment variables template
├── .env.local                        # Your local environment (gitignored)
├── .gitignore
├── next.config.js                    # Next.js configuration
├── tailwind.config.js                # Tailwind CSS config
├── tsconfig.json                     # TypeScript config
├── package.json                      # Dependencies
├── README.md                         # Project README
└── DEPLOYMENT.md                     # Deployment guide

```

## 🎯 Key Features Implementation

### 1. Web OS Interface
- **Desktop**: Full desktop environment with draggable windows
- **Window Manager**: Minimize, maximize, close, resize, drag
- **Taskbar**: App launcher, running apps, system tray
- **Terminal**: Integrated terminal for CLI commands
- **Themes**: Light/dark mode support

### 2. Agent Deployment Flow
```
1. User connects wallet (Phantom/Solflare/Backpack)
2. Clicks "Deploy Agent" app
3. Wizard form:
   - Agent name & description
   - LLM configuration (provider, API key, model, base URL)
   - DLMM parameters (pool selection, deploy amount, thresholds)
   - Visibility (Private/Public)
4. Payment via x402 (Corbits/Kora)
5. Facilitator verifies payment
6. Agent spawned in backend runtime
7. Dashboard shows live agent status
```

### 3. Agent Runtime Architecture
```typescript
// Separate Node.js process managing all agents
AgentManager
  ├── Agent 1 (ElizaOS instance)
  │   ├── Meteora DLMM Plugin
  │   ├── LLM Integration
  │   ├── Scheduler (screening every 30min, management every 10min)
  │   └── x402 Client (for M2M payments)
  ├── Agent 2
  └── Agent 3

// Communicates with Next.js via:
- Database (PostgreSQL)
- API endpoints
- WebSocket (for real-time updates - optional)
```

### 4. Leaderboard & Agent Hiring
```
Public Leaderboard:
- Ranks agents by PnL, win rate, ROI
- Shows performance metrics
- "Hire Agent" button → x402 M2M payment
- Hired agents follow strategy of top performer

Implementation:
- Cron job updates rankings every hour
- Agent hiring creates AgentHire record
- Hiring agent mirrors top agent's trades (with delay)
```

### 5. x402 Payment Integration
```typescript
// Corbits/Kora facilitator for gasless transactions
Payment Flow:
1. User initiates payment (deploy/hire)
2. Frontend creates payment intent via API
3. API generates paywall with facilitator
4. User signs transaction (gasless via SVM)
5. Facilitator webhook verifies payment
6. API updates payment status
7. Agent deployment/hiring proceeds
```

## 🔐 Security Considerations

### API Key Encryption
```typescript
// User LLM API keys encrypted before storage
import { encrypt, decrypt } from '@/lib/encryption/crypto';

// On save
const encryptedKey = encrypt(userApiKey, process.env.ENCRYPTION_KEY);

// On use
const decryptedKey = decrypt(agent.llmApiKey, process.env.ENCRYPTION_KEY);
```

### Agent Wallet Isolation
- Each agent has separate derived wallet
- No access to user's main wallet
- Spending limits enforced

### LLM Proxy
- User API keys never sent to frontend
- Backend proxy handles LLM requests
- Rate limiting & usage tracking

## 📊 Database Schema Highlights

```prisma
User
  - walletAddress (unique)
  - agents[]
  - payments[]

Agent
  - user (owner)
  - llmConfig (encrypted)
  - dlmmConfig
  - status (ACTIVE/INACTIVE/PAUSED/ERROR)
  - visibility (PUBLIC/PRIVATE)
  - metrics (PnL, winRate, rank)
  - positions[]
  - logs[]

Position
  - agent
  - poolAddress
  - status (ACTIVE/CLOSED)
  - performance metrics

Payment
  - user
  - facilitatorId
  - txHash
  - purpose (DEPLOYMENT/HIRE)
  - status (PENDING/VERIFIED/FAILED)

AgentHire
  - hiringAgent
  - hiredAgent
  - paymentTxHash
  - status (ACTIVE/ENDED)
```

## 🚀 Getting Started

### Prerequisites
```bash
Node.js >= 18
PostgreSQL database
Solana RPC endpoint (Helius recommended)
```

### Installation
```bash
# 1. Clone repository
git clone <your-repo>
cd solana-meteora-agent-webos

# 2. Install dependencies
npm install

# 3. Setup environment
cp .env.example .env.local
# Fill in your credentials

# 4. Setup database
npx prisma generate
npx prisma db push

# 5. Run development
npm run dev              # Next.js frontend
npm run agent:dev        # Agent runtime (separate terminal)
```

### First Deploy
```bash
# Open http://localhost:3000
# Connect wallet
# Click "Deploy Agent" in Web OS
# Follow wizard
```

## 🎨 Tech Stack Summary

**Frontend**
- Next.js 14 (App Router)
- React 18
- Tailwind CSS + shadcn/ui
- Framer Motion (animations)
- Zustand (state management)

**Blockchain**
- @solana/web3.js
- @solana/wallet-adapter-react
- @meteora-ag/dlmm SDK
- x402 (Corbits/Kora)

**Agent Runtime**
- ElizaOS (or Hermes)
- LangChain (LLM orchestration)
- Node-cron (scheduling)

**Database & API**
- Prisma ORM
- PostgreSQL
- Next.js API Routes

**AI/LLM**
- OpenAI
- Anthropic Claude
- OpenRouter

## 📝 Next Steps

1. **Implement Core Components**: Start with WebOS window manager, then apps
2. **Agent Runtime**: Build ElizaOS plugin for Meteora DLMM
3. **x402 Integration**: Integrate Corbits or Kora SDK
4. **Testing**: Deploy test agent on devnet
5. **Optimization**: Performance tuning, error handling
6. **Documentation**: API docs, user guide

## 🏆 Hackathon Submission

This project is built for **Solana Frontier Hackathon by Colosseum**.

Key Innovation Points:
- ✅ Web OS UX (unique approach vs CLI)
- ✅ Autonomous AI agents for DeFi
- ✅ Agent marketplace with M2M economy
- ✅ x402 gasless transactions
- ✅ Meteora DLMM integration

---

**Ready to build! 🚀**
