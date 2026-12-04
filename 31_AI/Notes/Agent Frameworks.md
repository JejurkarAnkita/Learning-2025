# AI Agent Frameworks – Interview Revision Notes

## 1. What are AI Agent Frameworks?

AI agent frameworks are tools or libraries that help developers build applications where LLMs can reason, use tools, retrieve information, collaborate with other agents, and execute workflows.

Examples:
- LangChain
- LangGraph
- Semantic Kernel
- AutoGen
- CrewAI

---

## 2. Frameworks – One-Line Definitions

| Framework | Simple Definition | Main Focus |
|---|---|---|
| **LangChain** | A toolkit for building LLM-powered applications. | LLM application development |
| **LangGraph** | A framework for building stateful, graph-based AI workflows. | Workflow control and orchestration |
| **Semantic Kernel** | Microsoft's SDK for integrating LLMs with existing applications and business services. | AI and application integration |
| **AutoGen** | Microsoft's framework for building applications where multiple agents communicate and collaborate. | Multi-agent communication |
| **CrewAI** | A framework for creating teams of AI agents with specific roles and responsibilities. | Role-based multi-agent teamwork |

### Memory Trick

- **LangChain = Toolkit**
- **LangGraph = Control**
- **Semantic Kernel = Integration**
- **AutoGen = Communication**
- **CrewAI = Teamwork**

---

# 3. LangChain

### What is LangChain?

LangChain is an open-source framework used to build applications powered by Large Language Models (LLMs).

It provides reusable components to connect LLMs with:
- Prompts
- Documents
- Vector databases
- Retrievers
- Tools and APIs
- External data sources

### Important Components

| Component | Meaning |
|---|---|
| Model | The LLM used to generate responses. |
| Prompt Template | A reusable template for sending instructions to an LLM. |
| Document Loader | Loads data from PDFs, websites, files, etc. |
| Text Splitter | Splits large documents into smaller chunks. |
| Embeddings | Converts text into numerical vectors. |
| Vector Store | Stores and searches vector embeddings. |
| Retriever | Retrieves relevant documents based on a query. |
| Tools | Functions or APIs an LLM can use. |
| Chain | Connects multiple processing steps together. |

### Example: PDF RAG Chatbot

Suppose we want to build a chatbot that answers questions from company PDFs.

Flow:

```text
PDF Documents
     |
Document Loader
     |
Text Splitter
     |
Chunks
     |
Embedding Model
     |
Vector Database
     |
User Question
     |
Retriever
     |
Relevant Context
     |
LLM
     |
Final Answer
```

### When to Use LangChain?

- Building RAG applications.
- Connecting LLMs with APIs and databases.
- Creating chatbots.
- Building LLM-powered applications.
- Connecting different models and tools.

### Interview Answer

LangChain is a framework that provides reusable components to develop LLM-powered applications. It helps connect LLMs with prompts, document loaders, retrievers, vector databases, and external tools. For example, I can use LangChain to build a RAG-based chatbot that retrieves relevant information from PDFs and generates answers using an LLM.

---

# 4. LangGraph

### What is LangGraph?

LangGraph is a framework used to build stateful, multi-step AI workflows using a graph structure.

It is built on top of the LangChain ecosystem.

Unlike a simple linear chain, LangGraph supports:
- Conditional routing.
- Loops.
- Multiple agents.
- Shared state.
- Checkpointing.
- Human-in-the-loop workflows.

### Important Components

| Component | Meaning | Simple Example |
|---|---|---|
| Node | A step or function in a workflow. | Retrieve documents |
| Edge | Connects one node to another. | Retrieve → Generate |
| Conditional Edge | Decides the next node based on a condition. | If confidence is low, ask for human review |
| State | Stores information shared between nodes. | User query, retrieved documents, response |
| Checkpoint | Saves workflow state so execution can resume later. | Resume an interrupted workflow |
| START | Entry point of the graph. | Workflow begins |
| END | Exit point of the graph. | Workflow finishes |

### Example: Insurance Claim Processing

