# PolyArb - Production-Ready Arbitrage Trading System

Welcome to the PolyArb project documentation!

PolyArb is a sophisticated arbitrage trading system designed for Polymarket's binary options market, featuring advanced risk management, real-time monitoring, and production-ready architecture.

## 🚀 Quick Start

### Prerequisites
- Node.js 18+ and Python 3.8+
- pnpm package manager
- Valid Polymarket API credentials

### Installation
```bash
# Clone repository
git clone https://github.com/termaulmaul/polyarb-dashboard.git
cd polyarb-dashboard

# Install dependencies
pnpm install
cd backend/python && pip install -r requirements.txt && cd ../..

# Start development environment
./start_full.sh
```

## 📊 System Overview

PolyArb consists of three main components:

### Frontend Dashboard (React/TypeScript)
- Real-time trading dashboard
- Live arbitrage opportunity display
- Risk management controls
- WebSocket-based live updates

### Backend Engine (Flask/Python)
- Core arbitrage logic
- Order execution and monitoring
- Position validation and safety checks
- API integration with Polymarket

### Risk Management System
- Multi-layer safety mechanisms
- Emergency stop capabilities
- Position size validation
- Loss limit enforcement

## ⚠️ Safety First

**IMPORTANT**: PolyArb includes multiple safety layers:
- Demo mode for safe testing
- Position size limits
- Emergency stop mechanisms
- Hedged position enforcement
- Real-time risk monitoring

## 📚 Documentation

### Getting Started
- [[Architecture Overview]] - System design and components
- [[Risk Management]] - Safety and risk controls
- [[API Reference]] - Complete API documentation

### Deployment & Operations
- [[Deployment Guide]] - Production deployment instructions
- [[Troubleshooting]] - Common issues and solutions
- [[Configuration]] - Configuration options and setup
- [[Monitoring]] - Monitoring and alerting systems

### Development
- [[Contributing]] - How to contribute to the project
- [[Testing]] - Testing strategies and procedures
- [[Security]] - Security best practices

## 🔗 Quick Links

- [GitHub Repository](https://github.com/termaulmaul/polyarb-dashboard)
- [Main README](https://github.com/termaulmaul/polyarb-dashboard/blob/main/README.md)
- [Live Demo](http://localhost:8080) (when running locally)

## 📈 Project Status

- **Version**: 1.0.0 (Production Ready)
- **Status**: ⚡ Active Development
- **License**: MIT
- **Last Updated**: January 2026

## 🛡️ Risk Warning

**Trading cryptocurrencies and derivatives involves substantial risk of loss and is not suitable for every investor.** The use of this software does not guarantee profits and may result in the loss of all invested capital. Always test thoroughly in demo mode before using real funds.

---

*This documentation is maintained via GitHub Wiki. For the latest updates, visit the [GitHub repository](https://github.com/termaulmaul/polyarb-dashboard).*