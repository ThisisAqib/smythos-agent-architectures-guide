# Architectures by Interaction Model

[← Back to README](README.md)

This section covers agent architectures organized by how they interact with users and systems.

---

## 1.1 Conversational Agents

**User Involvement:** High - continuous dialogue-based interaction

Interactive agents that engage in back-and-forth dialogue with users.

---

#### Architecture 1.1.1: Simple Q&A Bot

**Pattern Name:** "Knowledge-Based Responder"

**Description:** Answers questions using LLM knowledge without external data retrieval. The simplest conversational agent pattern.

**Architecture Diagram:**

```mermaid
flowchart LR
    A["User Message"] --> B["Agent Skill"]
    B --> C["GenAI LLM"]
    C --> D["Response"]
    D -.->|"conversation continues"| A
```

**Components:**
- **Agent Skill** - Entry point for user messages
- **GenAI LLM** - Processes question and generates answer

**Use Cases:**
- General knowledge Q&A
- Simple assistance
- FAQ handling
- Basic chatbot functionality

**Examples:**
- Basic chatbot for customer support
- General knowledge assistant
- FAQ responder

**When to Use:**
- Simple questions that don't require external data
- General knowledge is sufficient
- No document or database access needed
- Quick implementation needed

**Real-World Example:**
Basic customer support chatbot that answers common questions using LLM knowledge.

**Variations:**
- Add system prompts for specific domains
- Include conversation history for context
- Add personality/tonality customization

**Common Pitfalls:**
- Using for questions requiring factual data (use RAG instead)
- Not handling out-of-scope questions gracefully
- Missing conversation context

---

#### Architecture 1.1.2: RAG Knowledge Agent

**Pattern Name:** "Retrieval-Augmented Responder"

**Description:** Retrieves relevant information from documents/databases before answering questions. Grounds responses in actual data sources.

**Architecture Diagram:**

```mermaid
flowchart TD
    A[User Message] --> B[Agent Skill]
    B --> C[Query Processing]
    C --> D[Vector DB Query]
    D --> E[Context Retrieval]
    E --> F[GenAI LLM]
    F --> G[Response]
    G --> A
    
    H[(Vector Database)] --> D
    I[(Knowledge Base)] --> D
```

**Components:**
- **Agent Skill** - Entry point for user messages
- **Vector DB Query** - Searches for relevant context
- **Context Retrieval** - Retrieves relevant documents/chunks
- **GenAI LLM** - Generates answer using retrieved context

**Use Cases:**
- Document Q&A systems
- Knowledge base queries
- Context-aware responses
- Research assistance

**Examples:**
- Document assistant for company policies
- Knowledge base chatbot
- Research assistant with paper access
- Customer support with product knowledge

**When to Use:**
- Need document grounding for accuracy
- Factual responses required
- Knowledge base integration needed
- Reduce hallucinations

**Real-World Example:**
Customer support agent that retrieves product documentation before answering technical questions.

**Variations:**
- Multiple knowledge sources
- Hybrid search (keyword + semantic)
- Citation and source tracking
- Multi-document synthesis

**Common Pitfalls:**
- Insufficient context retrieval
- Not handling "no relevant context" cases
- Over-reliance on retrieved content without verification

---

#### Architecture 1.1.3: Tool-Using Assistant

**Pattern Name:** "Action-Capable Conversational Agent"

**Description:** Has skills to execute actions (book, order, lookup) while maintaining conversation. Can perform tasks, not just answer questions.

**Architecture Diagram:**

```mermaid
flowchart TD
    A[User Message] --> B[Agent Skill]
    B --> C[Intent Detection]
    C --> D{Action Needed?}
    D -->|Yes| E[Tool Selection]
    D -->|No| F[GenAI LLM]
    E --> G[Action Execution]
    G --> H[Result Processing]
    H --> I[Response]
    F --> I
    I --> A
    
    J[Tool Registry] --> E
    K[API Calls] --> G
    L[Database] --> G
```

**Components:**
- **Agent Skill** - Entry point with tool access
- **Intent Detection** - Determines if action needed
- **Tool Selection** - Chooses appropriate tool/skill
- **Action Execution** - Executes selected tool
- **GenAI LLM** - Handles conversation and tool results

**Use Cases:**
- Booking systems
- Order processing
- Lookup services
- Action-oriented conversations
- Task automation via chat

**Examples:**
- Booking assistant (hotels, flights, restaurants)
- Order assistant for e-commerce
- Lookup bot for databases
- Action chatbot for system operations

