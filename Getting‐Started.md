# 🚀 Getting Started with CNOE OSS Agents (Docker)

You can run any CNOE OSS Agent with a single `docker run` command, or use the `docker-compose.yml` below to launch multiple agents at once.
Each agent needs its own `.env` file with the required configuration.

---

## 1. Prepare Your Environment Files

**For each agent, create a corresponding `.env` file.**
Sample `.env` content for each agent is below.

---

### `argocd.env`

```env
LLM_PROVIDER=aws-bedrock
AGENT_NAME=ArgoCD

ARGOCD_TOKEN=
ARGOCD_API_URL=
ARGOCD_VERIFY_SSL=true

A2A_HOST=localhost
A2A_PORT=8000

AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_REGION=
AWS_BEDROCK_MODEL_ID="us.amazon.nova-pro-v1:0"
AWS_BEDROCK_PROVIDER="amazon"
```

---

### `atlassian.env`

```env
LLM_PROVIDER=aws-bedrock
AGENT_NAME=Atlassian

ATLASSIAN_API_TOKEN=
ATLASSIAN_EMAIL=
ATLASSIAN_SITE_URL=

A2A_HOST=localhost
A2A_PORT=8000

AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_REGION=
AWS_BEDROCK_MODEL_ID="us.amazon.nova-pro-v1:0"
AWS_BEDROCK_PROVIDER="amazon"
```

---

### `backstage.env`

```env
LLM_PROVIDER=aws-bedrock
AGENT_NAME=Backstage

BACKSTAGE_BASE_URL=
BACKSTAGE_AUTH_TOKEN=

A2A_HOST=localhost
A2A_PORT=8000

AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_REGION=
AWS_BEDROCK_MODEL_ID="us.amazon.nova-pro-v1:0"
AWS_BEDROCK_PROVIDER="amazon"
```

---

### `github.env`

```env
LLM_PROVIDER=aws-bedrock
AGENT_NAME=GitHub

GITHUB_TOKEN=
GITHUB_ORG=

A2A_HOST=localhost
A2A_PORT=8000

AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_REGION=
AWS_BEDROCK_MODEL_ID="us.amazon.nova-pro-v1:0"
AWS_BEDROCK_PROVIDER="amazon"
```

---

### `pagerduty.env`

```env
LLM_PROVIDER=aws-bedrock
AGENT_NAME=PagerDuty

PAGERDUTY_API_KEY=
PAGERDUTY_DEFAULT_USER_EMAIL=

A2A_HOST=localhost
A2A_PORT=8000

AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_REGION=
AWS_BEDROCK_MODEL_ID="us.amazon.nova-pro-v1:0"
AWS_BEDROCK_PROVIDER="amazon"
```

---

### `slack.env`

```env
LLM_PROVIDER=aws-bedrock
AGENT_NAME=Slack

SLACK_BOT_TOKEN=
SLACK_APP_TOKEN=
SLACK_SIGNING_SECRET=

A2A_HOST=localhost
A2A_PORT=8000

AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_REGION=
AWS_BEDROCK_MODEL_ID="us.amazon.nova-pro-v1:0"
AWS_BEDROCK_PROVIDER="amazon"
```

---

## 2. Docker Compose Configuration

Save this as `docker-compose.yml` in your working directory:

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

**For advanced setup and troubleshooting, see each agent’s README:**

* [[Agent ArgoCD](https://github.com/cnoe-io/agent-argocd)](https://github.com/cnoe-io/agent-argocd)
* [[Agent Atlassian (Jira/Confluence)](https://github.com/cnoe-io/agent-atlassian)](https://github.com/cnoe-io/agent-atlassian)
* [[Agent Backstage](https://github.com/cnoe-io/agent-backstage)](https://github.com/cnoe-io/agent-backstage)
* [[Agent GitHub](https://github.com/cnoe-io/agent-github)](https://github.com/cnoe-io/agent-github)
* [[Agent PagerDuty](https://github.com/cnoe-io/agent-pagerduty)](https://github.com/cnoe-io/agent-pagerduty)
* [[Agent Slack](https://github.com/cnoe-io/agent-slack)](https://github.com/cnoe-io/agent-slack)

---