# SmythOS Agent Architecture Guide

---

## Overview

This guide provides a comprehensive taxonomy of agent architectures for SmythOS, organized by three key dimensions:

1. **Interaction Model** - How the agent interacts with users/systems
2. **Orchestration Pattern** - How agents coordinate and execute tasks  
3. **Trigger Mechanism** - What initiates agent execution

This taxonomy-based approach enables builders to quickly identify the right architecture pattern for their specific use case, reducing design-review loops and ensuring consistent enterprise-grade delivery.

### How to Use This Guide

1. **Start with your use case** - Identify what you need to accomplish
2. **Use the decision trees** - Navigate through the [selection framework](selection-framework.md)
3. **Review reference implementations** - See real-world examples with diagrams in [reference implementations](reference-implementations.md)
4. **Combine patterns** - Mix and match architectures as needed (see [combinations](combinations.md))
5. **Follow best practices** - Avoid common pitfalls (see [best practices](best-practices.md))

---

## Documentation Structure

### Core Pattern Documentation

- **[Patterns by Interaction Model](patterns-by-interaction.md)** - Conversational, Autonomous, and Reactive agents
- **[Patterns by Orchestration](patterns-by-orchestration.md)** - Single Agent, Sequential Pipeline, Parallel Execution, Hierarchical, and Swarm patterns
- **[Patterns by Trigger Mechanism](patterns-by-trigger.md)** - User Message, API Call, Schedule, Event/Database, and Condition triggers

### Selection & Implementation

- **[Architecture Selection Framework](selection-framework.md)** - Decision trees and selection matrix
- **[Reference Implementations](reference-implementations.md)** - Detailed examples with diagrams
- **[Architecture Combinations](combinations.md)** - Common pattern combinations

### Best Practices

- **[Best Practices & Anti-Patterns](best-practices.md)** - Do's, don'ts, and common pitfalls

---

## Architecture Taxonomy

### Three-Dimensional Classification

Every agent architecture can be classified along three dimensions:

| Dimension | Options | Description |
|-----------|---------|-------------|
| **Interaction Model** | Conversational, Autonomous, Reactive | How the agent interacts |
| **Orchestration Pattern** | Single Agent, Sequential Pipeline, Parallel Execution, Hierarchical, Swarm | How agents coordinate |
| **Trigger Mechanism** | User Message, API Call, Schedule, Event/Database, Condition | What starts execution |

### Quick Classification Guide

**By Interaction Model:**
- **Conversational:** High user involvement, dialogue-based
- **Autonomous:** Low user involvement, self-directed
- **Reactive:** No user involvement, event-triggered

**By Orchestration Pattern:**
- **Single Agent:** One agent handles everything
- **Sequential Pipeline:** Agents pass output sequentially
- **Parallel Execution:** Multiple agents run simultaneously
- **Hierarchical:** Manager coordinates workers
- **Swarm:** Agents collaborate as peers

**By Trigger Mechanism:**
- **User Message:** Chat input, form submission
- **API Call:** REST endpoint, webhook
- **Schedule:** Cron, intervals
- **Event/Database:** Row insert, file upload
- **Condition:** Threshold breach, pattern match

---

## Quick Reference Guide

### Architecture Selection Quick Reference

**By Interaction Model:**

| Need | Architecture |
|------|-------------|
| User dialogue | Conversational Agent |
| Automatic tasks | Autonomous Agent |
| Event response | Reactive Agent |

**By Orchestration:**

| Task Type | Pattern |
|-----------|---------|
| Simple, single task | Single Agent |
| Dependent stages | Sequential Pipeline |
| Independent tasks | Parallel Execution |
| Complex coordination | Hierarchical |
| Peer collaboration | Swarm |

**By Trigger:**

| Initiation | Trigger |
|------------|---------|
| User input | User Message |
| External API | API Call |
| Time-based | Schedule |
| Database/File event | Event/Database |
| Condition match | Condition |

### Component Selection Quick Reference

**Entry Point:**
- User message → Agent Skill
- External event → Agent Skill (Advanced Request Parts)
- Time-based → Work Schedule

**AI Capabilities:**
- Text generation/analysis → GenAI LLM
- Classification/routing → Classifier
- Extraction → GenAI LLM with structured prompt
- Semantic search → Pinecone + LLM

**Flow Control:**
- Iteration → ForEach
- Parallel → Async + Await
- Conditional → Logic components
- Custom logic → Code

**Data Storage:**
- Fast, temporary → Memory
- Persistent, queryable → Supabase
- Files → FileStore
- Embeddings → Pinecone

**Integration:**
- External API → API Call
- Another agent → API Call (to agent endpoint)
- Custom logic → Code component

### Common Patterns Quick Reference

| Pattern | Use Case | Components |
|---------|----------|------------|
| Simple Chatbot | Basic Q&A | Agent Skill → GenAI LLM |
| RAG Q&A | Document Q&A | Agent Skill → Vector DB → LLM |
| Scheduled Sync | Periodic data | Work Schedule → API → Storage |
| Webhook Handler | Event processing | Agent Skill (Advanced) → Decode → Process |
| Batch Processor | Large datasets | ForEach → Process → Validate |
| Multi-Agent | Complex workflows | Master → Sub-Agents → Merge |
| Parallel Processing | Performance | Async → Agents → Await → Merge |

---

## Next Steps

1. **Identify your use case** using the [decision trees](selection-framework.md)
2. **Select appropriate architecture** from the taxonomy
3. **Review reference implementations** for detailed examples
4. **Follow best practices** and avoid anti-patterns
5. **Iterate and refine** based on requirements

