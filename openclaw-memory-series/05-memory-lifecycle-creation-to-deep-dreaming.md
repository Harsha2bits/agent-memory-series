# Memory Lifecycle: From Session Save to Deep Dreaming

![Hero: Memory Lifecycle](./images/article5-hero.png)

*This is Part 5 of a 5-part series on how OpenClaw built a production-grade memory system for AI agents.*

**Series Navigation:**
- [Part 1: Why AI Agents Need Memory](./01-why-ai-agents-need-memory.md)
- [Part 2: Inside the Memory Architecture](./02-inside-the-memory-architecture.md)
- [Part 3: The Hybrid Search Engine - Vector Meets Full-Text](./03-the-hybrid-search-engine.md)
- [Part 4: Active Memory & Proactive Recall](./04-active-memory-and-proactive-recall.md)
- **Part 5: Memory Lifecycle - From Creation to Deep Dreaming** (You are here)

---

## How Memories Are Born, Live, and Evolve

In the previous articles, we explored how memories are *stored* and *searched*. But where do memories come from? How does the system decide what's worth remembering? And what happens to memories over time?

This is the memory lifecycle -- and it's where OpenClaw's system most closely mirrors how human memory actually works.

Think about how your own memory operates:

1. **You experience something** (a conversation, a meeting, a decision)
2. **Short-term memory captures it** (you remember what happened today)
3. **Important things get consolidated** (you remember the key decisions weeks later, but forget what you had for lunch)
4. **Related memories merge** (the three meetings about the API redesign become a single coherent narrative in your mind)
5. **Unused memories fade** (that one-off debugging session from two years ago? Gone.)

OpenClaw implements each of these phases -- and what it calls its "dreaming" system is one of the most biologically-inspired pieces of AI engineering I've encountered. Let's trace the entire lifecycle.

---

## The Memory Creation Paths

Memories enter the system through multiple distinct paths:

```mermaid
flowchart TB
    subgraph PATHS["Memory Creation Paths"]
        A["Path A<br/>Session Save<br/><i>/new or /reset</i>"]
        B["Path B<br/>Delta Sync<br/><i>Threshold exceeded</i>"]
        C["Path C<br/>Manual Edit<br/><i>User edits files</i>"]
    end

    subgraph DREAMING["Dreaming System (3 Phases)"]
        LIGHT["Light Dreaming<br/><i>Every 6 hours</i><br/>Surface frequent recalls"]
        DEEP["Deep Dreaming<br/><i>Daily at 3 AM</i><br/>Short-term to long-term promotion"]
        REM["REM Dreaming<br/><i>Sundays at 5 AM</i><br/>Pattern synthesis"]
    end

    subgraph INDEX["Indexing Pipeline"]
        CHUNK["Chunk content<br/>(max 700 chars, heading/list/paragraph boundaries)"]
        EMBED["Generate embeddings"]
        INSERT["Index in SQLite<br/>chunks + chunks_vec + chunks_fts"]
    end

    A --> INDEX
    B --> INDEX
    C --> INDEX

    LIGHT -->|"Ingest + deduplicate"| INDEX
    DEEP -->|"Promote to MEMORY.md"| INDEX
    REM -->|"Synthesize patterns"| INDEX

    style A fill:#E3F2FD,stroke:#1565C0
    style B fill:#E8F5E9,stroke:#2E7D32
    style C fill:#FFF3E0,stroke:#E65100
    style LIGHT fill:#F3E5F5,stroke:#6A1B9A
    style DEEP fill:#FCE4EC,stroke:#AD1457
    style REM fill:#E0F7FA,stroke:#00695C
```

---

## Path A: Session Save -- The Most Common Path

When a user runs `/new` (to start a new conversation) or `/reset` (to clear the current one), the **session-memory hook** fires and captures the conversation.

```mermaid
sequenceDiagram
    autonumber
    participant User as User
    participant Agent as Agent Runtime
    participant Hook as session-memory Hook
    participant LLM as LLM (slug generator)
    participant FS as Filesystem
    participant Watcher as File Watcher
    participant Index as Indexing Pipeline

    User->>Agent: /new command
    Agent->>Hook: Trigger session-memory hook

    activate Hook
    Hook->>Hook: Find previous session file
    Note right of Hook: ~/.openclaw/agents/{id}/sessions/*.jsonl

    Hook->>Hook: Extract recent messages
    Note right of Hook: Default: 15 messages<br/>Filter out system messages

    Hook->>LLM: "Generate a descriptive slug<br/>for this conversation"

    LLM-->>Hook: "api-redesign-postgresql-decision"

    Hook->>FS: Write file
    Note right of FS: workspace/memory/<br/>2026-04-10-api-redesign-postgresql-decision.md

    deactivate Hook

    FS->>Watcher: File change detected
    Watcher->>Watcher: Debounce (1000ms default)
    Watcher->>Index: Trigger incremental sync

    activate Index
    Index->>Index: Parse into chunks<br/>(heading/list/paragraph boundaries,<br/>max 700 chars per snippet)
    Index->>Index: Generate embeddings
    Index->>Index: INSERT into chunks + chunks_vec + chunks_fts
    deactivate Index
```

