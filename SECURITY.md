# Security Policy

## Supported Versions

We actively support the following template versions with security updates:

| Version | Supported          |
| ------- | ------------------ |
| 1.x.x   | :white_check_mark: |
| < 1.0   | :x:                |

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues.**

Instead, please report them via email to: **security@rasimaghayev.com**

### What to Include

Please include the following information in your report:

- Type of issue (e.g., payment bypass, webhook forgery, idempotency flaw, PII exposure)
- Affected stack(s): Go, Java, Python, Node.js, Rust, or core template
- Full paths of source file(s) related to the manifestation of the issue
- The location of the affected source code (tag/branch/commit or direct URL)
- Any special configuration required to reproduce the issue
- Step-by-step instructions to reproduce the issue
- Proof-of-concept or exploit code (if possible)
- Impact of the issue, including how an attacker might exploit it
- Suggested fix or mitigation (if any)

### Response Timeline

- **Initial response**: Within 24 hours (payment services are high-value targets)
- **Status update**: Within 3 business days
- **Fix timeline**: Depends on severity, typically within 14 days for critical payment issues

### Disclosure Policy

- We follow responsible disclosure practices
- We will coordinate with you on public disclosure timing
- Credit will be given for responsible disclosure (unless you prefer anonymity)
- Fixed versions will be released with security advisories
- CVE requested for significant vulnerabilities

## Template Security Considerations

### Generated Projects

Projects generated from this template inherit security characteristics from:

- Payment provider SDKs (use official, maintained SDKs only)
- Webhook signature verification (HMAC-SHA256)
- Idempotency implementations
- Tokenization via provider vaults
- Encryption for PII at rest

### Template Security Features

- PCI DSS SAQ-A compliant by design
- No card data storage/processing in generated code
- Webhook signature verification mandatory
- Idempotency keys for all mutating operations
- Rate limiting on payment endpoints
- 3D Secure 2 support for SCA
- Comprehensive audit logging
- PII encryption at rest (AES-256-GCM)
- TLS 1.2+ for all external communications
- Non-root containers
- Read-only root filesystem
- Dropped capabilities
- Security scanning in CI (Trivy, Grype, Syft, gosec, bandit, cargo-audit)
- Dependency scanning (Dependabot, OWASP Dependency Check, npm audit, cargo-audit)
- SBOM generation (Syft)
- Policy-as-code (OPA/Rego examples)
- Secret detection (GitGuardian, TruffleHog)

### Known Security Considerations

- Template variables must be sanitized before use
- Generated secrets must be rotated immediately after project creation
- Default configurations are development-oriented; review for production
- Payment provider webhooks must be verified
- Regular template updates required to pick up security fixes
- PCI DSS scope must be validated per deployment

## Security Best Practices for Template Users

### For Template Consumers

1. **Audit generated code** before deploying to production
2. **Update dependencies** immediately after project generation
3. **Review and customize** all security configurations
4. **Enable security scanning** in your CI/CD pipeline
5. **Monitor Dependabot alerts** for your generated project
6. **Use external secret management** (Vault, AWS Secrets Manager, etc.)
7. **Implement network policies** in Kubernetes
8. **Run regular penetration tests** focused on payment flows
9. **Monitor audit logs** for anomalous activity
10. **Validate PCI DSS scope** annually with QSA

### For Template Maintainers

1. **Pin dependency versions** with known-good hashes
2. **Scan base images** weekly for vulnerabilities
3. **Test security features** in CI for each stack
4. **Update templates** within 7 days of critical CVEs
5. **Document security assumptions** clearly
6. **Provide migration guides** for security updates
7. **Maintain PCI DSS compliance evidence** templates

## Third-Party Dependencies

We regularly scan template dependencies for vulnerabilities using:

- GitHub Dependabot (all stacks)
- OWASP Dependency Check (Java, Python)
- Trivy/Grype (container images)
- Syft (SBOM generation)
- gosec (Go)
- bandit (Python)
- cargo-audit/cargo-deny (Rust)
- npm audit/Snyk (Node.js)
- Renovate/Dependabot (automated updates)

## Compliance

This template aims to help generated projects align with:

- PCI DSS v4.0 (SAQ-A)
- PSD2/SCA (RTS on Strong Customer Authentication)
- GDPR data protection principles
- SOX (audit trail requirements)
- NIST Cybersecurity Framework
- CIS Kubernetes Benchmarks
- SOC 2 Type II controls (for managed deployments)
- OWASP ASVS Level 2/3

## Contact

For security-related questions or concerns:
- Email: security@rasimaghayev.com
- PGP Key: Available on request
- Security Advisories: GitHub Security Advisories tab