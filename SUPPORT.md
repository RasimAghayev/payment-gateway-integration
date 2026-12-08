# Support

## Getting Help

### Documentation

- [README](README.md) - Project overview and quick start
- [Stack Templates](templates/) - Language-specific documentation
- [Architecture Docs](docs/architecture/) - ADRs and design decisions
- [API Documentation](docs/api/) - OpenAPI specifications
- [Runbooks](docs/runbooks/) - Operational procedures
- [Compliance Guide](docs/compliance-guide.md) - PCI DSS, PSD2 evidence
- [CHANGELOG](CHANGELOG.md) - Release history

### Community Support

- **GitHub Discussions**: [Ask questions, share ideas](https://github.com/RasimAghayev/payment-gateway-integration/discussions)
- **GitHub Issues**: [Bug reports and feature requests](https://github.com/RasimAghayev/payment-gateway-integration/issues)
- **Stack Overflow**: Tag `payment-gateway-integration`

### Direct Support

- **Email**: support@rasimaghayev.com
- **Response Time**: 1-2 business days (payment services are critical)

## Commercial Support

For enterprise support, SLA guarantees, and custom template development:

- **Email**: enterprise@rasimaghayev.com
- **Services**: Custom stack development, migration assistance, architecture review, PCI DSS consulting, security audit, training workshops, incident response

## Contributing to Support

Help improve support by:

- Improving template documentation
- Answering questions in Discussions
- Triaging issues
- Writing tutorials and guides for specific stacks
- Reporting bugs in generated projects
- Contributing compliance evidence templates

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## FAQ

### General Questions

**Q: What is this template for?**
A: Rapid initialization of production-ready payment gateway integrations in multiple languages/frameworks.

**Q: Which stacks are supported?**
A: Go (Chi/Gin), Java (Spring Boot 3), Python (FastAPI), Node.js (Fastify), Rust (Axum).

**Q: Which payment providers are supported?**
A: Stripe, PayPal, Adyen, Braintree, Square, Authorize.Net, Worldpay.

**Q: How do I use this template?**
A: Click "Use this template" on GitHub, select your stack, and follow the stack-specific README.

**Q: Can I add my own stack?**
A: Yes! See [CONTRIBUTING.md#adding-a-new-stack](CONTRIBUTING.md#adding-a-new-stack).

**Q: Is this production-ready?**
A: Yes, each stack includes production-grade payment processing, compliance, observability, security, and CI/CD.

### Payment Features

**Q: What payment methods are supported?**
A: Cards, ACH, SEPA, Digital Wallets (Apple Pay, Google Pay), BNPL, Crypto (provider-dependent).

**Q: Does it support 3D Secure 2?**
A: Yes, with dynamic linking and exemption support for PSD2/SCA compliance.

**Q: Is it PCI DSS compliant?**
A: Designed for SAQ-A eligibility (no card data touches your servers).

**Q: Does it support subscriptions?**
A: Yes, Stripe Subscriptions, PayPal Subscriptions, Adyen Recurring, Braintree Subscriptions.

**Q: What about refunds and chargebacks?**
A: Full/partial refunds, automated chargeback handling, webhook notifications.

### Template Usage

**Q: How do I customize a generated project?**
A: Modify the generated files directly. The template is a starting point, not a framework.

**Q: How do I update a generated project with template improvements?**
A: This is a copy-paste template, not a dependency. Manually apply improvements or re-generate.

**Q: Can I use just the Kubernetes/Helm parts?**
A: Yes, the `kubernetes/` and `docker/` directories are standalone.

**Q: How do I configure for my cloud provider?**
A: Use Kubernetes overlays (`kubernetes/overlays/`) and Helm values files.

### Compliance

**Q: Does this template make me PCI DSS compliant?**
A: It provides SAQ-A eligible architecture. You must complete your own SAQ-A and engage a QSA for validation.

**Q: What about PSD2/SCA?**
A: 3D Secure 2 implementation with dynamic linking and exemption engine included.

**Q: Is GDPR handled?**
A: PII encryption, data retention policies, right to erasure endpoints included.

### Troubleshooting

**Template generation fails**
- Ensure you have all prerequisites installed
- Check stack-specific requirements in `templates/<stack>/README.md`
- Run `make template-validate` to check template syntax

**Generated project doesn't build**
- Verify Docker is running
- Check stack-specific build instructions
- Ensure all dependencies are available

**CI pipeline fails**
- Check GitHub Actions logs
- Verify secrets are configured
- Ensure Docker registry access

**Kubernetes deployment fails**
- Verify kubectl context
- Check namespace exists
- Validate Helm values

**Webhook signature verification fails**
- Check webhook secret configuration
- Verify raw request body access
- Check timestamp tolerance

## Release Information

- **Release Cycle**: Monthly (security/compliance-focused)
- **Versioning**: [Semantic Versioning](https://semver.org/)
- **Announcements**: GitHub Releases, Discussions, Security Advisories
- **Migration Guides**: Provided for all breaking changes

## Stack-Specific Support

| Stack | Documentation | Issues |
|-------|---------------|--------|
| Go | [templates/go-payments/README.md](templates/go-payments/README.md) | [Go Issues](https://github.com/RasimAghayev/payment-gateway-integration/issues?q=label%3Ago) |
| Java | [templates/java-payments/README.md](templates/java-payments/README.md) | [Java Issues](https://github.com/RasimAghayev/payment-gateway-integration/issues?q=label%3Ajava) |
| Python | [templates/python-payments/README.md](templates/python-payments/README.md) | [Python Issues](https://github.com/RasimAghayev/payment-gateway-integration/issues?q=label%3Apython) |
| Node.js | [templates/node-payments/README.md](templates/node-payments/README.md) | [Node Issues](https://github.com/RasimAghayev/payment-gateway-integration/issues?q=label%3Anode) |
| Rust | [templates/rust-payments/README.md](templates/rust-payments/README.md) | [Rust Issues](https://github.com/RasimAghayev/payment-gateway-integration/issues?q=label%3Arust) |

## License

This project is licensed under the MIT License - see [LICENSE](LICENSE) for details.