### The Slug Generation

One of the clever touches is the **LLM-generated slug**. Instead of naming files with timestamps and random IDs, the system asks a lightweight LLM to read the conversation and generate a descriptive name.

Final filenames look like: `2026-04-10-api-redesign-postgresql-decision.md`

This makes the memory directory human-browsable:

```
workspace/memory/
    2026-04-08-project-kickoff-notes.md
    2026-04-09-authentication-approach-jwt.md
    2026-04-10-api-redesign-postgresql-decision.md
    2026-04-10-deployment-pipeline-github-actions.md
```

You can read, edit, or delete any memory file directly. They're just Markdown.

### Chunking Strategy

Files aren't split into arbitrary fixed-size chunks. The `MemoryIndexManager` uses **semantic chunking** that respects document structure:

- Split at heading boundaries (e.g., `## Section`)
- Split at list group boundaries
- Split at paragraph breaks
- Maximum chunk size: **700 characters** (`SNIPPET_MAX_CHARS`)
- Each chunk gets its own embedding and FTS index entry

This produces small, semantically coherent units that are ideal for both vector search and keyword matching.

---

## Path B: Delta Sync -- Continuous Memory During Long Sessions

Path A only captures memories when the session ends. But what about long-running sessions that go on for hours?

**Delta sync** monitors the session in real-time and indexes new content when configurable thresholds are exceeded:

```
During active session:
    |
    +-- Track accumulated bytes since last sync
    +-- Track accumulated message count
    |
    Check: deltaBytes > 4096? (default threshold)
    |
    Threshold exceeded?
        |
        Yes --> Export session delta --> Chunk --> Embed --> Index
        No  --> Continue tracking
```

Delta sync ensures that even in a four-hour debugging session, the important findings are indexed progressively rather than waiting for the session to end.

---

## Path C: Manual File Edit -- Human-in-the-Loop Memory

OpenClaw supports **manual memory editing** -- you can create, edit, or delete files in `workspace/memory/` and the system automatically reindexes.

This is one of the most powerful aspects of the system. Because memories are just Markdown files:

- **Correct mistakes**: If the AI stored something incorrectly, edit the file
- **Add context**: Create a `team-conventions.md` with your team's tech stack and preferences
- **Curate**: Delete irrelevant memories that are cluttering search results
- **Bulk import**: Drop a folder of meeting notes and let the system index them all

The file watcher handles everything automatically. Edit a file, save it, and within seconds the index is updated.

---

## The Dreaming System: Biologically-Inspired Memory Consolidation

This is where OpenClaw's memory system gets truly extraordinary. The **dreaming system** is a three-phase, cron-driven consolidation engine directly inspired by human sleep neuroscience.

During sleep, your brain moves through distinct phases:
- **Light sleep**: Surface-level processing, recent memory replay
- **Deep sleep**: Important memories consolidated into long-term storage
- **REM sleep**: Pattern recognition, creative synthesis, insight formation

OpenClaw implements all three phases:

```mermaid
flowchart TB
    subgraph PHASES["Three Dreaming Phases"]
        subgraph LIGHT["Light Dreaming"]
            LC["Every 6 hours<br/>Cron: 0 */6 * * *"]
            LP["Surface frequently<br/>recalled snippets"]
            LS["Lookback: 2 days<br/>Limit: 100 candidates<br/>Dedup: 0.9 similarity"]
        end

        subgraph DEEP_PHASE["Deep Dreaming"]
            DC["Daily at 3 AM<br/>Cron: 0 3 * * *"]
            DP["Promote short-term<br/>to long-term memory"]
            DS["Limit: 10 promotions<br/>Min score: 0.8<br/>Min recalls: 3"]
        end

        subgraph REM_PHASE["REM Dreaming"]
            RC["Sundays at 5 AM<br/>Cron: 0 5 * * 0"]
            RP["Synthesize patterns,<br/>identify durable truths"]
            RS["Lookback: 7 days<br/>Limit: 10 patterns<br/>Min strength: 0.75"]
        end
    end

    subgraph RECOVERY["Recovery System"]
        HEALTH["Health threshold: 0.35<br/>Auto-write confidence: 0.97"]
    end

    LC --> LP --> LS
    DC --> DP --> DS
    RC --> RP --> RS

    DS -->|"Below health<br/>threshold"| RECOVERY

    style LIGHT fill:#E3F2FD,stroke:#1565C0
    style DEEP_PHASE fill:#F3E5F5,stroke:#6A1B9A
    style REM_PHASE fill:#FCE4EC,stroke:#AD1457
    style RECOVERY fill:#FFF9C4,stroke:#F57F17
```

