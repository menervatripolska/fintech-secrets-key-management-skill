---
name: fintech-secrets-key-management
description: Audit fintech secrets, API keys, cryptographic keys, signing keys, OAuth client keys, webhook secrets, KMS/HSM usage, key rotation, secret scanning, leaked credentials, and crypto operation boundaries. Use when Codex needs to harden or investigate secret and key handling.
---

# Fintech Secrets Key Management

## Purpose

Use this skill for secrets and keys that protect money movement, payment provider access, OAuth clients, signing, encryption, and infrastructure.

## Review Areas

- Secret inventory and ownership.
- Storage in secret managers, KMS, HSM, or vaults.
- Least privilege for API keys.
- Rotation schedule and emergency revocation.
- Environment separation: dev, staging, production.
- Webhook signing secrets.
- JWT signing keys and JWKS publishing.
- MTLS certificates and private keys.
- Database encryption keys and backup keys.
- CI/CD secrets and GitHub Actions permissions.
- Secret scanning with Gitleaks, TruffleHog, or platform scanners.

## Incident Response

If a leak is suspected:

1. Identify credential type and scope.
2. Revoke or rotate safely.
3. Search logs for use.
4. Check downstream access and financial impact.
5. Preserve evidence.
6. Add detection/prevention.

## Output

Use:

`secret/key | location | privilege | exposure risk | rotation status | evidence | fix | owner`

## Rules

- Never print or repeat real secrets.
- Redact tokens in reports.
- Treat production payment and signing keys as critical.
