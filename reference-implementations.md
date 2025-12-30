# Reference Implementations

[← Back to README](README.md)

This section provides detailed reference implementations for key architectures, including Mermaid diagrams, component breakdowns, and real-world examples from case studies.

---

## Reference 1: Simple Q&A Bot (Conversational + Single Agent + User Message)

**Architecture:** Conversational Agent → Single Agent Orchestration → User Message Trigger

**Mermaid Diagram:**

```mermaid
flowchart LR
    A[User] -->|Message| B[Agent Skill]
    B --> C[GenAI LLM]
    C -->|Response| B
    B -->|Answer| A
    
    D[System Prompt] --> C
```

**Component Breakdown:**
- **Agent Skill:** Entry point, receives user messages
- **GenAI LLM:** Processes question, generates answer
- **System Prompt:** Defines agent behavior and personality

**Data Flow:**
1. User sends message to Agent Skill
2. Agent Skill passes message to GenAI LLM
3. GenAI LLM processes with system prompt
4. Response returned to user

**Real-World Example:**
Basic customer support chatbot answering FAQ questions.

**When to Use:**
- Simple Q&A needs
- No external data required
- Quick implementation
- General knowledge sufficient

**Variations:**
- Add conversation history
- Include personality customization
- Multi-language support

**Common Pitfalls:**
- Using for factual queries (use RAG)
- Not handling out-of-scope questions
- Missing error handling

