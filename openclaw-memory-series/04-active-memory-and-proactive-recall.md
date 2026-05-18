# Active Memory: How OpenClaw's AI Remembers Before You Ask

![Hero: Active Memory](./images/article4-hero.png)

*This is Part 4 of a 5-part series on how OpenClaw built a production-grade memory system for AI agents.*

**Series Navigation:**
- [Part 1: Why AI Agents Need Memory](./01-why-ai-agents-need-memory.md)
- [Part 2: Inside the Memory Architecture](./02-inside-the-memory-architecture.md)
- [Part 3: The Hybrid Search Engine - Vector Meets Full-Text](./03-the-hybrid-search-engine.md)
- **Part 4: Active Memory & Proactive Recall** (You are here)
- [Part 5: Memory Lifecycle - From Creation to Deep Dreaming](./05-memory-lifecycle-creation-to-deep-dreaming.md)

---

## The Difference Between Searching and Remembering

There's a fundamental difference between an AI that can *search* its memory and an AI that actually *remembers*.

**Search** is reactive. The user asks a question, the agent explicitly calls `memory_search`, gets results, and incorporates them into the response. It works, but it requires the agent to *know* it should search -- and to formulate the right query.

**Remembering** is proactive. When a friend mentions they're going to Italy, you don't consciously "search your memory database." Your brain automatically surfaces the fact that they're vegetarian, that you went to Rome two years ago, that they mentioned wanting to learn Italian. These memories just *appear* in your awareness.

OpenClaw's **active-memory** extension bridges this gap. Before every single prompt assembly, it proactively searches for memories that might be relevant to the current conversation -- without the agent or user explicitly asking.

---

## How It Works: The Big Picture

```mermaid
sequenceDiagram
    autonumber
    participant User as User
    participant Agent as Agent Runtime
    participant Context as Context Engine
    participant Active as active-memory
    participant SubAgent as Sub-Agent
    participant Memory as Memory Search

    User->>Agent: Sends message
    Agent->>Context: Begin prompt assembly

    rect rgb(255, 243, 224)
        Note over Context,Memory: Proactive Recall (happens automatically)
        Context->>Active: Fire before_prompt_build hook
        Active->>Active: Check eligibility
        Active->>Active: Build recall query from recent messages
        Active->>SubAgent: Spawn lightweight sub-agent
        SubAgent->>Memory: memory_search(derived query)
        Memory-->>SubAgent: Search results
        SubAgent->>SubAgent: Analyze & summarize relevant memories
        SubAgent-->>Active: Recall summary
        Active-->>Context: Inject memory context into prompt
    end

    Context-->>Agent: Assembled prompt (with proactive memories)
    Agent->>Agent: Run inference (memories already available)
    Agent-->>User: Response informed by past context
```

The key insight: **the user never asked for those memories.** The active-memory system decided on its own that they were relevant and injected them before the main agent even saw the prompt.

---

## The Eligibility Check: Not Every Message Needs Memory

Running a proactive memory search on every single message would be wasteful. A "hello" doesn't need memory recall. Neither does a "thanks!" response. The active-memory extension runs an **eligibility check** before doing anything:

```
Eligibility Check Pipeline
    |
    +-- Is the plugin enabled?
    |   (activeRecall.enabled: true)
    |
    +-- Is this agent in the allowed list?
    |   (activeRecall.agents: ["*"] or ["agent-1", "agent-2"])
    |
    +-- Is this channel excluded?
    |   (some channels may opt out)
    |
    +-- Is there meaningful conversation context?
    |   (skip if no user messages yet)
    |
    +-- Has enough time passed since last recall?
    |   (avoid redundant recalls on rapid messages)
    |
    All checks pass? → Proceed with recall
    Any check fails? → Skip (zero overhead)
```

This gating is important for two reasons:

1. **Performance**: The sub-agent takes 100-500ms. You don't want that on every keystroke in a fast-paced chat.
2. **Cost**: If using a cloud LLM for the sub-agent, every recall costs tokens. Gating prevents wasteful API calls.

---

## Building the Recall Query

When recall proceeds, the system needs to figure out *what* to search for. It doesn't just take the user's last message verbatim -- it analyzes the conversation context to build an effective search query.

### Three Query Modes

```mermaid
flowchart TB
    subgraph MODES["Query Construction Modes"]
        MSG["message mode<br/><i>Use only the last message</i><br/>Fast, but narrow context"]
        RECENT["recent mode (default)<br/><i>Use last N messages</i><br/>Good balance of context + speed"]
        FULL["full mode<br/><i>Use entire conversation</i><br/>Maximum context, higher cost"]
    end

    CONFIG["queryMode config"] --> MODES

    MSG --> Q1["Query: 'Can you set up<br/>the database migration?'"]
    RECENT --> Q2["Query derived from last 5-10<br/>messages of conversation"]
    FULL --> Q3["Query derived from entire<br/>conversation history"]

    style MSG fill:#E3F2FD,stroke:#1565C0
    style RECENT fill:#E8F5E9,stroke:#2E7D32
    style FULL fill:#FFF3E0,stroke:#E65100
```