---

## Light Dreaming: Surface Processing (Every 6 Hours)

Light dreaming is the most frequent phase. It's the brain's equivalent of reviewing the day's events during a nap.

### The Pipeline

```mermaid
sequenceDiagram
    autonumber
    participant Cron as Cron Timer
    participant Light as Light Dreaming Engine
    participant Daily as Daily Memory Files
    participant Session as Session Transcripts
    participant Recall as Recall Tracking File
    participant Output as Memory Output

    Cron->>Light: Trigger (every 6 hours)
    activate Light

    Note over Light: Step 1: Daily Memory Ingestion
    Light->>Daily: Parse memory/YYYY-MM-DD.md files
    Light->>Light: Strip managed dreaming blocks
    Note right of Light: Between openclaw:dreaming:start<br/>and openclaw:dreaming:end markers
    Light->>Light: Chunk by heading/list/paragraph<br/>(max 4 lines, 280 chars)
    Light->>Light: Assign base score: 0.62

    Note over Light: Step 2: Session Transcript Ingestion
    Light->>Session: Incremental cursor-based processing
    Note right of Light: SHA-1 dedup per scope<br/>Max 240 msgs per sweep<br/>Max 80 per file<br/>Base score: 0.58
    Light->>Light: Track lastProcessedIndex per scope

    Note over Light: Step 3: Recall Data Loading
    Light->>Recall: Load recall tracking file
    Light->>Light: Identify frequently accessed snippets

    Note over Light: Step 4: Deduplication
    Light->>Light: Remove near-duplicates<br/>(similarity > 0.9 threshold)

    Note over Light: Step 5: Merge & Stage Candidates
    Light->>Light: Merge ingested content with recall data
    Light->>Light: Build staged candidate list

    Note over Light: Step 6: Write Dreaming Block
    Light->>Output: Append managed block to daily file
    Note right of Output: Between marker comments<br/>openclaw:dreaming:start/end

    Note over Light: Step 7: Record Phase Signal
    Light->>Output: Record that light dreaming ran
    Note right of Output: Used for boost scoring<br/>in deep promotion

    Note over Light: Step 8: Generate Narrative
    Light->>Output: Human-readable dream summary

    deactivate Light
```

### Key Details

- **Daily files** are chunked into small, coherent units (max 4 lines, 280 chars) with a base relevance score of **0.62**
- **Session transcripts** are processed incrementally using a cursor system (`lastProcessedIndex`), avoiding reprocessing. They get a slightly lower base score of **0.58** (since session data is noisier than curated daily notes)
- **SHA-1 deduplication** per scope prevents the same message from being ingested twice
- Output is written between HTML comment markers (`<!-- openclaw:dreaming:start -->` ... `<!-- openclaw:dreaming:end -->`) so subsequent runs can strip and regenerate the dreaming block without corrupting human-written content

---

## Deep Dreaming: Short-Term to Long-Term Promotion (Daily at 3 AM)

This is the most sophisticated subsystem in the entire memory architecture. Deep dreaming decides which short-term memories have earned the right to become permanent.

### Recall Tracking: The Foundation

Every time `memory_search` returns results, the system **asynchronously records what was recalled**. This happens via `queueShortTermRecallTracking()` -- a fire-and-forget tracker that builds up a rich history of how memories are used.

Each tracked recall entry captures:

```typescript
{
  key: string,              // Chunk identifier
  path: string,             // Source file
  snippet: string,          // The recalled content
  recallCount: number,      // Total times recalled
  dailyCount: number,       // Recalls today
  groundedCount: number,    // Times confirmed by REM evidence
  totalScore: number,       // Cumulative search scores
  maxScore: number,         // Highest single search score
  queryHashes: string[],    // Unique query fingerprints
  recallDays: string[],     // Unique days recalled (YYYY-MM-DD)
  conceptTags: string[],    // Derived semantic tags
  promotedAt?: string       // Timestamp if already promoted
}
```

