# Payment Gateway Integration Template

A production-ready payment gateway integration template for rapid project initialization. This template provides a solid foundation for building secure, compliant payment processing services with support for multiple payment providers.

## Features

- **Multi-language Support**: Templates for Go, Java, Python, Node.js, and Rust
- **Payment Providers**: Stripe, PayPal, Adyen, Braintree, Square, Authorize.Net, Worldpay
- **Payment Methods**: Cards, ACH, SEPA, Digital Wallets (Apple Pay, Google Pay), BNPL, Crypto
- **Compliance**: PCI DSS SAQ-A, PSD2/SCA, GDPR, SOX-ready audit trails
- **Security**: Tokenization, 3D Secure 2, Fraud detection, Idempotency
- **Cloud-Native Ready**: Docker, Kubernetes, and Helm configurations
- **Observability Built-in**: Logging, metrics, tracing, audit logs
- **CI/CD Pipeline**: GitHub Actions with test, build, security scan, and deploy stages
- **Developer Experience**: Makefile, dev containers, and local tooling

## Quick Start

### Using as a Template

1. Click **"Use this template"** on GitHub
2. Choose your target stack:
   - `go-payments` - Go with Stripe/PayPal SDKs
   - `java-payments` - Java 21 with Spring Boot 3, Stripe/PayPal Java SDKs
   - `python-payments` - Python 3.11 with FastAPI, Stripe/PayPal Python SDKs
   - `node-payments` - Node.js 20 with Fastify, Stripe/PayPal Node SDKs
   - `rust-payments` - Rust with Axum, Stripe/PayPal Rust SDKs
3. Clone your new repository
4. Follow stack-specific README

### Local Development

```bash
# Clone the template
git clone https://github.com/RasimAghayev/payment-gateway-integration.git my-payment-service
cd my-payment-service

# Choose your stack (example: Go)
cp -r templates/go-payments/* .

# Install dependencies
make deps

# Run locally with Docker Compose
docker-compose up -d

# Run tests
make test
```

## Project Structure

```
payment-gateway-integration/
├── .github/
│   ├── workflows/          # CI/CD pipelines
│   ├── ISSUE_TEMPLATE/     # Issue templates
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── dependabot.yml      # Dependency updates
├── templates/
│   ├── go-payments/        # Go template
│   ├── java-payments/      # Java/Spring Boot template
│   ├── python-payments/    # Python/FastAPI template
│   ├── node-payments/      # Node.js/Fastify template
│   └── rust-payments/      # Rust/Axum template
├── kubernetes/             # K8s manifests (base + overlays)
├── docker/                 # Dockerfiles and compose
├── docs/
│   ├── architecture/       # ADRs and diagrams
│   ├── api/                # OpenAPI specs
│   └── runbooks/           # Operational procedures
├── Makefile                # Common development tasks
├── .devcontainer/          # VS Code dev container
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── LICENSE
├── SECURITY.md
├── SUPPORT.md
├── CHANGELOG.md
├── ACCESSIBILITY.md
└── CODEOWNERS
```

## Available Stacks

| Stack | Language | Framework | Payment SDKs | Status |
|-------|----------|-----------|--------------|--------|
| Go | Go 1.22+ | Chi/Gin | Stripe, PayPal, Adyen | ✅ Stable |
| Java | Java 21 | Spring Boot 3 | Stripe, PayPal, Adyen, Braintree | ✅ Stable |
| Python | Python 3.11+ | FastAPI | Stripe, PayPal, Adyen, Square | ✅ Stable |
| Node.js | Node.js 20+ | Fastify | Stripe, PayPal, Adyen, Braintree | ✅ Stable |
| Rust | Rust 1.75+ | Axum | Stripe, PayPal (community) | 🚧 Beta |

Each stack includes:
- Payment intent/creation flow
- Webhook handling with signature verification
- Refund and capture operations
- Subscription/billing management
- 3D Secure 2 authentication
- Idempotency key support
- PCI DSS compliant tokenization
- Fraud detection integration
- Multi-currency support
- Webhook retry with exponential backoff
- Comprehensive audit logging
- OpenAPI/Swagger documentation
- Complete test suite

## Payment Features