**`message` mode**: Takes only the latest user message. Fastest and cheapest, but might miss context. Best for: simple Q&A interactions.

**`recent` mode** (default): Takes the last N messages (configurable). Balances context breadth with speed. The sub-agent sees enough conversation to understand what's being discussed without processing the entire history.

**`full` mode**: Uses the entire conversation. Maximum recall quality, but highest cost and latency. Best for: long, complex conversations where earlier context matters.

---

## The Sub-Agent: A Tiny AI Inside Your AI

Here's the most fascinating part of the system: the recall is performed by a **separate, lightweight AI agent** that's spun up specifically for this task.

### Why a Sub-Agent?

You might wonder: why not just run a `memory_search` call directly? Why spawn a whole sub-agent?

The answer is **intelligence**. A simple search query might not capture what's relevant. The sub-agent can:

1. **Rephrase** the conversation into effective search queries
2. **Run multiple searches** if the first one isn't sufficient
3. **Filter and rank** results based on conversational relevance
4. **Synthesize** results into a concise summary

It's the difference between a librarian who gives you the book you asked for, and one who reads your research proposal and brings you the five books you didn't know you needed.

### Sub-Agent Configuration

```yaml
activeRecall:
  model: "github-copilot/gpt-5.4-mini"  # Lightweight model
  timeoutMs: 15000                        # 15 second max
```

The sub-agent uses a **cheap, fast model** (like GPT-4.1 Mini or a similar lightweight model). It doesn't need the power of GPT-4 or Claude -- it's doing search and summarization, not complex reasoning. This keeps costs low and latency acceptable.

The timeout is critical: if the sub-agent takes too long (network issues, slow model), the system gracefully skips recall rather than blocking the user's message.

---

## Four Prompt Styles: Tuning Recall Personality

Not every agent needs the same recall behavior. A creative writing assistant should recall loosely and broadly. A compliance agent should recall precisely and conservatively. The active-memory extension supports four **prompt styles** that control how the sub-agent behaves:

```mermaid
flowchart TB
    subgraph STYLES["Prompt Styles"]
        BAL["balanced (default)<br/><br/>Mix preferences + facts<br/>Good for general assistants"]
        STRICT["strict<br/><br/>Facts only, no speculation<br/>Good for compliance, legal"]
        RECALL["recall-heavy<br/><br/>Maximize breadth<br/>Good for creative, brainstorming"]
        PREC["precision-heavy<br/><br/>Only high-confidence matches<br/>Good for technical, coding"]
    end

    CONFIG["promptStyle config"] --> STYLES

    style BAL fill:#E8F5E9,stroke:#2E7D32
    style STRICT fill:#FCE4EC,stroke:#AD1457
    style RECALL fill:#E3F2FD,stroke:#1565C0
    style PREC fill:#FFF9C4,stroke:#F57F17
```

### Balanced (Default)
The sub-agent is told to mix user preferences, past decisions, and relevant facts. It might recall that "the user prefers Python" alongside "the team chose PostgreSQL for analytics." This is the most versatile style.

### Strict
The sub-agent only surfaces verified facts with high confidence. No inferences, no speculation, no "you might also be interested in..." Perfect for domains where accuracy is critical.

### Recall-Heavy
The sub-agent casts a wide net, bringing back anything that might be tangentially relevant. It errs on the side of inclusion. Great for creative tasks, brainstorming sessions, and exploratory conversations.

### Precision-Heavy
The opposite of recall-heavy. The sub-agent only surfaces results with very high relevance scores. It might return fewer results, but each one is almost certainly relevant. Ideal for technical work where irrelevant context is distracting.

---

## The Recall Cache: Don't Search Twice

If a user sends three messages in rapid succession, all about the same topic, we don't want to run three separate recall searches. The **recall cache** prevents this:

```
Message 1: "Let's work on the API"
    → Cache miss → Run recall → Store result (TTL: 5 min)

Message 2: "Specifically the authentication endpoint"
    → Cache miss (different query hash) → Run recall → Store result

Message 3: "The one we discussed last week"
    → Cache hit (similar context hash) → Return cached result

Message 4 (6 minutes later): "What did we decide?"
    → Cache expired → Run fresh recall
```

### How the Cache Works