**When to Use:**
- Need to execute actions, not just answer questions
- Tool integration required
- Action-oriented tasks
- Multi-step task completion

**Real-World Example:**
CoinPulse chatbot with 8 specialized skills: `get_top_movers`, `get_market_overview`, `get_symbol_analysis`, `get_breakouts`, `get_klines_for_chart`, `get_news_for_symbol`, `get_news_sentiment`, `get_breaking_news`.

**Variations:**
- Single tool vs multiple tools
- Tool chaining (one tool calls another)
- Conditional tool execution
- Tool result formatting

**Common Pitfalls:**
- Not validating tool inputs
- Missing error handling for tool failures
- Poor tool selection logic
- Not explaining actions to users

---

#### Architecture 1.1.4: Multi-Turn Specialist

**Pattern Name:** "Context-Preserving Conversational Agent"

**Description:** Maintains context across complex, multi-turn conversations. Remembers previous exchanges and builds on them.

**Architecture Diagram:**

```mermaid
flowchart TD
    A[User Message] --> B[Agent Skill]
    B --> C[Context Memory]
    C --> D[State Management]
    D --> E[Context Retrieval]
    E --> F[GenAI LLM]
    F --> G[Response Generation]
    G --> H[Context Update]
    H --> I[Response]
    I --> A
    
    J[(Memory/State Store)] --> C
    C --> J
```

**Components:**
- **Agent Skill** - Entry point
- **Context Memory** - Stores conversation history
- **State Management** - Tracks conversation state
- **Context Retrieval** - Retrieves relevant history
- **GenAI LLM** - Generates context-aware responses
- **Context Update** - Updates stored context

**Use Cases:**
- Complex problem-solving
- Multi-step conversations
- Context-dependent dialogue
- Consultation services
- Support specialists

**Examples:**
- Support specialist handling complex issues
- Consultation agent for planning
- Multi-step Q&A systems
- Troubleshooting assistant

**When to Use:**
- Complex conversations requiring context
- Multi-step problem solving
- Context needed across turns
- Long-running conversations

**Real-World Example:**
Customer support agent that maintains context across multiple interactions, remembering previous issues and solutions discussed.

**Variations:**
- Session-based vs persistent context
- Context summarization for long conversations
- Multi-user context management
- Context expiration policies

**Common Pitfalls:**
- Context window limits
- Storing too much or too little context
- Context confusion across sessions
- Not clearing context when needed

---

## 1.2 Autonomous Agents

**User Involvement:** Low - fire and forget, self-directed task completion

Background agents that run without user interaction, completing tasks independently.

---

#### Architecture 1.2.1: Scheduled Data Pipeline

**Pattern Name:** "Time-Driven Collector"

**Description:** Periodic fetch, transform, and store operations executed on schedule. Automates repetitive data collection tasks.

**Architecture Diagram:**

```mermaid
flowchart LR
    A[Work Schedule] --> B[API Call]
    B --> C[Transform]
    C --> D[Validate]
    D --> E[Storage]
    
    F[(External API)] --> B
    E --> G[(Database)]
    E --> H[(FileStore)]
```

**Components:**
- **Work Schedule** - Time-based trigger (cron-like)
- **API Call** - Fetches data from external sources
- **Transform** - Processes and transforms data
- **Validate** - Validates data quality
- **Storage** - Stores processed data

**Use Cases:**
- Data synchronization
- Periodic data collection
- Scheduled imports
- Regular data updates

**Examples:**
- Hourly data sync from external APIs
- Daily imports from databases
- Periodic API collection
- Scheduled data refresh

**When to Use:**
- Periodic data needs
- Scheduled operations
- Time-based automation
- Regular data collection

**Real-World Example:**
CoinPulse ticker collection runs every 5 minutes, fetching Binance US data for 150+ trading pairs and storing in Memory for instant access.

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

---

#### Architecture 1.2.2: Batch Processor

**Pattern Name:** "Chunk-Based Processor"

**Description:** Process large datasets in chunks with validation and error handling. Handles large volumes efficiently.

**Architecture Diagram:**

```mermaid
flowchart TD
    A[Input Dataset] --> B[Chunking]
    B --> C[ForEach Chunk]
    C --> D[Process]
    D --> E[Validate]
    E --> F{Valid?}
    F -->|No| G[Retry Logic]
    G --> D
    F -->|Yes| H[Aggregate]
    H --> I[Final Output]
    
    J[Chunk 1] --> C
    K[Chunk 2] --> C
    L[Chunk N] --> C
```

