# Inside OpenClaw's Memory Architecture: From Plugin Registry to SQLite

![Hero: Memory Architecture](./images/article2-hero.png)

*This is Part 2 of a 5-part series on how OpenClaw built a production-grade memory system for AI agents.*

**Series Navigation:**
- [Part 1: Why AI Agents Need Memory](./01-why-ai-agents-need-memory.md)
- **Part 2: Inside the Memory Architecture** (You are here)
- [Part 3: The Hybrid Search Engine - Vector Meets Full-Text](./03-the-hybrid-search-engine.md)
- [Part 4: Active Memory & Proactive Recall](./04-active-memory-and-proactive-recall.md)
- [Part 5: Memory Lifecycle - From Creation to Deep Dreaming](./05-memory-lifecycle-creation-to-deep-dreaming.md)

---

## From the Outside In

In Part 1, we looked at *why* AI agents need memory. Now let's look at *how* OpenClaw actually builds it. We'll trace the architecture from the top-level plugin system all the way down to the SQLite tables that store your memories.

The key design principle? **Memory is a plugin, not a feature.**

This means the entire memory system is built as an extension -- it can be swapped, extended, or disabled without touching core gateway code. Let's see how that works.

---

## The Plugin Architecture

OpenClaw's plugin system follows a **manifest-first, capability-based** design. Every extension declares what it provides in an `openclaw.plugin.json` manifest, and the gateway discovers and wires everything at startup.

For the memory system, three extensions collaborate:

```mermaid
flowchart TB
    subgraph GATEWAY["OpenClaw Gateway Core"]
        REGISTRY["Plugin Registry<br/><i>Discovers & loads extensions</i>"]
        MEMSTATE["Memory State Registry<br/><i>Central coordination point</i>"]
        HOOKS["Hook System<br/><i>before_prompt_build, session events</i>"]
    end

    subgraph EXTENSIONS["Memory Extensions"]
        MC["memory-core<br/><i>Primary indexing & search engine</i><br/>Registers: capability + tools + prompt builder"]
        AM["active-memory<br/><i>Proactive recall engine</i><br/>Registers: before_prompt_build hook"]
        MW["memory-wiki<br/><i>Knowledge base integration</i><br/>Registers: corpus supplement + tools"]
    end

    subgraph SDK["Plugin SDK Surface"]
        FACADE["memory-host-search.ts<br/><i>getActiveMemorySearchManager()</i>"]
        CONTRACT["MemorySearchManager<br/><i>Interface contract</i>"]
    end

    REGISTRY -->|"load manifests<br/>call definePluginEntry()"| EXTENSIONS
    MC -->|"registerMemoryCapability()"| MEMSTATE
    MW -->|"registerMemoryCorpusSupplement()"| MEMSTATE
    AM -->|"register hook"| HOOKS
    FACADE -->|"resolve from"| MEMSTATE
    CONTRACT -.->|"implemented by"| MC

    style GATEWAY fill:#E3F2FD,stroke:#1565C0
    style EXTENSIONS fill:#F3E5F5,stroke:#6A1B9A
    style SDK fill:#E8F5E9,stroke:#2E7D32
```

Each extension has a specific role:

### memory-core
This is the heavyweight. When its `definePluginEntry()` runs, it:
1. **Registers a `MemoryPluginCapability`** -- telling the system "I provide memory services"
2. **Registers two tools** -- `memory_search` and `memory_get`, which agents can call directly
3. **Registers a prompt section builder** -- a function that generates the "Memory Recall" section of the system prompt
4. **Creates a `MemoryPluginRuntime`** -- a factory that creates backend-specific `MemorySearchManager` instances

### active-memory
Lighter weight, but critically important. It:
1. **Registers a `before_prompt_build` hook** -- fires before every single prompt assembly
2. **Spawns a sub-agent** -- a lightweight model that proactively searches for relevant memories
3. **Manages a recall cache** -- avoids redundant searches with a TTL-based cache

