# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Initial template structure with multi-stack payment support
- Community health files (CODE_OF_CONDUCT, CONTRIBUTING, SECURITY, SUPPORT)
- Generic CI workflow with validation
- Comprehensive README with payment feature overview

### Changed
- Enhanced documentation structure

### Security
- Added SECURITY.md with vulnerability reporting process
- PCI DSS SAQ-A compliance guidance

## [1.0.0] - 2024-01-15

### Added
- Go payment template (Stripe, PayPal, Adyen, 3DS2, idempotency)
- Java payment template (Spring Boot 3, Stripe, PayPal, Adyen, Braintree)
- Python payment template (FastAPI, Stripe, PayPal, Adyen, Square)
- Node.js payment template (Fastify, Stripe, PayPal, Adyen, Braintree)
- Rust payment template (Axum, Stripe, PayPal) - Beta
- Kubernetes manifests with Kustomize overlays
- Helm charts for all stacks
- Docker multi-stage builds
- GitHub Actions CI/CD pipelines with security/compliance scanning
- Dependabot configuration for all stacks
- OpenTelemetry instrumentation
- Prometheus metrics and Grafana dashboards
- OpenAPI 3.0 specifications
- Architecture Decision Records (ADRs)
- Operational runbooks (incident response, reconciliation)
- Developer guide
- Compliance guide (PCI DSS, PSD2 evidence templates)
- Dev container configurations
- Makefile with cross-stack commands
- Template validation and testing
- Comprehensive audit logging
- Idempotency key support
- Webhook signature verification
- 3D Secure 2 support
- Fraud detection integration hooks

### Security
- PCI DSS SAQ-A eligible architecture
- No card data storage/processing
- Webhook HMAC verification
- Idempotency for all mutating operations
- Rate limiting on payment endpoints
- PII encryption at rest (AES-256-GCM)
- TLS 1.2+ for external communications
- Non-root containers
- Read-only root filesystem
- Dropped capabilities
- Security scanning in CI (Trivy, Grype, Syft, gosec, bandit, cargo-audit)
- SBOM generation
- OPA policy examples
- Secret detection (GitGuardian, TruffleHog)

### Compliance
- PCI DSS v4.0 SAQ-A evidence templates
- PSD2/SCA RTS compliance (3DS2, dynamic linking)
- GDPR data protection (encryption, retention, erasure)
- SOX-ready audit trails (7-year retention)

---

## Release Notes Template

### [Version] - YYYY-MM-DD

#### Added
- New features

#### Changed
- Changes in existing functionality

#### Deprecated
- Soon-to-be removed features

#### Removed
- Removed features

#### Fixed
- Bug fixes

#### Security
- Vulnerability fixes
- Compliance updates

#### Stack Updates
- Go: changes
- Java: changes
- Python: changes
- Node.js: changes
- Rust: changes