**Components:**
- **Input** - Large dataset
- **Chunking** - Breaks into manageable chunks
- **ForEach** - Iterates through chunks
- **Process** - Processes each chunk
- **Validate** - Validates processing results
- **Retry Logic** - Handles failures
- **Aggregate** - Combines results

**Use Cases:**
- Large dataset processing
- Bulk operations
- Batch transformations
- Mass data imports

**Examples:**
- Bulk data processing
- Large file processing
- Batch imports
- Mass updates

**When to Use:**
- Large volumes
- Chunked processing needed
- Validation required
- Error recovery important

**Real-World Example:**
Work Order Handler processes PDFs with 100+ work orders in chunks of 20, with validation at each stage and auto-retry logic.

**Variations:**
- Sequential vs parallel chunking
- Dynamic chunk sizing
- Progress tracking
- Partial failure handling

**Common Pitfalls:**
- Chunk size too large (timeouts)
- Chunk size too small (inefficiency)
- No progress tracking
- Missing validation

---

#### Architecture 1.2.3: Content Enrichment

**Pattern Name:** "AI-Enhanced Processor"

**Description:** Enhance data with AI analysis, extraction, or generation. Adds intelligence to raw data.

**Architecture Diagram:**

```mermaid
flowchart LR
    A[Input Content] --> B[GenAI LLM]
    B --> C[Analysis/Extraction]
    C --> D[Enrichment]
    D --> E[Transform]
    E --> F[Storage]
    
    G[Sentiment] --> D
    H[Summary] --> D
    I[Entities] --> D
```

**Components:**
- **Input** - Raw content/data
- **GenAI LLM** - Performs AI analysis
- **Analysis/Extraction** - Extracts insights
- **Enrichment** - Adds metadata/insights
- **Transform** - Formats enriched data
- **Storage** - Stores enriched content

**Use Cases:**
- Content analysis
- Data enrichment
- AI-powered processing
- Metadata generation

**Examples:**
- News analysis with sentiment
- Content summarization
- Sentiment analysis
- Data extraction from unstructured content

**When to Use:**
- AI enhancement needed
- Content analysis required
- Data enrichment needed
- Metadata generation

**Real-World Example:**
CoinPulse news collection processes each article through Claude 4 Sonnet, extracting sentiment, importance rating, category, summaries, and coin mentions.

**Variations:**
- Single vs multi-pass analysis
- Custom extraction schemas
- Batch vs streaming processing
- Quality scoring

**Common Pitfalls:**
- Over-enrichment (too much metadata)
- Inconsistent extraction
- Missing validation
- High LLM costs

---

#### Architecture 1.2.4: Report Generator

**Pattern Name:** "Periodic Summary Creator"

**Description:** Create periodic summaries, reports, or analytics automatically. Generates insights on schedule.

**Architecture Diagram:**

```mermaid
flowchart TD
    A[Work Schedule] --> B[Data Collection]
    B --> C[Analysis]
    C --> D[Report Generation]
    D --> E[Formatting]
    E --> F[Distribution]
    
    G[(Data Sources)] --> B
    F --> H[Email]
    F --> I[Dashboard]
    F --> J[File Storage]
```

**Components:**
- **Work Schedule** - Triggers report generation
- **Data Collection** - Gathers data from sources
- **Analysis** - Analyzes collected data
- **Report Generation** - Creates report content
- **Formatting** - Formats report
- **Distribution** - Sends/distributes report

**Use Cases:**
- Periodic reporting
- Analytics generation
- Summary creation
- Dashboard updates

**Examples:**
- Daily reports
- Weekly summaries
- Analytics dashboards
- Executive summaries

**When to Use:**
- Regular reporting needs
- Automated summaries
- Periodic analytics
- Scheduled insights

**Real-World Example:**
Daily market summary report that collects data, analyzes trends, generates insights, and emails to stakeholders.

**Variations:**
- Multiple report formats
- Customizable recipients
- Interactive vs static reports
- Report scheduling flexibility

**Common Pitfalls:**
- Missing data handling
- Report format issues
- Distribution failures
- No error notifications

---

#### Architecture 1.2.5: Monitor & Alert

**Pattern Name:** "Threshold-Based Monitor"

**Description:** Watch metrics, conditions, or data and notify on threshold breaches or pattern matches. Continuous monitoring with alerts.

**Architecture Diagram:**

