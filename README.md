# AWS Automation: CLI, SDK, and Access Keys

While the AWS Management Console is well suited for interactive exploration, manual browser workflows do not scale for recurring operational tasks such as batch uploads, automated backend file storage, or scheduled instance shutdowns. Programmatic AWS automation relies on three core components—the **AWS CLI**, **AWS SDKs**, and **Access Keys** (alongside modern temporary credentials)—to interact with AWS services reliably and securely.

## How AWS Requests Work: The Shared API Model

Every action in AWS is an HTTPS API call sent to a service endpoint (such as `s3.amazonaws.com`). Regardless of the tool used, AWS processes the same underlying API requests; the only difference is the interface packaging the request and the credentials authenticating it.

| Component | Interface / Role | Primary Audience |
| :--- | :--- | :--- |
| **AWS Management Console** | Web browser UI | Interactive users exploring or managing resources manually |
| **AWS CLI** | Terminal commands and shell scripts | Developers, DevOps engineers, and CI/CD pipelines |
| **AWS SDK** | Language-specific code libraries (Python, JavaScript, Java, etc.) | Backend applications, microservices, and serverless functions |
| **Access Keys** | Cryptographic credentials (digital signatures) | Authenticating programmatic callers and verifying permissions |

> **Takeaway:** Separate the **interface** (Console, CLI, SDK) from the **identity** (Access Keys or IAM Roles). All interfaces talk to the exact same AWS APIs.

## AWS CLI (Command Line Interface)

The AWS CLI is an open-source tool for managing AWS services directly from a terminal. **AWS CLI v2** (the current standard) translates human-readable commands into authenticated HTTPS API requests, sends them to AWS, and returns structured output—typically JSON—for inspection or downstream scripting.

### Core Advantages

- **Speed:** Querying or updating multiple resources (such as checking 20 EC2 instances) takes a single command rather than navigating multiple console pages.
- **Repeatability:** Commands can be stored in `.sh` scripts so complex operations execute identically every time.
- **Automation:** CI/CD pipelines (such as GitHub Actions) use the CLI to upload build artifacts or invalidate caches after deployments.

### Example: Deploying a Static Site to Amazon S3

Instead of uploading files manually through the console, a single CLI command synchronizes a local build directory with an S3 bucket:

```bash
aws s3 sync ./dist s3://my-portfolio-bucket --delete
```

This command compares `./dist` with the target bucket, uploads only modified or new files, and removes files from S3 that no longer exist locally. Pairing this with a CloudFront cache invalidation command completes the deployment in seconds.

> **Takeaway:** Use the AWS CLI for ad-hoc administration, shell scripting, and CI/CD automation steps.

**Architecture diagram:** [Open the diagram](./diagrams/aws_cli_dark.png)


## AWS SDK (Software Development Kit)

Shelling out to CLI commands from inside an application is slow, fragile, and difficult to parse. An **AWS SDK** solves this by providing a native, language-specific library that integrates directly into application code. AWS maintains official SDKs for Python (**Boto3**), JavaScript/Node.js, Java, Go, .NET, Ruby, Rust, Swift, and more.

### What the SDK Handles Automatically

- **Request Signing:** Cryptographically signs every request using **Signature Version 4 (SigV4)**.
- **Serialization:** Formats requests and parses responses according to exact XML/JSON schemas.
- **Resilience:** Automatically retries failed requests with exponential backoff during transient network issues.
- **Pagination:** Handles multi-page responses when AWS returns large result sets.
- **Native Abstractions:** Exposes idiomatic methods (such as `s3.put_object()` in Python) with structured error handling.

### Example: Uploading an Invoice with Python (Boto3)

In an e-commerce backend, completing a purchase might generate a PDF receipt, upload it to a private S3 bucket, record the order in Amazon DynamoDB, and trigger a confirmation email via Amazon SES:

```python
import boto3

s3 = boto3.client("s3")

s3.upload_file(
    Filename="invoices/order_1042.pdf",
    Bucket="my-store-private-invoices",
    Key="2026/11/order_1042.pdf"
)
```

Notice that no credentials appear in the code—the SDK resolves them automatically from the runtime environment.

> **Takeaway:** Use an AWS SDK whenever AWS operations are embedded directly inside application logic.

**Architecture diagram:** [Open the diagram](./diagrams/aws_sdk_dark.png)

## AWS Access Keys

Access Keys are long-term credential pairs used to authenticate programmatic requests made via the AWS CLI or SDKs.

| Segment | Example Format | Function |
| :--- | :--- | :--- |
| **Access Key ID** | `AKIAIOSFODNN7EXAMPLE` | Identifies *who* is making the request (analogous to a username). |
| **Secret Access Key** | `wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY` | Signs requests locally (analogous to a password). Shown **only once** at creation. |

