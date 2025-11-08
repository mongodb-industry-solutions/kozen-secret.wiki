# ⚙️ Configuration

This page explains how to tailor Kozen-Secret for your environments, covering CLI flags, environment variables, and provider-specific settings.

## 🛠️ Core CLI arguments
- `--module=secret`: Forces Kozen to route the request to the Secret controller when you use generic actions.
- `--action=secret:<command>`: Available commands are `set`, `get`, and `metadata`.
- `--key=<name>`: Identifier of the secret you want to manage. This is required for every command.
- `--value=<content>`: Mandatory for `set` operations; accepts strings or JSON payloads.
- `--driver=<aws|mdb>`: Chooses the backend delegate at runtime. Defaults to the type defined in the IoC configuration.
- `--stack=<id>` and `--project=<id>`: Optional tags used in logging and multi-tenant secret partitioning.
- `--config=<file>`: Points to the Kozen configuration (IoC) that wires the secret module.
- `--moduleLoad=@mongodb-solution-assurance/kozen-secret`: Loads Kozen-Secret on demand when the module is not already registered via environment variables.

## 🌐 Environment fallbacks
Kozen-Secret automatically reads environment variables when CLI flags are omitted. The most relevant keys are:
- `KOZEN_MODULE_LOAD`: Loads the secret module without passing the CLI flag.
- `KOZEN_ACTION`, `KOZEN_STACK`, `KOZEN_PROJECT`: Default Kozen execution context.
- `KOZEN_SM_KEY`, `KOZEN_SM_VAL`, `KOZEN_SM_DRIVER`: Preload the secret key, value, and driver. These values are applied by the `fill` helper in `SecretCLIController`.
- `KOZEN_SM_ALT`: Alternative key alias for MongoDB encryption data keys.
- `KOZEN_CONFIG`: Shortcut for the default configuration file path.

Provider credentials can also originate from environment variables:
- `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, and optionally `AWS_REGION` for AWS Secrets Manager.
- `MDB_URI` (or any variable referenced in `mdb.uri`) for MongoDB client connections.
- `MDB_MASTER_KEY` to override the local KMS base64 key when CSFLE is enabled.

## 🗄️ MongoDB CSFLE options
When the driver is `mdb`, the following options inside the `mdb` object control behavior:
- `uri`: Name of the environment variable that stores the MongoDB connection string.
- `database` / `collection`: Where encrypted secrets and key vault metadata live.
- `algorithm`: Optional CSFLE algorithm override (defaults to `AEAD_AES_256_CBC_HMAC_SHA_512-Random`).
- `keyAltName`: Alternate name for the generated data key. Falls back to `KOZEN_SM_ALT` or an automatic `<database>-<collection>.alt` value.
- `source`: Set to `cloud` when you want to reuse AWS KMS with your MongoDB deployment.

## ☁️ AWS Secrets Manager options
For the `aws` driver, the `cloud` block defines how the delegate builds the SDK client:
- `region`: AWS region used when the environment does not define `AWS_REGION`.
- `accessKeyId` / `secretAccessKey`: Environment variable names that hold the actual credentials (e.g., `AWS_ACCESS_KEY_ID`).

Note that the AWS delegate currently supports retrieval (`get`) operations. Writes must go through a future enhancement or your existing AWS management pipeline.

## 🧠 Advanced IoC configuration
Declare or override the module wiring by extending your Kozen IoC file. The following example mirrors the default `ioc.json` shipped with Kozen-Secret and can be copied into your project when you need custom defaults for cloud credentials or MongoDB namespaces.

```json
{
  "secret:manager": {
    "target": "SecretManager",
    "type": "class",
    "lifetime": "singleton",
    "path": "services",
    "args": [
      {
        "type": "mdb",
        "cloud": {
          "region": "us-east-1",
          "accessKeyId": "AWS_ACCESS_KEY_ID",
          "secretAccessKey": "AWS_SECRET_ACCESS_KEY"
        },
        "mdb": {
          "enabled": true,
          "database": "kozen",
          "collection": "secrets",
          "uri": "MDB_URI"
        }
      }
    ]
  }
}
```

Point Kozen to your IoC file when executing (`--config=./secret.ioc.json`) or rely on `KOZEN_CONFIG` so the CLI and MCP controllers resolve the correct services at startup.

## 📈 Logging and observability
- Every controller call emits structured logs with `flow`, `src`, and `category` so you can trace operations across distributed systems.
- Use Kozen log-level variables (`KOZEN_LOG_LEVEL`, `KOZEN_LOG_TYPE`) to tune verbosity when debugging secret resolution.

---

← Previous: [Get-Started](https://github.com/mongodb-industry-solutions/kozen-secret/wiki/Get-Started) | Next: [Home](https://github.com/mongodb-industry-solutions/kozen-secret/wiki/Home)