```mermaid
flowchart TD
    A[Work Schedule] --> B[Data Collection]
    B --> C[Condition Check]
    C --> D{Threshold Breach?}
    D -->|Yes| E[Alert Logic]
    D -->|No| F[Continue Monitoring]
    E --> G[Notification]
    F --> A
    
    H[(Metrics Source)] --> B
    G --> I[Email]
    G --> J[Slack]
    G --> K[SMS]
```

**Components:**
- **Work Schedule** - Periodic monitoring trigger
- **Data Collection** - Gathers metrics/data
- **Condition Check** - Evaluates thresholds/patterns
- **Alert Logic** - Determines alert severity
- **Notification** - Sends alerts

**Use Cases:**
- System monitoring
- Threshold alerts
- Condition-based notifications
- Health monitoring

**Examples:**
- Health monitoring
- Performance alerts
- Threshold notifications
- Anomaly detection

**When to Use:**
- Monitoring needs
- Alert requirements
- Threshold-based actions
- Continuous oversight

**Real-World Example:**
System health monitor that checks CPU, memory, disk usage every 5 minutes and sends alerts when thresholds exceed 90%.

**Variations:**
- Multiple thresholds
- Alert escalation
- Alert deduplication
- Recovery notifications

**Common Pitfalls:**
- Alert fatigue (too many alerts)
- Missing critical alerts
- No alert history
- False positives

---

## 1.3 Reactive Agents

**User Involvement:** None - event-triggered, responds to external events

Event-driven agents activated by external signals without user interaction.

---

#### Architecture 1.3.1: Webhook Handler

**Pattern Name:** "Event Payload Processor"

**Description:** Process incoming webhook payloads from external systems. Handles real-time event notifications.

**Architecture Diagram:**

```mermaid
flowchart LR
    A[Webhook Request] --> B[Agent Skill]
    B --> C[Advanced Request Parts]
    C --> D[Decode]
    D --> E[Validate]
    E --> F[Process]
    F --> G[Respond]
    
    H[External System] --> A
```

**Components:**
- **Agent Skill** - Webhook endpoint (Advanced Request Parts enabled)
- **Decode** - Decodes webhook payload
- **Validate** - Validates payload structure
- **Process** - Processes event
- **Respond** - Sends acknowledgment

**Use Cases:**
- Third-party integrations
- Webhook processing
- Event handling
- Real-time notifications

**Examples:**
- Payment webhooks (Stripe, PayPal)
- GitHub webhooks
- Stripe events
- External notifications

**When to Use:**
- External webhook integration
- Event processing
- Third-party events
- Real-time event handling

**Real-World Example:**
Gmail Conversational Agent receives Pub/Sub webhooks from Google, decodes base64 messages, extracts email information, and processes accordingly.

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

---

#### Architecture 1.3.2: Form Processor

**Pattern Name:** "Submission Handler"

**Description:** Handle form submissions end-to-end with validation and processing. Complete form workflow automation.

**Architecture Diagram:**

```mermaid
flowchart TD
    A[Form Submission] --> B[Agent Skill]
    B --> C[Form Data Extraction]
    C --> D[Validation]
    D --> E{Valid?}
    E -->|No| F[Error Response]
    E -->|Yes| G[Process]
    G --> H[Response/Notification]
    
    I[Form Fields] --> C
    H --> J[User]
    H --> K[Admin]
```

**Components:**
- **Agent Skill** - Receives form submission
- **Form Data Extraction** - Extracts form fields
- **Validation** - Validates form data
- **Process** - Processes submission
- **Response/Notification** - Sends confirmation

**Use Cases:**
- Form handling
- Submission processing
- Data collection forms
- Registration workflows

**Examples:**
- Contact forms
- Survey processing
- Application forms
- Registration forms

**When to Use:**
- Form submissions
- Data collection
- Submission processing
- Form automation

**Real-World Example:**
Contact form handler that extracts fields, validates email format, stores in database, sends confirmation email, and notifies admin.

**Variations:**
- Multi-step forms
- File uploads
- Conditional validation
- Integration with CRM

**Common Pitfalls:**
- Missing validation
- Not handling file uploads
- No confirmation to user
- Spam handling

---

#### Architecture 1.3.3: Multi-Agent Orchestrator

**Pattern Name:** "Event-Driven Coordinator"

**Description:** Coordinate specialist sub-agents in response to events. Complex event processing with multiple agents.

**Architecture Diagram:**