```
┌─────────────────────────────────────────┐
│            Recall Cache                  │
│                                          │
│  Key: SHA-256(queryContext)              │
│  Value: ActiveRecallResult              │
│  TTL: 300,000ms (5 minutes, default)    │
│                                          │
│  ┌─────────┬──────────┬────────────┐    │
│  │ Hash    │ Result   │ Expires At │    │
│  ├─────────┼──────────┼────────────┤    │
│  │ a3f2... │ {ok,...} │ 11:30:15   │    │
│  │ b7c1... │ {ok,...} │ 11:28:42   │    │
│  │ d9e4... │ {empty}  │ 11:32:01   │    │
│  └─────────┴──────────┴────────────┘    │
│                                          │
│  Eviction: TTL-based (no LRU needed)    │
└─────────────────────────────────────────┘
```

The cache key is a hash of the query context (the messages used to build the recall query). If the context hasn't changed significantly, the cached result is returned instantly.

```yaml
activeRecall:
  cacheTtlMs: 300000    # 5 minutes default
```

---

## Context Injection: Where Memory Goes in the Prompt

Once the sub-agent returns its recall result, the active-memory extension injects it into the prompt at two specific locations:

```
┌─────────────────────────────────────────────┐
│              SYSTEM PROMPT                   │
│                                              │
│  ┌─────────────────────────────────────┐    │
│  │  PREPENDED CONTEXT                   │    │
│  │  (active_memory_plugin guidance)     │    │  ← Injected BEFORE
│  │                                      │    │     the main system prompt
│  │  "You have access to recalled        │    │
│  │   memories. Use them to personalize  │    │
│  │   your responses..."                 │    │
│  └─────────────────────────────────────┘    │
│                                              │
│  [Base system prompt]                        │
│  [Agent instructions]                        │
│  [Memory recall section]                     │
│  [Tool definitions]                          │
│                                              │
│  ┌─────────────────────────────────────┐    │
│  │  APPENDED CONTEXT                    │    │  ← Injected AFTER
│  │  (recall summary metadata)           │    │     the main content
│  │                                      │    │
│  │  "Recalled memories (relevance):     │    │
│  │   - User prefers TypeScript (0.89)   │    │
│  │   - Team chose PostgreSQL (0.82)     │    │
│  │   - Sprint planning is Mondays (0.71)│    │
│  └─────────────────────────────────────┘    │
│                                              │
│  [Conversation history]                      │
└─────────────────────────────────────────────┘
```

### Prepended Context
A guidance block that tells the main agent: "Hey, I found some relevant memories for you. Here's how to use them." This is added *before* the main system prompt so it sets the context early.

### Appended Context
The actual recalled memory summaries, with relevance scores. Added *after* the main content but before conversation history, so the agent sees them as recent context.

This two-point injection ensures the agent both **knows how to use** the recalled memories (guidance) and **has access to** them (summary).

---

## Handling Edge Cases

The active-memory system is designed to fail gracefully:

### Timeout
If the sub-agent takes longer than `timeoutMs` (default 15 seconds), the recall is abandoned and the prompt assembles without proactive memories. The user experiences zero delay -- they just don't get proactive recall for that message.

### Empty Results
If the sub-agent searches memory and finds nothing relevant, it returns an `empty` status. No context is injected, and there's no overhead in the prompt.

### Error
If the embedding provider is down or the search fails, the error is logged and recall is skipped. The agent falls back to its regular behavior -- it can still use the `memory_search` tool explicitly if needed.

```mermaid
flowchart TB
    RECALL["Sub-agent recall"] --> STATUS{"Result status?"}

    STATUS -->|"ok"| INJECT["Inject memory context<br/>into prompt"]
    STATUS -->|"timeout"| SKIP1["Skip injection<br/>Log timeout warning"]
    STATUS -->|"empty"| SKIP2["Skip injection<br/>No relevant memories"]
    STATUS -->|"error"| SKIP3["Skip injection<br/>Log error for debugging"]

    INJECT --> CONTINUE["Continue prompt assembly"]
    SKIP1 --> CONTINUE
    SKIP2 --> CONTINUE
    SKIP3 --> CONTINUE

    style STATUS fill:#FFFFFF,stroke:#37474F
    style INJECT fill:#E8F5E9,stroke:#2E7D32
    style SKIP1 fill:#FFF9C4,stroke:#F57F17
    style SKIP2 fill:#ECEFF1,stroke:#37474F
    style SKIP3 fill:#FCE4EC,stroke:#AD1457
```

---

## The Dual Memory Access Pattern

With active memory in place, OpenClaw's agent has two complementary ways to access memories:

### Passive Recall (Active Memory)
- Happens automatically before every prompt
- Uses a lightweight sub-agent
- Best for: surfacing context the agent didn't know it needed
- Cost: ~100-500ms + sub-agent tokens per eligible message

### Active Search (Memory Tools)
- Happens when the agent explicitly calls `memory_search`
- Direct search without sub-agent overhead
- Best for: answering specific questions about past conversations
- Cost: ~10-300ms per search (no sub-agent tokens)

