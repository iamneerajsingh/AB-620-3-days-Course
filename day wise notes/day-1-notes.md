<div align="center">

# 🤖 AB-620 Certification Study Notes — Day 1

### Design and Build Integrated AI Agent Solutions in Microsoft Copilot Studio

![Exam](https://img.shields.io/badge/Exam-AB--620-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![Certification](https://img.shields.io/badge/Microsoft%20Certified-AI%20Agent%20Builder%20Associate-5C2D91?style=for-the-badge)
![Day](https://img.shields.io/badge/Day-1%20of%203-107C10?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Intermediate-FFB900?style=for-the-badge)

**Learning Path 1:** Design and configure agents  •  **Learning Path 2:** Automate business processes with workflows
**Labs:** Lab 1 (Design and configure an agent)  •  Lab 2 (Data setup and start of workflows)

</div>

---

## 📑 Table of Contents

1. [Day 1 at a Glance](#-day-1-at-a-glance)
2. [Exam Context](#-exam-context)
3. [Agent Fundamentals](#-1-agent-fundamentals)
4. [Agent Harnesses](#-2-agent-harnesses--choosing-the-runtime)
5. [Usage, Cost and Copilot Credits](#-3-usage-cost-and-copilot-credits)
6. [Instruction-Driven Agents](#-4-instruction-driven-agents)
7. [The Agent Component Model](#-5-the-agent-component-model)
8. [Skills — Reusable Behavior](#-6-skills--reusable-behavior)
9. [Environments, Solutions and ALM Basics](#-7-environments-solutions-and-alm-basics)
10. [Workflows and Integration Strategy](#-8-workflows-and-integration-strategy)
11. [Human-in-the-Loop](#-9-human-in-the-loop-workflows)
12. [Labs — Certification Focus](#-labs--certification-focus)
13. [Examples and Use Cases](#-examples-and-use-cases)
14. [Exam Tips](#-exam-tips)
15. [High-Priority AB-620 Exam Topics](#-high-priority-ab-620-exam-topics)

---

## 🗺️ Day 1 at a Glance

| # | Topic | Exam relevance |
|---|---|---|
| 1 | Agents vs assistants, models, orchestration | Foundational vocabulary for every scenario question |
| 2 | Agent harnesses (Microsoft Copilot, standard, Customer Conversation, Copilot Chat) | Choosing the right runtime for a business scenario |
| 3 | Copilot Credits and cost drivers | Cost-aware design, build-time vs run-time consumption |
| 4 | Writing agent instructions | Purpose, scope, boundaries, grounding, escalation |
| 5 | Component model: instructions, knowledge, tools, skills, memory | Mapping a requirement to the right component |
| 6 | Skills | Packaging reusable procedures |
| 7 | Environments and solutions | Application lifecycle management (ALM) foundation |
| 8 | Workflows and integration strategy | Deterministic automation inside agents |
| 9 | Human-in-the-loop | Approvals and request-for-information patterns |

```mermaid
flowchart LR
    A[Course intro] --> B[LP1: Design and configure agents]
    B --> C[Lab 1: Environment, solution,<br/>agent, instructions, skills]
    C --> D[LP2: Workflows and agents]
    D --> E[Lab 2: Data setup and<br/>first workflow]
    style B fill:#0078D4,color:#fff
    style D fill:#5C2D91,color:#fff
    style C fill:#107C10,color:#fff
    style E fill:#107C10,color:#fff
```

---

## 🎯 Exam Context

- **Credential:** Microsoft Certified: AI Agent Builder Associate (exam AB-620).
- **Passing score:** 700 or greater.
- **Target audience:** advanced makers and professional developers who already build in Copilot Studio, understand generative AI at an intermediate level and are comfortable with REST APIs.
- **What the course builds end to end:** one **Customer Support Rep Assistant** across five cumulative labs: configure the agent → add workflows → integrate knowledge and tools → connect a specialist agent → evaluate, publish and monitor.

> [!IMPORTANT]
> The exam is moving to the **Microsoft Copilot harness** (shown in some places as the *GitHub Copilot harness*; both names mean the same runtime). Learn the **instructions + skills + tools + workflows** build path, not the classic topics-based path, as your primary model.

---

## 🧠 1. Agent Fundamentals

### Assistant vs agent
- An **assistant** responds to a prompt; an **agent** works toward a **goal**. It reasons, picks tools, takes actions and adapts to results.
- An agent combines a **large language model (LLM)** with **instructions**, **knowledge**, **tools** and **orchestration**.

### Core building blocks
| Concept | What it means | Why it matters |
|---|---|---|
| **LLM / model** | The reasoning engine that interprets requests and generates responses | Model choice affects quality, speed and cost |
| **RAG (retrieval-augmented generation)** | Grounds answers in your approved content | Reduces hallucination; answers cite real sources |
| **Orchestration** | Decides what to do next: answer, search knowledge, call a tool, invoke a skill | The orchestrator is what makes an agent "agentic" |

### Model selection
- Copilot Studio lets you choose the **model** for an agent from the agent's settings.
- Model choice is a **design decision** that affects reasoning depth, latency and **credit consumption**.

> [!TIP]
> **Exam tip:** When a question contrasts "answer a question" with "complete a multi-step task across systems", the second describes an **agent**, not just a chat assistant.

---

## 🧩 2. Agent Harnesses — Choosing the Runtime

A **harness** is the runtime architecture that hosts an agent. Harness choice affects **orchestration, available capabilities, authoring experience, publishing options and billing**.

### The harnesses
| Harness | Authoring model | Best fit |
|---|---|---|
| **Microsoft Copilot harness** (formerly GitHub Copilot harness) | Natural-language **instructions**, **skills**, **tools**, **workflows** | Open-ended, reasoning-heavy, multi-step work |
| **Standard harness** | Topics, triggers, nodes and agent flows | Predictable, scripted, guided conversations |
| **Customer Conversation harness** | Built for customer-facing conversations | External customer service scenarios |
| **Copilot Chat** | Lightweight agents inside Microsoft 365 Copilot Chat | Simple Q&A over organizational content |

### How the Microsoft Copilot harness thinks
The harness does **not** run a fixed plan. It runs a **loop**:

```mermaid
flowchart LR
    T[🧠 Think] --> A[⚙️ Act]
    A --> O[👀 Observe]
    O --> D{Goal met?}
    D -- No --> T
    D -- Yes --> R[✅ Respond]
```

- **Think → act → observe → decide again** from the latest state.
- It can chain one tool's output into the next and **recover** when a tool call fails instead of stopping.
- Its reasoning is visible in the **activity map / trace** in Preview, which is the fastest way to debug behavior.

### Scenario mapping (practiced in class)
| Business scenario | Recommended harness | Why |
|---|---|---|
| **Contract review** (read, compare, reason over clauses) | Microsoft Copilot harness | Open-ended reasoning across documents |
| **Equipment return** (fixed steps, same path every time) | Standard harness | Deterministic, scripted conversation |
| **Employee onboarding questions** | Copilot Chat | Simple grounded Q&A for licensed employees |

> [!TIP]
> **Exam tip:** Look for keywords. *"Reason", "multi-step", "adapt", "decide which tool"* → **Microsoft Copilot harness**. *"Fixed script", "same steps every time", "guided form"* → **standard harness**. *"External customers"* → **Customer Conversation**.

---

## 💳 3. Usage, Cost and Copilot Credits

### How consumption works
- Agents on the Microsoft Copilot harness are billed through **Copilot Credits** (usage-based).
- Consumption is driven by **tokens**: the **prompt** (instructions + context + user input) **plus** the **generated output**.
- **Each harness meters credits differently.** Compare billing models per harness when designing.

### Runtime vs build-time consumption
| Type | What drives it |
|---|---|
| **Runtime** | Every user turn, knowledge retrieval, tool call, skill invocation, connected-agent handoff, reasoning steps |
| **Build-time** | Testing in **Preview**, re-prompting, running **evaluations** while authoring |

> [!WARNING]
> **Preview is not free.** Testing in Preview, tool calls, connected-agent handoffs and evaluations all consume Copilot Credits. Keep test conversations short and focused.

### Cost-aware design practices
- Keep **instructions concise**: long instructions are sent on every turn and inflate token usage.
- Move **procedures into skills** so they load only when relevant.
- Use **knowledge** for static reference content, **tools** for live data. Do not paste facts into instructions.
- Use the **Copilot Credit Estimator** to forecast usage before rollout.
- Administrators **fund and monitor capacity** at the environment/tenant level (admin cost governance).

> [!TIP]
> **Exam tip:** If a scenario asks how to *reduce* credit consumption, prefer answers that **shrink per-turn context** (shorter instructions, skills instead of in-instruction procedures, targeted knowledge) over answers that reduce testing quality.

---

## ✍️ 4. Instruction-Driven Agents

On the Microsoft Copilot harness, **natural-language instructions are the primary way to define behavior**.

### The five things instructions must define
1. **Purpose**: what the agent is for
2. **Scope**: what it will and won't handle
3. **Behavior**: tone, format and response style
4. **Boundaries**: what it must refuse or escalate
5. **Grounding**: which sources it relies on and how to cite them

### Instruction template (modeled on the lab's Customer Support Rep Assistant)

```markdown
## Role and audience
You are the Customer Support Rep Assistant. You help INTERNAL customer
service reps handle support tickets. You never talk to customers directly.
Respond to the rep in second person ("the customer asked...", "you can offer...").

## Tone and response style
Be patient and precise. Prefer short, structured answers.
Use numbered steps for diagnostics or action sequences.
Name your source explicitly ("per the FAQ", "per the order record").
Never invent order details, specifications, policies or refund amounts.

## Scope
Only company products, customer orders, and returns/refunds.
Politely decline out-of-scope requests and suggest a next step.
No legal, financial, medical or HR advice.

## Escalation and edge cases
Fraud, threats, safety or account compromise → do not resolve;
recommend supervisor escalation with a 3–5 bullet hand-off summary.
Out-of-policy requests → state the standard policy; exceptions are a supervisor decision.

## Security and compliance
Never ask for passwords, one-time passcodes or full card numbers.
Never repeat or store sensitive credentials pasted into the chat.
```

### Best practices
- Use **Markdown headings** to structure instructions; the model follows structure well.
- State **who the user is** (internal rep vs customer). It changes voice and permissions.
- Explicitly say **"do not invent"** and **"say so if you don't know"** to reduce hallucination.
- Handle **PII and credentials** in instructions: tell the agent never to request or echo them.
- **Preview → observe → refine**: test with realistic prompts, inspect the trace, tighten instructions.

### Preview vs test vs memory
- **Preview** is the in-studio test chat used to refine behavior before publishing.
- **Memory** lets an agent retain context; whether context persists **across separate chats** is a design and configuration decision to verify in testing.

> [!TIP]
> **Exam tip:** A requirement such as *"communicate professionally, use simple language, avoid jargon"* is solved with **instructions**, not knowledge, tools or skills.

---

## 🧱 5. The Agent Component Model

The core design skill: **put each job in the right component.**

```mermaid
flowchart TB
    U[User request] --> O((Orchestrator))
    O --> I[📜 Instructions<br/>always-on behavior]
    O --> K[📚 Knowledge<br/>grounding content]
    O --> T[🔧 Tools<br/>live data and actions]
    O --> S[🎯 Skills<br/>on-demand procedures]
    O --> M[🧠 Memory<br/>retained context]
    O --> W[🔁 Workflows<br/>deterministic processes]
    O --> C[🤝 Connected agents<br/>specialist delegation]
```

### Component decision table
| Component | Use it for | Anti-pattern |
|---|---|---|
| **Instructions** | Role, tone, scope, boundaries, escalation rules | Pasting facts or long procedures (burns context every turn) |
| **Knowledge** | Static reference content: files, SharePoint, websites, FAQs | Live, changing data (goes stale) |
| **Tools** | Live lookups and actions via connectors, MCP servers, APIs | Static content better served by knowledge |
| **Skills** | Repeatable procedures loaded only when relevant | Always-on rules (belong in instructions) |
| **Memory** | Retaining user or conversation context | Storing sensitive data |
| **Workflows** | Processes that must produce the same result every time | Open-ended reasoning tasks |
| **Connected agents** | Delegating to a specialist agent | Simple tasks a single agent can handle |

### Requirement → component mapping (practiced in class)
| Requirement | Component |
|---|---|
| "Communicate professionally, simple language, no jargon" | **Instructions** |
| "Answer VPN, password reset and laptop questions using IT support documents" | **Knowledge** |
| "Look up a live order or create a ticket" | **Tool** |
| "Follow a standard multi-step troubleshooting procedure when relevant" | **Skill** |
| "Process a refund the same way every time with approval" | **Workflow** |

### Knowledge and access
- Knowledge sources respect the **user's permissions**: if a user lacks access to a SharePoint site, the agent cannot ground answers in it for that user.
- Microsoft 365 work data (for example **mailbox** content via Work IQ) is an additional grounding option, subject to permissions.
- Without proper grounding, an agent may still respond, **but not correctly**. Grounding is what makes answers trustworthy.

> [!CAUTION]
> **Adding a tool does not guarantee the agent selects it.** The orchestrator chooses based on **instructions** and **tool/skill descriptions**. If the wrong component fires, check the descriptions and the run trace.

---

## 🎯 6. Skills — Reusable Behavior

- A **skill** packages a **reusable procedure** that the orchestrator loads **only when a request matches its description**.
- Keeps instructions short and focused; procedures stay out of context until needed.
- Skills can be **authored, packaged and referenced from agent instructions**, and reused **across agents and environments**.

### When to choose a skill
| Choose a **skill** when… | Choose **instructions** when… |
|---|---|
| The behavior is a multi-step procedure | The rule applies to every conversation |
| It applies only to certain requests | It defines tone, scope or identity |
| You want to reuse it across agents | It is unique to one agent |

### Best practices
- Write a **clear, specific description**. It is how the orchestrator decides to load the skill.
- Keep one skill = **one procedure**.
- Reference the skill from instructions when you want to strongly steer its use.

> [!TIP]
> **Exam tip:** "The instructions have grown into a wall of text that applies to every conversation" → move procedures into **skills**.

---

## 🏗️ 7. Environments, Solutions and ALM Basics

### Environments
- A **Power Platform environment** is the container for agents, Dataverse data, connections and workflows.
- Creating environments can be **restricted by tenant admins** to admins only. If makers get an "environment creation disabled" error, an admin must create it or grant permission.
- Agents are built through Copilot Studio and the Power Apps maker portal (`make.powerapps.com`) within an environment.

### Solutions
- A **solution** is used to **organize, package and move agents and related components between environments** (dev → test → prod).
- Solutions are the foundation of **ALM**: version, export, import, deploy.
- Build in a **custom solution from day one**, not in the default solution.

> [!NOTE]
> **Solution exports contain Dataverse table definitions, not sample records.** Data must be imported separately in the target environment.

> [!TIP]
> **Exam tip:** "Why create a solution?" → **to package and move agents and components between environments.** It does *not* improve response quality or remove the need for knowledge sources.

---

## 🔁 8. Workflows and Integration Strategy

### Choosing an integration approach
For each business need, identify the capability it calls for, then:
1. **Match the outcome** to an available capability (knowledge, connector tool, MCP server, workflow, connected agent).
2. **Confirm identity and access**: whose credentials does it run under, and does that identity have access?
3. **Write descriptions that help the agent choose**: tool and workflow descriptions drive selection.

### Workflows
- Workflows give agents a **deterministic, auditable path** for actions that **must produce the same result every time**.
- Use a workflow **instead of agent reasoning** when consistency, compliance or auditability matter.

| Use **agent reasoning** | Use a **workflow** |
|---|---|
| Open-ended questions | Refunds, returns, approvals |
| Varying paths | Fixed sequence of steps |
| Summarizing, explaining | Writing to systems of record |

### Designing a workflow
- Define a clear **input and output contract**: what the agent passes in and what it gets back.
- **Build and publish** the workflow as a standalone workflow, then **add it to the agent as a tool**.
- Enable **end-user confirmation** before consequential actions.
- **Test and troubleshoot**: cover happy path, missing inputs and failures; use run history to monitor.

```mermaid
sequenceDiagram
    participant U as User
    participant A as Agent
    participant W as Workflow
    participant S as System of record
    U->>A: "Process a refund for order 1234"
    A->>A: Reason and gather inputs
    A->>U: Confirm action?
    U->>A: Yes
    A->>W: Inputs (order ID, amount, reason)
    W->>S: Update record
    S-->>W: Result
    W-->>A: Outputs (status, reference)
    A-->>U: Refund submitted, reference #
```

> [!TIP]
> **Exam tip:** "Must produce the same result every time" or "must be auditable" → **workflow**. "Requires judgment or interpretation" → **agent reasoning**.

---

## 🙋 9. Human-in-the-Loop Workflows

Bring people into a workflow when a step needs **their decision or their information**.

| Pattern | Purpose | Example |
|---|---|---|
| **Request for information** | Pause the workflow to collect a missing value | Ask the rep for the return reason before continuing |
| **Approval** | Require sign-off before a sensitive action runs | Supervisor approves a refund above a threshold |
| **Branch on decision** | Route the workflow based on the human's response | Approved → process refund; rejected → notify rep |

### Best practices
- Add approval **before** irreversible or financially sensitive steps.
- Keep the approval request self-contained: what, why, how much, who asked.
- Monitor **workflow runs** to see where items are waiting on humans.

---

## 🧪 Labs — Certification Focus

### Lab 1 — Design and configure an agent
**What it demonstrates:** the full foundation of a Microsoft Copilot harness agent.

| Lab activity | Certification concept |
|---|---|
| Access a Power Platform environment | Environments as the container; admin restrictions on creation |
| Create a **custom solution** | ALM foundation: package and move components |
| Create the **base agent** on the Microsoft Copilot harness | Harness selection for reasoning-heavy work |
| Write structured **instructions** (role, tone, scope, escalation, security) | Purpose, scope, boundaries, grounding, PII handling |
| Add **knowledge** | Grounding vs instructions; permission-trimmed access |
| Create a reusable **skill** | On-demand procedures; description-driven selection |
| Test in **Preview** and inspect the trace | Build-time credit consumption; iterative refinement |

**Key decision points for the exam:**
- Which content goes in **instructions** vs **knowledge** vs **skills**.
- Why the agent must be built **inside a solution**.
- Why tests should be **brief**: every Preview turn consumes credits.

### Lab 2 (start) — Data setup and first workflow
**What it demonstrates:** preparing Dataverse data and adding deterministic automation.

| Lab activity | Certification concept |
|---|---|
| **Data setup**: import sample data into Dataverse tables | Solutions carry table *definitions*, not *records* |
| Begin building **return and refund workflows** | Deterministic, auditable actions with input/output contracts |
| Plan **approval checkpoints** | Human-in-the-loop for sensitive actions |
| Review **run monitoring** | Troubleshooting workflow behavior |

> [!NOTE]
> Lab data setup must be completed **before** building the workflows. The workflows depend on the Dataverse records existing.

---

## 💡 Examples and Use Cases

| Scenario | Design | Components used |
|---|---|---|
| **Customer support rep assistant** | Internal agent that advises reps on orders and returns | Instructions + knowledge (FAQ, policy) + Dataverse tool + refund workflow |
| **IT helpdesk agent** | Answers VPN, password and laptop questions | Instructions + knowledge (IT documents) + ticket-creation tool |
| **Contract review agent** | Compares contract clauses against policy | Microsoft Copilot harness + knowledge + review skill |
| **Equipment return bot** | Same fixed steps for every return | Standard harness or workflow |
| **Employee onboarding Q&A** | Answers new-hire questions from HR content | Copilot Chat agent + SharePoint knowledge |
| **Refund over threshold** | Requires supervisor sign-off | Workflow + approval step |

---

## 📝 Exam Tips

> [!TIP]
> - 🔑 **Harness keywords:** reasoning or multi-step → Microsoft Copilot harness; scripted → standard; external customers → Customer Conversation; simple Q&A → Copilot Chat.
> - 🔑 **Instructions = always-on behavior.** Tone, scope, refusal and escalation rules.
> - 🔑 **Knowledge grounds, tools retrieve.** Static content → knowledge; live data or actions → tools.
> - 🔑 **Skills = procedures on demand.** Loaded only when the description matches.
> - 🔑 **Workflows = same result every time.** Deterministic, auditable, with input/output contracts.
> - 🔑 **Descriptions drive selection.** If the wrong tool fires, fix the description, then check the trace.
> - 🔑 **Solutions move components between environments.** They export table definitions, not data.
> - 🔑 **Preview, tool calls, handoffs and evaluations consume Copilot Credits.**
> - 🔑 **Tokens = prompt + output.** Shorter instructions = lower per-turn cost.
> - 🔑 **Permissions flow through.** Users only get answers from content they can access.
> - ⚠️ **Common trap:** "Add the tool" alone is never the full answer if the agent isn't using it. Check instructions, descriptions and trace.
> - ⚠️ **Common trap:** a solution does *not* make an agent smarter. It is for packaging and ALM.

---

## 🏆 High-Priority AB-620 Exam Topics

Ranked by importance for revision:

| Rank | Topic | What to master |
|:---:|---|---|
| 🥇 1 | **Agent component model** | Map any requirement to instructions, knowledge, tools, skills, memory, workflows or connected agents |
| 🥈 2 | **Harness selection** | Compare Microsoft Copilot, standard, Customer Conversation and Copilot Chat harnesses for a scenario |
| 🥉 3 | **Writing effective instructions** | Purpose, scope, behavior, boundaries, grounding, escalation, PII handling |
| 4 | **Workflows vs agent reasoning** | When determinism is required; input/output contracts; end-user confirmation |
| 5 | **Human-in-the-loop** | Approval, request-for-information and branch-on-decision patterns |
| 6 | **Copilot Credits and cost drivers** | Tokens, runtime vs build-time consumption, credit estimation, admin governance |
| 7 | **Skills** | When to package behavior as a skill; description-driven loading; reuse across agents |
| 8 | **Tool selection and descriptions** | Why a tool isn't chosen; tracing orchestrator decisions in Preview |
| 9 | **Environments and solutions (ALM)** | Purpose of solutions, environment permissions, what exports include |
| 10 | **Knowledge grounding and access** | Permission-trimmed SharePoint/M365 grounding; static vs live data |

---

<div align="center">

📚 **Next up — Day 2:** Finish workflows (Lab 2) • Integrate agents with enterprise systems (Dataverse, MCP, connectors) • Lab 3

*Study notes for exam AB-620: Design and build integrated AI agent solutions in Microsoft Copilot Studio*

</div>