### Core Payments
- **Payment Intents**: Create, confirm, cancel, capture
- **Payment Methods**: Save, list, detach, update
- **Refunds**: Full, partial, automatic
- **Captures**: Manual, automatic, delayed
- **Voids**: Cancel authorized payments

### Provider-Specific
- **Stripe**: PaymentIntents, SetupIntents, Subscriptions, Connect
- **PayPal**: Orders, Subscriptions, Vault, Smart Buttons
- **Adyen**: Payments, Recurring, Risk, MarketPay
- **Braintree**: Transactions, Subscriptions, Vault, 3DS
- **Square**: Payments, Subscriptions, Cards API
- **Authorize.Net**: AIM, ARB, CIM, Accept.js

### Compliance & Security
- **PCI DSS**: SAQ-A compliant (no card data touches your servers)
- **PSD2/SCA**: 3D Secure 2, dynamic linking, exemptions
- **Tokenization**: Network tokens, provider tokens
- **Idempotency**: Retry-safe operations
- **Fraud**: Rules engine, ML scoring, manual review
- **Audit**: Immutable transaction logs

## Development Workflow

### Prerequisites

- Docker & Docker Compose
- Make
- Stack-specific tools (Go, Java, Python, Node.js, Rust)
- kubectl (for Kubernetes deployment)
- helm (for Helm charts)
- Payment provider test accounts (Stripe, PayPal sandbox, etc.)

### Common Commands

```bash
# Show all available commands
make help

# Install dependencies for all stacks
make deps-all

# Run tests for all stacks
make test-all

# Build Docker images for all stacks
make docker-build-all

# Lint all stacks
make lint-all

# Security scan
make security-scan

# Run database migrations
make migrate

# Generate documentation
make docs
```

## CI/CD Pipeline

The template includes a comprehensive GitHub Actions workflow:

1. **Validate** - Lint, format, security scan, secret detection
2. **Test** - Unit, integration, contract, compliance tests
3. **Build** - Multi-arch Docker images with SBOM
4. **Scan** - Vulnerability scanning (Trivy, Grype, Snyk)
5. **Compliance** - PCI DSS checks, policy validation
5. **Deploy** - Staging and production deployments
6. **Release** - Automated semantic versioning

### Branch Strategy

- `main` - Protected, production-ready
- `develop` - Integration branch
- `feature/*` - Feature branches
- `release/*` - Release preparation
- `hotfix/*` - Emergency fixes

## Configuration

### Environment Variables

Each stack uses a consistent configuration pattern:

```bash
# Application
SERVICE_NAME=payment-gateway
ENVIRONMENT=development
LOG_LEVEL=debug

# Database
DATABASE_URL=postgresql://user:pass@localhost:5432/payments_db
DATABASE_POOL_SIZE=20

# Redis (idempotency, rate limiting, cache)
REDIS_URL=redis://localhost:6379/0

# Stripe
STRIPE_SECRET_KEY=sk_test_xxx
STRIPE_PUBLISHABLE_KEY=pk_test_xxx
STRIPE_WEBHOOK_SECRET=whsec_xxx
STRIPE_API_VERSION=2023-10-16

# PayPal
PAYPAL_CLIENT_ID=xxx
PAYPAL_CLIENT_SECRET=xxx
PAYPAL_WEBHOOK_ID=xxx
PAYPAL_MODE=sandbox

# Adyen
ADYEN_API_KEY=xxx
ADYEN_MERCHANT_ACCOUNT=xxx
ADYEN_HMAC_KEY=xxx
ADYEN_ENVIRONMENT=test

# Security
IDEMPOTENCY_KEY_HEADER=Idempotency-Key
IDEMPOTENCY_TTL=86400
ENCRYPTION_KEY=xxx
WEBHOOK_SIGNATURE_HEADER=Stripe-Signature

# Compliance
PCI_DSS_MODE=saq-a
AUDIT_LOG_ENABLED=true
DATA_RETENTION_DAYS=2555

# Observability
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317
PROMETHEUS_PORT=9090

# Feature Flags
ENABLE_3DS2=true
ENABLE_FRAUD_DETECTION=true
ENABLE_NETWORK_TOKENS=true
```

### Configuration Files

- `.env.example` - Example environment variables
- `config/` - Stack-specific configuration
- `kubernetes/overlays/` - Environment-specific K8s configs

## Deployment

### Docker Compose (Local)