Updates are **atomic and file-locked** using PID-based stale lock detection (10-second timeout, 40ms retry interval) to safely handle concurrent access from multiple agent sessions.

### The 6-Component Weighted Scoring System

This is where it gets really interesting. The promotion decision isn't a simple "recalled 3 times? Promote it!" It uses a **6-component weighted composite score**:

```mermaid
flowchart TB
    subgraph SCORING["6-Component Promotion Score"]
        FREQ["Frequency (0.24)<br/><i>How often recalled</i><br/>min(1, count / cap)"]
        REL["Relevance (0.30)<br/><i>Search score quality</i><br/>maxScore from searches"]
        DIV["Diversity (0.15)<br/><i>Variety of query contexts</i><br/>min(1, hashes / cap)"]
        REC["Recency (0.15)<br/><i>Freshness of recalls</i><br/>exp decay, 14-day half-life"]
        CON["Consolidation (0.10)<br/><i>Temporal spacing</i><br/>0.55*spacing + 0.45*span"]
        CONCEPT["Conceptual (0.06)<br/><i>Semantic richness</i><br/>min(1, tags / cap)"]
    end

    FREQ --> COMPOSITE
    REL --> COMPOSITE
    DIV --> COMPOSITE
    REC --> COMPOSITE
    CON --> COMPOSITE
    CONCEPT --> COMPOSITE

    COMPOSITE["Composite Score<br/>= 0.24*freq + 0.30*rel + 0.15*div<br/>+ 0.15*rec + 0.10*con + 0.06*concept"]

    COMPOSITE --> BOOST["Phase Signal Boost<br/>Light: +0.05 max (14-day decay)<br/>REM: +0.08 max (14-day decay)"]

    BOOST --> GATE{"Passes all gates?"}
    GATE -->|"Score >= 0.75<br/>Recalls >= 3<br/>Queries >= 2"| PROMOTE["Promote to MEMORY.md"]
    GATE -->|"No"| SKIP["Skip (remain short-term)"]

    style FREQ fill:#E3F2FD,stroke:#1565C0
    style REL fill:#E8F5E9,stroke:#2E7D32
    style DIV fill:#FFF3E0,stroke:#E65100
    style REC fill:#F3E5F5,stroke:#6A1B9A
    style CON fill:#FCE4EC,stroke:#AD1457
    style CONCEPT fill:#E0F7FA,stroke:#00695C
    style COMPOSITE fill:#FFF9C4,stroke:#F57F17
```

Let's break down each component:

### 1. Frequency (Weight: 0.24)
```
frequencyScore = min(1.0, recallCount / frequencyCap)
```
Simple: how many times was this memory recalled across all searches? More recalls = higher score. Capped at 1.0 to prevent a single heavily-used memory from dominating.

### 2. Relevance (Weight: 0.30)
```
relevanceScore = maxScore
```
The highest relevance score this memory achieved in any single search. This captures how *well* the memory matched a query, not just how often. A memory that scored 0.95 once is more valuable than one that scored 0.4 ten times.

This is the highest-weighted component, reflecting that **quality of match matters more than frequency of recall.**

### 3. Diversity (Weight: 0.15)
```
diversityScore = min(1.0, uniqueQueryHashes.length / diversityCap)
```
How many *different* queries led to this memory being recalled? A memory that matches 8 different query contexts is more generally useful than one that only matches 1 specific query (even if that query is run frequently).

### 4. Recency (Weight: 0.15)
```
recencyScore = exp(-lambda * daysSinceLastRecall)
// where lambda = ln(2) / 14 (14-day half-life)
```
When was this memory last useful? Exponential decay with a 14-day half-life means a memory recalled today gets full credit, one recalled 2 weeks ago gets half credit, and one recalled a month ago gets about 25%.

### 5. Consolidation (Weight: 0.10)
```
consolidationScore = 0.55 * spacingScore + 0.45 * spanScore
```
This is the most neuroscience-inspired component. It measures **temporal spacing** of recalls -- memories recalled across multiple days with good spacing score highest.

This effectively implements a **spaced repetition detector**. In learning science, information reviewed at increasing intervals is retained better than information crammed in one session. OpenClaw applies the same principle: a memory recalled on Monday, Wednesday, and Friday is more likely to be "real knowledge" than one recalled three times in five minutes.

