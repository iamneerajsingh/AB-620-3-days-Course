<div align="center">

# 🤖 AB-620 Certification Study Notes — Day 2

### Design and Build Integrated AI Agent Solutions in Microsoft Copilot Studio

![Exam](https://img.shields.io/badge/Exam-AB--620-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![Certification](https://img.shields.io/badge/Microsoft%20Certified-AI%20Agent%20Builder%20Associate-5C2D91?style=for-the-badge)
![Day](https://img.shields.io/badge/Day-2%20of%203-107C10?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Intermediate-FFB900?style=for-the-badge)

**Lab 2 (finish):** Workflows, approvals and run monitoring  •  **Learning Path 3:** Integrate agents with enterprise systems
**Lab 3:** Integrate knowledge and tools  •  **Learning Path 4:** Design and build connected agent solutions

</div>

---

## 📑 Table of Contents

1. [Day 2 at a Glance](#-day-2-at-a-glance)
2. [Recap: Where Day 1 Left Off](#-recap-where-day-1-left-off)
3. [Memory and Personalization](#-1-memory-and-personalization)
4. [Workflows in Practice (Lab 2)](#-2-workflows-in-practice)
5. [Approvals and Multi-Stage Human Review](#-3-approvals-and-multi-stage-human-review)
6. [Integration Strategy](#-4-integration-strategy--choosing-the-right-capability)
7. [Grounding in Enterprise Knowledge](#-5-grounding-in-enterprise-knowledge)
8. [Extending Agents with Tools](#-6-extending-agents-with-tools)
9. [Model Context Protocol (MCP)](#-7-model-context-protocol-mcp)
10. [Microsoft IQ: Work IQ, Foundry IQ, Fabric IQ](#-8-microsoft-iq-work-iq-foundry-iq-fabric-iq)
11. [Dataverse as the Agent's System of Record](#-9-dataverse-as-the-agents-system-of-record)
12. [Connected Agents and Multi-Agent Design](#-10-connected-agents-and-multi-agent-design)
13. [Labs — Certification Focus](#-labs--certification-focus)
14. [Examples and Use Cases](#-examples-and-use-cases)
15. [Exam Tips](#-exam-tips)
16. [High-Priority AB-620 Exam Topics](#-high-priority-ab-620-exam-topics)

---

## 🗺️ Day 2 at a Glance

| # | Topic | Exam relevance |
|---|---|---|
| 1 | Memory and personalization | Why responses differ between users and sessions |
| 2 | Workflows in practice | Return/refund automation, input/output contracts, run monitoring |
| 3 | Approvals | Human-in-the-loop before writing to a system of record |
| 4 | Integration strategy | Mapping a requirement to knowledge, tool, workflow, MCP or agent |
| 5 | Enterprise knowledge | Trusted sources, validating grounded answers |
| 6 | Tools | Connectors, Dataverse, REST/OpenAPI, workflow tools, descriptions |
| 7 | MCP | When to use an MCP server; authentication; tool selection |
| 8 | Microsoft IQ | Work IQ, Foundry IQ and Fabric IQ for grounding |
| 9 | Dataverse | Tables, rows, sample-data import |
| 10 | Connected agents | When to split into multiple agents; routing descriptions |

```mermaid
flowchart LR
    A[Lab 2: Finish workflows<br/>and approvals] --> B[LP3: Integrate agents<br/>with enterprise systems]
    B --> C[Lab 3: Dataverse, MCP,<br/>connector and workflow tools]
    C --> D[LP4: Connected agent<br/>solutions]
    style B fill:#0078D4,color:#fff
    style D fill:#5C2D91,color:#fff
    style A fill:#107C10,color:#fff
    style C fill:#107C10,color:#fff
```

---

## 🔁 Recap: Where Day 1 Left Off

- The **Customer Support Rep Assistant** exists in a custom **solution** with **instructions**, **knowledge** and a **skill**.
- **Dataverse sample data** (orders, customers, returns) was imported to support workflows.
- Key Day 1 rule carried forward: **instructions = always-on behavior, knowledge = static grounding, tools = live data and actions, workflows = deterministic processes.**

---

## 🧠 1. Memory and Personalization

### What memory does
- **Memory** lets an agent retain context so it can personalize responses.
- Responses are shaped by **the prompt + retained memory + grounding**, so the **same question can produce different answers** for different users or sessions.

### Short-term vs long-term
| Type | Scope | Example |
|---|---|---|
| **Conversation context** (short-term) | Within the current chat | The agent remembers the order number mentioned three turns ago |
| **Long-term memory** | Across separate chats | The agent remembers a user's preferred response format next week |

### Exam-relevant points
- Whether memory is **retained across chats** is a configuration and design decision. Verify it in testing by starting a **new chat** and checking what the agent recalls.
- Memory is **personal**. It must never be used to store **credentials, PII or secrets**.
- Memory increases context, and **more context means more tokens**, which affects Copilot Credit consumption.

> [!TIP]
> **Exam tip:** If a scenario says "two users asked the same question and got different answers", consider **memory/personalization** and **permission-trimmed grounding** before assuming a bug.

---

## ⚙️ 2. Workflows in Practice

### The lab scenario
> A rep reports: *"A customer on order 9876 says the blender is defective and wants to return it. Please authorize the return."*

The agent must:
1. **Look up** the order in Dataverse (tool)
2. **Check** the return policy (knowledge)
3. **Run** the return/refund workflow (deterministic)
4. **Pause for approval** before writing the return authorization
5. **Report back** to the rep with the outcome and reference

### Workflow design checklist
| Element | What to define |
|---|---|
| **Trigger** | Called by the agent as a tool |
| **Inputs** | Order ID, customer email, return reason |
| **Steps** | Validate order → check eligibility → request approval → create return record |
| **Outputs** | Status, authorization number, message for the rep |
| **Confirmation** | End-user confirmation before consequential actions |
| **Monitoring** | Run history to see success, failure and waiting states |

```mermaid
flowchart TD
    A[Agent receives return request] --> B[Tool: Look up order in Dataverse]
    B --> C{Order found?}
    C -- No --> X[Tell rep: order not found,<br/>suggest next step]
    C -- Yes --> D[Workflow: Check return eligibility]
    D --> E{Eligible?}
    E -- No --> Y[State standard policy;<br/>exceptions = supervisor decision]
    E -- Yes --> F[🙋 Approval request]
    F --> G{Approved?}
    G -- No --> Z[Notify rep: rejected]
    G -- Yes --> H[Create return authorization row]
    H --> I[Return authorization number to rep]
```

### Does the agent update data "automatically"?
- **No.** An agent can only change data through a **tool or workflow that performs that action**.
- If the agent must **update a customer's email in Dataverse**, you need a tool or workflow step that **updates a row**. Reading a row and updating a row are **separate capabilities**.

> [!IMPORTANT]
> An agent's abilities equal the **actions you grant it**. No write tool means no write, regardless of what the instructions say.

---

## ✅ 3. Approvals and Multi-Stage Human Review

### Approval patterns
| Pattern | Behavior | When to use |
|---|---|---|
| **Single approval** | One approver must approve before continuing | Standard returns |
| **Sequential approvals** | Approver 1 → Approver 2 → Approver 3, each must approve in order | Escalating authority (e.g., high-value refunds) |
| **Parallel approvals** | Several approvers at once; first response or all must respond | Cross-team sign-off |
| **Request for information** | Workflow pauses to collect a missing value | Missing return reason or order ID |

### What happens to the agent while approvals are pending?
- The **workflow waits** at the approval step. The record is **not updated** until every required approval is complete.
- With **two or three required approvals**, the update runs only after the **final** approval. A rejection at any stage branches to the rejection path.
- The agent should **tell the rep the request is pending** rather than claiming completion.

> [!TIP]
> **Exam tip:** "Ensure a manager signs off before a record is updated" → **approval step in a workflow**, placed **before** the write action, not an instruction telling the agent to "ask a manager".

---

## 🧭 4. Integration Strategy — Choosing the Right Capability

Integration starts with the **business need**, not the technology.

### Step-by-step method
1. **Identify the capability** the need calls for: answer, look up, act or delegate.
2. **Compare agent tools** that can deliver it.
3. **Confirm identity and access**: does it run as the **user** or as a **maker/service** connection?
4. **Write descriptions** that help the agent choose correctly.

### Capability decision table
| Need | Capability | Example |
|---|---|---|
| Answer from trusted documents | **Knowledge** | Return policy PDF, product FAQ |
| Look up current data | **Tool** (connector / Dataverse) | Order status for order 9876 |
| Take an action in a system | **Tool** or **workflow** | Create a return authorization |
| Same multi-step result every time, with approvals | **Workflow** | Refund processing |
| Reach custom or internal services through a standard protocol | **MCP server** | Internal inventory service |
| Use Microsoft 365 work context | **Work IQ** | User's mail, meetings, files |
| Delegate to a specialist | **Connected agent** | Refunds specialist agent |

### Identity and access
| Auth model | Runs as | Use when |
|---|---|---|
| **User authentication** | The signed-in end user | Results must respect each user's permissions |
| **Maker / service connection** | A fixed identity configured by the maker | Shared data every user may see, or system actions |

> [!CAUTION]
> **Maker credentials can over-expose data.** If each user should only see their own records, use **user authentication**.

---

## 📚 5. Grounding in Enterprise Knowledge

- Knowledge should come from a **set of trusted documents and systems** that **own the answer**.
- Ground in the **authoritative source**, not a copy that goes stale.

### Knowledge source types
| Source | Best for |
|---|---|
| **Files / uploaded documents** | Stable reference content (policies, manuals) |
| **SharePoint / OneDrive** | Team-owned documents that change over time |
| **Public websites** | Public product information |
| **Dataverse** | Structured business data |
| **Copilot connectors** | Indexed external content (e.g., ServiceNow, other line-of-business systems) |
| **Microsoft IQ** (Work IQ, Foundry IQ, Fabric IQ) | Work context, curated knowledge bases, business data |

### Validate grounded answers
- Test in **Preview** and check **which source** the answer used.
- If the agent picks the wrong source, refine **source descriptions** and **instructions**.
- Plan **evaluations** for grounded answers (covered fully on Day 3).

> [!TIP]
> **Exam tip:** "Answers must come only from approved company documents" → restrict knowledge to **trusted sources** and instruct the agent to **say when it doesn't know**.

---

## 🔧 6. Extending Agents with Tools

Tools let an agent **look up current information** or **take authorized actions**.

### Tool types
| Tool type | What it is | Example |
|---|---|---|
| **Prebuilt connector** | Power Platform connector for a popular service | Outlook, SharePoint, Dataverse |
| **Custom connector** | Your own connector wrapping an API | Internal order API |
| **REST API tool** | Created from an **OpenAPI specification** | Shipping provider API |
| **Dataverse tool** | Read/create/update rows in Dataverse tables | Get order, add return row |
| **Workflow tool** | A published workflow exposed to the agent | Return authorization workflow |
| **MCP server tools** | Tools exposed by an MCP server | Internal services through MCP |

### Tool descriptions drive selection
- The orchestrator chooses tools **based on their name, description and input descriptions**.
- Write descriptions that state **what the tool does, when to use it and what inputs it needs**.
- Make descriptions **distinct**: overlapping descriptions cause the wrong tool to fire.

```text
❌ "Gets data"
✅ "Looks up a single customer order in Dataverse by order number.
    Use when the rep provides an order number and needs status,
    items, or the customer's email."
```

### Test tool use
- In **Preview**, confirm the **intended tool ran**, with the **right inputs**, and returned the **right result**.
- Use the **activity map / trace** to see why a tool was or wasn't chosen.

> [!WARNING]
> Every tool call consumes **Copilot Credits**. Test with targeted prompts rather than long exploratory chats.

---

## 🔌 7. Model Context Protocol (MCP)

### What MCP is
- **MCP (Model Context Protocol)** is an **open standard** (originally introduced by Anthropic) for connecting AI models to **tools and resources** in a consistent way.
- An **MCP server** exposes a set of tools; the agent discovers and calls them through the protocol.
- MCP servers can sit in front of other services. For example, an MCP server can call **Microsoft Graph** behind the scenes.

```mermaid
flowchart LR
    A[Copilot Studio agent] -- MCP --> S[MCP server]
    S --> T1[Tool: get inventory]
    S --> T2[Tool: create ticket]
    S --> T3[Tool: query Graph]
    T3 --> G[(Microsoft Graph)]
```

### When to use MCP vs connectors vs REST
| Choose | When |
|---|---|
| **Prebuilt connector** | A supported connector already exists for the service |
| **REST API tool (OpenAPI)** | You have a single API with an OpenAPI spec |
| **MCP server** | Your organization exposes **custom or internal services** through MCP, or you want **many standardized tools** from one endpoint |

### Configuring MCP in Copilot Studio
1. **Add an MCP server** to the agent (onboarding wizard).
2. **Configure authentication**: **API key** or **OAuth 2.0**.
3. **Choose which MCP tools** the agent may use. Disable tools it doesn't need.
4. **Test and troubleshoot** tool calls in Preview.

> [!TIP]
> **Exam tip:** Limiting the agent to **only the MCP tools it needs** improves selection accuracy and reduces risk. It's a common "best practice" answer.

---

## 💡 8. Microsoft IQ: Work IQ, Foundry IQ, Fabric IQ

| Service | Grounds the agent in… | Example |
|---|---|---|
| **Work IQ** | Microsoft 365 **work context**: mail, meetings, files, chats | "Summarize my recent emails about order 9876" |
| **Foundry IQ** | A curated **knowledge base** in Microsoft Foundry | Product engineering documentation |
| **Fabric IQ** | **Business data** in Microsoft Fabric | Sales or returns analytics |

- Work IQ respects the **user's Microsoft 365 permissions**; users only see their own accessible content.
- Choose the IQ capability that matches **where the data already lives**.

> [!TIP]
> **Exam tip:** "Use the user's mailbox and meetings as context" → **Work IQ**. "Ground in analytics/business data" → **Fabric IQ**. "Ground in a curated AI knowledge base" → **Foundry IQ**.

---

## 🗄️ 9. Dataverse as the Agent's System of Record

- **Dataverse** stores the structured data the agent reads and writes (orders, customers, return authorizations).
- Agents interact with Dataverse through **tools** (get row, list rows, add a new row, update a row) or **workflow steps**.

### Practical points
| Task | How |
|---|---|
| Import sample data | Open the **table → Import** (from CSV) |
| Add a new row from a workflow | Use the **Add a new row** action and select the **table name** |
| Agent can't find a record | Check that sample **rows were imported**; solutions carry **table definitions, not data** |
| Agent can't add Dataverse as a tool | Check **environment permissions** and **connection sign-in** |

> [!NOTE]
> A common reason an agent "can't see" a record is that **the record doesn't exist in this environment**. Data must be imported separately from the solution.

---

## 🤝 10. Connected Agents and Multi-Agent Design

### When to use more than one agent
| Use **one agent** | Use **multiple agents** |
|---|---|
| One domain, manageable instructions | Distinct domains with separate owners |
| Few tools | Many tools causing selection confusion |
| Single team maintains it | Specialist agents reused across solutions |

### Connected agents
- A **primary agent** delegates work to a **specialist (connected) agent**.
- Each connected agent needs a **specific, distinct routing description** so the orchestrator knows when to hand off.
- The specialist must be **prepared for other agents to connect** (published and configured to allow it).
- A **published agent can also be called from a workflow** through an **agent node**.

```mermaid
flowchart LR
    U[Rep] --> P[Customer Support<br/>Rep Assistant]
    P -- "refund questions" --> R[Refunds specialist]
    P -- "shipping questions" --> S[Shipping specialist]
    W[Workflow] -- agent node --> R
```

### Test and troubleshoot delegation
- In **Preview**, confirm requests route to the **right specialist**.
- **Misrouting** is usually fixed by making routing descriptions **more specific and non-overlapping**.
- Handoffs **consume Copilot Credits**.

> [!TIP]
> **Exam tip:** On the Microsoft Copilot harness, the multi-agent pattern is **connected agents**. Classic **child agents** belong to the standard harness.

---

## 🧪 Labs — Certification Focus

### Lab 2 (finish) — Add workflows to the agent
| Lab activity | Certification concept |
|---|---|
| Build **return and refund workflows** | Deterministic actions with clear input/output contracts |
| Add **approval checkpoints** | Human-in-the-loop before writing to Dataverse |
| Add the workflow to the agent as a **tool** | Workflow tools and description-driven selection |
| Test with a realistic return request | End-to-end validation in Preview |
| Review **workflow run monitoring** | Troubleshooting failed or waiting runs |

### Lab 3 — Integrate knowledge and tools
| Lab activity | Certification concept |
|---|---|
| Add a **Dataverse** tool for orders | Live structured data via tools, not knowledge |
| Add an **MCP** server and its tools | MCP onboarding, authentication, tool selection |
| Add a **connector** tool | Prebuilt connectors and connection identity |
| Add a **workflow** tool | Deterministic actions exposed to the agent |
| Test which tool the agent picks | Descriptions, trace, credit-aware testing |

**Key decision points for the exam:**
- **Knowledge vs tool:** static policy → knowledge; live order → Dataverse tool.
- **Connector vs REST vs MCP:** choose by what already exists and how the service is exposed.
- **User vs maker auth:** choose by whose permissions must apply.
- **Read vs write:** a write needs its own tool or workflow action.

---

## 💼 Examples and Use Cases

| Scenario | Design | Components |
|---|---|---|
| **Authorize a product return** | Look up the order, check policy, approve, write the authorization | Dataverse tool + policy knowledge + workflow + approval |
| **High-value refund** | Requires two approvers in sequence | Workflow with sequential approvals |
| **Update customer email** | The rep confirms the new address and the agent updates the record | Dataverse **update row** tool with confirmation |
| **Internal inventory check** | Query internal service through a standard protocol | MCP server tool |
| **Summarize recent customer emails** | Use the rep's own mailbox context | Work IQ |
| **Shipping questions** | Delegate to a shipping specialist | Connected agent |
| **Third-party API with OpenAPI spec** | Call it directly | REST API tool |

---

## 📝 Exam Tips

> [!TIP]
> - 🔑 **No tool, no action.** Agents only read or write through the tools and workflows you add.
> - 🔑 **Read ≠ write.** Updating a Dataverse row needs an update-capable tool or workflow step.
> - 🔑 **Approvals go before the write.** Multi-stage approvals complete before the record changes.
> - 🔑 **Knowledge grounds, tools retrieve.** Static → knowledge; live → tool.
> - 🔑 **MCP** = open protocol for standardized tools; configure **API key or OAuth 2.0**; enable only needed tools.
> - 🔑 **Connector vs REST vs MCP:** existing connector → connector; OpenAPI spec → REST tool; internal services via MCP → MCP server.
> - 🔑 **User auth** respects per-user permissions; **maker auth** uses a shared identity.
> - 🔑 **Work IQ** = Microsoft 365 context; **Fabric IQ** = business data; **Foundry IQ** = curated knowledge base.
> - 🔑 **Distinct descriptions** prevent wrong tool and wrong agent selection.
> - 🔑 **Memory personalizes.** Different users or sessions can get different answers.
> - ⚠️ **Common trap:** "Add instructions telling the agent to update the record" is wrong. It needs a **tool**.
> - ⚠️ **Common trap:** "The agent can't find the order" is often **missing data**, not a broken tool.

---

## 🏆 High-Priority AB-620 Exam Topics

Ranked by importance for revision:

| Rank | Topic | What to master |
|:---:|---|---|
| 🥇 1 | **Integration strategy** | Map a business need to knowledge, tool, workflow, MCP, Microsoft IQ or connected agent |
| 🥈 2 | **Tools and descriptions** | Connector, custom connector, REST/OpenAPI, Dataverse, workflow tools; writing distinct descriptions |
| 🥉 3 | **Workflows with approvals** | Input/output contracts, single/sequential/parallel approvals, request-for-information, run monitoring |
| 4 | **MCP** | When to choose MCP, onboarding, API key vs OAuth 2.0, enabling only needed tools |
| 5 | **Identity and access** | User vs maker authentication and its impact on data exposure |
| 6 | **Enterprise knowledge grounding** | Trusted sources, validating which source answered, Copilot connectors |
| 7 | **Microsoft IQ** | Work IQ vs Foundry IQ vs Fabric IQ use cases |
| 8 | **Connected agents** | When to use multiple agents, routing descriptions, calling an agent from a workflow |
| 9 | **Dataverse operations** | Read vs add vs update rows; data import vs solution export |
| 10 | **Memory** | Short-term vs long-term, personalization, privacy and cost impact |

---

<div align="center">

📚 **Next up — Day 3:** Lab 4 (connected agents) • Evaluate, publish and manage agents • Lab 5 (evaluation, publishing to Teams, monitoring)

*Study notes for exam AB-620: Design and build integrated AI agent solutions in Microsoft Copilot Studio*

</div>
