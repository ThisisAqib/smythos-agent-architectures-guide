# Architecture Combinations

[← Back to README](README.md)

Real-world agents often combine multiple architecture patterns. This section documents common combinations and their use cases.

---

## Combination 1: Conversational + Tool-Using + User Message Trigger

**Pattern:** Conversational Agent with Tool Capabilities

**Description:** Agent that converses with users and executes actions based on conversation.

**Example:** Booking assistant that converses with users to understand requirements, then executes bookings using tool skills.

**Architecture:**
- Interaction Model: Conversational
- Orchestration: Single Agent with Tool Access
- Trigger: User Message

**Use Cases:**
- Booking systems
- Order processing via chat
- Action-oriented assistants
- Task automation through conversation

**Related Patterns:**
- [Tool-Using Assistant](patterns-by-interaction.md#architecture-113-tool-using-assistant)
- [Simple Q&A Bot](patterns-by-interaction.md#architecture-111-simple-qa-bot)

---

## Combination 2: Autonomous + Scheduled Data Pipeline + Schedule Trigger

**Pattern:** Scheduled Autonomous Data Collection

**Description:** Agent that runs automatically on schedule, collecting and processing data.

**Example:** Daily data sync that runs automatically at 2 AM, collects data from multiple sources, transforms, validates, and stores.

**Architecture:**
- Interaction Model: Autonomous
- Orchestration: Sequential Pipeline
- Trigger: Schedule

**Use Cases:**
- Periodic data synchronization
- Scheduled imports
- Regular data updates
- Automated data collection

**Related Patterns:**
- [Scheduled Data Pipeline](patterns-by-interaction.md#architecture-121-scheduled-data-pipeline)
- [Chain of Processors](patterns-by-orchestration.md#architecture-221-chain-of-processors)

---

## Combination 3: Reactive + Multi-Agent Orchestrator + Event/Database Trigger

**Pattern:** Event-Driven Multi-Agent Coordination

**Description:** Agent that responds to events and coordinates multiple specialized agents.

**Example:** Order processing that receives order events, validates, then coordinates inventory, shipping, and notification agents in parallel.

**Architecture:**
- Interaction Model: Reactive
- Orchestration: Hierarchical (Manager-Worker)
- Trigger: Event/Database

**Use Cases:**
- Complex event processing
- Multi-stage event workflows
- Event-driven automation
- Coordinated event handling

**Related Patterns:**
- [Multi-Agent Orchestrator](patterns-by-interaction.md#architecture-133-multi-agent-orchestrator)
- [Manager-Worker Pattern](patterns-by-orchestration.md#architecture-241-manager-worker-pattern)

---

## Combination 4: Conversational + RAG Knowledge Agent + User Message Trigger

**Pattern:** Document-Grounded Conversational Agent

**Description:** Conversational agent that retrieves documents before answering questions.

**Example:** Document Q&A system that converses with users, retrieves relevant documents, and answers questions based on document content.

**Architecture:**
- Interaction Model: Conversational
- Orchestration: Single Agent with RAG
- Trigger: User Message

**Use Cases:**
- Document Q&A systems
- Knowledge base chatbots
- Research assistants
- Context-aware support

**Related Patterns:**
- [RAG Knowledge Agent](patterns-by-interaction.md#architecture-112-rag-knowledge-agent)
- [Simple Q&A Bot](patterns-by-interaction.md#architecture-111-simple-qa-bot)

---

## Combination 5: Autonomous + Batch Processor + Schedule Trigger

**Pattern:** Scheduled Batch Processing

**Description:** Agent that runs on schedule to process large batches of data.

**Example:** Weekly report generator that processes all transactions from the week, validates, aggregates, and generates comprehensive reports.

**Architecture:**
- Interaction Model: Autonomous
- Orchestration: Sequential Pipeline with Chunking
- Trigger: Schedule

**Use Cases:**
- Scheduled batch operations
- Large dataset processing
- Periodic bulk operations
- Scheduled data transformations

**Related Patterns:**
- [Batch Processor](patterns-by-interaction.md#architecture-122-batch-processor)
- [Chain of Processors](patterns-by-orchestration.md#architecture-221-chain-of-processors)

---

## Combination 6: Reactive + Integration Bridge + Event/Database Trigger

**Pattern:** Event-Driven System Integration

**Description:** Agent that connects two systems, syncing data bidirectionally based on events.

**Example:** CRM ↔ Email sync that updates CRM when emails arrive and sends emails when CRM records change.

**Architecture:**
- Interaction Model: Reactive
- Orchestration: Single Agent with Bidirectional Logic
- Trigger: Event/Database

**Use Cases:**
- System integration
- Bidirectional sync
- Event-driven synchronization
- Real-time data sync

**Related Patterns:**
- [Integration Bridge](patterns-by-interaction.md#architecture-134-integration-bridge)
- [Event-Driven Processor](patterns-by-trigger.md#architecture-341-event-driven-processor)

---

## How to Combine Patterns

When combining patterns:

1. **Start with Interaction Model** - This determines the primary user experience
2. **Add Orchestration** - Determines how tasks are coordinated
3. **Select Trigger** - Determines what initiates execution
4. **Review Best Practices** - See [Best Practices](best-practices.md) for guidance on combining patterns effectively

**Key Considerations:**
- Don't over-complicate - start simple and add complexity only when needed
- Consider performance implications of combinations
- Ensure patterns complement each other, not conflict
- Test combinations thoroughly before production

---

[← Back to README](README.md) | [Previous: Reference Implementations ←](reference-implementations.md) | [Next: Best Practices →](best-practices.md)

