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

### Example `.env` for ArgoCD Agent (Choose ONE LLM Provider section)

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

---

### Sample `.env` files for other agents

Replace the agent-specific variables at the top; the LLM section is the same for all agents.

#### Atlassian Agent (`atlassian.env`)

```env
ATLASSIAN_TOKEN =
ATLASSIAN_EMAIL=
ATLASSIAN_API_URL=

# (Don't forget to add LLM Provider section as above)
```

#### Backstage Agent (`backstage.env`)

```env
BACKSTAGE_BASE_URL=
BACKSTAGE_AUTH_TOKEN=

# (Don't forget to add LLM Provider section as above)
```

#### GitHub Agent (`github.env`)

```env
GITHUB_PERSONAL_ACCESS_TOKEN =

# (Don't forget to add LLM Provider section as above)
```

#### PagerDuty Agent (`pagerduty.env`)

```env
PAGERDUTY_API_KEY=<your-pagerduty-key>
PAGERDUTY_API_URL=https://api.pagerduty.com

# (Don't forget to add LLM Provider section as above)
```

#### Slack Agent (`slack.env`)

```env
SLACK_BOT_TOKEN=<your-bot-token>
SLACK_APP_TOKEN=<your-app-token>
SLACK_SIGNING_SECRET=<your-signing-secret>
SLACK_CLIENT_SECRET=<your-client-secret>
SLACK_TEAM_ID=<your-team-id>

# (Don't forget to add LLM Provider section as above)
```

---

## 2. Docker Compose Configuration

Save this as `docker-compose.yml`:

```yaml
version: '3.8'

services:
  agent-argocd:
    image: ghcr.io/cnoe-io/agent-argocd:a2a-latest
    ports:
      - "8001:8000"
    volumes:
      - ./argocd.env:/app/.env
    restart: unless-stopped

  agent-atlassian:
    image: ghcr.io/cnoe-io/agent-atlassian:a2a-latest
    ports:
      - "8002:8000"
    volumes:
      - ./atlassian.env:/app/.env
    restart: unless-stopped

  agent-backstage:
    image: ghcr.io/cnoe-io/agent-backstage:a2a-latest
    ports:
      - "8003:8000"
    volumes:
      - ./backstage.env:/app/.env
    restart: unless-stopped

  agent-github:
    image: ghcr.io/cnoe-io/agent-github:a2a-latest
    ports:
      - "8004:8000"
    volumes:
      - ./github.env:/app/.env
    restart: unless-stopped

  agent-pagerduty:
    image: ghcr.io/cnoe-io/agent-pagerduty:a2a-latest
    ports:
      - "8005:8000"
    volumes:
      - ./pagerduty.env:/app/.env
    restart: unless-stopped

  agent-slack:
    image: ghcr.io/cnoe-io/agent-slack:a2a-latest
    ports:
      - "8006:8000"
    volumes:
      - ./slack.env:/app/.env
    restart: unless-stopped
```

---

## 3. Start All Agents

```bash
docker-compose up -d
```

Each agent will be available on its respective port.

---

## 4. Single Agent Quickstart

You can also run any agent individually. For example:

```bash
docker run -p 0.0.0.0:8000:8000 -it \
  -v $(pwd)/argocd.env:/app/.env \
  ghcr.io/cnoe-io/agent-argocd:a2a-latest
```

Replace the image and env file for other agents.

---
### Run the CLI Client

Use the [agent-chat-cli](https://github.com/cnoe-io/agent-chat-cli) to interact with the agent:

```bash
uvx https://github.com/cnoe-io/agent-chat-cli.git a2a
```
---
### Run the Backstage plugin Client

**Note:** Backstage Jarvis Plugin (agent-forge) is currently under view by community-plugins repo. This is a forked repo of the upstream community-plugins. This repo is used for upstream contribution review.

- [Backstage Agent Forge Plugin](https://github.com/cisco-eti/community-plugins/tree/plugin-agent-forge/workspaces/agent-forge) 

```
git clone https://github.com/cisco-eti/community-plugins -b plugin-agent-forge
cd workspaces/agent-forge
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