### memory-wiki
The knowledge curator. It:
1. **Registers a `MemoryCorpusSupplement`** -- additional search results are merged into core memory searches
2. **Registers five tools** -- `wiki_search`, `wiki_get`, `wiki_apply`, `wiki_lint`, `wiki_status`
3. **Manages an Obsidian vault** -- structured markdown knowledge with claim/evidence tracking

---

## The Memory State Registry: The Brain's Switchboard

At the center of everything is the **Memory State Registry** (`src/plugins/memory-state.ts`). Think of it as a switchboard that connects all the pieces:

```mermaid
flowchart TB
    subgraph MSR["Memory State Registry"]
        CAP["Capability Registration<br/><i>Which plugin owns memory?</i>"]
        CORP["Corpus Supplements[]<br/><i>Additional search sources</i>"]
        PROMPT["Prompt Supplements[]<br/><i>Additional prompt sections</i>"]
        BUILDER["Prompt Section Builder<br/><i>Builds memory guidance text</i>"]
        FLUSH["Flush Plan Resolver<br/><i>Handles memory flush/clear</i>"]
        RUNTIME["Memory Plugin Runtime<br/><i>Factory for search managers</i>"]
    end

    MC["memory-core"] -->|"registerMemoryCapability()"| CAP
    MC -->|"provides"| RUNTIME
    MC -->|"provides"| BUILDER
    MC -->|"provides"| FLUSH

    MW["memory-wiki"] -->|"registerMemoryCorpusSupplement()"| CORP
    MW -->|"registerMemoryPromptSupplement()"| PROMPT

    AGENT["Agent Runtime"] -->|"getMemoryRuntime()"| RUNTIME
    AGENT -->|"buildMemoryPromptSection()"| BUILDER
    AGENT -->|"listMemoryCorpusSupplements()"| CORP

    style MSR fill:#FFF3E0,stroke:#E65100
```

The registry enforces a key invariant: **only one plugin can register the primary memory capability**. Multiple plugins can register corpus supplements and prompt supplements, but there's exactly one "owner" of the core memory functionality.

This is critical for avoiding conflicts. If two plugins both tried to own memory search, you'd get duplicate results, conflicting tool definitions, and a mess. The registry prevents that.

---

## Gateway Startup: How Memory Comes Alive

When the OpenClaw gateway starts, the memory system goes through a carefully orchestrated initialization sequence. Let's trace it:

```mermaid
sequenceDiagram
    autonumber
    participant GW as Gateway Server
    participant Startup as server-startup-memory.ts
    participant Config as Config Resolver
    participant Factory as SearchManager Factory
    participant Manager as MemoryIndexManager
    participant SQLite as SQLite Database
    participant Embed as Embedding Provider
    participant Watcher as File Watcher

    GW->>Startup: startGatewayMemoryBackend()
    activate Startup

    Startup->>Config: resolveMemorySearchConfig()
    activate Config
    Config->>Config: Read memory.* config keys
    Config->>Config: Determine backend (builtin vs qmd)
    Config->>Config: Resolve embedding provider
    Config-->>Startup: ResolvedMemorySearchConfig
    deactivate Config

    Startup->>Factory: getMemorySearchManager(config)
    activate Factory

    Note over Factory,SQLite: Backend = "builtin" path shown

    Factory->>Manager: new MemoryIndexManager(config)
    activate Manager

    Manager->>SQLite: Open/create database
    activate SQLite
    SQLite->>SQLite: CREATE TABLE chunks
    SQLite->>SQLite: CREATE VIRTUAL TABLE chunks_fts USING fts5
    SQLite->>SQLite: Load sqlite-vec extension
    SQLite->>SQLite: CREATE VIRTUAL TABLE chunks_vec USING vec0
    SQLite-->>Manager: Database ready
    deactivate SQLite

    Manager->>Embed: probeEmbeddingAvailability()
    activate Embed
    Embed->>Embed: Check API key / model availability
    Embed-->>Manager: Available (model, dimensions)
    deactivate Embed

    Manager->>Watcher: Start file watcher
    activate Watcher
    Watcher->>Watcher: Watch workspace/memory/ directory
    Watcher-->>Manager: Watching
    deactivate Watcher

    Note over Manager,SQLite: Initial Sync

    Manager->>Manager: Scan workspace/memory/**
    Manager->>Manager: Diff against indexed state
    loop For each new/modified file
        Manager->>Manager: Chunk file (token-based)
        Manager->>Embed: Generate embeddings
        Embed-->>Manager: Vectors
        Manager->>SQLite: INSERT chunks + vec + fts
    end

    Manager-->>Factory: Manager ready
    deactivate Manager
    Factory-->>Startup: MemorySearchManager
    deactivate Factory

    Startup-->>GW: Memory backend initialized
    deactivate Startup
```