```text
             START
                |
        Receive Claim
                |
        Verify Documents
                |
        Retrieve Policy
                |
        Check Eligibility
                |
        Is Claim Valid?
           /       \
         Yes        No
          |          |
    Human Approval   Reject
          |          |
       Approve       END
          |
         END
```

### What is State?

State is shared information that passes between nodes during workflow execution.

Example:

```python
state = {
    "user_query": "What is my policy coverage?",
    "documents": [],
    "answer": "",
    "status": "pending"
}
```

One node can update the state, and another node can use the updated information.

### What is Checkpointing?

Checkpointing means saving the current state of a workflow at different execution points.

Why is it useful?

- Resume interrupted workflows.
- Maintain conversation progress.
- Support human approval.
- Debug workflow execution.
- Avoid restarting long-running workflows from the beginning.

### When to Use LangGraph?

- Complex agentic workflows.
- Conditional routing.
- Multi-agent orchestration.
- Human-in-the-loop applications.
- Workflows requiring state and checkpointing.
- Applications involving loops and retries.

### Interview Answer

LangGraph is a framework for building stateful and controllable AI workflows using nodes and edges. Each node performs a specific task, while edges define how execution moves between nodes. It supports shared state, conditional routing, checkpointing, and human-in-the-loop execution. I would use LangGraph when I need more control over a complex agentic workflow.

---

# 5. Semantic Kernel

### What is Semantic Kernel?

Semantic Kernel is an open-source SDK from Microsoft that helps developers integrate LLMs into existing applications.

It acts as a bridge between AI models and application code or business services.

It is especially useful when integrating AI capabilities into existing enterprise applications.

### Important Components

| Component | Meaning |
|---|---|
| Kernel | The central component that connects AI services, plugins, and functions. |
| Plugins | Collections of functions that expose application capabilities to AI. |
| Functions | Individual operations that an LLM can invoke. |
| AI Services | LLM or embedding services connected to the application. |
| Prompt Templates | Reusable prompts for interacting with LLMs. |
| Filters | Intercept or customize execution at different stages. |
| Memory / Vector Store | Stores and retrieves information for AI applications. |

### Example: Banking Application

Suppose we have an existing banking application.

We want to add an AI assistant that can:
- Check account balance.
- Retrieve transaction history.
- Explain loan eligibility.
- Answer banking questions.

We can expose existing banking APIs as Semantic Kernel plugin functions.

```text
User
 |
AI Assistant
 |
Semantic Kernel
 |
Kernel
 |
Banking Plugin
 |
-------------------------
|          |            |
Balance  Transactions  Loan API
|          |            |
-------------------------
 |
LLM generates response
 |
User receives answer
```

### Simple Example

Suppose we create a plugin with a function:

```python
def get_account_balance(account_id: str):
    return "Your balance is 50,000"
```

The function can be exposed through a plugin so the AI application can invoke it when required.

### When to Use Semantic Kernel?

- Integrating AI into existing enterprise applications.
- Connecting LLMs with business APIs.
- Building AI assistants using existing application logic.
- Applications built around Microsoft technologies.
- Combining traditional code with AI capabilities.

### Interview Answer

Semantic Kernel is Microsoft's open-source SDK for integrating LLM capabilities into existing applications. It provides a central Kernel that connects AI services, plugins, and functions. We can expose existing business logic, such as banking APIs or database operations, as plugins so that an AI assistant can invoke them when required.

---

# 6. AutoGen

### What is AutoGen?

AutoGen is an open-source framework from Microsoft for building multi-agent AI applications where multiple agents can communicate and collaborate to solve a problem.

The main focus is agent-to-agent communication.

### Important Concepts

| Component | Meaning |
|---|---|
| Agent | An AI entity with a specific responsibility. |
| Team | A group of agents working together. |
| Messages | Communication between agents. |
| Group Chat | A conversation involving multiple agents. |
| Speaker Selection | Decides which agent should speak next. |
| Termination Condition | Defines when the agent conversation should stop. |
| Tools | Functions or APIs that agents can use. |

### Example: Research and Report Generation

Suppose we want to generate a market research report.