```bash
# Start all services (PostgreSQL, Redis, Payment Service)
docker-compose up -d

# View logs
docker-compose logs -f payment-service

# Stop services
docker-compose down
```

### Kubernetes

```bash
# Deploy to development
kubectl apply -k kubernetes/overlays/dev

# Deploy to production
kubectl apply -k kubernetes/overlays/prod

# Check status
kubectl get pods -n payments
```

### Helm

```bash
# Install chart
helm install payment-gateway ./kubernetes/helm/payment-gateway \
  --namespace payments \
  --create-namespace \
  --values ./kubernetes/helm/payment-gateway/values-dev.yaml

# Upgrade
helm upgrade payment-gateway ./kubernetes/helm/payment-gateway \
  --namespace payments \
  --values ./kubernetes/helm/payment-gateway/values-prod.yaml
```

## Observability

### Metrics

- Prometheus metrics at `/metrics`
- Payment metrics (volume, success rate, latency, errors)
- Provider-specific metrics
- Refund/chargeback rates
- Fraud detection metrics
- Latency histograms (RED metrics)

### Logging

- Structured JSON logging
- Correlation IDs for request tracing
- Log levels: debug, info, warn, error
- Audit logging for all payment operations
- PII masking in logs
- Centralized logging (ELK/Loki)

### Tracing

- OpenTelemetry instrumentation
- Distributed tracing with Jaeger/Tempo
- W3C Trace Context propagation
- Custom spans for payment operations

### Health Checks

- Liveness probe at `/health/live`
- Readiness probe at `/health/ready`
- Startup probe at `/health/startup`
- Dependency health checks (DB, Redis, providers)

## Security

- Non-root containers
- Read-only root filesystem
- Dropped capabilities
- Security scanning in CI
- Dependency scanning (Dependabot, Trivy, Grype)
- SBOM generation (Syft)
- Policy enforcement (OPA/Gatekeeper)
- Secret detection (GitGuardian, TruffleHog)
- PII encryption at rest
- TLS 1.2+ for all external communications

See [SECURITY.md](SECURITY.md) for vulnerability reporting.

## API Reference

### Payment Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/payments` | Create payment intent |
| GET | `/api/v1/payments/{id}` | Get payment details |
| POST | `/api/v1/payments/{id}/confirm` | Confirm payment |
| POST | `/api/v1/payments/{id}/capture` | Capture payment |
| POST | `/api/v1/payments/{id}/cancel` | Cancel payment |
| POST | `/api/v1/payments/{id}/refund` | Refund payment |

### Payment Method Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/payment-methods` | Save payment method |
| GET | `/api/v1/payment-methods` | List payment methods |
| GET | `/api/v1/payment-methods/{id}` | Get payment method |
| PATCH | `/api/v1/payment-methods/{id}` | Update payment method |
| DELETE | `/api/v1/payment-methods/{id}` | Detach payment method |

### Webhook Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/webhooks/stripe` | Stripe webhooks |
| POST | `/api/v1/webhooks/paypal` | PayPal webhooks |
| POST | `/api/v1/webhooks/adyen` | Adyen webhooks |

### Subscription/Billing (if supported)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/subscriptions` | Create subscription |
| GET | `/api/v1/subscriptions/{id}` | Get subscription |
| PATCH | `/api/v1/subscriptions/{id}` | Update subscription |
| POST | `/api/v1/subscriptions/{id}/cancel` | Cancel subscription |

## Testing

```bash
# Unit tests
make test-unit

# Integration tests
make test-integration

# Contract tests (Pact)
make test-contract

# Compliance tests (PCI DSS)
make test-compliance

# Security tests
make test-security

# End-to-end tests
make test-e2e

# Load tests (k6)
make test-load

# All tests
make test-all
```

## Documentation

- **API**: OpenAPI 3.0 specs in `docs/api/`
- **Architecture**: ADRs in `docs/architecture/`
- **Operations**: Runbooks in `docs/runbooks/`
- **Developer Guide**: `docs/developer-guide.md`
- **Compliance Guide**: `docs/compliance-guide.md`

Generate docs:
```bash
make docs
```

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

This project is licensed under the MIT License - see [LICENSE](LICENSE).

## Support

See [SUPPORT.md](SUPPORT.md) for support options.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for release history.