Let's break down the key steps:

### Step 1: Configuration Resolution

The config resolver reads your memory settings and produces a `ResolvedMemorySearchConfig`. This determines:

```yaml
memory:
  enabled: true
  backend: "builtin"          # or "qmd"
  sources:
    - "memory"                # workspace/memory/ files
    - "sessions"              # session transcripts
  embedding:
    provider: "openai"        # which embedding API to use
    model: "text-embedding-3-small"
  chunking:
    maxTokens: 512            # tokens per chunk
    overlapTokens: 50         # overlap between chunks
  sync:
    watchDebounceMs: 1000     # debounce file change events
    deltaBytes: 4096          # delta sync threshold
  query:
    maxResults: 10
    hybrid:
      vectorWeight: 0.7
      textWeight: 0.3
```

### Step 2: Backend Selection

OpenClaw supports two memory backends:

**Builtin Backend (MemoryIndexManager):**
- Uses SQLite with the `sqlite-vec` extension for vector search and `FTS5` for full-text search
- Everything runs in-process -- no external services needed
- Default for most users

**QMD Backend (QmdMemoryManager):**
- Uses an external `qmd` binary for advanced memory operations
- Supports collections, MCP-based routing (mcporter), and more sophisticated indexing
- Better for large-scale deployments

### Step 3: Database Schema Creation

The builtin backend creates three tables in SQLite:

```sql
-- Main chunks table: stores the actual memory content
CREATE TABLE IF NOT EXISTS chunks (
    id          INTEGER PRIMARY KEY,
    path        TEXT,        -- Source file relative path
    startLine   INTEGER,     -- Where this chunk starts in the source
    endLine     INTEGER,     -- Where this chunk ends
    content     TEXT,        -- The actual text content
    source      TEXT,        -- "memory" or "sessions"
    metadata    TEXT,        -- JSON metadata blob
    createdAt   TEXT,        -- ISO timestamp
    modifiedAt  TEXT         -- ISO timestamp
);

-- Vector search virtual table (sqlite-vec extension)
CREATE VIRTUAL TABLE IF NOT EXISTS chunks_vec USING vec0 (
    id          INTEGER PRIMARY KEY,
    embedding   FLOAT[1536]  -- Dimensions vary by provider
);

-- Full-text search virtual table (FTS5 extension)
CREATE VIRTUAL TABLE IF NOT EXISTS chunks_fts USING fts5 (
    content,                 -- Tokenized chunk text
    path,                    -- Tokenized file path
    tokenize = 'unicode61'   -- Or 'trigram' for partial matching
);
```

This triple-table design is the foundation of hybrid search -- we'll explore it in depth in Part 3.

### Step 4: Embedding Provider Probe

Before any search can work, the system needs embeddings. At startup, it probes the configured embedding provider:

| Provider | Check |
|----------|-------|
| OpenAI | Verify `OPENAI_API_KEY` is set, test embedding generation |
| Gemini | Verify Google API credentials, model availability |
| Voyage | Verify Voyage API key |
| Ollama | Check if Ollama is running locally, model is pulled |
| Local (node-llama) | Check if GGUF model file exists |

