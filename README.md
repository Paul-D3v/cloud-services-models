# ☁️ Cloud Service Providers and Models

> **Course:** Cloud Computing | **Due:** March 22, 2026

---

## Table of Contents

1. [IaaS, PaaS, and SaaS — Real-World Examples](#1-iaas-paas-and-saas--real-world-examples)
2. [Major Cloud Providers — AWS vs GCP](#2-major-cloud-providers--aws-vs-gcp)
3. [Managed Service Setup — AWS Elastic Beanstalk](#3-managed-service-setup--aws-elastic-beanstalk)
4. [Key Takeaways](#4-key-takeaways)

---

## 1. IaaS, PaaS, and SaaS — Real-World Examples

Cloud computing services are typically categorized into three models depending on how much of the underlying infrastructure is abstracted away from the user.

### 🏗️ IaaS — Infrastructure as a Service

The provider supplies virtualized computing resources over the internet. The user manages the OS, middleware, runtime, and applications.

| Example | Provider | How It's Used Daily |
|---|---|---|
| **EC2** | AWS | Spinning up virtual servers to host web apps |
| **Google Compute Engine** | GCP | Running custom VMs for data processing |
| **Azure Virtual Machines** | Microsoft Azure | Hosting enterprise applications |
| **DigitalOcean Droplets** | DigitalOcean | Affordable VPS for personal/dev projects |

**Key Characteristic:** You manage everything above the hypervisor. Maximum flexibility, maximum responsibility.

---

### 🧩 PaaS — Platform as a Service

The provider manages infrastructure, OS, and runtime. The user focuses purely on building and deploying applications.

| Example | Provider | How It's Used Daily |
|---|---|---|
| **Elastic Beanstalk** | AWS | Deploy web apps without managing servers |
| **App Engine** | GCP | Auto-scaling web apps with zero server config |
| **Heroku** | Salesforce | Push-to-deploy for small/medium web projects |
| **Vercel / Netlify** | Independent | Frontend deployments triggered by Git push |

**Key Characteristic:** You bring the code; the platform handles deployment, scaling, and maintenance.

---

### 📦 SaaS — Software as a Service

Fully managed software accessible via browser or API. No infrastructure or platform management required.

| Example | Provider | How It's Used Daily |
|---|---|---|
| **Gmail / Google Workspace** | Google | Email, docs, and collaboration |
| **Microsoft 365** | Microsoft | Word, Excel, Teams — all cloud-hosted |
| **Slack** | Salesforce | Team messaging and integrations |
| **Zoom** | Zoom Video | Video conferencing without local servers |
| **Notion** | Notion Labs | Notes, wikis, and project tracking |

**Key Characteristic:** You consume the software. No deployment, no patching, no infrastructure.

---

### 📊 Visual Summary

```
                USER MANAGES ◄─────────────────────────── PROVIDER MANAGES
┌────────────────┬────────────────┬────────────────────────────────────────┐
│      IaaS      │      PaaS      │                 SaaS                   │
├────────────────┼────────────────┼────────────────────────────────────────┤
│ Application ✅  │ Application ✅  │                                        │
│ Runtime     ✅  │ Runtime     ☁️  │         Everything is                  │
│ OS          ✅  │ OS          ☁️  │         managed by                     │
│ Networking  ☁️  │ Networking  ☁️  │         the provider ☁️                 │
│ Hardware    ☁️  │ Hardware    ☁️  │                                        │
└────────────────┴────────────────┴────────────────────────────────────────┘
  ✅ = User manages    ☁️ = Provider manages
```

---

## 2. Major Cloud Providers — AWS vs GCP

### Amazon Web Services (AWS)

**Founded:** 2006 | **Market Share:** ~31% (largest globally)

AWS is the most mature and widely adopted cloud platform, offering over 200 fully featured services.

#### Core Offerings

| Category | Service | Description |
|---|---|---|
| Compute | EC2, Lambda, ECS | VMs, serverless functions, containers |
| Storage | S3, EBS, Glacier | Object, block, and archival storage |
| Database | RDS, DynamoDB, Aurora | Relational, NoSQL, and serverless DB |
| Networking | VPC, Route 53, CloudFront | Virtual networks, DNS, CDN |
| PaaS | Elastic Beanstalk | Managed app deployment |
| ML/AI | SageMaker, Rekognition | ML training and vision APIs |

#### Strengths
- Largest service catalog in the industry
- Extensive global infrastructure (33 regions, 105 availability zones)
- Mature ecosystem with deep third-party integrations
- Strong enterprise support and compliance certifications

#### Pricing Model
- Pay-as-you-go; Reserved Instances for discounts up to 75%
- Free Tier available (12 months + always-free services)

---

### Google Cloud Platform (GCP)

**Founded:** 2008 | **Market Share:** ~12%

GCP is built on the same infrastructure that powers Google Search and YouTube, with particular strengths in data analytics and AI.

#### Core Offerings

| Category | Service | Description |
|---|---|---|
| Compute | Compute Engine, Cloud Run, GKE | VMs, serverless containers, Kubernetes |
| Storage | Cloud Storage, Persistent Disk | Object and block storage |
| Database | Cloud SQL, Firestore, BigQuery | Relational, NoSQL, and analytics |
| Networking | Cloud VPC, Cloud CDN, Cloud DNS | Networking and delivery |
| PaaS | App Engine | Fully managed app platform |
| ML/AI | Vertex AI, AutoML, Gemini API | End-to-end ML platform |

#### Strengths
- Industry-leading data analytics (BigQuery)
- Best-in-class Kubernetes support (GKE — Google invented Kubernetes)
- Strong AI/ML tooling powered by Google Research
- Competitive pricing, especially for sustained use discounts (automatic)

#### Pricing Model
- Per-second billing for most compute services
- Sustained use discounts applied automatically (no reservation needed)
- $300 free credit for new accounts

---

### AWS vs GCP — Side-by-Side Comparison

| Feature | AWS | GCP |
|---|---|---|
| Market Share | ~31% | ~12% |
| Global Regions | 33 | 40 |
| Free Tier | 12-month + always-free | $300 credit + always-free |
| PaaS Option | Elastic Beanstalk | App Engine |
| Kubernetes | EKS (managed) | GKE (best-in-class) |
| AI/ML | SageMaker | Vertex AI |
| Data Analytics | Redshift | BigQuery (stronger) |
| Pricing Simplicity | Complex | More straightforward |
| Documentation | Extensive | Clean and modern |
| Best For | General enterprise workloads | Data-heavy and AI/ML workloads |

---

## 3. Managed Service Setup — AWS Elastic Beanstalk

AWS Elastic Beanstalk is a PaaS offering that automatically handles deployment, capacity provisioning, load balancing, auto-scaling, and health monitoring.

### Prerequisites

- AWS account with IAM user (AdministratorAccess or ElasticBeanstalkFullAccess)
- AWS CLI installed and configured
- Python 3.x or Node.js installed locally
- EB CLI installed

---

### Step 1 — Install the EB CLI

```bash
pip install awsebcli --upgrade
eb --version
# EB CLI 3.22.1 (Python 3.14.2)
```

---

### Step 2 — Configure AWS CLI

```bash
aws configure
# Enter your:
# AWS Access Key ID
# AWS Secret Access Key
# Default region: us-west-2
# Output format: json
```

> ⚠️ Never commit your AWS credentials to GitHub. Add `.aws/` to your `.gitignore`.

---

### Step 3 — Create a Sample Application

Create a simple Node.js app (or use Python/any supported platform):

```bash
mkdir my-eb-app && cd my-eb-app
```

Create `app.js`:

```javascript
const http = require('http');

const server = http.createServer((req, res) => {
  res.writeHead(200, { 'Content-Type': 'text/plain' });
  res.end('Hello from AWS Elastic Beanstalk!\n');
});

server.listen(process.env.PORT || 8080, () => {
  console.log('Server running on port', process.env.PORT || 8080);
});
```

Create `package.json`:

```json
{
  "name": "my-eb-app",
  "version": "1.0.0",
  "scripts": {
    "start": "node app.js"
  }
}
```

---

### Step 4 — Initialize Elastic Beanstalk

```bash
eb init
```

You will be prompted to:
1. Select a region (e.g., `us-west-2`)
2. Create a new application or select existing
3. Choose a platform: select **Node.js**
4. Choose platform version (latest recommended)
5. Set up SSH (optional but recommended for debugging)

---

### Step 5 — Create an Environment and Deploy

```bash
eb create my-env-prod
```

This command provisions real AWS infrastructure. In this deployment:
- **Environment ID:** `e-qn3ne93fwb`
- **Platform:** Node.js 24 running on 64bit Amazon Linux 2023/6.9.0
- **Region:** `us-west-2` (Oregon)
- **Instance type:** `t3.micro`
- **App version:** `app-260318_040556679223` (uploaded to S3)

Resources automatically created:
- S3 bucket for app version storage
- EC2 instance (`i-04c0945a5f0a5dbb4`)
- Auto Scaling Group with scale-up and scale-down policies
- Application Load Balancer
- CloudWatch alarms (high/low CPU)
- Security groups

Deployment takes 3–5 minutes with real-time logs in the terminal.

---

### Step 6 — Open the Application

```bash
eb open
```

This launches your app in the browser using the auto-generated Elastic Beanstalk URL.
The live URL for this deployment was:
`http://my-env-prod.eba-myepmwct.us-west-2.elasticbeanstalk.com`

> ⚠️ This environment has since been terminated (see Step 9). See `screenshots/eb-open.png` for proof of the live deployment.

---

### Step 7 — View Logs and Health

```bash
# View application health
eb health

# Stream application logs
eb logs

# Open the EB console in your browser
eb console
```

---

### Step 8 — Update and Redeploy

After making changes to your code:

```bash
eb deploy
```

Elastic Beanstalk performs a rolling update with zero downtime by default.

---

### Step 9 — Terminate the Environment (Avoid Charges)

```bash
eb terminate my-env-prod
```

> 💡 Always terminate unused environments to avoid AWS charges.

---

### Elastic Beanstalk Architecture Overview

```
          ┌─────────────────────────────────────┐
          │        Elastic Beanstalk             │
          │                                     │
 User ──► │  Load Balancer (ELB)                │
          │       │                             │
          │  ┌────▼────┐    ┌─────────┐         │
          │  │  EC2 #1  │    │  EC2 #2  │  ...  │
          │  │ (App)   │    │ (App)   │         │
          │  └─────────┘    └─────────┘         │
          │       │                             │
          │  Auto Scaling Group                 │
          │       │                             │
          │  CloudWatch (Monitoring)            │
          └─────────────────────────────────────┘
                  │
          S3 (App Version Storage)
```

---

### Screenshots to Include in Your Repository

Add the following screenshots to a `/screenshots` folder in your repo:

| Screenshot | What It Shows |
|---|---|
| `cli-versions.png` | AWS CLI 2.34.11 and EB CLI 3.22.1 verified in terminal |
| `eb-init.png` | Terminal output of `eb init` — app and platform selected |
| `eb-create.png` | Full deployment log from `eb create my-env-prod` |
| `eb-open.png` | Browser showing live app at the Beanstalk URL |
| `eb-health.png` | `eb health` output showing Ok status, 100% 2xx, t3.micro instance |
| `eb-console.png` | AWS Console showing the Beanstalk application |
| `eb-terminate.png` | Terminal output of `eb terminate` — all resources deleted |

---

## 4. Key Takeaways

| Concept | Summary |
|---|---|
| **IaaS** | Raw infrastructure — you manage OS and above (EC2, GCE) |
| **PaaS** | Managed platform — you manage only your code (Beanstalk, App Engine) |
| **SaaS** | Managed software — you just use it (Gmail, Slack, Zoom) |
| **AWS** | Most mature, largest service catalog, best for general enterprise use |
| **GCP** | Best for AI/ML and data analytics; clean pricing model |
| **Elastic Beanstalk** | Deploy web apps in minutes without managing infrastructure |

---

## Repository Structure

```
cloud-services-models/
├── README.md               ← This file
├── my-eb-app/
│   ├── app.js              ← Sample Node.js application
│   └── package.json
└── screenshots/
    ├── cli-versions.png
    ├── eb-init.png
    ├── eb-create.png
    ├── eb-open.png
    ├── eb-health.png
    ├── eb-console.png
    └── eb-terminate.png
```

---

> **Author:** [Your Name] | **Course:** Cloud Computing | **Date:** March 2026
