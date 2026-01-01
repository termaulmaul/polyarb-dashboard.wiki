# Contributing to PolyArb

## 🤝 How to Contribute

We welcome contributions from the community! PolyArb is an open-source project that benefits from diverse perspectives and expertise. Whether you're fixing bugs, adding features, improving documentation, or helping with testing, your contributions are valuable.

### Types of Contributions
- **🐛 Bug Fixes**: Identify and fix issues
- **✨ New Features**: Implement new functionality
- **📚 Documentation**: Improve guides and docs
- **🧪 Testing**: Add or improve test coverage
- **🔧 Tooling**: Development tools and automation
- **🎨 UI/UX**: Interface and user experience improvements
- **📊 Analytics**: Performance monitoring and metrics

## 🛠️ Development Setup

### System Requirements

#### Minimum Requirements
- **OS**: macOS 10.15+, Windows 10+, Ubuntu 18.04+
- **RAM**: 8GB minimum, 16GB recommended
- **Storage**: 2GB free space
- **Network**: Stable internet for API calls

#### Required Software
- **Node.js**: 18.0+ (LTS recommended)
- **Python**: 3.8+ (3.9+ recommended)
- **pnpm**: Latest stable version
- **Git**: 2.28+ with Git LFS support

#### Optional Tools
- **Docker**: For containerized development
- **VS Code**: Recommended IDE with extensions
- **Postman**: API testing and development

### 🚀 Quick Start Development

#### 1. Fork & Clone
```bash
# Fork the repository on GitHub first
# Then clone your fork
git clone https://github.com/your-username/polyarb-dashboard.git
cd polyarb-dashboard

# Set upstream remote
git remote add upstream https://github.com/termaulmaul/polyarb-dashboard.git
```

#### 2. Environment Setup
```bash
# Copy environment template
cp .env.example .env

# Edit environment variables (start with demo mode)
nano .env
```

#### 3. Dependency Installation
```bash
# Frontend dependencies (fast with pnpm)
pnpm install

# Backend dependencies (Python virtual environment recommended)
cd backend/python
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
cd ../..
```

#### 4. Development Servers
```bash
# Option 1: Full development stack
./start_full.sh

# Option 2: Frontend only (for UI development)
./start_dev.sh

# Option 3: With wallet integration
./start_with_wallet.sh
```

#### 5. Verify Installation
```bash
# Check frontend
curl http://localhost:8080

# Check backend
curl http://localhost:3001/health

# Check demo mode
# Visit http://localhost:8080 and verify "DEMO MODE" banner
```

### 🐳 Docker Development (Alternative)

```bash
# Build and run with Docker
docker-compose up --build

# Or use individual containers
docker build -t polyarb-frontend .
docker build -t polyarb-backend ./backend
```

## 📋 Contribution Guidelines

### 🎯 Development Workflow

#### Branch Strategy
```bash
# Create feature branch from main
git checkout main
git pull upstream main
git checkout -b feature/your-feature-name

# Or for bug fixes
git checkout -b fix/issue-description

# Or for documentation
git checkout -b docs/update-guide
```

