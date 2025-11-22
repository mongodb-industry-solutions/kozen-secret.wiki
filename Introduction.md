# 📘 Introduction

Kozen-Secret adds a secret-operations domain to the Kozen automation runtime, reusing the same dependency-injection, logging, and configuration primitives described in the Kozen framework documentation [Kozen Wiki](https://github.com/mongodb-industry-solutions/kozen-engine/wiki). This ensures a consistent developer experience whether secrets are managed from the command line or within MCP-enabled assistants.

## 🧩 What the module does
- Resolves and stores secrets through a single `secret` controller, invoked as `kozen --action=secret:<command>` or via the MCP tools `kozen_secret_select` and `kozen_secret_save`.
- Delegates provider-specific logic to pluggable services resolved by the Kozen IoC container (`secret:manager`, `secret:manager:aws`, `secret:manager:mdb`).
- Applies centralized logging, flow correlation, and environment-aware defaults inherited from Kozen core.

## 🔌 Supported providers today
- **AWS Secrets Manager**: Uses the AWS SDK v3 to fetch JSON-encoded payloads. Credentials and region can be supplied via environment variables or the optional cloud block in the configuration [AWS Secrets Manager Overview](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html).
- **MongoDB CSFLE**: Persists secrets in an encrypted collection using Client-Side Field Level Encryption, automatically generating data keys when needed and supporting local or AWS KMS providers [MongoDB CSFLE Guide](https://www.mongodb.com/docs/manual/core/csfle/).

## 🔒 Security foundations
- Every operation is wrapped with Kozen logging metadata (`flow`, `category`, and controller source identifiers) to simplify auditing.
- Secrets are fetched lazily and can fall back to environment variables, reducing noisy failures in hybrid setups.
- MongoDB secrets are encrypted at rest and can reuse existing key vault namespaces and alternate key names.

## 🗺️ Roadmap vaults to watch
Kozen-Secret is designed to grow. The most requested secret managers that are not yet implemented but are on the product roadmap include:
- Azure Key Vault
- Google Cloud Secret Manager
- HashiCorp Vault
- CyberArk Conjur
- 1Password Secrets Automation

---

← Previous: [Home](https://github.com/mongodb-industry-solutions/kozen-secret/wiki/Home) | Next: [Get-Started](https://github.com/mongodb-industry-solutions/kozen-secret/wiki/Get-Started) →
