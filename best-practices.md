# Best Practices & Anti-Patterns

[← Back to README](README.md)

This section covers best practices for implementing agent architectures and common anti-patterns to avoid.

---

## Best Practices

### 1. Match Interaction Model to User Needs
- **Conversational:** Use when users need to interact and get responses
- **Autonomous:** Use when tasks should run automatically without user involvement
- **Reactive:** Use when responding to external events is required

**Example:** Don't use conversational agent for scheduled data sync - use autonomous instead.

**Related:** See [Patterns by Interaction Model](patterns-by-interaction.md)

---

### 2. Choose Orchestration Pattern Based on Task Dependencies
- **Single Agent:** Simple, independent tasks
- **Sequential Pipeline:** Tasks with clear dependencies
- **Parallel Execution:** Independent tasks that can run simultaneously
- **Hierarchical:** Complex workflows requiring coordination
- **Swarm:** Distributed systems without central control

**Example:** Customer Intelligence System uses hierarchical because it needs coordination of specialized agents.

**Related:** See [Patterns by Orchestration](patterns-by-orchestration.md)

---

### 3. Select Trigger Mechanism Based on Initiation Source
- **User Message:** User-initiated interactions
- **API Call:** External system integration
- **Schedule:** Time-based automation
- **Event/Database:** Real-time event processing
- **Condition:** Threshold/pattern-based activation

**Example:** Use schedule trigger for daily reports, not user message trigger.

**Related:** See [Patterns by Trigger Mechanism](patterns-by-trigger.md)

---

### 4. Combine Patterns Appropriately
- Mix interaction models, orchestration patterns, and triggers as needed
- Don't over-complicate - start simple and add complexity only when needed
- Consider performance implications of combinations

**Example:** Conversational + Tool-Using + User Message is perfect for action-oriented chatbots.

**Related:** See [Architecture Combinations](combinations.md)

---

### 5. Consider Scalability and Performance
- Use parallel execution for independent tasks
- Use sequential for dependent operations
- Consider resource limits and rate limits
- Plan for error handling and retries

**Example:** CoinPulse uses parallel execution to process 150+ symbols simultaneously, achieving 4x performance improvement.

**Related:** See [Parallel Execution](patterns-by-orchestration.md#architecture-231-concurrent-processors)

---

### 6. Implement Proper Error Handling
- Multi-level validation for critical operations
- Auto-retry with limits for transient failures
- Graceful degradation for partial failures
- Clear error messages for users

**Example:** Work Order Handler validates at 5 checkpoints and retries up to 3 times.

**Related:** See [Reference Implementations](reference-implementations.md#reference-6-batch-processor-autonomous--sequential-pipeline--schedule)

---

### 7. Use Appropriate Data Storage
- **Memory:** Fast-changing data, temporary state, inter-skill bridge
- **Supabase:** Persistent data, relationships, historical data
- **FileStore:** Documents, files, reports
- **Pinecone:** Embeddings, RAG, semantic search

**Example:** CoinPulse uses Memory for ticker data (changes every few seconds) and Supabase for historical klines.

---

## Anti-Patterns

### Anti-Pattern 1: Using Conversational Agent for Autonomous Tasks

**Wrong:** Building a conversational agent for scheduled data collection that users never interact with.

**Right:** Use Autonomous Agent with Schedule Trigger for scheduled tasks.

**Impact:** Unnecessary complexity, poor user experience, wasted resources.

**Related:** See [Autonomous Agents](patterns-by-interaction.md#12-autonomous-agents)

---

### Anti-Pattern 2: Sequential Processing When Parallel Possible

**Wrong:** Calling 10 APIs one after another when they're independent.

**Right:** Use Parallel Execution (Async/Await) for independent operations.

**Impact:** 4x+ slower performance, poor resource utilization.

**Example:** Customer Intelligence System runs 4 agents in parallel instead of sequentially, achieving 4x performance improvement.

**Related:** See [Parallel Execution](patterns-by-orchestration.md#architecture-231-concurrent-processors)

---

### Anti-Pattern 3: Wrong Trigger Mechanism for Use Case

**Wrong:** Using user message trigger for scheduled reports.

**Right:** Use Schedule Trigger for time-based automation.

**Impact:** Poor architecture fit, unnecessary user interaction, incorrect automation pattern.

**Related:** See [Patterns by Trigger Mechanism](patterns-by-trigger.md)

---

### Anti-Pattern 4: Over-Complicating with Unnecessary Orchestration

**Wrong:** Using hierarchical orchestration for simple single-agent tasks.

**Right:** Start with Single Agent, add complexity only when needed.

**Impact:** Increased complexity, harder to maintain, slower development.

**Related:** See [Single Agent](patterns-by-orchestration.md#21-single-agent)

---

### Anti-Pattern 5: Mismatched Interaction Model and User Expectations

**Wrong:** Building autonomous agent when users expect to interact and get responses.

**Right:** Match interaction model to user needs and expectations.

**Impact:** Poor user experience, confusion, reduced adoption.

**Related:** See [Selection Framework](selection-framework.md)

---

### Anti-Pattern 6: Database for Fast-Changing Data

**Wrong:** Storing ticker data that changes every few seconds in database.

**Right:** Use Memory for frequently-changing data, database for persistence.

**Impact:** Poor performance, unnecessary database load, slow queries.

**Example:** CoinPulse uses Memory for ticker data (changes every few seconds) and Supabase for historical klines.

---

### Anti-Pattern 7: Missing Validation Checkpoints

**Wrong:** Assuming operations always succeed, only validating at the end.

**Right:** Validate at multiple checkpoints throughout workflow.

**Impact:** Data integrity issues, hard to debug, poor error recovery.

**Example:** Work Order Handler validates at 5 different checkpoints to ensure data integrity.

**Related:** See [Reference Implementations](reference-implementations.md#reference-6-batch-processor-autonomous--sequential-pipeline--schedule)

---

### Anti-Pattern 8: No Retry Limits

**Wrong:** Retrying indefinitely on failure.

**Right:** Implement maximum retry attempts (e.g., 3) to prevent infinite loops.

**Impact:** Infinite loops, resource exhaustion, system instability.

---

### Anti-Pattern 9: Monolithic Single Agent When Specialization Needed

**Wrong:** One agent handling everything when specialized agents would be better.

**Right:** Break into specialized agents with orchestrator when complexity warrants.

**Impact:** Hard to maintain, poor scalability, difficult to optimize.

**Example:** Customer Intelligence System uses 6 specialized agents instead of one monolithic agent.

**Related:** See [Manager-Worker Pattern](patterns-by-orchestration.md#architecture-241-manager-worker-pattern)

---

### Anti-Pattern 10: Not Handling Errors Gracefully

**Wrong:** Failing completely when one operation fails.

**Right:** Implement graceful degradation, partial success handling, clear error messages.

**Impact:** Poor user experience, system instability, difficult debugging.

---

## Summary

**Do:**
✅ Match patterns to use case requirements
✅ Start simple, add complexity when needed
✅ Use parallel execution for independent tasks
✅ Validate at multiple checkpoints
✅ Implement proper error handling and retries
✅ Use appropriate data storage for each use case

**Don't:**
❌ Over-complicate simple tasks
❌ Use wrong interaction model for use case
❌ Process sequentially when parallel is possible
❌ Skip validation checkpoints
❌ Retry indefinitely
❌ Use database for fast-changing data
❌ Fail completely on partial errors

---

[← Back to README](README.md) | [Previous: Combinations ←](combinations.md)

