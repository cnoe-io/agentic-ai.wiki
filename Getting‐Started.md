# 🚀 Getting Started with CNOE OSS Agents

You can run any CNOE OSS Agent with a single `docker run` command, or use the `docker-compose.yml` below to launch multiple agents at once.
Each agent requires its own `.env` file with the necessary configuration.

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

2. **Connect to the A2A agent (host network)**

   ```bash
   docker run -it --network=host ghcr.io/cnoe-io/agent-chat-cli:stable
   ```

   *Or, clone and run the chat client manually:*

   ```bash
   uvx https://github.com/cnoe-io/agent-chat-cli.git <a2a|mcp>
   ```

---

## ⚙️ Start Individual Agents

### 1. Prepare Your Environment Files

Each agent requires a separate `.env` file.
Below are sample templates for AWS Bedrock, Azure OpenAI, and OpenAI. Pick the provider relevant to your setup.

> 💡 **For a detailed and updated list of supported LLM providers and configuration options, visit:**
> [https://github.com/cnoe-io/cnoe-agent-utils](https://github.com/cnoe-io/cnoe-agent-utils)

---

## 🔁 ArgoCD Agent

### Set up `.env.argocd`

```env
# Common configuration
ARGOCD_TOKEN=
ARGOCD_API_URL=
ARGOCD_VERIFY_SSL=true

########### LLM PROVIDER SELECTION ############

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

### Run the ArgoCD Agent

```bash
docker pull ghcr.io/cnoe-io/agent-argocd:a2a-stable
docker run -p 8000:8000 -it \
  -v $(pwd)/.env.argocd:/app/.env \
  ghcr.io/cnoe-io/agent-argocd:a2a-stable
```

---

## 🧾 Atlassian Agent

### Set up `.env.atlassian`

```env
ATLASSIAN_TOKEN=
ATLASSIAN_EMAIL=
ATLASSIAN_API_URL=
```

### Run the Atlassian Agent

```bash
docker pull ghcr.io/cnoe-io/agent-atlassian:a2a-stable
docker run -p 8000:8000 -it \
  -v $(pwd)/.env.atlassian:/app/.env \
  ghcr.io/cnoe-io/agent-atlassian:a2a-stable
```

---

## 🧑‍💻 GitHub Agent

### Set up `.env.github`

```env
GITHUB_PERSONAL_ACCESS_TOKEN=
```

### Run the GitHub Agent

```bash
docker pull ghcr.io/cnoe-io/agent-github:a2a-stable
docker run -p 8000:8000 -it \
  -v $(pwd)/.env.github:/app/.env \
  -v /var/run/docker.sock:/var/run/docker.sock \
  ghcr.io/cnoe-io/agent-github:a2a-stable
```

---

## 🚨 PagerDuty Agent

### Set up `.env.pagerduty`

```env
PAGERDUTY_API_KEY=<your-pagerduty-key>
PAGERDUTY_API_URL=https://api.pagerduty.com
```

### Run the PagerDuty Agent

```bash
docker pull ghcr.io/cnoe-io/agent-pagerduty:a2a-stable
docker run -p 8000:8000 -it \
  -v $(pwd)/.env.pagerduty:/app/.env \
  ghcr.io/cnoe-io/agent-pagerduty:a2a-stable
```

---

## 💬 Slack Agent

### Set up `.env.slack`

```env
SLACK_BOT_TOKEN=<your-bot-token>
SLACK_APP_TOKEN=<your-app-token>
SLACK_SIGNING_SECRET=<your-signing-secret>
SLACK_CLIENT_SECRET=<your-client-secret>
SLACK_TEAM_ID=<your-team-id>
```

### Run the Slack Agent

```bash
docker pull ghcr.io/cnoe-io/agent-slack:a2a-stable
docker run -p 8000:8000 -it \
  -v $(pwd)/.env.slack:/app/.env \
  ghcr.io/cnoe-io/agent-slack:a2a-stable
```

---

## 💻 Run the CLI Client

Use the [[agent-chat-cli](https://github.com/cnoe-io/agent-chat-cli)](https://github.com/cnoe-io/agent-chat-cli) to interact with running agents:

### Using Docker

```bash
docker run -it --network=host ghcr.io/cnoe-io/agent-chat-cli:stable
```

### Using UVX

```bash
uvx https://github.com/cnoe-io/agent-chat-cli.git <a2a|mcp>
```

---

## 🧩 Run the Backstage Plugin Client

> 🔧 The Backstage Jarvis Plugin (agent-forge) is under review in the community-plugins repository.
> This is a fork used for upstream contribution.

* [[Agent Forge Plugin on GitHub](https://github.com/cisco-eti/community-plugins/tree/plugin-agent-forge/workspaces/agent-forge)](https://github.com/cisco-eti/community-plugins/tree/plugin-agent-forge/workspaces/agent-forge)

```bash
git clone https://github.com/cnoe-io/community-plugins -b plugin-agent-forge
cd community-plugins/workspaces/agent-forge
```

```bash
yarn install
yarn start
```

---

## 📘 Per-Agent Documentation

Refer to each agent’s README for advanced setup and troubleshooting:

* [[Agent ArgoCD](https://github.com/cnoe-io/agent-argocd)](https://github.com/cnoe-io/agent-argocd)
* [[Agent Atlassian (Jira/Confluence)](https://github.com/cnoe-io/agent-atlassian)](https://github.com/cnoe-io/agent-atlassian)
* [[Agent GitHub](https://github.com/cnoe-io/agent-github)](https://github.com/cnoe-io/agent-github)
* [[Agent PagerDuty](https://github.com/cnoe-io/agent-pagerduty)](https://github.com/cnoe-io/agent-pagerduty)
* [[Agent Slack](https://github.com/cnoe-io/agent-slack)](https://github.com/cnoe-io/agent-slack)

---

> 💡 **Latest provider matrix and environment variable samples available at:**
> [https://github.com/cnoe-io/cnoe-agent-utils](https://github.com/cnoe-io/cnoe-agent-utils)