We create three agents:

1. Researcher Agent – Collects information.
2. Analyst Agent – Analyzes the collected information.
3. Reviewer Agent – Reviews the final report.

Flow:

```text
          User Request
               |
          Researcher
               |
            Analyst
               |
            Reviewer
               |
         Final Report
```

Agents can communicate with one another, share results, and improve the output.

### What is Group Chat?

Group Chat allows multiple agents to participate in a shared conversation.

A speaker-selection mechanism determines which agent should respond next.

### What is a Termination Condition?

A termination condition defines when the agent conversation or task should stop.

For example:
- When the final report is generated.
- When the reviewer approves the output.
- When a maximum number of messages is reached.

### When to Use AutoGen?

- Multiple agents need to communicate.
- Agents need to collaborate on a task.
- Research and analysis workflows.
- Tasks involving discussion, feedback, and review.
- Dynamic agent interaction.

### Interview Answer

AutoGen is a Microsoft framework for building multi-agent applications. It allows multiple agents to communicate and collaborate through messages and team-based interaction patterns. For example, a researcher agent can collect information, an analyst agent can analyze it, and a reviewer agent can validate the final output.

**Note:** AutoGen has evolved. Newer versions use concepts such as AgentChat and Core. Older examples using UserProxyAgent and GroupChat may belong to earlier versions, so always check the version when following tutorials.

Microsoft Agent Framework is a newer framework that brings together ideas and capabilities from the Semantic Kernel and AutoGen ecosystems.

---

# 7. CrewAI

### What is CrewAI?

CrewAI is an open-source framework for building multi-agent systems where agents work together with predefined roles, goals, and responsibilities.

It follows a team-based approach.

### Important Components

| Component | Meaning | Example |
|---|---|---|
| Agent | An AI worker with a role and responsibility. | Researcher |
| Role | Defines the agent's identity. | Market Researcher |
| Goal | Defines what the agent should achieve. | Find market trends |
| Backstory | Provides context about the agent's expertise. | Experienced market analyst |
| Task | A specific job assigned to an agent. | Prepare a market analysis |
| Crew | A team of agents working together. | Research team |
| Process | Defines how tasks are executed. | Sequential or hierarchical |
| Flow | Helps define a structured workflow with state and control. | Complete report generation |

### Example: Report Generation

Suppose we want to generate a technical report.

We create three agents:

| Agent | Role | Task |
|---|---|---|
| Researcher | Research expert | Collect information |
| Writer | Content writer | Prepare the report |
| Reviewer | Quality reviewer | Check accuracy and quality |

Flow:

```text
             User Request
                  |
             Researcher
                  |
               Writer
                  |
              Reviewer
                  |
             Final Report
```

### What is a Crew?

A Crew is a team of agents that work together to complete a task.

### What is a Task?

A Task defines what an agent needs to accomplish and what output is expected.

### What is a Process?

A Process defines how tasks are executed.

Common patterns include:

- **Sequential:** Agents execute tasks one after another.
- **Hierarchical:** A manager agent coordinates and delegates tasks to other agents.

### What is a Flow?

A Flow is used to define a structured workflow with steps, state, and control logic.

### When to Use CrewAI?

- Role-based multi-agent systems.
- Research and report generation.
- Tasks with clearly defined responsibilities.
- Sequential or hierarchical task execution.
- Workflows where agents behave like specialized team members.

### Interview Answer

CrewAI is a framework for building role-based multi-agent systems. We define agents with specific roles, goals, and backstories, assign tasks to them, and group them into a Crew. The Crew executes the tasks using a defined process, such as sequential or hierarchical execution.

---

# 8. LangChain vs LangGraph vs Semantic Kernel vs AutoGen vs CrewAI

