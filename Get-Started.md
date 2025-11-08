# 🚀 Get Started

Follow these steps to install, configure, and run Kozen-Secret locally or in your automation environments.

## 📥 1. Install

Add Kozen-Secret to your project alongside the Kozen core runtime.

```shell
npm install @mongodb-solution-assurance/kozen-secret
```

Verify that Kozen CLI lists the secret module commands.

```shell
npx kozen --action=help
npx kozen --action=secret:help
```

## 🧩 2. Wire the controller

Declare the secret controller in your Kozen configuration (JSON or TypeScript). The default `ioc.json` shipped with the module binds the `secret:manager` service and its AWS/MongoDB delegates. You can reuse it or create your own minimal file, for example:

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

Point Kozen to this file when you run it (for example with `--config=./secret.ioc.json`).

## 📝 3. Set environment defaults

Create an `.env` file (or export variables directly) to preload your preferred command options.

```env
KOZEN_MODULE_LOAD=@mongodb-solution-assurance/kozen-secret
KOZEN_ACTION=secret:get
KOZEN_STACK=dev
KOZEN_PROJECT=sample-app

KOZEN_SM_KEY=PAYMENT_API_KEY
KOZEN_SM_VAL=sk_test_abc123
KOZEN_SM_DRIVER=mdb
KOZEN_SM_ALT=kozen-secrets.alt

AWS_ACCESS_KEY_ID=...               # used by AWS Secrets Manager
AWS_SECRET_ACCESS_KEY=...
MDB_URI=mongodb+srv://user:pass@cluster.mongodb.net/?retryWrites=true&w=majority
MDB_MASTER_KEY=BASE64_MASTER_KEY    # optional local KMS key override
```

Load the variables before calling Kozen:

```shell
npx kozen --action=secret:metadata --envFile=.env
```

## 🔐 4. Save a secret

Store or update a secret using the CLI. The driver is resolved from the IoC options but can be overridden at runtime.

```shell
npx kozen --action=secret:set --key=PAYMENT_API_KEY --value="sk_live_example" --driver=mdb
```

When MongoDB is active, the value is encrypted at rest and the controller logs the flow identifier for traceability.

## 🔍 5. Retrieve a secret

Fetch the stored secret through the CLI or from MCP-aware assistants.

```shell
# CLI
npx kozen --action=secret:get --key=PAYMENT_API_KEY --driver=mdb

# MCP tools (pseudo invocation)
kozen_secret_select => { "key": "PAYMENT_API_KEY" }
```

The MCP `kozen_secret_save` tool mirrors the CLI `set` command, enabling assistants to rotate credentials programmatically while reusing the same validation logic.

---

← Previous: [Introduction](https://github.com/mongodb-industry-solutions/kozen-secret/wiki/Introduction) | Next: [Configuration](https://github.com/mongodb-industry-solutions/kozen-secret/wiki/Configuration)