If the probe fails, the system gracefully degrades -- memory search still works via FTS5 (keyword search), but vector similarity search is unavailable.

### Step 5: File Watcher & Initial Sync

The system sets up a file watcher on the `workspace/memory/` directory. Any file changes trigger an incremental re-index after a configurable debounce period.

During initial sync, the manager:
1. Scans all `.md` files in `workspace/memory/`
2. Compares timestamps/hashes against the indexed state
3. Chunks new or modified files
4. Generates embeddings for each chunk
5. Inserts into all three SQLite tables

---

## The MemorySearchManager Contract

At the heart of the architecture is the `MemorySearchManager` interface -- the contract that all backends must implement:

```typescript
interface MemorySearchManager {
    // Core search - returns ranked, scored results
    search(query: string, opts?: {
        maxResults?: number;
        minScore?: number;
        sessionKey?: string;
    }): Promise<MemorySearchResult[]>;

    // Read specific memory content by path
    readFile(params: {
        relPath: string;
        from?: number;
        lines?: number;
    }): Promise<{ text: string; path: string }>;

    // Backend health and statistics
    status(): Promise<MemoryProviderStatus>;

    // Trigger index synchronization
    sync(params?: {
        reason?: string;
        force?: boolean;
        sessionFiles?: string[];
    }): Promise<void>;

    // Check if embeddings are available
    probeEmbeddingAvailability(): Promise<MemoryEmbeddingProbeResult>;

    // Check if vector search is available
    probeVectorAvailability(): Promise<boolean>;

    // Cleanup resources
    close(): Promise<void>;
}
```

This interface is clean and minimal -- it hides all the complexity of hybrid search, temporal decay, and backend-specific details behind a simple contract. Both `MemoryIndexManager` (builtin) and `QmdMemoryManager` (qmd) implement this interface, making them completely interchangeable.

The search results come back in a consistent format:

```typescript
interface MemorySearchResult {
    path: string;       // Source file path
    startLine: number;  // Where the chunk starts
    endLine: number;    // Where the chunk ends
    score: number;      // Relevance score (0-1)
    snippet: string;    // Text content
    source: string;     // "memory" | "sessions" | "wiki"
    citation?: string;  // "[1]", "[2]", etc. if citations enabled
}
```

---

## The Plugin SDK Facade

External code (tools, hooks, other extensions) never interacts with the Memory State Registry directly. Instead, they use the **Plugin SDK Facade**:

```typescript
// This is the ONE public entry point for memory search
import { getActiveMemorySearchManager } from "openclaw/plugin-sdk/memory-host-search";

// Get the current manager (created by whatever backend is active)
const manager = await getActiveMemorySearchManager({ agentId, sessionKey });

// Now search
const results = await manager.search("API redesign decision", {
    maxResults: 5,
    minScore: 0.3
});
```

This facade pattern has several benefits:

1. **Extension isolation** -- Extensions can't mess with each other's memory state
2. **Backend transparency** -- The calling code doesn't know if it's hitting SQLite or qmd
3. **Lifecycle management** -- The facade handles manager creation, caching, and cleanup
4. **Config-driven behavior** -- Switching backends is a config change, not a code change

---

## Data Flow: From User Message to Stored Memory

Let's trace a complete data flow to understand how everything connects:

