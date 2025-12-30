# Architectures by Trigger Mechanism

[← Back to README](README.md)

This section covers agent architectures organized by what initiates agent execution.

---

## 3.1 User Message Trigger

**Examples:** Chat input, form submission

---

#### Architecture 3.1.1: Conversational Trigger Handler

**Pattern Name:** "Message-Driven Processor"

**Description:** Agent activated by user messages, maintaining conversation context. User-initiated interactions.

**Architecture Diagram:**

```mermaid
flowchart LR
    A[User Message] --> B[Agent Skill]
    B --> C[Context Retrieval]
    C --> D[Processing]
    D --> E[Response]
    E --> A
    
    F[(Context Store)] --> C
```

**Components:**
- **User Message** - Chat input
- **Agent Skill** - Message handler
- **Context Retrieval** - Gets conversation context
- **Processing** - Processes message
- **Response** - Returns answer

**Use Cases:**
- Customer support
- Q&A systems
- Conversational interfaces
- Chat-based automation

**Examples:**
- Chatbots
- Support agents
- Q&A bots
- Conversational assistants

**When to Use:**
- User interaction needed
- Conversational interface
- Message-driven
- Real-time responses

**Real-World Example:**
Customer support chatbot that receives user messages, retrieves conversation history, processes query, and responds with helpful information.

**Variations:**
- Multi-channel support
- Voice integration
- Rich media responses
- Context persistence

**Common Pitfalls:**
- Context loss
- Slow response times
- Poor error handling
- Missing user feedback

---

## 3.2 API Call Trigger

**Examples:** REST endpoint, webhook

---

#### Architecture 3.2.1: API Endpoint Handler

**Pattern Name:** "Request-Response Processor"

**Description:** Agent exposed as API endpoint, processing requests and returning responses. Service-oriented architecture.

**Architecture Diagram:**

```mermaid
flowchart LR
    A[API Request] --> B[Agent Skill]
    B --> C[Processing]
    C --> D[API Response]
    
    E[HTTP/REST] --> A
    D --> E
```

**Components:**
- **API Request** - HTTP request
- **Agent Skill** - API endpoint
- **Processing** - Request processing
- **API Response** - HTTP response

**Use Cases:**
- API integrations
- Service endpoints
- Request processing
- Microservices

**Examples:**
- REST APIs
- Webhook endpoints
- Service integrations
- API gateways

**When to Use:**
- API integration
- Service exposure
- Request-response pattern
- System integration

**Real-World Example:**
Agent exposed as REST API endpoint that receives JSON requests, processes data, and returns structured JSON responses.

**Variations:**
- Authentication/authorization
- Rate limiting
- Request validation
- Response formatting

**Common Pitfalls:**
- Missing authentication
- No rate limiting
- Poor error responses
- API versioning issues

---

## 3.3 Schedule Trigger

**Examples:** Cron, intervals

---

#### Architecture 3.3.1: Scheduled Executor

**Pattern Name:** "Time-Based Processor"

**Description:** Agent executes on schedule, performing periodic tasks automatically. Time-driven automation.

**Architecture Diagram:**

```mermaid
flowchart LR
    A[Work Schedule] --> B[Agent Skill]
    B --> C[Processing]
    C --> D[Output/Storage]
    
    E[Cron/Interval] --> A
```

**Components:**
- **Work Schedule** - Time-based trigger
- **Agent Skill** - Scheduled task
- **Processing** - Task execution
- **Output/Storage** - Results storage

**Use Cases:**
- Scheduled tasks
- Periodic operations
- Time-based automation
- Regular maintenance

**Examples:**
- Scheduled reports
- Periodic sync
- Time-based processing
- Cron jobs

**When to Use:**
- Periodic operations
- Scheduled tasks
- Time-based triggers
- Regular automation

**Real-World Example:**
Daily report generator that runs at 9 AM every day, collects data, generates report, and emails to stakeholders.

**Variations:**
- Multiple schedules
- Timezone handling
- Schedule dependencies
- Failure recovery

**Common Pitfalls:**
- Timezone issues
- Schedule conflicts
- Missing error handling
- No execution history

---

## 3.4 Event/Database Trigger

**Examples:** Row insert, file upload

---

#### Architecture 3.4.1: Event-Driven Processor

**Pattern Name:** "Event-Triggered Handler"

**Description:** Agent activated by database events, file uploads, or system events. Real-time event processing.

**Architecture Diagram:**

```mermaid
flowchart LR
    A[Event] --> B[Agent Skill]
    B --> C[Processing]
    C --> D[Response/Action]
    
    E[DB Insert] --> A
    F[File Upload] --> A
    G[System Event] --> A
```

**Components:**
- **Event** - Database/file/system event
- **Agent Skill** - Event handler
- **Processing** - Event processing
- **Response/Action** - Result action

**Use Cases:**
- Real-time processing
- Event-driven workflows
- Database triggers
- File processing

**Examples:**
- File processing
- Database event handling
- Real-time workflows
- Event automation

**When to Use:**
- Event-driven needs
- Real-time processing
- Database/file triggers
- Immediate response needed

**Real-World Example:**
File upload handler that processes uploaded PDFs immediately, extracts data, validates, and stores in database.

**Variations:**
- Multiple event types
- Event filtering
- Event batching
- Event replay

**Common Pitfalls:**
- Event loss
- Duplicate processing
- Event ordering issues
- Missing event validation

---

## 3.5 Condition Trigger

**Examples:** Threshold breach, pattern match

---

#### Architecture 3.5.1: Conditional Monitor

**Pattern Name:** "Condition-Based Activator"

**Description:** Agent monitors conditions and activates when thresholds are breached or patterns match. Conditional automation.

**Architecture Diagram:**

```mermaid
flowchart TD
    A[Monitor] --> B[Condition Check]
    B --> C{Threshold/Pattern Match?}
    C -->|Yes| D[Agent Activation]
    C -->|No| A
    D --> E[Processing]
    E --> F[Action]
```

**Components:**
- **Monitor** - Continuous monitoring
- **Condition Check** - Evaluates conditions
- **Threshold/Pattern Match** - Detects matches
- **Agent Activation** - Triggers agent
- **Processing** - Conditional processing
- **Action** - Result action

**Use Cases:**
- Alerting
- Monitoring
- Conditional automation
- Threshold-based actions

**Examples:**
- Alert systems
- Monitoring agents
- Conditional processors
- Threshold automation

**When to Use:**
- Monitoring needs
- Conditional activation
- Threshold-based triggers
- Pattern detection

**Real-World Example:**
System monitor that checks CPU usage every minute, activates agent when usage exceeds 90%, and sends alert notifications.

**Variations:**
- Multiple conditions
- Condition combinations
- Alert escalation
- Recovery detection

**Common Pitfalls:**
- Alert fatigue
- False positives
- Missing critical conditions
- No recovery handling

---

[← Back to README](README.md) | [Previous: Patterns by Orchestration ←](patterns-by-orchestration.md) | [Next: Selection Framework →](selection-framework.md)

