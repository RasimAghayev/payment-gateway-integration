## Description

Brief description of changes and motivation.

Fixes #(issue number)

## Type of Change

- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] New feature (non-breaking change which adds functionality)
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] Documentation update
- [ ] Refactoring (no functional changes)
- [ ] Performance improvement
- [ ] Security enhancement
- [ ] Compliance enhancement
- [ ] Test coverage improvement
- [ ] Dependency update
- [ ] New stack addition
- [ ] New payment provider
- [ ] Template improvement

## Affected Stack(s)

- [ ] Core template
- [ ] Go (Chi/Gin)
- [ ] Java (Spring Boot 3)
- [ ] Python (FastAPI)
- [ ] Node.js (Fastify)
- [ ] Rust (Axum)
- [ ] Kubernetes/Helm
- [ ] Docker
- [ ] CI/CD
- [ ] Documentation

## Affected Payment Provider(s)

- [ ] Stripe
- [ ] PayPal
- [ ] Adyen
- [ ] Braintree
- [ ] Square
- [ ] Authorize.Net
- [ ] Worldpay
- [ ] Multiple/All

## Security Impact Assessment

**Required for all payment-related changes**

- [ ] No security impact
- [ ] Improves security posture
- [ ] Changes payment flow
- [ ] Changes webhook handling
- [ ] Changes idempotency logic
- [ ] Changes encryption/key management
- [ ] Changes rate limiting
- [ ] Changes fraud detection
- [ ] Changes tokenization

If any security impact boxes checked, **security review is required**.

## Compliance Impact Assessment

**Required for all payment-related changes**

- [ ] No compliance impact
- [ ] PCI DSS SAQ-A scope change
- [ ] PSD2/SCA requirement change
- [ ] GDPR data processing change
- [ ] SOX audit trail change
- [ ] Changes data retention

If any compliance impact boxes checked, **compliance review is required**.

## Testing

### Test Coverage

- [ ] Template validation passes (`make template-validate`)
- [ ] Generated project builds (`make template-test-build`)
- [ ] Unit tests added/updated for affected stack(s)
- [ ] Integration tests added/updated
- [ ] Security tests added/updated (`make test-security`)
- [ ] Compliance tests added/updated (`make test-compliance`)
- [ ] Manual testing performed

### Test Results

```bash
# Paste relevant test output here
make test-all
```

### Test Scenarios

- [ ] Template renders correctly
- [ ] Generated project compiles/builds
- [ ] Generated project tests pass
- [ ] Docker image builds
- [ ] Kubernetes manifests validate
- [ ] Helm chart lints
- [ ] CI workflow runs successfully
- [ ] Security scan passes
- [ ] Payment flows work (create, confirm, capture, refund, webhook)
- [ ] Idempotency works correctly
- [ ] Webhook signature verification works

## Checklist

### Code Quality

- [ ] Code follows project style guidelines for affected stack(s)
- [ ] No new linter warnings
- [ ] Code is self-documenting with clear naming
- [ ] Complex logic has comments
- [ ] No commented-out code
- [ ] Template variables use consistent `{{PLACEHOLDER}}` syntax

### Security

- [ ] No secrets or credentials in template
- [ ] Generated projects use secure defaults
- [ ] Security scanning considerations addressed
- [ ] Dependencies pinned with hashes where possible
- [ ] Non-root containers maintained
- [ ] Webhook signature verification implemented
- [ ] Idempotency for all mutating operations
- [ ] Rate limiting configured
- [ ] PII encryption at rest

### Compliance

- [ ] PCI DSS SAQ-A eligibility maintained
- [ ] PSD2/SCA requirements met
- [ ] GDPR data protection considered
- [ ] Audit logging for all financial transactions
- [ ] Data retention policies documented

### Documentation

- [ ] Root README updated (if needed)
- [ ] Stack README updated (if needed)
- [ ] CONTRIBUTING.md updated (if process changed)
- [ ] SECURITY.md updated (if security posture changed)
- [ ] CHANGELOG.md updated (Unreleased section)
- [ ] Configuration changes documented with security/compliance notes
- [ ] Migration guide (if breaking changes)
- [ ] Architecture Decision Record (for significant changes)
- [ ] Compliance guide updated (docs/compliance-guide.md)

### Template Quality

- [ ] All placeholder variables documented
- [ ] Secure defaults provided (not development defaults)
- [ ] `.env.example` files updated
- [ ] Generated project structure consistent
- [ ] Cross-stack consistency maintained

### Deployment

- [ ] Kubernetes manifests updated (if needed)
- [ ] Helm chart updated (if needed)
- [ ] Dockerfiles updated (if needed)
- [ ] CI/CD workflows updated (if needed)
- [ ] Backward compatibility maintained
- [ ] Rollback plan considered

## Screenshots / Recordings

If applicable, add screenshots or recordings demonstrating the changes.

## Additional Notes

Any additional information, concerns, or context for reviewers.

---

### For Reviewers

- [ ] Template validation passes
- [ ] Generated project test build passes
- [ ] Security review completed (if required)
- [ ] Compliance review completed (if required)
- [ ] All CI checks pass
- [ ] Security scan passes
- [ ] Documentation accurate
- [ ] No merge conflicts
- [ ] Cross-stack impact assessed
- [ ] Payment flow changes tested against provider sandboxes