```mermaid
flowchart TB
    subgraph INPUT["User Interaction"]
        MSG["User sends message<br/>'Remember that we chose<br/>PostgreSQL for analytics'"]
    end

    subgraph AGENT["Agent Processing"]
        INFER["Agent inference<br/>(LLM processes message)"]
        REPLY["Agent replies<br/>'Got it! I'll remember that.'"]
    end

    subgraph SESSION["Session Recording"]
        TRANSCRIPT["Session transcript<br/>(JSONL file)"]
        DELTA["Delta sync check<br/>(threshold exceeded?)"]
    end

    subgraph SAVE["Memory Save Path"]
        NEWCMD["User runs /new or /reset"]
        HOOK["session-memory hook fires"]
        LLM["LLM generates slug:<br/>'database-choice-postgresql'"]
        MDFILE["Write file:<br/>2026-04-10-database-choice-postgresql.md"]
    end

    subgraph INDEX["Indexing Pipeline"]
        WATCH["File watcher detects change"]
        CHUNK["Chunk file into<br/>512-token segments"]
        EMBED["Generate embedding vectors<br/>(e.g., OpenAI text-embedding-3-small)"]
        INSERT["INSERT into SQLite<br/>chunks + chunks_vec + chunks_fts"]
    end

    subgraph RETRIEVE["Later Retrieval"]
        QUERY["Agent calls memory_search<br/>'what database for analytics?'"]
        HYBRID["Hybrid search<br/>(vector + FTS parallel)"]
        RESULT["Result: 'We chose PostgreSQL<br/>for the analytics service'<br/>score: 0.87"]
    end

    MSG --> INFER
    INFER --> REPLY
    REPLY --> TRANSCRIPT
    TRANSCRIPT --> DELTA
    DELTA -->|"Yes"| INDEX
    TRANSCRIPT --> NEWCMD
    NEWCMD --> HOOK
    HOOK --> LLM
    LLM --> MDFILE
    MDFILE --> WATCH
    WATCH --> CHUNK
    CHUNK --> EMBED
    EMBED --> INSERT

    INSERT -.->|"Minutes or days later"| QUERY
    QUERY --> HYBRID
    HYBRID --> RESULT

    style INPUT fill:#E3F2FD,stroke:#1565C0
    style AGENT fill:#E8F5E9,stroke:#2E7D32
    style SESSION fill:#FFF3E0,stroke:#E65100
    style SAVE fill:#F3E5F5,stroke:#6A1B9A
    style INDEX fill:#FCE4EC,stroke:#AD1457
    style RETRIEVE fill:#E0F7FA,stroke:#00695C
```

### The Key Insight

Notice something important: **memories are stored as Markdown files.** Not as opaque database entries. Not as binary blobs. Human-readable, editable Markdown files in `workspace/memory/`.

This is a deliberate design choice:

1. **Human-editable**: You can open any memory file in your editor and fix, update, or delete it
2. **Git-friendly**: Memory files can be version-controlled
3. **Portable**: No proprietary database format -- just `.md` files
4. **Debuggable**: When the AI gets something wrong, you can see exactly what it stored

The SQLite database is a *derived index*, not the source of truth. The Markdown files are the source of truth. If you delete the database, it gets rebuilt from the files on next startup.

---

## The Two Backends in Detail

### Builtin Backend: MemoryIndexManager

The `MemoryIndexManager` (~842 lines of code) is the default backend. Here's what makes it tick:

**SQLite as the foundation**: Using SQLite might seem like a simple choice, but with the `sqlite-vec` and `FTS5` extensions, it becomes a powerful hybrid search engine that runs entirely in-process. No external services, no network latency, no configuration headaches.

**Chunking strategy**: Files are split into chunks of configurable size (default 512 tokens) with configurable overlap (default 50 tokens). Overlap ensures that information spanning a chunk boundary isn't lost.

**Dual indexing**: Every chunk gets indexed in *both* the vector table (for semantic search) and the FTS table (for keyword search). This is the foundation of hybrid search.

**Incremental sync**: Only new or modified files are re-indexed. The manager tracks file timestamps and content hashes to detect changes efficiently.

### QMD Backend: QmdMemoryManager

The `QmdMemoryManager` (~1,400+ lines of code) integrates with the external `qmd` binary for more advanced scenarios:

**Collections**: Unlike the flat SQLite approach, qmd supports named collections (e.g., "memory", "sessions") with independent indices.

