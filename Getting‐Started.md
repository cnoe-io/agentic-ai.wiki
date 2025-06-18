# 🚀 Getting Started with CNOE OSS Agents

You can run any CNOE OSS AI Platform Engineer with a single `docker run` command or use the provided `docker-compose.yml` to launch multiple agents at once.

Each agent requires necessary configuration in `.env` file.

---

## 🧠 Run AI Platform Engineer

1. **Clone the repository**

   ```bash
   git clone https://github.com/your-org/ai-platform-engineering.git
   cd ai-platform-engineering
   ```

2. **Configure environment variables**

   ```bash
   cp .env.example .env
   ```

   Update `.env` with your configuration.

---

## 🏁 Launch the System

1. **Start with Docker Compose**

   ```bash
   docker-compose up
   ```

---

## 💻 Run the CLI Client (Connect to A2A Agent)

Use the [agent-chat-cli](https://github.com/cnoe-io/agent-chat-cli) to interact with running agents:

### Using Docker (Host Network)

```bash
docker run -it --network=host ghcr.io/cnoe-io/agent-chat-cli:stable
```

### Using UVX (Clone and Run Locally)

```bash
uvx https://github.com/cnoe-io/agent-chat-cli.git <a2a|mcp>
```

---

## 🧩 Run the Backstage Plugin Client

> 🔧 The Backstage Jarvis Plugin (`agent-forge`) is published to backstage/community-plugins repository.
> Note: The `docker compose up` setup will bring-up the containerized plugin `docker run -p 3000:3000 ghcr.io/cnoe-io/backstage-plugin-agent-forge:latest`. 
> The instructions below are helpful for local development

* [[Agent Forge Plugin on GitHub](https://github.com/backstage/community-plugins/tree/main/workspaces/agent-forge)

```bash
git clone https://github.com/backstage/community-plugins
cd community-plugins/workspaces/agent-forge
```

```bash
yarn install
yarn start
```

---

## 🧱 Run Individual Sub-Agents

Each sub-agent runs independently and requires a `.env` file that includes both agent-specific configuration and LLM provider settings.

---

### 🤖 ⚙️ LLM Provider Configuration

Each agent supports one of the following LLM providers. Choose one and uncomment it in your `.env` file:

```env
########### LLM PROVIDER CONFIGURATION ###########

# --- AWS Bedrock ---
# LLM_PROVIDER=aws-bedrock
# AWS_ACCESS_KEY_ID=
# AWS_SECRET_ACCESS_KEY=
# AWS_REGION=
# AWS_BEDROCK_MODEL_ID="us.amazon.nova-pro-v1:0"
# AWS_BEDROCK_PROVIDER="amazon"

# --- Azure OpenAI ---
# LLM_PROVIDER=azure-openai
# AZURE_OPENAI_API_KEY=
# AZURE_OPENAI_ENDPOINT=
# AZURE_OPENAI_DEPLOYMENT=
# AZURE_OPENAI_API_VERSION=

# --- OpenAI ---
# LLM_PROVIDER=openai
# OPENAI_API_KEY=
# OPENAI_ENDPOINT=https://api.openai.com/v1
# OPENAI_MODEL_NAME=gpt-4o
```

> 💡 For the latest supported providers and `.env` examples, see:
> [https://github.com/cnoe-io/cnoe-agent-utils](https://github.com/cnoe-io/cnoe-agent-utils)

---

### 🔁 ArgoCD Agent

#### ⚙️ `.env` Configuration

```env
# === ArgoCD Agent Configuration ===
ARGOCD_TOKEN=
ARGOCD_API_URL=
ARGOCD_VERIFY_SSL=true
```

Combine this with the **LLM Provider Configuration** above in a single `.env` file.

#### ▶️ Run the ArgoCD Agent

```bash
docker pull ghcr.io/cnoe-io/agent-argocd:a2a-stable
docker run -p 8000:8000 -it \
  -v $(pwd)/.env:/app/.env \
  ghcr.io/cnoe-io/agent-argocd:a2a-stable
```

---

### 🧾 Atlassian Agent

#### ⚙️ `.env` Configuration

```env
# === Atlassian Agent Configuration ===
ATLASSIAN_TOKEN=
ATLASSIAN_EMAIL=
ATLASSIAN_API_URL=
```

Include the **LLM Provider Configuration** as well.

#### ▶️ Run the Atlassian Agent

```bash
docker pull ghcr.io/cnoe-io/agent-atlassian:a2a-stable
docker run -p 8000:8000 -it \
  -v $(pwd)/.env:/app/.env \
  ghcr.io/cnoe-io/agent-atlassian:a2a-stable
```

---

### 🧑‍💻 GitHub Agent

#### ⚙️ `.env` Configuration

```env
# === GitHub Agent Configuration ===
GITHUB_PERSONAL_ACCESS_TOKEN=
```

Include the **LLM Provider Configuration** in the same `.env`.

#### ▶️ Run the GitHub Agent

```bash
docker pull ghcr.io/cnoe-io/agent-github:a2a-stable
docker run -p 8000:8000 -it \
  -v $(pwd)/.env:/app/.env \
  -v /var/run/docker.sock:/var/run/docker.sock \
  ghcr.io/cnoe-io/agent-github:a2a-stable
```

---

### 🚨 PagerDuty Agent

#### ⚙️ `.env` Configuration

```env
# === PagerDuty Agent Configuration ===
PAGERDUTY_API_KEY=
PAGERDUTY_API_URL=https://api.pagerduty.com
```

Add the LLM block to the same `.env` file.

### ▶️ Run the PagerDuty Agent

```bash
docker pull ghcr.io/cnoe-io/agent-pagerduty:a2a-stable
docker run -p 8000:8000 -it \
  -v $(pwd)/.env:/app/.env \
  ghcr.io/cnoe-io/agent-pagerduty:a2a-stable
```

---

## 💬 Slack Agent

### ⚙️ `.env` Configuration

```env
# === Slack Agent Configuration ===
SLACK_BOT_TOKEN=
SLACK_APP_TOKEN=
SLACK_SIGNING_SECRET=
SLACK_CLIENT_SECRET=
SLACK_TEAM_ID=
```

Don’t forget to include the LLM provider block in your `.env`.

### ▶️ Run the Slack Agent

```bash
docker pull ghcr.io/cnoe-io/agent-slack:a2a-stable
docker run -p 8000:8000 -it \
  -v $(pwd)/.env:/app/.env \
  ghcr.io/cnoe-io/agent-slack:a2a-stable
```

---

## 📘 Per-Agent Documentation

Refer to each agent’s README for advanced usage and troubleshooting:

* [[Agent ArgoCD](https://github.com/cnoe-io/agent-argocd)](https://github.com/cnoe-io/agent-argocd)
* [[Agent Atlassian (Jira/Confluence)](https://github.com/cnoe-io/agent-atlassian)](https://github.com/cnoe-io/agent-atlassian)
* [[Agent GitHub](https://github.com/cnoe-io/agent-github)](https://github.com/cnoe-io/agent-github)
* [[Agent PagerDuty](https://github.com/cnoe-io/agent-pagerduty)](https://github.com/cnoe-io/agent-pagerduty)
* [[Agent Slack](https://github.com/cnoe-io/agent-slack)](https://github.com/cnoe-io/agent-slack)