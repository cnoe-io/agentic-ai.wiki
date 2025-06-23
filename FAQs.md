## Agents vs MCP Servers

### MCP
[MCP (Model Context Protocol)](https://modelcontextprotocol.io/introduction) provides a **standardized way for LLMs to access tools and data sources**

### Agent

- Agents are systems that leverage LLM-based reasoning to plan and take actions, including invoking MCP tools when needed. They can handle complex tasks involving multiple MCP tools and maintain both short-term and long-term memory.
- **Agents provide another layer of encapsulation** beyond the tool calling to MCP servers. 

Agents have these capabilities:
* **Maintain Conversation Context**: Conversation context is maintained so previous conversation in the same thread can be used in LLM reasoning and actions.
* **Prompt Engineering** – customizing behavior through carefully designed system prompts
* **Evaluation** – validating agent behavior through a standardized set of rubrics to measure accuracy, correctness, etc.  and agent->tool trajectory audits
* **Flexible LLM Bindings** – flexibility in using heterogeneous foundation models (e.g., GPT, Claude, Mistral)
* **MCP Tool pruning for large MCP Server** – invoke tools exposed via MCP, potentially filter tools using [RAG](https://en.wikipedia.org/wiki/Retrieval-augmented_generation)

This makes agents **composable, validated blackbox units**. They can be reused across various multi-agent systems and persona agents.

Our **opinionated agents are exposed via the A2A protocol**, which standardizes external I/O and includes built-in **authentication and authorization** mechanisms.

---

### System Diagram

```mermaid
flowchart TD
  subgraph Client Layer
    A[User Client A2A]
  end
  subgraph Agent Transport Layer
    B[Google A2A]
  end
  subgraph Agent Graph Layer
    C[LangGraph ReAct Agent]
  end
  subgraph Tools Layer
    D[LangChain MCP Adapter]
    E[ArgoCD MCP Server]
    F[ArgoCD API Server]
  end

  A --> B --> C --> D --> E --> F
  F --> E --> D --> C --> B --> A
```

---

### Sequence Diagram

```mermaid
sequenceDiagram
  participant User
  participant A2A
  participant Agent as LangGraph ReAct Agent
  participant LLM
  participant MCP as ArgoCD MCP Server
  participant APIServer as ArgoCD API Server

  note over Agent,MCP: 🛠️ Agent Setup Phase
  rect rgb(245, 245, 220)
    Agent->>MCP: Get Tools
    Agent->>LLM: Bind Tools
  end

  rect rgb(220, 232, 243)
    note over User,A2A: 🧑‍💻 User Input Phase
    User->>A2A: Send request
    A2A->>Agent: Forward to LangGraph Agent

    note over Agent,LLM: 🧠 Agent Reasoning & Tool Selection
    Agent->>LLM: [Reason] User Input
    LLM-->>Agent: [Act] Execute MCP Tool

    note over MCP,APIServer: 🛠️ API Invocation Phase
    Agent->>MCP: Invoke tool
    MCP->>APIServer: Call API
    APIServer-->>MCP: Return data
    MCP-->>Agent: Return data

    note over Agent,LLM: 🧠 Agent Reasoning & Output Structuring
    Agent->>LLM: Input API result data for further ReAct loop
    LLM-->>Agent: Return Structured Output

    note over User,A2A: 📤 User Output Phase
    Agent-->>A2A: Respond with Structured Output
    A2A-->>User: Respond to user (Non-stream or streaming)
  end
```