**Multiple search modes**:
- `query` -- Natural language queries
- `search` -- Keyword search
- `vsearch` -- Pure vector similarity search

**Session export**: Converts JSONL session files into markdown format suitable for qmd indexing.

**mcporter**: MCP-based routing that enables remote qmd access across network boundaries.

---

## Context Injection: How Memory Reaches the Prompt

Having memories stored and searchable is only half the story. The other half is getting those memories into the right place at the right time. Here's how the context injection pipeline works:

```
Step 1: PROMPT ASSEMBLY BEGINS
    |
Step 2: ACTIVE MEMORY HOOK (before_prompt_build)
    |   +-- Proactive recall sub-agent runs
    |   +-- Relevant memories prepended to context
    |
Step 3: MEMORY PROMPT SECTION (buildMemoryPromptSection)
    |   +-- memory-core contributes:
    |   |   "## Memory Recall"
    |   |   Guidance on using memory_search tool
    |   |   Citations mode instructions
    |   |
    |   +-- memory-wiki contributes:
    |       "## Compiled Wiki"
    |       Compiled digest from knowledge base
    |       Wiki tool usage guidance
    |
Step 4: TOOL INJECTION
    |   +-- memory_search tool definition
    |   +-- memory_get tool definition
    |   +-- wiki_search, wiki_get, wiki_apply tools
    |
Step 5: FINAL SYSTEM PROMPT ASSEMBLED
        [active recall context]
        [base system prompt]
        [memory prompt sections]
        [tool definitions]
        [conversation history]
```

The agent's system prompt is carefully assembled with memory context woven in at specific positions:

- **Before** the main system prompt: Active memory recall context (proactive memories)
- **In** the system prompt: Memory guidance sections from registered builders
- **As tools**: Memory search and retrieval tools available for the agent to call

This layered approach means the agent gets both **passive context** (proactively injected memories) and **active tools** (search and retrieval capabilities it can use on demand).

---

## Key Design Decisions

Before we move on to the search algorithm deep-dive, let's highlight the architectural decisions that make this system work:

### 1. Files as Source of Truth, Index as Derived State
Markdown files are canonical. The SQLite database is rebuilt from files. This means you never lose data due to database corruption, and you can always inspect/edit memories directly.

### 2. Plugin-based, Not Built-in
Memory is an extension, not core code. This means:
- You can disable it entirely (`memory.enabled: false`)
- You can swap backends without touching core code
- Third-party developers can build custom memory backends
- The core gateway stays lean for users who don't need memory

### 3. Capability Registration, Not Hardcoding
The Memory State Registry uses a **capability registration** pattern instead of hardcoding which plugin provides memory. This means the system doesn't know or care *which* plugin provides memory -- it just knows that *someone* registered the capability.

### 4. Corpus Supplements for Extensibility
Instead of trying to put all knowledge in one index, the system supports **corpus supplements** -- additional search sources that get merged into results. This is how memory-wiki integrates without needing to put wiki content into the same SQLite database.

### 5. Prompt Section Builders for Composability
Each extension contributes its own section to the system prompt via registered **prompt section builders**. This means adding a new memory-related extension doesn't require modifying the prompt assembly code -- it just registers its builder and the system composes everything automatically.

---

## What's Next

Now that you understand the architecture -- the plugins, the registry, the data flow, the storage -- we're ready to go deep on the most interesting part: **how the search actually works**.

In Part 3, we'll explore the hybrid search engine in detail: how vector search and full-text search run in parallel, how results are merged with configurable weights, how temporal decay gives recency a boost, and how MMR diversification prevents result clustering. Including the actual math.

---

*If you're finding this series useful, star the [OpenClaw repo](https://github.com/openclaw/openclaw) and share with your team.*

---

**Next up:** [Part 3: The Hybrid Search Engine - Vector Meets Full-Text](./03-the-hybrid-search-engine.md)