### How Request Signing Works

Your Secret Access Key is **never sent over the network** to AWS:

1. The CLI or SDK collects the request metadata (service, timestamp, parameters) and computes a local cryptographic hash (digital signature) using your Secret Access Key.
2. It transmits the request along with your Access Key ID and the computed signature.
3. AWS looks up the corresponding Secret Access Key server-side, recomputes the signature, and verifies that both signatures match.

Intercepting a request in transit does not reveal the Secret Access Key, though an exposed key pair can still be replayed or abused if leaked.

### Common Use Case

Workloads running outside AWS—such as an on-premises server or a third-party WordPress backup plugin pushing daily backups to Amazon S3—do not have a native AWS identity. In these cases, create a dedicated IAM user (e.g., `wp-backup-bot`), attach a strict policy permitting writes only to that specific S3 bucket, and configure its Access Key pair in the external tool.

> **Takeaway:** Access Keys authenticate requests through local cryptographic signing, never by transmitting the secret key in transit.

**Architecture diagram:** [Open the diagram](./diagrams/access_keys_dark.png)

## Default Credential Provider Chain

Both the AWS CLI and AWS SDKs locate credentials automatically by checking sources in a predictable order called the **credential provider chain**:

| Priority | Credential Source | Details |
| :--- | :--- | :--- |
| **1** | **Environment Variables** | `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, and optionally `AWS_SESSION_TOKEN` |
| **2** | **Shared Credentials & Config Files** | `~/.aws/credentials` and `~/.aws/config` (created automatically by `aws configure`) |
| **3** | **IAM Identity Center / SSO Cache** | Short-lived credentials cached after signing in via `aws sso login` |
| **4** | **Compute Environment Roles** | Temporary role credentials fetched automatically via IMDS or container credentials on EC2, ECS, or Lambda |

> **Takeaway:** Because of the credential provider chain, the exact same application code runs unchanged locally (using `~/.aws/config`) and in AWS production (using an attached IAM Role).

**Architecture diagram:** [Open the diagram](./diagrams/cred_prov_dark.png)

## Quick Comparison: CLI vs. SDK vs. Access Keys

| Concept | Meaning | Who / What Uses It | Primary Use Case |
| :--- | :--- | :--- | :--- |
| **AWS CLI** | Open-source tool for accessing AWS services via terminal commands | Developers, DevOps engineers, shell scripts | Administrative tasks, automation scripts, CI/CD steps |
| **AWS SDK** | Language-specific code libraries (Boto3, JS SDK, etc.) for AWS services | Backend apps, Lambda functions, microservices | Embedding AWS operations directly inside application logic |
| **Access Keys** | Long-term credential pair (Access Key ID + Secret Access Key) | IAM Users (typically external apps or legacy scripts) | Authenticating programmatic requests when temporary roles are unavailable |

## Security Best Practices: Prefer Temporary Credentials

Static Access Keys should be treated as a **last resort, not the default**. Leaked long-term keys accidentally committed to public repositories can be exploited within minutes.

AWS IAM best practices strongly recommend **temporary security credentials** issued by the **AWS Security Token Service (AWS STS)**. These include an Access Key ID, Secret Access Key, and Session Token that automatically expire after a short window (**15 minutes to 12 hours**).

### Recommended Alternatives to Static Access Keys

| Environment | Recommended Approach | How It Works |
| :--- | :--- | :--- |
| **Inside AWS** (EC2, Lambda, ECS) | **IAM Roles** | Attach an IAM Role to the compute resource; AWS automatically rotates temporary credentials with zero stored keys. |
| **Local Development** (AWS CLI) | **AWS IAM Identity Center** (`aws configure sso`) | Authenticate through the browser with MFA to receive short-lived CLI session credentials. |
| **External CI/CD** (e.g., GitHub Actions) | **OIDC Federation** | Temporarily assume an IAM Role during deployment without storing permanent secrets in repositories. |

**Architecture diagram:** [Open the diagram](./diagrams/conclusion_dark.png)

### Safeguards When Static Access Keys Are Unavoidable

If an on-premises server or third-party SaaS integration does not yet support IAM Roles or OIDC federation:

- **Never** create Access Keys for the AWS account root user.
- **Never** hardcode keys in source code or commit `.env` or `~/.aws/credentials` files to Git.
- **Rotate** keys regularly and delete unused keys immediately.
- **Enforce least privilege** so any compromised key has a minimal blast radius.

> **Takeaway:** Default to IAM Roles, IAM Identity Center (SSO), and OIDC federation. Reserve static Access Keys strictly for external workloads that cannot use temporary credentials.