- **spacingScore**: How evenly distributed are the recall events across days?
- **spanScore**: How many total days has this memory been recalled on?

### 6. Conceptual (Weight: 0.06)
```
conceptualScore = min(1.0, conceptTags.length / conceptTagCap)
```
How semantically rich is this memory? Memories that span multiple concept tags (e.g., "api", "database", "migration") are more likely to be useful in diverse future contexts than single-concept memories.

### Phase Signal Boosting

After computing the base score, memories get a bonus if they were also surfaced during Light or REM dreaming:

```
Light boost: max +0.05, decays with 14-day half-life
REM boost: max +0.08, decays with 14-day half-life
```

This creates a reinforcement loop: memories that appear across multiple dreaming phases accumulate bonuses, making them more likely to be promoted.

### The Three Gates

Even with a high composite score, a memory must pass three hard gates:

| Gate | Threshold | Purpose |
|------|:---------:|---------|
| **Minimum score** | >= 0.75 | Overall quality bar |
| **Minimum recalls** | >= 3 | Must be recalled at least 3 times |
| **Minimum unique queries** | >= 2 | Must match at least 2 different queries |

### Promotion Application

Memories that pass all gates get promoted by being appended to `MEMORY.md` with HTML marker comments:

```markdown
<!-- openclaw:promoted:start:{key} -->
The team decided to use PostgreSQL for the analytics service.
Key reasons: complex query support, window functions, JSONB.
<!-- openclaw:promoted:end:{key} -->
```

These markers allow future compilations to identify and manage promoted blocks.

---

## REM Dreaming: Pattern Synthesis (Sundays at 5 AM)

REM dreaming is the "big picture" phase. While Light dreaming processes surface-level content and Deep dreaming promotes individual memories, REM dreaming looks for **patterns, durable truths, and recurring themes**.

### The REM Evidence System

The most fascinating component is the **REM Evidence System** (`rem-evidence.ts`, 1,078 lines), which classifies memory snippets as **durable** vs. **situational** using approximately 25 regex-based signal detectors.

```mermaid
flowchart TB
    subgraph INPUT["Memory Snippet"]
        SNIPPET["'The user always prefers<br/>TypeScript over JavaScript<br/>for backend services'"]
    end

    subgraph POSITIVE["Positive Signals (Durable)"]
        P1["Persistence patterns: +3.2<br/><i>'always', 'every time', 'consistently'</i>"]
        P2["Memory/preference: +2.4<br/><i>'remember that', 'don't forget'</i>"]
        P3["Person/identity: +2.3<br/><i>Names, roles, relationships</i>"]
        P4["Explicit preference: +1.8<br/><i>'I prefer', 'I like', 'I want'</i>"]
    end

    subgraph NEGATIVE["Negative Signals (Situational)"]
        N1["Monitoring/status: -4.2<br/><i>'currently running', 'checking status'</i>"]
        N2["Situational context: -2.8<br/><i>'right now', 'at the moment'</i>"]
        N3["Metadata/system: -2.4<br/><i>Timestamps, file paths, build output</i>"]
    end

    subgraph CLASSIFICATION["Classification"]
        SCORE["Net Signal Score"]
        DUR["likely_durable<br/>(score >= 4)"]
        UNC["unclear<br/>(0.25 < score < 4)"]
        SIT["likely_situational<br/>(score <= 0.25)"]
    end

    INPUT --> POSITIVE
    INPUT --> NEGATIVE
    POSITIVE --> SCORE
    NEGATIVE --> SCORE
    SCORE --> DUR
    SCORE --> UNC
    SCORE --> SIT

    style POSITIVE fill:#E8F5E9,stroke:#2E7D32
    style NEGATIVE fill:#FCE4EC,stroke:#AD1457
    style DUR fill:#E8F5E9,stroke:#2E7D32
    style SIT fill:#FCE4EC,stroke:#AD1457
    style UNC fill:#FFF9C4,stroke:#F57F17
```

### Example Classifications

| Snippet | Positive Signals | Negative Signals | Net Score | Classification |
|---------|:---:|:---:|:---:|---|
| "The user always prefers TypeScript" | +3.2 (persistence) +1.8 (preference) | -- | **+5.0** | likely_durable |
| "Currently checking the build status" | -- | -4.2 (monitoring) -2.8 (situational) | **-7.0** | likely_situational |
| "John manages the backend team" | +2.3 (person/identity) | -- | **+2.3** | unclear |
| "Remember that the API key expires monthly" | +2.4 (memory pattern) | -- | **+2.4** | unclear |