**Related Patterns:**
- See [Simple Q&A Bot](patterns-by-interaction.md#architecture-111-simple-qa-bot) in Patterns by Interaction Model

---

## Reference 2: RAG Knowledge Agent (Conversational + Single Agent + User Message)

**Architecture:** Conversational Agent → Single Agent Orchestration → User Message Trigger

**Mermaid Diagram:**

```mermaid
flowchart TD
    A[User] -->|Query| B[Agent Skill]
    B --> C[Query Processing]
    C --> D[Vector DB Query]
    D --> E[(Vector Database)]
    E --> F[Context Retrieval]
    F --> G[GenAI LLM]
    G --> H[Response]
    H --> A
    
    I[(Knowledge Base)] --> E
```

**Component Breakdown:**
- **Agent Skill:** Entry point
- **Query Processing:** Prepares query for search
- **Vector DB Query:** Searches vector database
- **Context Retrieval:** Retrieves relevant documents
- **GenAI LLM:** Generates answer using context

**Data Flow:**
1. User query received
2. Query processed and embedded
3. Vector database searched for relevant context
4. Top-k documents retrieved
5. Context + query sent to LLM
6. Answer generated and returned

**Real-World Example:**
Document Q&A system that answers questions about company policies by retrieving relevant policy documents.

**When to Use:**
- Document-based Q&A
- Knowledge base queries
- Factual accuracy required
- Reduce hallucinations

**Variations:**
- Multiple knowledge sources
- Hybrid search (keyword + semantic)
- Citation tracking
- Multi-document synthesis

**Common Pitfalls:**
- Insufficient context retrieval
- Not handling "no context" cases
- Over-reliance on retrieved content

**Related Patterns:**
- See [RAG Knowledge Agent](patterns-by-interaction.md#architecture-112-rag-knowledge-agent) in Patterns by Interaction Model

---

## Reference 3: Scheduled Data Pipeline (Autonomous + Sequential Pipeline + Schedule)

**Architecture:** Autonomous Agent → Sequential Pipeline Orchestration → Schedule Trigger

**Mermaid Diagram:**

```mermaid
flowchart LR
    A[Work Schedule] -->|Every 5 min| B[API Call]
    B --> C[Transform]
    C --> D[Validate]
    D --> E[Storage]
    
    F[(External API)] --> B
    E --> G[(Memory)]
    E --> H[(Supabase)]
```

**Component Breakdown:**
- **Work Schedule:** Time-based trigger (every 5 minutes)
- **API Call:** Fetches data from external API
- **Transform:** Processes and transforms data
- **Validate:** Validates data quality
- **Storage:** Stores in Memory (fast) and Supabase (persistent)

**Data Flow:**
1. Work Schedule triggers at scheduled time
2. API Call fetches data from external source
3. Data transformed to required format
4. Data validated for quality
5. Stored in Memory (fast access) and Supabase (persistence)

**Real-World Example:**
CoinPulse ticker collection: Runs every 5 minutes, fetches Binance US data for 150+ trading pairs, stores in Memory for instant access, and Supabase for historical data.

**When to Use:**
- Periodic data collection
- Scheduled synchronization
- Time-based automation
- Regular data updates

**Variations:**
- Multiple data sources
- Incremental vs full sync
- Error handling and retries
- Data deduplication

**Common Pitfalls:**
- Not handling API rate limits
- Missing error recovery
- No data validation
- Scheduling conflicts

**Related Patterns:**
- See [Scheduled Data Pipeline](patterns-by-interaction.md#architecture-121-scheduled-data-pipeline) in Patterns by Interaction Model
- See [Chain of Processors](patterns-by-orchestration.md#architecture-221-chain-of-processors) in Patterns by Orchestration

---

## Reference 4: Multi-Agent Orchestrator (Reactive + Hierarchical + Event/Database)

**Architecture:** Reactive Agent → Hierarchical Orchestration → Event/Database Trigger

**Mermaid Diagram:**

```mermaid
flowchart TD
    A[Event Trigger] --> B[Master Agent]
    B --> C[Input Validation]
    C --> D[Business Context Agent]
    D --> E[Intelligence Parameters]
    E --> F[Async Launch]
    F --> G[Competitor Agent]
    F --> H[Creator Agent]
    F --> I[Hashtag Agent]
    F --> J[Keyword Agent]
    G --> K[Await]
    H --> K
    I --> K
    J --> K
    K --> L[Merge Results]
    L --> M[Final Output]
    
    N[Error Handling] --> B
```

**Component Breakdown:**
- **Master Agent:** Coordinates workflow
- **Input Validation:** Validates required fields
- **Business Context Agent:** Sequential dependency (must complete first)
- **Async Launch:** Parallel execution trigger
- **Specialized Agents:** Parallel workers
- **Await/Merge:** Result aggregation
- **Error Handling:** Graceful degradation

**Data Flow:**
1. Event triggers master agent
2. Input validated (12 required fields)
3. Business Context Agent runs (sequential dependency)
4. Intelligence parameters extracted
5. 4 agents launched in parallel (Async)
6. All agents complete (Await)
7. Results merged and aggregated
8. Final output returned

**Real-World Example:**
Customer Intelligence System: Receives customer data event, validates input, calls business context agent sequentially, then coordinates 4 parallel specialized agents (competitor, creator, hashtag, keyword), aggregates results with error handling.

**When to Use:**
- Complex event processing
- Multi-agent coordination
- Specialized processing needed
- Sequential dependencies then parallel execution

**Variations:**
- Different agent combinations
- Conditional routing
- Dynamic agent selection
- Partial success handling

**Common Pitfalls:**
- Manager bottleneck
- Poor error handling
- Sequential dependency failures
- Result aggregation issues

**Related Patterns:**
- See [Multi-Agent Orchestrator](patterns-by-interaction.md#architecture-133-multi-agent-orchestrator) in Patterns by Interaction Model
- See [Manager-Worker Pattern](patterns-by-orchestration.md#architecture-241-manager-worker-pattern) in Patterns by Orchestration

---

## Reference 5: Webhook Handler (Reactive + Single Agent + API Call)

**Architecture:** Reactive Agent → Single Agent Orchestration → API Call Trigger

**Mermaid Diagram:**

```mermaid
flowchart TD
    A[Webhook Request] --> B[Agent Skill]
    B --> C[Advanced Request Parts]
    C --> D[Code: Decode]
    D --> E[Code: Parse]
    E --> F[Code: Filter]
    F --> G[Gmail API Call]
    G --> H[GenAI LLM]
    H --> I[Response]
    
    J[Pub/Sub Message] --> A
    K[Base64 Encoded] --> D
```

**Component Breakdown:**
- **Agent Skill:** Webhook endpoint (Advanced Request Parts enabled)
- **Code: Decode:** Decodes base64 Pub/Sub message
- **Code: Parse:** Parses JSON payload
- **Code: Filter:** Filters for new messages
- **Gmail API Call:** Fetches email content
- **GenAI LLM:** Generates conversational response

**Data Flow:**
1. Pub/Sub webhook received
2. Base64 message decoded
3. JSON payload parsed
4. Message filtered for new emails
5. Gmail API fetches email content
6. LLM generates conversational response
7. Response returned

**Real-World Example:**
Gmail Conversational Agent: Receives Pub/Sub webhooks from Google, decodes base64 messages, extracts email information, fetches email content, and generates conversational responses.

**When to Use:**
- External webhook integration
- Event processing
- Third-party events
- Real-time event handling

**Variations:**
- Multiple webhook sources
- Webhook signature verification
- Async processing
- Webhook replay handling

**Common Pitfalls:**
- Not validating webhook signatures
- Missing error handling
- Slow response times
- Not acknowledging webhooks

**Related Patterns:**
- See [Webhook Handler](patterns-by-interaction.md#architecture-131-webhook-handler) in Patterns by Interaction Model

---

## Reference 6: Batch Processor (Autonomous + Sequential Pipeline + Schedule)

**Architecture:** Autonomous Agent → Sequential Pipeline Orchestration → Schedule Trigger

**Mermaid Diagram:**

```mermaid
flowchart TD
    A[Work Schedule] --> B[Input Dataset]
    B --> C[Code: Chunking]
    C --> D[ForEach Chunk]
    D --> E[API Call: Fetch Details]
    E --> F[Code: Validate]
    F --> G{Valid?}
    G -->|No| H[Retry Logic]
    H --> E
    G -->|Yes| I[API Call: Mark Complete]
    I --> J[Code: Build Report]
    J --> K[API Call: Google Sheets]
    K --> L[Next Chunk]
    L --> D
    L --> M[Final Validation]
    M --> N[Complete]
```

**Component Breakdown:**
- **Work Schedule:** Triggers batch processing
- **Code: Chunking:** Breaks dataset into chunks of 20
- **ForEach:** Iterates through chunks sequentially
- **API Call:** Fetches work order details
- **Code: Validate:** Validates at multiple checkpoints
- **Retry Logic:** Auto-retry up to 3 times
- **API Call: Mark Complete:** Marks orders as complete
- **Code: Build Report:** Creates report array
- **API Call: Google Sheets:** Logs to spreadsheet

**Data Flow:**
1. Scheduled trigger initiates batch
2. Dataset chunked into groups of 20
3. ForEach processes chunks sequentially
4. Each chunk: Fetch → Validate → Mark Complete → Log
5. Validation at 5 checkpoints
6. Retry logic for failures
7. Final validation ensures completeness

**Real-World Example:**
Work Order Handler: Processes PDFs with 100+ work orders in chunks of 20, validates at 5 checkpoints, auto-retries failures, and logs to Google Sheets.

**When to Use:**
- Large dataset processing
- Chunked processing needed
- Validation required
- Error recovery important

**Variations:**
- Dynamic chunk sizing
- Parallel chunk processing
- Progress tracking
- Partial failure handling

**Common Pitfalls:**
- Chunk size too large (timeouts)
- Chunk size too small (inefficiency)
- Missing validation checkpoints
- No progress tracking

**Related Patterns:**
- See [Batch Processor](patterns-by-interaction.md#architecture-122-batch-processor) in Patterns by Interaction Model
- See [Chain of Processors](patterns-by-orchestration.md#architecture-221-chain-of-processors) in Patterns by Orchestration

---

[← Back to README](README.md) | [Previous: Selection Framework ←](selection-framework.md) | [Next: Combinations →](combinations.md)

