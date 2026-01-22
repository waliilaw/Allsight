<p align="center">
  <img src="AllSight.gif" alt="AllSight Demo" width="600" height="400"/>
  <h1 align="center">
    AllSight
  </h1>

  <p align="center">
    Cross-Platform Intelligence Layer for Prediction Markets
    <br />
    <a href="./SETUP.md"><strong>Get Started »</strong></a>
    <br />
    <br />
    <a href="./CLAUDE_SETUP.md">AI Features</a>
    ·
    <a href="https://github.com/waliilaw/Allsight">GitHub</a>
    ·
    <a href="https://github.com/waliilaw/Allsight/issues">Issues</a>
  </p>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-early%20stage-yellow?style=flat&colorA=000000&colorB=yellow" alt="Status"/>
  <img src="https://img.shields.io/badge/TypeScript-5.3-blue?style=flat&colorA=000000&colorB=3178C6" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/AI-Claude%203.5%20Haiku-blueviolet?style=flat&colorA=000000&colorB=8B5CF6" alt="AI Powered"/>
  <img src="https://img.shields.io/badge/license-MIT-green?style=flat&colorA=000000&colorB=00C853" alt="License"/>
</p>

---

## About the Project

**AllSight** is a cross-platform intelligence layer for prediction markets. It aggregates markets across Web2 and Web3, normalizes their structure and rules, and exposes pricing inconsistencies and resolution risk through a single coherent surface.

### The Problem

The challenge isn't access to markets—it's **fragmentation**.

Prices, deadlines, resolution sources, and settlement logic vary across platforms. Reconciling this manually is slow, error-prone, and expensive. AllSight exists to remove that overhead.

### What AllSight Does

✅ **Ingests** live and batch market data from multiple platforms  
✅ **Normalizes** schemas, timing, and resolution criteria  
✅ **Maps** equivalent markets with AI-assisted verification  
✅ **Compares** implied probabilities across venues  
✅ **Flags** arbitrage opportunities, rule conflicts, and execution risk  
✅ **Exposes** read-only insights via REST API, WebSocket, and dashboard  

### What AllSight Is Not

❌ Not a betting platform  
❌ Not custodial  
❌ Not automation-first  

---

## Why AllSight

Prediction markets are fragmented across dozens of platforms—Polymarket, Kalshi, Betfair, Manifold, and more. Each has different:

- **Pricing formats** (decimal odds, American odds, percentages)
- **Resolution criteria** (ambiguous or contradictory rules)
- **Data structures** (incompatible APIs and schemas)
- **Settlement timing** (varying deadlines for the same events)

Traditional approaches require custom integrations for each platform, manual reconciliation, and constant monitoring. AllSight provides a unified layer that handles all of this automatically, powered by **Claude 3.5 Haiku** for intelligent semantic market matching.

---

## Design Philosophy

🎯 **Analytics Before Execution** — Understand the landscape before taking action  
🔒 **Correctness Over Speed** — Precision matters in financial markets  
🤝 **Human-in-the-Loop** — AI assists, humans verify ambiguity  
🏗️ **Infrastructure, Not Hype** — Production-grade systems, not experiments  

---

## Architecture

```
allsight/
│
├── ingestion/           # Platform connectors and data pipelines
│   ├── adapters/        # Polymarket, Kalshi, Betfair, Drift, Hedgehog, Smarkets
│   ├── websockets/      # Real-time price feeds
│   ├── rest/            # Polling for platforms without WebSocket support
│   └── queue/           # Kafka message broker for ingestion events
│
├── normalization/       # Schema mapping and market matching
│   ├── parsers/         # Extract resolution criteria, deadlines, sources
│   ├── matcher/         # AI-powered semantic market matching (Claude 3.5 Haiku)
│   ├── validator/       # Rule conflict detection
│   └── cache/           # Redis-backed normalized market state store
│
├── analysis/            # Pricing and opportunity detection
│   ├── pricing/         # Implied probability calculation engine
│   ├── arbitrage/       # Cross-platform arbitrage scanner
│   ├── risk/            # Settlement risk scoring
│   └── signals/         # Custom alert triggers
│
├── execution/           # Order routing and strategy automation
│   ├── router/          # Platform selection logic
│   ├── strategies/      # Pre-built arbitrage, hedge, and farm templates
│   ├── executor/        # Order placement abstraction layer
│   └── positions/       # Cross-platform position tracking
│
├── api/                 # External interface
│   ├── rest/            # Read endpoints for market data
│   ├── websocket/       # Live price streams for pro users
│   ├── auth/            # JWT token-gating and subscription management
│   └── webhooks/        # Alert delivery system
│
├── dashboard/           # Next.js frontend
│   ├── markets/         # Comparison view with filters and search
│   ├── arb/             # Opportunity feed with execution UI
│   ├── alerts/          # Alert configuration and history
│   └── analytics/       # User stats and performance tracking
│
└── infra/               # Platform services
    ├── db/              # PostgreSQL + TimescaleDB for pricing history
    ├── cache/           # Redis for hot data and rate limiting
    ├── monitoring/      # Grafana for metrics, error tracking, platform health
    └── workers/         # Background jobs for reconciliation and cleanup
```