```mermaid
flowchart TD
    A[Event Trigger] --> B[Master Agent]
    B --> C[Route]
    C --> D[Sub-Agent A]
    C --> E[Sub-Agent B]
    C --> F[Sub-Agent C]
    D --> G[Aggregate]
    E --> G
    F --> G
    G --> H[Final Output]
    
    I[Parallel Execution] --> D
    I --> E
    I --> F
    J[Sequential Execution] --> D
```

**Components:**
- **Event Trigger** - Initiates orchestration
- **Master Agent** - Coordinates workflow
- **Route** - Routes to appropriate agents
- **Sub-Agents** - Specialized processors
- **Aggregate** - Combines results

**Use Cases:**
- Complex event processing
- Multi-agent coordination
- Event-driven workflows
- Specialized processing

**Examples:**
- Order processing orchestration
- Event-driven automation
- Complex event handling
- Multi-stage event processing

**When to Use:**
- Complex events
- Multi-agent coordination
- Specialized processing needed
- Event-driven workflows

**Real-World Example:**
Customer Intelligence System receives customer data event, master orchestrator calls business context agent (sequential), then coordinates 4 parallel agents (competitor, creator, hashtag, keyword), and aggregates results.

**Variations:**
- Sequential then parallel
- Conditional routing
- Error handling strategies
- Partial success handling

**Common Pitfalls:**
- Orchestration complexity
- Single point of failure
- Poor error handling
- Agent communication overhead

---

#### Architecture 1.3.4: Integration Bridge

**Pattern Name:** "Bidirectional System Connector"

**Description:** Connect two systems bidirectionally, syncing data and events. Enables seamless system integration.

**Architecture Diagram:**

```mermaid
flowchart LR
    A[System A] --> B[Event A]
    B --> C[Transform]
    C --> D[System B Update]
    D --> E[Event B]
    E --> F[Transform]
    F --> G[System A Update]
    G --> A
    
    H[Data Mapping] --> C
    H --> F
```

**Components:**
- **System A/B Events** - Events from each system
- **Transform** - Maps data between schemas
- **System Updates** - Updates target system
- **Data Mapping** - Schema transformation logic

**Use Cases:**
- System integration
- Bidirectional sync
- Data synchronization
- System connectivity

**Examples:**
- CRM ↔ Email sync
- Database ↔ API sync
- System integrations
- Data synchronization

**When to Use:**
- Two systems need connection
- Bidirectional sync
- Integration needs
- Data synchronization

**Real-World Example:**
Notion Data Fetcher connects Notion database with FreightOS API, mapping Notion fields to FreightOS parameters, extracting PDF data, calling FreightOS for estimates, and updating Notion records.

**Variations:**
- One-way vs bidirectional
- Real-time vs batch sync
- Conflict resolution
- Sync filtering

**Common Pitfalls:**
- Schema mismatch issues
- Sync conflicts
- Missing data handling
- Infinite sync loops

---

#### Architecture 1.3.5: Event Router

**Pattern Name:** "Intelligent Event Dispatcher"

**Description:** Route events to appropriate handlers based on event type, content, or conditions. Smart event distribution.

**Architecture Diagram:**

```mermaid
flowchart TD
    A[Event] --> B[Classification]
    B --> C[Routing Logic]
    C --> D{Route To}
    D -->|Type A| E[Handler A]
    D -->|Type B| F[Handler B]
    D -->|Type C| G[Handler C]
    E --> H[Process]
    F --> H
    G --> H
    
    I[Classifier] --> B
    J[Rules Engine] --> C
```

**Components:**
- **Event** - Incoming event
- **Classification** - Classifies event type
- **Routing Logic** - Determines handler
- **Handler Selection** - Selects appropriate handler
- **Process** - Processes routed event

**Use Cases:**
- Event routing
- Intelligent dispatching
- Conditional processing
- Multi-handler systems

**Examples:**
- Email routing
- Ticket routing
- Event classification
- Smart routing

**When to Use:**
- Multiple handlers
- Routing logic needed
- Conditional processing
- Event classification

**Real-World Example:**
RFP Scraper orchestrator routes URLs based on extension (.pdf vs non-.pdf) and content availability (raw_content parameter), sending to appropriate specialized handlers.

**Variations:**
- Content-based routing
- Priority-based routing
- Load balancing
- Fallback handlers

**Common Pitfalls:**
- Incorrect classification
- Missing handler cases
- No fallback routing
- Routing performance issues

---

[← Back to README](README.md) | [Next: Patterns by Orchestration →](patterns-by-orchestration.md)