```
┌──────────────────────┐     ┌──────────────────────┐
│   PASSIVE RECALL     │     │   ACTIVE SEARCH       │
│   (active-memory)    │     │   (memory tools)      │
│                      │     │                        │
│  "Before you even    │     │  "When the agent       │
│   ask, I've already  │     │   explicitly wants to  │
│   looked up what     │     │   find something."     │
│   might be useful."  │     │                        │
│                      │     │  memory_search(query)  │
│  Automatic           │     │  memory_get(path)      │
│  Sub-agent driven    │     │  Direct search         │
│  Pre-prompt          │     │  On-demand             │
└──────────────────────┘     └──────────────────────┘
         |                              |
         v                              v
┌─────────────────────────────────────────────┐
│         Agent has rich memory context        │
│         from BOTH passive and active         │
│         memory access patterns               │
└─────────────────────────────────────────────┘
```

Together, these two patterns create an AI that truly "remembers" -- it proactively surfaces relevant context while also giving the agent the ability to dig deeper when needed.

---

## Configuration Reference

Here's the complete active-memory configuration with all options:

```yaml
activeRecall:
  # Master switch
  enabled: true

  # Which agents get proactive recall
  # "*" = all agents, or specify a list
  agents: ["*"]

  # Model for the recall sub-agent
  # Use a cheap, fast model -- this is search + summary, not reasoning
  model: "github-copilot/gpt-5.4-mini"

  # How the sub-agent approaches recall
  # balanced | strict | recall-heavy | precision-heavy
  promptStyle: "balanced"

  # Maximum time for the sub-agent to complete
  # If exceeded, recall is skipped gracefully
  timeoutMs: 15000

  # How much conversation context to include
  # message = last message only
  # recent = last N messages (default, good balance)
  # full = entire conversation (expensive but thorough)
  queryMode: "recent"

  # How long to cache recall results
  # Same context within TTL returns cached result
  cacheTtlMs: 300000    # 5 minutes

  # Debug option: save sub-agent transcripts
  # Useful for tuning prompt style and understanding recall behavior
  persistTranscripts: false
```

---

## Real-World Impact

Here's what active memory looks like in practice:

### Without Active Memory
```
User: "Can you help me set up the deployment pipeline?"
Agent: "Sure! What deployment tool are you using? What's your
        infrastructure setup? Where are you deploying to?"
```

The agent has to ask a bunch of questions it should already know the answers to.

### With Active Memory
```
[Active recall finds: "User's team uses GitHub Actions, deploys to AWS ECS,
 uses Terraform for infrastructure, prefers blue-green deployments"]

User: "Can you help me set up the deployment pipeline?"
Agent: "Sure! Since your team uses GitHub Actions with AWS ECS and
        Terraform, I'd suggest setting up a workflow that triggers
        on merge to main, builds the Docker image, pushes to ECR,
        and uses your existing Terraform modules for blue-green
        deployment. Want me to draft the workflow YAML?"
```

The agent already knows the context. It skips the interrogation and goes straight to being useful. That's the power of proactive recall.

---

## Performance Budget

Let's be honest about the costs:

| Component | Latency | Token Cost |
|-----------|:-------:|:----------:|
| Eligibility check | < 1ms | 0 |
| Cache check | < 1ms | 0 |
| Cache hit (return cached) | < 1ms | 0 |
| Sub-agent spawn + search | 100-500ms | ~200-500 tokens |
| Context injection | < 1ms | ~100-300 tokens in prompt |
| **Total (cache miss)** | **100-500ms** | **~300-800 tokens** |
| **Total (cache hit)** | **< 2ms** | **0 extra** |

For most users, the 100-500ms latency is invisible -- it happens while the system is already assembling the prompt, and many model API calls take 1-3 seconds anyway. The token cost is minimal, especially with a lightweight model.

---

## Key Takeaways

1. **Proactive recall is what makes memory feel like memory**, not just a search feature. The difference between "I can search if you ask" and "I already know what's relevant" is the difference between a database and a colleague.

2. **The sub-agent pattern is elegant** -- by using a separate lightweight model for recall, the system gets intelligent search query formulation without burdening the main inference with extra work.

3. **Prompt styles give you control** -- you can tune recall behavior for your domain without changing code. Strict for compliance, broad for creativity, precise for engineering.

4. **Graceful degradation is essential** -- timeouts, empty results, and errors are all handled silently. The user's experience is never blocked by a memory system issue.

5. **Caching makes it affordable** -- the TTL-based cache means rapid message exchanges don't trigger redundant recall searches.

---

**Next up:** [Part 5: Memory Lifecycle - From Creation to Deep Dreaming](./05-memory-lifecycle-creation-to-deep-dreaming.md) -- The five paths through which memories are born, and the "deep dreaming" process that consolidates them over time.