---

## Tech Stack

| Component | Technology |
|-----------|-----------|
| **Language** | TypeScript 5.3+ |
| **Runtime** | Node.js 18+ |
| **AI/ML** | Anthropic Claude 3.5 Haiku |
| **Database** | PostgreSQL + TimescaleDB |
| **Cache** | Redis |
| **Message Queue** | Apache Kafka |
| **Frontend** | Next.js 14 |
| **API** | Express + WebSocket (ws) |
| **Blockchain** | Solana Web3.js, ethers.js |
| **Build** | Turborepo (monorepo) |

---

## Features

### 🤖 AI-Powered Market Matching

AllSight uses **Claude 3.5 Haiku** to semantically match equivalent markets across platforms, even when worded differently. This enables:

- Intelligent question similarity detection
- Resolution criteria alignment analysis
- Automated market grouping
- Conflict detection

[Learn more about AI features →](./CLAUDE_SETUP.md)

### 📊 Real-Time Data Aggregation

- WebSocket connections to supported platforms
- REST API polling for others
- Kafka-based event streaming
- Redis caching for sub-second latency

### 🔍 Arbitrage Detection

- Cross-platform price comparison
- Implied probability calculation
- Edge detection with confidence scores
- Risk-adjusted opportunity ranking

### 📈 Analytics Dashboard

- Market comparison views
- Live arbitrage feed
- Custom alert configuration
- Performance tracking

---

## Quick Start

### Prerequisites

- Node.js 18+
- Docker (for PostgreSQL, Redis, Kafka)
- Anthropic API key (for AI features)

### Installation

```bash
# Clone the repository
git clone https://github.com/waliilaw/Allsight.git
cd Allsight

# Install dependencies
npm install

# Configure environment
cp .env.example .env
# Edit .env with your API keys

# Start infrastructure
docker-compose up -d

# Run migrations
psql -h localhost -U user -d allsight -f infra/db/schema.sql

# Start development servers
npm run dev
```

For detailed setup instructions, see [SETUP.md](./SETUP.md).

For Claude AI integration, see [CLAUDE_SETUP.md](./CLAUDE_SETUP.md).

---

## Supported Platforms

| Platform | Type | WebSocket | REST API | Status |
|----------|------|-----------|----------|--------|
| **Polymarket** | Web3 | ✅ | ✅ | Active |
| **Kalshi** | Web2 | ❌ | ✅ | Active |
| **Betfair** | Web2 | ✅ | ✅ | Active |
| **Manifold** | Web2 | ✅ | ✅ | Planned |
| **PredictIt** | Web2 | ❌ | ✅ | Planned |
| **Drift** | Web3 | ✅ | ✅ | Planned |

---

## Roadmap

- [x] Core data ingestion pipeline
- [x] Market normalization and parsing
- [x] AI-powered semantic matching (Claude 3.5 Haiku)
- [x] REST API with authentication
- [x] Basic dashboard UI
- [ ] WebSocket streaming for pro users
- [ ] Advanced arbitrage strategies
- [ ] Multi-platform position tracking
- [ ] Mobile app (iOS/Android)
- [ ] Public API access with tiered pricing

---

## Contributing

AllSight is an open-source project and contributions are welcome! Whether you're fixing bugs, adding features, or improving documentation, we appreciate your help.

### How to Contribute

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/amazing-feature`)
3. **Commit** your changes (`git commit -m 'Add amazing feature'`)
4. **Push** to the branch (`git push origin feature/amazing-feature`)
5. **Open** a Pull Request

Please read [CONTRIBUTING.md](./CONTRIBUTING.md) for detailed guidelines.

---

## Security

If you discover a security vulnerability within AllSight, please send an email to **security@allsight.io**. All security reports will be promptly addressed, and you'll be credited accordingly.

Do not create public GitHub issues for security vulnerabilities.

---

## License

AllSight is open-source software licensed under the [MIT License](./LICENSE).

You are free to use, modify, and distribute this software as long as you include the original copyright and license notice.

---

## Acknowledgments

Built with:
- [Anthropic Claude](https://www.anthropic.com) for AI-powered market matching
- [Next.js](https://nextjs.org) for the dashboard
- [PostgreSQL](https://www.postgresql.org) + [TimescaleDB](https://www.timescale.com) for time-series data
- [Apache Kafka](https://kafka.apache.org) for event streaming
- [Turborepo](https://turbo.build) for monorepo management

---

<p align="center">
  <img width="1479" alt="AllSight Dashboard Preview" src="https://github.com/user-attachments/assets/302d83da-a4e8-4413-8b5d-9c05da88e554" />
</p>

<p align="center">
  Made with ❤️ for the prediction markets community
</p>