| Feature | LangChain | LangGraph | Semantic Kernel | AutoGen | CrewAI |
|---|---|---|---|---|---|
| Main purpose | LLM application toolkit | Stateful workflow orchestration | AI and application integration | Agent communication | Role-based agent teamwork |
| Main concept | Chains and components | Nodes, edges, state | Kernel and plugins | Agents and messages | Agents, tasks, crews |
| Workflow | Often component-based | Graph-based | Application/function-based | Team and conversation-based | Task and process-based |
| Multi-agent support | Possible | Yes | Possible | Core focus | Core focus |
| State management | Depends on application/components | Built-in graph state | Depends on application design | Depends on agent/team pattern | Flow supports state |
| Conditional routing | Possible | Core capability | Through application logic | Through team patterns | Through flows/process logic |
| Human-in-the-loop | Can be implemented | Supported workflow pattern | Can be implemented | Can be implemented | Can be implemented |
| Best suited for | RAG and LLM applications | Complex controlled workflows | Enterprise application integration | Agent collaboration | Role-based team workflows |

**Important:** These frameworks overlap. The table describes their typical strengths, not strict limitations.

---

# 9. LangGraph vs AutoGen vs CrewAI

This is an important interview comparison.

| Point | LangGraph | AutoGen | CrewAI |
|---|---|---|---|
| Main focus | Workflow control | Agent communication | Agent teamwork |
| Structure | Nodes and edges | Agents and messages | Agents, tasks, crews |
| Execution | Graph-based | Conversation/team-based | Task/process-based |
| Control | Explicit workflow control | Team interaction patterns | Defined roles and task execution |
| Best example | Claim processing workflow | Researcher and analyst agents discussing a problem | Researcher, writer, and reviewer completing a report |

### Easy Memory Trick

- LangGraph: How should the workflow move?
- AutoGen: How should agents communicate?
- CrewAI: Who should do which task?

---

# 10. Same Project Using Different Frameworks

Imagine we are building an AI customer support application.

The application should:
1. Understand the user's query.
2. Retrieve relevant information.
3. Check customer details.
4. Resolve the issue.
5. Escalate to a human if needed.

| Framework | How We Would Use It |
|---|---|
| LangChain | Connect the LLM, prompts, retriever, vector database, and customer APIs. |
| LangGraph | Define the complete workflow with nodes, edges, conditional routing, state, and human approval. |
| Semantic Kernel | Integrate the LLM with existing customer support APIs and business functions. |
| AutoGen | Create support, billing, and technical agents that communicate and collaborate. |
| CrewAI | Create role-based agents such as Support Agent, Billing Agent, and Reviewer, and assign tasks to them. |

---

# 11. Important Concepts for Interviews

| Concept | Simple Explanation |
|---|---|
| Chain | A sequence of connected operations. |
| Retriever | Finds relevant documents for a query. |
| Node | A step in a graph workflow. |
| Edge | Defines the connection between nodes. |
| State | Shared information used by workflow nodes. |
| Checkpoint | Saves workflow state for later resumption. |
| Kernel | Central component connecting AI services and plugins in Semantic Kernel. |
| Plugin | A collection of functions exposed to an AI application. |
| Function | An individual operation that can be invoked. |
| Group Chat | A shared conversation between multiple agents. |
| Speaker Selection | Chooses the next agent to speak. |
| Termination Condition | Defines when an agent interaction should stop. |
| Agent | An AI worker with a specific responsibility. |
| Task | A specific job assigned to an agent. |
| Crew | A team of agents working together. |
| Process | Defines how tasks are executed. |
| Flow | A structured workflow with state and control logic in CrewAI. |

---

# 12. Which Framework Should I Choose?

| Scenario | Suitable Framework | Why? |
|---|---|---|
| Build a PDF-based RAG chatbot | LangChain | Provides loaders, splitters, embeddings, and retrievers. |
| Build a complex agentic workflow | LangGraph | Supports state, conditional routing, loops, and checkpoints. |
| Integrate an LLM into an existing enterprise application | Semantic Kernel | Connects LLMs with application code and business functions. |
| Build agents that discuss and collaborate | AutoGen | Focuses on agent communication and teamwork. |
| Build a team of agents with predefined roles and tasks | CrewAI | Provides role-based agent and task orchestration. |

---

# 13. Important Interview Question: Are LangChain and LangGraph the Same?

**Answer:**

No. LangChain and LangGraph are related but serve different purposes.