### REM Candidate Truth Selection

Beyond classification, REM dreaming identifies "candidate truths" -- statements that are likely to remain valid over time:

```
confidence = 0.45 * avgScore + 0.25 * recallStrength + 0.20 * consolidation + 0.10 * conceptual
```

Candidates with `confidence >= 0.45` become "candidate truths" that are recorded for long-term reference.

### Concept Tag Analysis

REM also analyzes concept tag frequency statistics. Tags appearing above the `minPatternStrength` threshold (default 0.75) become **reflection topics** -- themes that the system recognizes as persistent areas of interest.

For example, if the tags "typescript," "backend," and "api-design" keep appearing across multiple memories and multiple days, REM dreaming identifies "Backend API Design in TypeScript" as a persistent theme.

---

## The Complete Dreaming Cycle

Here's how the three phases work together over a week:

```
Monday
  ├── 6:00 AM  - Light dreaming: Ingest weekend sessions + daily notes
  ├── 12:00 PM - Light dreaming: Surface morning conversation highlights
  ├── 6:00 PM  - Light dreaming: Capture afternoon work context
  └── 12:00 AM - Light dreaming: Evening session processing

Tuesday
  ├── 3:00 AM  - DEEP dreaming: Promote Monday's best memories to MEMORY.md
  ├── 6:00 AM  - Light dreaming: ...continues every 6 hours...
  └── ...

Wednesday through Saturday: Same pattern
  ├── Deep dreaming every night at 3 AM
  └── Light dreaming every 6 hours

Sunday
  ├── 3:00 AM  - DEEP dreaming: Weekly promotion pass
  └── 5:00 AM  - REM dreaming: Pattern synthesis for the entire week
                  - Classify durable vs situational memories
                  - Identify candidate truths
                  - Analyze concept tag frequency
                  - Write reflection report
```

### The Reinforcement Loop

The three phases create a powerful reinforcement loop:

```
User conversations
    --> Light dreaming surfaces frequently recalled snippets
        --> Deep dreaming sees light-phase boosted memories
            --> Promotion to MEMORY.md
                --> Promoted memories rank higher in future searches
                    --> Higher recall frequency
                        --> Stronger signal in next dreaming cycle

REM dreaming runs across the full week:
    --> Identifies durable patterns
        --> Grounds memories with evidence classification
            --> Grounded memories get REM boost in deep promotion
                --> Higher-quality promotions over time
```

---

## The Memory-Wiki Integration: Structured Knowledge

Alongside the organic memory lifecycle, OpenClaw supports a **curated knowledge layer** through the memory-wiki extension.

### How It Differs from Memory

| Aspect | Memory (Organic) | Wiki (Curated) |
|--------|:-:|:-:|
| **Source** | Auto-captured from conversations | Manually authored or imported |
| **Format** | Conversation transcripts | Structured documents with claims |
| **Quality** | Variable (includes noise) | High (curated, reviewed) |
| **Updates** | Automatic via dreaming | Manual or tool-assisted |
| **Temporal decay** | Yes | No (persistent by design) |
| **Best for** | Preferences, decisions, context | Procedures, facts, references |

### Vault Modes

The wiki supports three operating modes:

| Mode | Description | Use Case |
|------|-------------|----------|
| **isolated** (default) | Wiki operates independently | Personal knowledge base |
| **bridge** | Wiki reads memory artifacts, indexes dream reports | Integrated knowledge management |
| **unsafe-local** | Direct filesystem access | Power users, custom integrations |

### Claim Health Tracking

Wiki pages contain **claims** -- factual assertions with freshness tracking:

| Freshness State | Score Modifier | Meaning |
|:---:|:---:|---|
| `fresh` | +8 | Recently verified |
| `aging` | +4 | Not updated recently |
| `stale` | -2 | Needs review |
| `unknown` | -4 | No verification history |
| `contested` | -6 | Conflicting evidence found |

This means wiki search automatically deprioritizes stale or contested claims.

### Auto-Generated Dashboards

The wiki compilation pipeline generates five dashboards:

1. **Open Questions** -- Pages with unresolved questions
2. **Contradictions** -- Pages with conflicting claims
3. **Low Confidence** -- Claims below confidence threshold
4. **Claim Health** -- Overall freshness and evidence assessment
5. **Stale Pages** -- Pages not updated recently

These dashboards give you a bird's-eye view of your knowledge base quality.

### Corpus Supplement Integration

Wiki results merge seamlessly into memory searches:

