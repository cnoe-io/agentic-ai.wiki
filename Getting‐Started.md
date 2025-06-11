# 🚀 Getting Started with CNOE OSS Agents

You can run any CNOE OSS Agent with a single `docker run` command, or use the `docker-compose.yml` below to launch multiple agents at once.
Each agent needs its own `.env` file with the required configuration.

---

## 1. Prepare Your Environment Files

**For each agent, create a corresponding `.env` file.**
Sample `.env` templates for all three major LLM providers are shown below.
Pick the section for **AWS Bedrock**, **Azure OpenAI**, or **OpenAI** and fill in your credentials.

> 💡 **For a detailed and up-to-date list of additional LLM providers and their config options, check:**
> [https://github.com/cnoe-io/cnoe-agent-utils](https://github.com/cnoe-io/cnoe-agent-utils)

---
## ArgoCD Agent

### Setup `.env.argocd` 

> **Note:** Choose one LLM Provider below

```env
# Common agent configuration
ARGOCD_TOKEN=
ARGOCD_API_URL=
ARGOCD_VERIFY_SSL=true

########### LLM PROVIDER SELECTION ############

# --- Use AWS Bedrock ---
# LLM_PROVIDER=aws-bedrock
# AWS_ACCESS_KEY_ID=
# AWS_SECRET_ACCESS_KEY=
# AWS_REGION=
# AWS_BEDROCK_MODEL_ID="us.amazon.nova-pro-v1:0"
# AWS_BEDROCK_PROVIDER="amazon"

# --- OR Use Azure OpenAI ---
# LLM_PROVIDER=azure-openai
# AZURE_OPENAI_API_KEY=
# AZURE_OPENAI_ENDPOINT=
# AZURE_OPENAI_DEPLOYMENT=
# AZURE_OPENAI_API_VERSION=

# --- OR Use OpenAI ---
# LLM_PROVIDER=openai
# OPENAI_API_KEY=
# OPENAI_ENDPOINT=https://api.openai.com/v1
# OPENAI_MODEL_NAME=gpt-4o
```

### Run ArgoCD Agent

```
docker pull ghcr.io/cnoe-io/agent-argocd:a2a-stable && docker run -p 0.0.0.0:8000:8000 -it \
  -v $(pwd)/.env.argocd:/app/.env \
  ghcr.io/cnoe-io/agent-argocd:a2a-stable
```

---

## Atlassian Agent

### Setup `.env.atlassian`

> **Note:** Update agent-specific variables; the LLM section is the same for all agents.

```env
ATLASSIAN_TOKEN =
ATLASSIAN_EMAIL=
ATLASSIAN_API_URL=

```

### Run Atlassian Agent

```
docker pull ghcr.io/cnoe-io/agent-atlassian:a2a-stable && docker run -p 0.0.0.0:8000:8000 -it \
  -v $(pwd)/.env.atlassian:/app/.env \
  ghcr.io/cnoe-io/agent-atlassian:a2a-stable
```
---

## Github Agent

#### Setup `.env.github`

> **Note:** Update agent-specific variables; the LLM section is the same for all agents.

```env
GITHUB_PERSONAL_ACCESS_TOKEN=
```

#### Run GitHub Agent

```
docker pull ghcr.io/cnoe-io/agent-github:a2a-stable && docker run -p 0.0.0.0:8000:8000 -it \
  -v $(pwd)/.env.github:/app/.env \
  -v /var/run/docker.sock:/var/run/docker.sock \
  ghcr.io/cnoe-io/agent-github:a2a-stable
```

---

## PagerDuty Agent

### Setup `.env.pagerduty`

> **Note:** Update agent-specific variables; the LLM section is the same for all agents.

```env
PAGERDUTY_API_KEY=<your-pagerduty-key>
PAGERDUTY_API_URL=https://api.pagerduty.com
```

#### Run PagerDuty Agent
```
docker pull ghcr.io/cnoe-io/agent-pagerduty:a2a-stable && docker run -p 0.0.0.0:8000:8000 -it \
  -v $(pwd)/.env.pagerduty:/app/.env \
  ghcr.io/cnoe-io/agent-pagerduty:a2a-stable
```

## Slack Agent

### Setup `.env.slack`

> **Note:** Update agent-specific variables; the LLM section is the same for all agents.

```env
SLACK_BOT_TOKEN=<your-bot-token>
SLACK_APP_TOKEN=<your-app-token>
SLACK_SIGNING_SECRET=<your-signing-secret>
SLACK_CLIENT_SECRET=<your-client-secret>
SLACK_TEAM_ID=<your-team-id>
```

### Run Slack Agent

```
docker pull ghcr.io/cnoe-io/agent-slack:a2a-stable && docker run -p 0.0.0.0:8000:8000 -it \
  -v $(pwd)/.env.slack:/app/.env \
  ghcr.io/cnoe-io/agent-slack:a2a-stable
```

---

## Run the CLI Client

Use the [agent-chat-cli](https://github.com/cnoe-io/agent-chat-cli) to interact with the agent:

### Running with Docker

```bash
# Use --network=host to connect to A2A agent on host network
docker run -it --network=host ghcr.io/cnoe-io/agent-chat-cli:stable
```

### Running with UVX

```bash
uvx https://github.com/cnoe-io/agent-chat-cli.git <a2a|mcp>
```

---

## Run the Backstage plugin Client

**Note:** Backstage Jarvis Plugin (agent-forge) is currently under view by community-plugins repo. This is a forked repo of the upstream community-plugins. This repo is used for upstream contribution review.

- [Backstage Agent Forge Plugin](https://github.com/cisco-eti/community-plugins/tree/plugin-agent-forge/workspaces/agent-forge) 

```
git clone https://github.com/cnoe-io/community-plugins -b plugin-agent-forge
cd community-plugins/workspaces/agent-forge
```

```
yarn install
yarn start
```

---
**For advanced setup and troubleshooting, see each agent’s README:**

* [Agent ArgoCD](https://github.com/cnoe-io/agent-argocd)
* [Agent Atlassian (Jira/Confluence)](https://github.com/cnoe-io/agent-atlassian)
* [Agent GitHub](https://github.com/cnoe-io/agent-github)
* [Agent PagerDuty](https://github.com/cnoe-io/agent-pagerduty)
* [Agent Slack](https://github.com/cnoe-io/agent-slack)

---

> 💡 **Find the latest provider support matrix and environment variable examples at:**
> [https://github.com/cnoe-io/cnoe-agent-utils](https://github.com/cnoe-io/cnoe-agent-utils)

---