LangChain provides reusable components for building LLM applications, such as prompts, models, retrievers, and tools.

LangGraph is used to orchestrate complex, stateful workflows using nodes, edges, shared state, conditional routing, and checkpointing.

For example, I can use LangChain components to build a RAG pipeline and LangGraph to control the overall workflow, including retrieval, response generation, validation, and human approval.

---

# 14. Important Interview Question: Can We Use LangChain and LangGraph Together?

**Answer:**

Yes. They can be used together.

For example:
- LangChain can provide the LLM, retriever, tools, and prompt templates.
- LangGraph can orchestrate the overall workflow using nodes, edges, and state.

This combination is useful when building complex agentic RAG applications.

---

# 15. One-Minute Interview Answer

**Question: What is your understanding of different AI agent frameworks?**

I have primarily worked with LangChain and LangGraph for building LLM and agentic AI applications.

LangChain provides reusable components for building LLM applications, such as prompts, retrievers, tools, and RAG pipelines.

LangGraph helps orchestrate complex, stateful workflows using nodes, edges, conditional routing, and checkpointing.

Apart from these, I have also studied other frameworks.

Semantic Kernel is Microsoft's SDK for integrating LLMs with existing applications through plugins and functions.

AutoGen focuses on multi-agent communication and collaboration, where agents interact with each other to complete tasks.

CrewAI follows a role-based approach where we define agents with specific responsibilities, assign tasks, and organize them into a team called a Crew.

The choice of framework depends on the application requirements, especially the level of workflow control, agent collaboration, and application integration required.

---

# 16. How to Answer If You Have Not Used a Framework Hands-On

Do not claim production experience if you have only studied the framework.

A good answer:

"I have hands-on experience with LangChain and LangGraph. I understand the concepts and architecture of Semantic Kernel, AutoGen, and CrewAI, but I have not yet implemented them in a production project. My understanding is that Semantic Kernel focuses on integrating AI with existing applications, AutoGen focuses on agent communication, and CrewAI focuses on role-based multi-agent task execution."

This is honest and still demonstrates conceptual understanding.

---

# 17. Quick Last-Minute Revision

| Framework | Remember This |
|---|---|
| LangChain | LLM application building toolkit |
| LangGraph | Graph-based workflow orchestration |
| Semantic Kernel | Microsoft AI integration SDK |
| AutoGen | Microsoft multi-agent communication |
| CrewAI | Role-based multi-agent teamwork |

### Five Keywords to Remember

| Framework | Keywords |
|---|---|
| LangChain | Prompt, Model, Retriever, Chain, Tool |
| LangGraph | Node, Edge, State, Checkpoint, Routing |
| Semantic Kernel | Kernel, Plugin, Function, AI Service |
| AutoGen | Agent, Message, Team, Group Chat, Termination |
| CrewAI | Agent, Role, Goal, Task, Crew, Process, Flow |

### Final Memory Trick

```text
LangChain       = BUILD
LangGraph       = CONTROL
Semantic Kernel = INTEGRATE
AutoGen         = COMMUNICATE
CrewAI          = DELEGATE
```

**Interview tip:** If asked which framework you would choose, first explain the problem requirements and then justify the framework based on its strengths. Avoid saying that one framework is always better than another.


---

Final interview-ready answer
Question: If LangChain can integrate LLMs with applications, why do we need Semantic Kernel?

"Both LangChain and Semantic Kernel can integrate LLMs with existing applications, connect APIs, execute functions, and build AI agents.

However, their design philosophies are different.

LangChain provides a broad ecosystem of reusable components for building LLM applications, particularly RAG pipelines, tool integrations, and agent workflows.

Semantic Kernel is Microsoft's SDK designed to integrate AI capabilities into existing software applications. It provides a central Kernel that manages AI services, plugins, and functions.

For example, if an organization already has a C#/.NET enterprise application and wants to add an AI copilot using its existing business services, Semantic Kernel provides a natural integration approach.

So, I would choose based on the existing technology stack, application architecture, and requirements rather than saying one framework is always better."