```
memory_search("deployment process")
    |
    +-- Primary search (memory-core)
    |   [1] "We deployed to staging using..." (score: 0.82)
    |   [2] "Last deployment had a rollback..." (score: 0.67)
    |
    +-- Corpus supplement (memory-wiki)
    |   [3] "Deployment Procedure v2.1..." (score: 0.91, source: wiki)
    |   [4] "Rollback Checklist..." (score: 0.73, source: wiki)
    |
    +-- Merged results (sorted by score)
        [1] wiki: "Deployment Procedure v2.1..." (0.91)
        [2] memory: "We deployed to staging..." (0.82)
        [3] wiki: "Rollback Checklist..." (0.73)
        [4] memory: "Last deployment had..." (0.67)
```

---

## Embedding Providers: The Neural Foundation

Every memory creation path ends with embedding generation. OpenClaw supports seven providers with automatic fallback:

| Provider | Dimensions | Latency | Cost | Best For |
|----------|:-:|:-:|:-:|---|
| OpenAI (small) | 1536 | ~100ms | $0.02/1M | General use |
| OpenAI (large) | 3072 | ~150ms | $0.13/1M | Maximum quality |
| Google/Gemini | 768 | ~80ms | Free tier | Budget-conscious |
| Voyage | 1024 | ~120ms | $0.06/1M | Code-heavy workloads |
| Mistral | 1024 | ~100ms | $0.10/1M | EU data residency |
| Ollama | Varies | ~30ms | Free | Full privacy |
| node-llama | Varies | ~50ms | Free | Offline/air-gapped |

### Auto-Selection & Fallback

Providers are sorted by `autoSelectPriority` and tried in order. If the primary fails, the system has a full fallback chain:

```
Explicit config → Available API key → Fallback provider → Local model

If primary fails at runtime:
    FallbackMemoryManager permanently switches to builtin backend
    Cache entry evicted so next session retries primary fresh
```

Even the embedding cache is smart -- a separate `embedding_cache` SQLite table stores raw vectors keyed by content hash, avoiding redundant API calls across sessions.

---

## A Day in the Life: Complete Timeline

Let's follow a full day of memory activity:

### 9:00 AM - Morning standup
```
User discusses sprint priorities with AI agent.
--> Session transcript accumulates in JSONL
--> Delta sync tracking bytes
```

### 10:30 AM - Deep technical discussion
```
Two-hour debugging session. Delta threshold exceeded at 11:15 AM.
--> Delta sync exports and indexes mid-session content (Path B)
--> Agent can now search this session's content
```

### 12:00 PM - Light dreaming fires (cron)
```
--> Ingests morning daily file + session transcripts
--> SHA-1 dedup removes duplicate messages
--> 100 candidate snippets staged
--> Dedup removes near-duplicates (>0.9 similarity)
--> Dreaming block appended to today's memory file
--> Phase signal recorded for deep promotion boost
```

### 12:05 PM - User runs /new
```
--> session-memory hook fires (Path A)
--> LLM generates slug: "debugging-oauth-token-refresh"
--> Memory file written
--> File watcher triggers reindex
```

### 2:00 PM - User manually adds context
```
Creates workspace/memory/team-conventions.md (Path C)
--> File watcher detects, chunks, embeds, indexes
```

### 3:00 PM - Agent retrieves debugging memory
```
User: "What was that OAuth issue we fixed?"
--> memory_search returns relevant chunks
--> Recall tracking fires asynchronously:
    recallCount++, queryHash recorded, recallDay recorded
```

### 6:00 PM - Light dreaming fires again
```
--> Processes afternoon conversations
--> Surfaces the OAuth debugging memory (high recall count)
--> Records phase signal
```

### 3:00 AM (next day) - Deep dreaming
```
--> Loads all recall tracking data
--> 6-component scoring for each candidate:
    OAuth fix: freq=0.24*(4/cap), rel=0.30*0.87, div=0.15*(3/cap),
               rec=0.15*1.0, con=0.10*0.8, concept=0.06*(2/cap)
    = composite 0.79
--> Light phase boost: +0.03
--> Final: 0.82 (> 0.75 threshold, 4 recalls > 3 min, 3 queries > 2 min)
--> PROMOTED to MEMORY.md with marker comments
```

### Sunday 5:00 AM - REM dreaming
```
--> Analyzes the full week's memories
--> REM evidence system classifies snippets:
    "User always prefers TypeScript" --> likely_durable (+5.0)
    "Currently checking build" --> likely_situational (-7.0)
--> Identifies candidate truth:
    "Team uses PostgreSQL for analytics" (confidence: 0.78)
--> Concept tags "typescript", "api-design" hit pattern threshold
--> Writes weekly reflection report
```

