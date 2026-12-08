# Contributing to Payment Gateway Integration Template

Thank you for your interest in contributing! This template aims to be the best starting point for payment processing services.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Workflow](#development-workflow)
- [Adding a New Stack](#adding-a-new-stack)
- [Coding Standards](#coding-standards)
- [Testing](#testing)
- [Security & Compliance Requirements](#security--compliance-requirements)
- [Documentation](#documentation)
- [Pull Request Process](#pull-request-process)
- [Issue Reporting](#issue-reporting)
- [Security Issues](#security-issues)

## Code of Conduct

This project adheres to the [Contributor Covenant Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code. Please report unacceptable behavior to security@rasimaghayev.com.

## Getting Started

### Prerequisites

- Git
- Make
- Docker & Docker Compose
- At least one stack toolchain (Go, Java, Python, Node.js, Rust)
- kubectl, helm (for Kubernetes work)
- Payment provider test accounts (Stripe, PayPal sandbox, etc.)

### Setting Up Development Environment

1. Fork the repository
2. Clone your fork:
   ```bash
   git clone https://github.com/YOUR_USERNAME/payment-gateway-integration.git
   cd payment-gateway-integration
   ```
3. Add upstream remote:
   ```bash
   git remote add upstream https://github.com/RasimAghayev/payment-gateway-integration.git
   ```
4. Verify setup:
   ```bash
   make help
   ```

## Development Workflow

### Branch Naming Convention

- Stack addition: `stack/<language>-payments`
- Feature: `feature/description`
- Bug fix: `fix/description`
- Documentation: `docs/description`
- Template improvement: `template/description`
- Security: `security/description`
- Compliance: `compliance/description`
- CI/CD: `ci/description`

### Commit Message Format

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `ci`, `template`, `security`, `compliance`

Scopes: `go`, `java`, `python`, `node`, `rust`, `k8s`, `docker`, `ci`, `docs`, `core`, `payments`, `stripe`, `paypal`, `adyen`

Examples:
```
feat(go): add Stripe Connect support
fix(java): resolve PayPal webhook signature verification
template(python): add Adyen 3D Secure 2 flow
security(core): add PII encryption for audit logs
compliance(pci): update SAQ-A evidence checklist
```

## Adding a New Stack

To add a new language/framework stack for payments:

1. **Create stack directory**:
   ```
   templates/<language>-payments/
   ```

2. **Required structure**:
   ```
   templates/<language>-payments/
   ├── README.md                 # Stack-specific docs
   ├── Dockerfile                # Multi-stage build
   ├── docker-compose.yml        # Local development (PostgreSQL, Redis)
   ├── Makefile                  # Stack-specific commands
   ├── .github/workflows/        # CI/CD for this stack
   ├── src/                      # Source code
   ├── tests/                    # Test files
   ├── migrations/               # Database migrations
   ├── config/                   # Configuration examples
   ├── kubernetes/               # K8s manifests
   ├── helm/                     # Helm chart
   ├── docs/                     # Stack-specific docs
   └── .devcontainer/            # Dev container (optional)
   ```

3. **Required payment features**:
   - [ ] Payment intent creation and confirmation
   - [ ] Webhook handling with signature verification
   - [ ] Refund and capture operations
   - [ ] Idempotency key support
   - [ ] PCI DSS SAQ-A compliance (no card data storage)
   - [ ] 3D Secure 2 support
   - [ ] Multi-provider abstraction (Stripe, PayPal, Adyen, etc.)
   - [ ] Subscription/billing management (if applicable)
   - [ ] Fraud detection integration
   - [ ] Comprehensive audit logging
   - [ ] OpenAPI/Swagger documentation
   - [ ] Unit, integration, contract tests
   - [ ] Docker multi-stage build
   - [ ] Kubernetes manifests with Kustomize
   - [ ] Helm chart
   - [ ] CI/CD workflow with security/compliance scanning
   - [ ] Dependabot configuration
   - [ ] README with quick start

4. **Security & Compliance requirements** (MANDATORY):
   - [ ] No hardcoded secrets or API keys
   - [ ] Secure defaults for all configurations
   - [ ] Input validation on all endpoints
   - [ ] SQL injection prevention (parameterized queries)
   - [ ] PII encryption at rest and in transit
   - [ ] Webhook signature verification
   - [ ] Idempotency for all mutating operations
   - [ ] Rate limiting on payment endpoints
   - [ ] Audit logging for all financial transactions
   - [ ] PCI DSS scope minimization

5. **Update root Makefile** to include new stack targets

6. **Update documentation** in `docs/` and root README

7. **Add CI workflow** for the new stack

8. **Test thoroughly** before submitting PR

## Coding Standards

### General Principles

- Follow each language's official style guide
- Use consistent project structure across stacks
- Prefer composition over inheritance
- Design for testability
- Document public APIs
- Handle errors explicitly
- **Security-first mindset**: validate all inputs, use parameterized queries, never log PII/secrets
- **Compliance-aware**: document PCI DSS implications of changes

### Language-Specific

| Language | Style Guide | Linter | Formatter | Security Tools |
|----------|-------------|--------|-----------|----------------|
| Go | Effective Go | golangci-lint | gofmt | gosec, govulncheck |
| Java | Google Java Style | Checkstyle, SpotBugs | google-java-format | OWASP Dependency Check |
| Python | PEP 8 | ruff, mypy, bandit | black, isort | safety, pip-audit |
| Node.js | StandardJS | ESLint | Prettier | npm audit, Snyk |
| Rust | Rust API Guidelines | Clippy | rustfmt | cargo-audit, cargo-deny |

## Testing

### Test Categories

1. **Unit Tests** - Fast, isolated, no external dependencies
2. **Integration Tests** - Test interactions with databases, Redis, payment providers
3. **Contract Tests** - Consumer-driven contracts (Pact)
4. **Compliance Tests** - PCI DSS, PSD2/SCA validation
5. **Security Tests** - Injection, fraud bypass, idempotency
6. **E2E Tests** - Full payment flows
7. **Load Tests** - Performance benchmarks (k6)

### Running Tests

```bash
# All stacks
make test-all

# Specific stack
make test-go
make test-java
make test-python
make test-node
make test-rust

# Specific test type
make test-unit
make test-integration
make test-contract
make test-compliance
make test-security
make test-e2e
make test-load
```

### Coverage Targets

- Unit: ≥ 85% (payment code paths)
- Integration: ≥ 70%
- Compliance: 100% of PCI DSS requirements covered
- Security: 100% of OWASP Top 10 for payments
- Overall: ≥ 80%

## Security & Compliance Requirements

### Mandatory for All Stacks

1. **PCI DSS Compliance**
   - SAQ-A eligibility (no card data storage/processing)
   - Tokenization via provider vaults
   - No logging of PAN, CVV, expiry
   - Secure key management

2. **Payment Security**
   - Webhook signature verification (HMAC)
   - Idempotency keys for all mutating operations
   - Rate limiting: ≤ 100 req/min per IP
   - 3D Secure 2 for SCA compliance
   - Fraud detection integration

3. **Data Protection**
   - PII encryption at rest (AES-256-GCM)
   - TLS 1.2+ for all external communications
   - Key rotation policies
   - Data retention: 7 years (financial records)

4. **Audit Logging**
   - Immutable transaction logs
   - All payment operations logged
   - Correlation IDs for tracing
   - Tamper-evident storage

### Recommended

- [ ] Network tokenization
- [ ] ML-based fraud scoring
- [ ] Chargeback management
- [ ] Reconciliation automation
- [ ] Multi-region deployment

## Documentation

### Required Documentation

Each stack must include:

- `README.md` - Quick start, configuration, API reference
- `docs/architecture/` - ADRs for key decisions
- `docs/api/openapi.yaml` - OpenAPI 3.0 spec
- `docs/runbooks/` - Operational procedures (incident response)
- `docs/compliance-guide.md` - PCI DSS, PSD2 compliance evidence
- `CHANGELOG.md` - Stack-specific changelog

## Pull Request Process

### Before Submitting

- [ ] All tests pass (`make test-all`)
- [ ] Compliance tests pass (`make test-compliance`)
- [ ] Security tests pass (`make test-security`)
- [ ] Linting passes (`make lint-all`)
- [ ] Security scan passes (`make security-scan`)
- [ ] No secrets in code (`make secret-scan`)
- [ ] Documentation updated
- [ ] CHANGELOG.md updated (Unreleased section)
- [ ] Conventional commit messages
- [ ] Template variables work correctly

### PR Requirements

1. **Title**: Follow conventional commits format
2. **Description**: Clear description of changes and motivation
3. **Stack Affected**: List affected stacks
4. **Security Impact**: Assess security implications
5. **Compliance Impact**: Assess PCI DSS/PSD2 implications
6. **Breaking Changes**: Clearly marked with migration guide
7. **Screenshots**: For UI/CLI changes

### Review Process

1. Automated checks must pass (CI)
2. Security review required for payment changes
3. Compliance review for PCI DSS scope changes
4. At least 1 approval from maintainers
5. All conversations resolved
6. Branch up to date with `main`
7. Template validation passes

## Issue Reporting

### Bug Reports

Use the [Bug Report Template](.github/ISSUE_TEMPLATE/bug.md).

### Feature Requests

Use the [Feature Request Template](.github/ISSUE_TEMPLATE/feature.md).

### Stack Requests

For new stack requests, use the feature template and include:
- Language and framework justification
- Payment provider SDK availability
- Security feature parity plan
- Maintenance commitment
- Example use cases

### Documentation Issues

Use the [Documentation Template](.github/ISSUE_TEMPLATE/docs.md).

## Security Issues

**Do not create public issues for security vulnerabilities.**

Report security issues privately to: **security@rasimaghayev.com**

See [SECURITY.md](SECURITY.md) for our full security policy.

## Recognition

Contributors recognized in:
- CONTRIBUTORS.md (auto-generated)
- Release notes
- Template README credits
- Security hall of fame

## Questions?

- Open a [Discussion](https://github.com/RasimAghayev/payment-gateway-integration/discussions)
- Check existing [Issues](https://github.com/RasimAghayev/payment-gateway-integration/issues)
- Email: dev@rasimaghayev.com