#### Commit Convention
We use [Conventional Commits](https://conventionalcommits.org/) format:

```bash
# Feature commits
feat: add real-time arbitrage notifications
feat: implement advanced risk metrics dashboard

# Bug fixes
fix: resolve websocket connection timeout
fix: correct position size calculation error

# Documentation
docs: update API reference for new endpoints
docs: add deployment troubleshooting guide

# Testing
test: add unit tests for order validation
test: implement integration tests for wallet manager

# Maintenance
refactor: optimize arbitrage scanning algorithm
chore: update dependencies to latest versions
```

### 🎨 Coding Standards

#### TypeScript/JavaScript Standards
```typescript
// ✅ Good: Clear naming and types
interface ArbitrageOpportunity {
  marketId: string;
  buyPrice: number;
  sellPrice: number;
  edge: number;
  volume: number;
  timestamp: Date;
}

// ✅ Good: Small, focused functions
function calculateArbitrageEdge(buyPrice: number, sellPrice: number): number {
  return ((sellPrice - buyPrice) / buyPrice) * 100;
}

// ❌ Bad: Large functions, unclear naming
function calc(x, y) {
  // 50+ lines of mixed logic
}
```

#### Python Standards
```python
# ✅ Good: Type hints and docstrings
from typing import Optional, List

def validate_trade_amount(amount: float, max_amount: float) -> bool:
    """
    Validate trade amount against maximum allowed.

    Args:
        amount: Trade amount in USD
        max_amount: Maximum allowed amount

    Returns:
        True if valid, False otherwise
    """
    return 0 < amount <= max_amount

# ✅ Good: Error handling with context
try:
    result = execute_trade(trade_params)
except InsufficientFundsError as e:
    logger.error(f"Trade failed: insufficient funds for {trade_params.market}")
    raise
```

#### Code Quality Requirements
- **TypeScript**: Strict mode enabled, no `any` types
- **Python**: Type hints required, PEP 8 compliance
- **Testing**: Minimum 80% coverage for new code
- **Linting**: ESLint (frontend), Flake8 + Black (backend)
- **Documentation**: JSDoc/TSDoc for functions, docstrings for Python

### 🧪 Testing Requirements

#### Unit Testing
```typescript
// Frontend unit test example
describe('calculateArbitrageEdge', () => {
  it('should calculate positive edge correctly', () => {
    expect(calculateArbitrageEdge(100, 102)).toBe(2);
  });

  it('should handle zero buy price', () => {
    expect(() => calculateArbitrageEdge(0, 100)).toThrow();
  });
});
```

#### Integration Testing
```python
# Backend integration test
def test_arbitrage_execution_flow():
    # Setup mock market data
    mock_market = MockMarketData(buy_price=100, sell_price=102)

    # Execute arbitrage
    result = execute_arbitrage(mock_market, amount=50)

    # Verify both legs executed
    assert result.buy_leg.status == 'filled'
    assert result.sell_leg.status == 'filled'
    assert result.profit > 0
```

#### Manual Testing Checklist
- [ ] Demo mode functionality verified
- [ ] Risk management limits respected
- [ ] Error handling tested
- [ ] UI responsive on mobile/desktop
- [ ] Performance acceptable (< 2s load times)

### 🔄 Pull Request Process

#### PR Template
```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Testing
- [ ] Unit tests added/updated
- [ ] Integration tests passed
- [ ] Manual testing completed
- [ ] Demo mode verified

## Checklist
- [ ] Code follows style guidelines
- [ ] Documentation updated
- [ ] Security review completed
- [ ] Performance impact assessed
```

#### Review Process
1. **Automated Checks**: CI/CD pipeline runs tests and linting
2. **Peer Review**: At least one maintainer review required
3. **Security Review**: Critical changes reviewed by security team
4. **Merge**: Squash merge with conventional commit message

#### PR Size Guidelines
- **Small**: < 200 lines - Quick review, low risk
- **Medium**: 200-500 lines - Standard review process
- **Large**: > 500 lines - Split into multiple PRs
- **Breaking**: Any API changes - Extended review period

### 🎯 Areas for Contribution

#### 🔥 High Priority (Immediate Impact)

##### Risk Management Enhancements
- **Dynamic Position Sizing**: ML-based position size optimization
- **Market Volatility Detection**: Real-time volatility assessment
- **Correlation Analysis**: Cross-market risk monitoring
- **Emergency Stop Improvements**: Multi-trigger emergency systems

##### Performance Optimizations
- **Algorithm Optimization**: Faster arbitrage detection (< 100ms)
- **Memory Management**: Reduce memory footprint
- **Network Efficiency**: API batching and caching improvements
- **Database Optimization**: Query optimization and indexing

##### User Experience
- **Mobile Optimization**: Full mobile trading interface
- **Accessibility**: WCAG 2.1 AA compliance
- **Internationalization**: Multi-language support
- **Dark Mode**: Complete dark theme implementation

##### Testing & Quality
- **Integration Test Suite**: End-to-end testing framework
- **Performance Testing**: Load testing and benchmarking
- **Security Testing**: Automated vulnerability scanning
- **Visual Regression**: UI consistency testing

#### 📈 Medium Priority (Future Releases)

##### Advanced Analytics
- **Portfolio Analytics**: P&L analysis and reporting
- **Market Analysis Tools**: Technical indicators and signals
- **Performance Metrics**: Advanced trading statistics
- **Risk Analytics**: Value at Risk (VaR) calculations

##### Trading Features
- **Advanced Order Types**: Limit orders, stop losses, brackets
- **Portfolio Management**: Multi-market position tracking
- **Strategy Builder**: Custom arbitrage strategy creation
- **Backtesting Engine**: Historical strategy testing

##### Infrastructure
- **API Rate Limiting**: Intelligent rate limit management
- **Caching Layer**: Redis integration for performance
- **Monitoring Dashboard**: Advanced system monitoring
- **Logging Improvements**: Structured logging with ELK stack

#### 🚀 Future Enhancements (Roadmap)

##### Multi-Exchange Support
- **DEX Integration**: Uniswap, SushiSwap, PancakeSwap
- **CEX Integration**: Binance, Coinbase Pro, Kraken
- **Cross-Exchange Arbitrage**: Multi-exchange opportunity detection
- **Liquidity Aggregation**: Best price discovery across exchanges

##### AI/ML Features
- **Predictive Analytics**: ML-based price prediction
- **Sentiment Analysis**: Social media and news sentiment
- **Pattern Recognition**: Chart pattern detection
- **Automated Strategy Optimization**: AI-driven parameter tuning

##### Advanced Trading
- **Options Strategies**: Complex options arbitrage
- **Futures Arbitrage**: Cross-market futures opportunities
- **Statistical Arbitrage**: Mean-reversion strategies
- **High-Frequency Trading**: Ultra-low latency execution

##### Social & Community
- **Social Trading**: Strategy sharing and following
- **Community Signals**: Crowdsourced trading signals
- **Strategy Marketplace**: Buy/sell trading strategies
- **Educational Platform**: Trading education and tutorials

### 🏆 Contribution Impact Levels

#### 🌟 Game Changers
- Security improvements
- Performance optimizations (10x+ improvement)
- Major feature additions
- Critical bug fixes

#### ⭐ High Impact
- New trading strategies
- UI/UX improvements
- Testing infrastructure
- Documentation improvements

#### 👍 Helpful
- Minor bug fixes
- Code cleanup
- Small feature additions
- Translation contributions

### 💡 Getting Started with Contributions

#### For Beginners
1. **Start with documentation** - Fix typos, improve clarity
2. **Add unit tests** - Improve test coverage
3. **UI improvements** - Enhance user experience
4. **Bug fixes** - Address GitHub issues

#### For Experienced Developers
1. **Performance optimization** - Algorithm improvements
2. **New features** - Implement roadmap items
3. **Security hardening** - Vulnerability fixes
4. **Architecture improvements** - System design enhancements

#### Research Opportunities
1. **Algorithm research** - New arbitrage strategies
2. **Market analysis** - Trading signal development
3. **Risk modeling** - Advanced risk management
4. **Machine learning** - Predictive modeling

## 🛡️ Development Best Practices

### 🔒 Security First

#### Trading Logic Safety
⚠️ **CRITICAL REQUIREMENTS** for trading-related code:

- **Mandatory Demo Testing**: All trading logic must be tested in demo mode first
- **Risk Validation**: Every trade must pass comprehensive risk checks
- **Position Limits**: Never exceed predefined position size limits
- **Hedged Positions**: All positions must be properly hedged
- **Emergency Stops**: Include kill switches for all automated systems
- **Audit Trail**: Log all trading decisions and executions

#### Code Security
```typescript
// ✅ Good: Input validation
function validateTradeAmount(amount: number): boolean {
  return Number.isFinite(amount) &&
         amount > 0 &&
         amount <= MAX_TRADE_SIZE;
}

// ✅ Good: Secure credential handling
class SecureWalletManager {
  private encryptKey(key: string): string {
    // Use proper encryption, never store plain text
    return encrypt(key, process.env.ENCRYPTION_KEY);
  }
}
```

#### Dependency Security
- **Regular Updates**: Keep dependencies updated and secure
- **Vulnerability Scanning**: Run security audits regularly
- **Code Review**: Security review for all critical changes
- **Access Control**: Least privilege principle

### 🐛 Issue Reporting

#### Bug Report Template
```markdown
## Bug Description
Clear, concise description of the bug

## Steps to Reproduce
1. Go to '...'
2. Click on '....'
3. See error

## Expected Behavior
What should happen

## Actual Behavior
What actually happens

## Environment
- OS: [e.g., macOS 12.1]
- Browser: [e.g., Chrome 96]
- Node Version: [e.g., 18.0.0]
- Python Version: [e.g., 3.9.0]

## Additional Context
- Screenshots
- Console logs
- Network requests
- Demo mode: Yes/No
```

#### Feature Request Template
```markdown
## Problem Statement
What's the problem this feature would solve?

## Proposed Solution
Describe the solution you'd like

## Alternative Solutions
Describe any alternative solutions

## Additional Context
Any other context or screenshots
```

### 🤝 Code of Conduct

#### Our Standards
- **Respectful Communication**: Be kind and constructive
- **Inclusive Language**: Use welcoming and inclusive language
- **Collaborative Mindset**: Help others learn and grow
- **Professionalism**: Maintain professional standards

#### Unacceptable Behavior
- Harassment or discriminatory language
- Personal attacks or trolling
- Spamming or off-topic content
- Sharing private information
- Violating security practices

#### Enforcement
- **Warning**: First violation gets a warning
- **Temporary Ban**: Repeated violations lead to temporary suspension
- **Permanent Ban**: Serious violations result in permanent removal

### 📋 Development Checklist

#### Pre-Commit Checklist
- [ ] Code follows style guidelines
- [ ] Unit tests written and passing
- [ ] Integration tests added (if applicable)
- [ ] Documentation updated
- [ ] Demo mode tested
- [ ] Security review completed
- [ ] Performance impact assessed

#### Pre-Pull Request Checklist
- [ ] Branch up to date with main
- [ ] All tests passing in CI/CD
- [ ] Code reviewed by at least one person
- [ ] Breaking changes documented
- [ ] Migration guide provided (if needed)
- [ ] Changelog updated

### 🎓 Learning Resources

#### Getting Started
- [[Home]] - Project overview and quick start
- [[Architecture Overview]] - System design and components
- [[Testing]] - Testing strategies and procedures

#### Advanced Topics
- [[Configuration]] - Environment and system configuration
- [[Security]] - Security best practices and guidelines
- [[Monitoring]] - System monitoring and alerting

#### External Resources
- [React Documentation](https://react.dev/)
- [TypeScript Handbook](https://typescriptlang.org/docs/)
- [Flask Documentation](https://flask.palletsprojects.com/)
- [Python Best Practices](https://python-guide.org/)

### 💬 Getting Help

#### Communication Channels
- **GitHub Issues**: Bug reports and feature requests
- **GitHub Discussions**: General questions and community discussion
- **Pull Request Comments**: Code review discussions

#### Response Times
- **Bug Fixes**: Within 24 hours for critical issues
- **Feature Requests**: Within 1 week for initial response
- **General Questions**: Within 48 hours

### 📄 License & Legal

#### Contribution License
By contributing to PolyArb, you agree that your contributions will be licensed under the MIT License. This ensures that the project remains open source and accessible to the community.

#### Intellectual Property
- **Your Rights**: You retain copyright of your contributions
- **Licensing**: Contributions are licensed under MIT
- **Attribution**: Original authors are credited in git history

#### Commercial Use
- **Allowed**: Commercial use permitted under MIT license
- **Requirements**: Include copyright notice and license text
- **Support**: Commercial support available upon request

---

## 🙏 Acknowledgments

We appreciate all contributors who help make PolyArb better. Every contribution, no matter how small, makes a difference in building a robust and reliable trading system.

**Thank you for contributing to PolyArb!** 🚀