---

## Configuration Quick Reference

Here's the complete memory configuration:

```yaml
# Core memory settings
memory:
  enabled: true
  backend: "builtin"
  sources: ["memory", "sessions"]
  embedding:
    provider: "openai"
    model: "text-embedding-3-small"
  chunking:
    maxTokens: 512
    overlapTokens: 50
  sync:
    watchDebounceMs: 1000
    deltaBytes: 4096
  query:
    maxResults: 10
    minScore: 0.0
    hybrid:
      enabled: true
      vectorWeight: 0.7
      textWeight: 0.3
      candidateMultiplier: 3
      mmr:
        enabled: false       # disabled by default
        lambda: 0.7
      temporalDecay:
        enabled: false       # disabled by default
        halfLifeDays: 30
  citations: "auto"

# Dreaming system cron schedules
dreaming:
  light:
    cron: "0 */6 * * *"      # Every 6 hours
    lookback: "2d"
    limit: 100
    dedupeSimilarity: 0.9
  deep:
    cron: "0 3 * * *"        # Daily at 3 AM
    limit: 10
    minScore: 0.8
    minRecallCount: 3
    recovery:
      triggerBelowHealth: 0.35
      autoWriteMinConfidence: 0.97
  rem:
    cron: "0 5 * * 0"        # Sundays at 5 AM
    lookback: "7d"
    limit: 10
    minPatternStrength: 0.75

# Short-term promotion scoring weights
promotionWeights:
  frequency: 0.24
  relevance: 0.30
  diversity: 0.15
  recency: 0.15
  consolidation: 0.10
  conceptual: 0.06
```

---

## Design Philosophy: Why This Works

### 1. Files as Source of Truth
Markdown files are canonical. The SQLite database is a derived index. You never lose data due to database corruption, and you can always inspect/edit memories directly.

### 2. Biologically-Inspired Phases
The three-phase dreaming system (Light/Deep/REM) mirrors human sleep neuroscience. Each phase has a distinct purpose and operates on a different timescale.

### 3. Spaced Repetition as a Signal
The consolidation scoring component detects spaced repetition patterns -- memories recalled across multiple days with good temporal spacing score highest. This isn't just a learning technique; it's a signal that the memory represents genuine, recurring knowledge.

### 4. Evidence-Based Classification
The REM evidence system doesn't just check frequency. It uses 25+ regex-based signal detectors to classify memories as durable vs. situational. "Always prefers TypeScript" is durable. "Currently checking build status" is situational.

### 5. Graceful Degradation
Every component has fallbacks: sqlite-vec falls back to JavaScript cosine similarity, QMD backend falls back to builtin, embedding providers have fallback chains. The system never catastrophically fails.

### 6. Atomic Concurrency
Short-term recall tracking uses PID-based file locking with stale lock detection. Multiple agent sessions can safely track recalls concurrently without data corruption.

---

## Series Conclusion

Over these five articles, we've traced the complete journey of AI agent memory in OpenClaw:

1. **[Part 1](./01-why-ai-agents-need-memory.md)**: Why AI agents need memory and how vanilla RAG falls short
2. **[Part 2](./02-inside-the-memory-architecture.md)**: The plugin architecture, state registry, and data flow
3. **[Part 3](./03-the-hybrid-search-engine.md)**: The 10-step hybrid search pipeline with vector, FTS, temporal decay, and MMR
4. **[Part 4](./04-active-memory-and-proactive-recall.md)**: How proactive recall uses sub-agents to anticipate memory needs
5. **[Part 5](./05-memory-lifecycle-creation-to-deep-dreaming.md)**: The five creation paths and three-phase biologically-inspired dreaming system

The result is a memory system that doesn't just store and retrieve -- it **learns, consolidates, classifies, and anticipates**. The dreaming system alone -- with its three biologically-inspired phases, 6-component weighted scoring, spaced repetition detection, and 25-regex evidence classifier -- represents some of the most thoughtful AI engineering in the open-source ecosystem.

This isn't just RAG with extra steps. It's an attempt to give AI agents something that genuinely resembles how human memory works.

---

*The OpenClaw memory system is open source. Explore the code, contribute, or adapt it for your own AI agents.*

**Star the repo:** [github.com/openclaw/openclaw](https://github.com/openclaw/openclaw)

---

*Thank you for reading the complete series. If you found it valuable, share it with your team and the AI engineering community.*
