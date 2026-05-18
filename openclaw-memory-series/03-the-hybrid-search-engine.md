# The Hybrid Search Engine: How OpenClaw Combines Vector and Full-Text Search

![Hero: Hybrid Search](./images/article3-hero.png)

*This is Part 3 of a 5-part series on how OpenClaw built a production-grade memory system for AI agents.*

**Series Navigation:**
- [Part 1: Why AI Agents Need Memory](./01-why-ai-agents-need-memory.md)
- [Part 2: Inside the Memory Architecture](./02-inside-the-memory-architecture.md)
- **Part 3: The Hybrid Search Engine** (You are here)
- [Part 4: Active Memory & Proactive Recall](./04-active-memory-and-proactive-recall.md)
- [Part 5: Memory Lifecycle - From Creation to Deep Dreaming](./05-memory-lifecycle-creation-to-deep-dreaming.md)

---

## The Search Problem Nobody Talks About

When you build a RAG system, the first thing everyone tells you is: "embed your documents and use cosine similarity." That's vector search. It works well for semantic queries -- "what was the decision about the database?" will find a chunk about "we chose PostgreSQL for the analytics service" even though the words don't overlap much.

But here's what nobody tells you: **vector search alone has serious blind spots.**

Try searching for "GENAICA-702" (a Jira ticket number). Or "config.yaml". Or "port 8443". Vector search is *terrible* at exact matches, identifiers, and technical terms. The embedding model doesn't know your project's vocabulary, and it maps these specific tokens to generic regions of the embedding space.

This is why OpenClaw doesn't choose between vector search and text search. **It runs both in parallel and merges the results.**

---

## The 10-Step Search Pipeline

When you call `memory_search("what database for analytics?")`, here's what happens behind the scenes:

```mermaid
flowchart TB
    subgraph S1["Step 1: Input"]
        QUERY["Query: 'what database for analytics?'"]
        OPTS["Options: maxResults=10, minScore=0.0"]
    end

    subgraph S2["Step 2: Embedding"]
        CACHE{"Embedding<br/>cache hit?"}
        PROVIDER["Call embedding provider<br/>(OpenAI text-embedding-3-small)"]
        VECTOR["Query vector<br/>[0.023, -0.041, 0.089, ...]<br/>1536 dimensions"]
    end

    subgraph S3["Step 3-4: Parallel Search"]
        subgraph VECPATH["Vector Path"]
            VECSQL["SELECT id, distance<br/>FROM chunks_vec<br/>WHERE embedding MATCH ?<br/>ORDER BY distance<br/>LIMIT 30"]
            VECRESULT["Vector Candidates<br/>+ cosine similarity scores"]
        end

        subgraph FTSPATH["FTS Path"]
            FTSSQL["SELECT id, rank<br/>FROM chunks_fts<br/>WHERE chunks_fts MATCH ?<br/>ORDER BY rank"]
            FTSRESULT["FTS Candidates<br/>+ BM25 scores"]
        end
    end

    subgraph S5["Step 5: Hybrid Merge"]
        MERGE["score = 0.7 * vecScore + 0.3 * ftsScore"]
    end

    subgraph S6["Step 6: Dedup"]
        DEDUP["Remove duplicates<br/>(same path + line range)"]
    end

    subgraph S7["Step 7: Temporal Decay"]
        DECAY["score *= exp(-age / halfLife)"]
    end

    subgraph S8["Step 8: MMR"]
        MMR["Maximal Marginal Relevance<br/>diversification"]
    end

    subgraph S9["Step 9: Top-K"]
        TOPK["Select top 10 results<br/>above minScore threshold"]
    end

    subgraph S10["Step 10: Supplements"]
        WIKISEARCH["Query corpus supplements<br/>(memory-wiki, etc.)"]
        FINALMERGE["Merge supplement results<br/>Apply citations if enabled"]
    end

    QUERY --> CACHE
    CACHE -->|"Hit"| VECTOR
    CACHE -->|"Miss"| PROVIDER --> VECTOR
    VECTOR --> VECSQL --> VECRESULT
    QUERY --> FTSSQL --> FTSRESULT
    VECRESULT --> MERGE
    FTSRESULT --> MERGE
    MERGE --> DEDUP --> DECAY --> MMR --> TOPK
    TOPK --> WIKISEARCH --> FINALMERGE

    style S1 fill:#E3F2FD,stroke:#1565C0
    style S2 fill:#E8F5E9,stroke:#2E7D32
    style S3 fill:#F3E5F5,stroke:#6A1B9A
    style S5 fill:#FFF3E0,stroke:#E65100
    style S6 fill:#ECEFF1,stroke:#37474F
    style S7 fill:#FCE4EC,stroke:#AD1457
    style S8 fill:#E0F7FA,stroke:#00695C
    style S9 fill:#FFF9C4,stroke:#F57F17
    style S10 fill:#F3E5F5,stroke:#6A1B9A
```

Let's go through each step in detail.

---

## Step 1: Query Input

The search begins with a query string and optional parameters:

```typescript
const results = await manager.search("what database for analytics?", {
    maxResults: 10,    // How many results to return
    minScore: 0.0,     // Minimum relevance threshold (0-1)
    sessionKey: "agent:default:main"  // Scope to a specific agent/session
});
```

The `sessionKey` parameter is interesting -- it allows scoping search results to a specific agent's memories. In a multi-agent setup, Agent A's memories don't pollute Agent B's search results.

---

## Step 2: Embedding Generation

The query needs to be converted into a vector for semantic search. But embedding API calls aren't free -- they cost money and add latency. So the system checks the embedding cache first.

```
Query: "what database for analytics?"
                |
                v
    ┌───────────────────┐
    │  Embedding Cache   │
    │  (in-memory LRU)   │
    └───────┬───────────┘
            |
     Cache hit?
    /            \
  Yes              No
   |                |
   v                v
Return           Call Provider API
cached           (OpenAI, Gemini, etc.)
vector           Store in cache
                 Return vector
```

The result is a high-dimensional vector (e.g., 1536 dimensions for OpenAI's `text-embedding-3-small`) that captures the semantic meaning of the query.

### Supported Embedding Providers

| Provider | Model | Dimensions | Speed | Cost |
|----------|-------|------------|-------|------|
| OpenAI | text-embedding-3-small | 1536 | Fast | $0.02/1M tokens |
| OpenAI | text-embedding-3-large | 3072 | Fast | $0.13/1M tokens |
| Google/Gemini | text-embedding-004 | 768 | Fast | Free tier available |
| Voyage | voyage-3 | 1024 | Fast | $0.06/1M tokens |
| Mistral | mistral-embed | 1024 | Fast | $0.1/1M tokens |
| Ollama | any embedding model | Varies | Local | Free |
| node-llama | local GGUF model | Varies | Local | Free |

The system picks the provider based on your configuration, falling back through the priority chain: explicit config > available API key > fallback provider > local model.

---

## Steps 3 & 4: Parallel Search -- The Core Innovation

This is where OpenClaw diverges from typical RAG systems. Instead of running one search, it runs **two in parallel**:

### Vector Search (Semantic)

```sql
-- sqlite-vec cosine similarity search
SELECT c.id, c.path, c.content, c.startLine, c.endLine,
       c.source, c.metadata, c.createdAt,
       vec_distance_cosine(v.embedding, ?) AS distance
FROM chunks c
JOIN chunks_vec v ON c.id = v.id
ORDER BY distance ASC
LIMIT ? -- candidateMultiplier * maxResults (default: 30)
```

This finds chunks whose *meaning* is similar to the query. "what database for analytics?" will match "we selected PostgreSQL for the analytics service" because the embeddings capture the semantic relationship between "database" and "PostgreSQL."

**Strengths:** Finds semantically related content even without keyword overlap.
**Weaknesses:** Struggles with exact identifiers, technical terms, and proper nouns.

### Full-Text Search (Lexical)

```sql
-- FTS5 BM25 ranking search
SELECT c.id, c.path, c.content, c.startLine, c.endLine,
       c.source, c.metadata, c.createdAt,
       rank AS bm25_score
FROM chunks c
JOIN chunks_fts f ON c.id = f.rowid
WHERE chunks_fts MATCH ?
ORDER BY rank
LIMIT ? -- candidateMultiplier * maxResults (default: 30)
```

This finds chunks containing the query terms, ranked by BM25 (a standard information retrieval scoring function that considers term frequency, document frequency, and document length).

**Strengths:** Perfect for exact matches, identifiers, code snippets, and technical terms.
**Weaknesses:** Can't find semantically related content without keyword overlap.

### Why Both?

Consider these queries against a memory that says: *"The team decided to use PostgreSQL for the analytics service. The connection string is postgres://analytics-db.internal:5432/metrics."*

| Query | Vector Search | FTS Search | Hybrid |
|-------|:---:|:---:|:---:|
| "what database for analytics?" | High | Medium | High |
| "postgres://analytics-db" | Low | High | High |
| "data storage decision" | Medium | None | Medium |
| "port 5432" | None | High | Medium |

Neither search alone catches everything. Together, they complement each other perfectly.

---

## Step 5: Hybrid Merge -- The Scoring Formula

Now we have two candidate lists with different score scales. Vector scores are cosine distances (0 to 1). FTS scores are BM25 values (negative numbers, lower is better). We need to normalize and merge them.

### Score Normalization

First, each candidate list's scores are normalized to a 0-1 range:

```
For vector candidates:
    normalizedVecScore = 1 - distance  (cosine distance → similarity)

For FTS candidates:
    normalizedFtsScore = (score - minScore) / (maxScore - minScore)
```

### Weighted Merge

Then the hybrid score is computed:

```
hybridScore = vectorWeight * normalizedVecScore
            + textWeight * normalizedFtsScore
```

With the default configuration:

```
hybridScore = 0.7 * vectorSimilarity + 0.3 * ftsRelevance
```

### Why 70/30?

The default 70/30 split favors semantic understanding while still giving meaningful weight to keyword matches. In practice:

- **Pure semantic queries** ("what was the decision?") -- vector dominates, FTS contributes little
- **Mixed queries** ("PostgreSQL decision") -- both contribute meaningfully
- **Pure keyword queries** ("GENAICA-702") -- FTS dominates despite lower weight, because vector scores will be near-zero for arbitrary identifiers

The weights are fully configurable:

```yaml
query:
  hybrid:
    vectorWeight: 0.7    # Tune this higher for more semantic focus
    textWeight: 0.3      # Tune this higher for more keyword focus
```

You could even set `vectorWeight: 0.0` to run pure keyword search, or `textWeight: 0.0` for pure vector search.

### The Candidate Multiplier

Notice we fetch `candidateMultiplier * maxResults` (default 3x) candidates from each path. If you want 10 final results, we fetch 30 from vector and 30 from FTS. This over-fetching ensures we have enough candidates for the merge, dedup, and diversification steps that follow.

---

## Step 6: Deduplication

After merging, we may have duplicate entries -- the same chunk might appear in both the vector results and the FTS results. Deduplication removes these by matching on `path + startLine + endLine`:

```
Before dedup:
  [1] PostgreSQL decision  (score: 0.87, source: vector + FTS)
  [2] PostgreSQL decision  (score: 0.72, source: FTS only)  ← duplicate
  [3] Database comparison   (score: 0.65, source: vector)
  [4] Analytics schema      (score: 0.61, source: FTS)

After dedup:
  [1] PostgreSQL decision  (score: 0.87)  ← kept highest score
  [3] Database comparison   (score: 0.65)
  [4] Analytics schema      (score: 0.61)
```

When a chunk appears in both lists, we keep the higher hybrid score.

---

## Step 7: Temporal Decay -- Recency Matters

Not all memories are equally relevant. A decision made yesterday is probably more important than one from six months ago. OpenClaw applies an **exponential temporal decay** function:

```
decayedScore = score * exp(-age_in_days / halfLifeDays)
```

### How It Works

With a half-life of 30 days (the default):

| Memory Age | Decay Factor | Effect |
|------------|:---:|---|
| Today | 1.0 | Full score |
| 1 week | 0.79 | 21% reduction |
| 2 weeks | 0.63 | 37% reduction |
| 30 days | 0.37 | 63% reduction (half-life) |
| 60 days | 0.14 | 86% reduction |
| 90 days | 0.05 | 95% reduction |
| 180 days | 0.002 | Essentially zero |

### Visualizing the Decay Curve

```
Score
  1.0 ┤╲
      │ ╲
  0.8 ┤  ╲
      │   ╲
  0.6 ┤    ╲
      │     ╲
  0.4 ┤      ╲─ half-life (30 days)
      │        ╲
  0.2 ┤         ╲___
      │              ╲_____
  0.0 ┤                    ╲___________
      └──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──
         0  15 30 45 60 75 90 105 120 days
```

### Why Exponential Decay?

The exponential function has a nice property: **it never reaches zero**. Very old memories still have a tiny score, so if they're the *only* match for a query, they'll still surface. But they'll be ranked below any moderately relevant recent memory.

### Configuring Decay

```yaml
query:
  hybrid:
    temporalDecay:
      enabled: true        # Set to false to disable
      halfLifeDays: 30     # Increase for "longer memory"
```

Setting `halfLifeDays: 365` would give your agent a much longer memory horizon -- old memories would barely decay. Setting it to `7` would create a very recency-focused agent.

---

## Step 8: MMR Diversification -- Avoiding Echo Chambers

Here's a problem that simple top-K selection creates: if your memory contains five slightly different versions of the same meeting notes, all five might rank in the top-10. That's five slots wasted on basically the same information.

**Maximal Marginal Relevance (MMR)** solves this by balancing relevance with diversity:

```
MMR(doc) = lambda * sim(doc, query) - (1 - lambda) * max(sim(doc, already_selected))
```

Where:
- `lambda` controls the relevance vs. diversity trade-off
- `sim(doc, query)` is the document's relevance to the query
- `max(sim(doc, already_selected))` is the maximum similarity to any already-selected document

### The Algorithm

```
function mmrRerank(candidates, query, lambda=0.7, maxResults=10):
    selected = []
    remaining = [...candidates]

    while selected.length < maxResults and remaining.length > 0:
        bestScore = -Infinity
        bestDoc = null

        for doc in remaining:
            relevance = sim(doc, query)
            redundancy = max(sim(doc, s) for s in selected) or 0
            mmrScore = lambda * relevance - (1 - lambda) * redundancy

            if mmrScore > bestScore:
                bestScore = mmrScore
                bestDoc = doc

        selected.push(bestDoc)
        remaining.remove(bestDoc)

    return selected
```

### Example

Imagine three memory chunks:
- **A:** "We chose PostgreSQL for analytics" (relevance: 0.87)
- **B:** "PostgreSQL was selected for the analytics database" (relevance: 0.85)
- **C:** "Analytics will use Redis for caching" (relevance: 0.72)

Without MMR: Returns A, B, C (A and B are essentially duplicates).

With MMR (lambda=0.7):
1. Select A (highest relevance, no redundancy penalty)
2. For B: MMR = 0.7 * 0.85 - 0.3 * 0.95 = 0.310 (penalized for similarity to A)
3. For C: MMR = 0.7 * 0.72 - 0.3 * 0.20 = 0.444 (lower relevance, but much more diverse)
4. Select C (higher MMR than B despite lower raw relevance)

Result: A, C, B -- the agent gets more diverse information in its top results.

### Configuring MMR

```yaml
query:
  hybrid:
    mmr:
      enabled: true     # Set to false for pure relevance ranking
      lambda: 0.7       # Higher = more relevance, lower = more diversity
```

---

## Step 9: Top-K Selection

After all the scoring adjustments, we take the top K results (where K = `maxResults`, default 10) that meet the minimum score threshold:

```
filtered = results.filter(r => r.score >= minScore)
topK = filtered.slice(0, maxResults)
```

---

## Step 10: Corpus Supplement Merge

The final step merges results from **corpus supplements** -- additional search sources registered by other extensions.

The primary supplement is **memory-wiki**, which searches an Obsidian vault:

```mermaid
flowchart LR
    subgraph MAIN["Primary Results"]
        R1["Result 1: 0.87"]
        R2["Result 2: 0.72"]
        R3["Result 3: 0.65"]
    end

    subgraph WIKI["Wiki Supplement"]
        W1["Wiki Result 1: 0.78"]
        W2["Wiki Result 2: 0.62"]
    end

    subgraph MERGED["Final Results"]
        F1["Result 1: 0.87 (memory)"]
        F2["Wiki 1: 0.78 (wiki)"]
        F3["Result 2: 0.72 (memory)"]
        F4["Result 3: 0.65 (memory)"]
        F5["Wiki 2: 0.62 (wiki)"]
    end

    MAIN --> MERGED
    WIKI --> MERGED
```

Supplement results are interleaved with primary results by score, and each result carries a `source` tag ("memory", "sessions", "wiki") so the agent knows where the information came from.

### Citations

If citations mode is enabled (`memory.citations: "auto"` or `"on"`), each result gets a citation marker:

```
[1] PostgreSQL was chosen for the analytics service (memory)
[2] Analytics architecture overview (wiki)
[3] Database comparison notes from Q3 (memory)
```

The agent can reference these citations in its responses, giving users traceability back to the source.

---

## Putting It All Together: A Complete Example

Let's trace a real query through the entire pipeline:

**Query:** "what was the decision about the API redesign?"

### Step 1-2: Embedding
```
Query → OpenAI API → [0.023, -0.041, 0.089, ..., 0.012] (1536 dims)
```

### Step 3-4: Parallel Search

**Vector results (top 3 of 30):**
| Chunk | Path | Cosine Similarity |
|-------|------|:-:|
| "We decided to migrate the API to REST from GraphQL..." | 2026-03-15-api-redesign.md | 0.89 |
| "The API team presented three options for the redesign..." | 2026-03-10-team-meeting.md | 0.84 |
| "API documentation needs updating after the redesign" | 2026-03-20-action-items.md | 0.81 |

**FTS results (top 3 of 30):**
| Chunk | Path | BM25 Score |
|-------|------|:-:|
| "API redesign decision: migrate to REST" | 2026-03-15-api-redesign.md | 0.92 |
| "Discussed API redesign timeline in standup" | 2026-03-18-standup.md | 0.78 |
| "API v2 design document draft" | 2026-02-28-api-v2-design.md | 0.71 |

### Step 5: Hybrid Merge (0.7 * vec + 0.3 * fts)
| Chunk | Vec | FTS | Hybrid |
|-------|:-:|:-:|:-:|
| api-redesign.md (decision) | 0.89 | 0.92 | 0.899 |
| team-meeting.md (options) | 0.84 | -- | 0.588 |
| action-items.md (docs) | 0.81 | -- | 0.567 |
| standup.md (timeline) | -- | 0.78 | 0.234 |
| api-v2-design.md (draft) | -- | 0.71 | 0.213 |

### Step 6: Dedup
No duplicates in this case (different files).

### Step 7: Temporal Decay (half-life = 30 days, today = April 10)
| Chunk | Age (days) | Decay Factor | Decayed Score |
|-------|:-:|:-:|:-:|
| api-redesign.md | 26 | 0.42 | 0.378 |
| team-meeting.md | 31 | 0.36 | 0.212 |
| action-items.md | 21 | 0.50 | 0.284 |
| standup.md | 23 | 0.46 | 0.108 |
| api-v2-design.md | 41 | 0.25 | 0.053 |

### Step 8: MMR (lambda = 0.7)
Most results are from different files/topics, so MMR doesn't reorder much here.

### Step 9: Final Top-K
```
[1] api-redesign.md:5-18     score: 0.378  "We decided to migrate..."
[2] action-items.md:1-12     score: 0.284  "API documentation needs..."
[3] team-meeting.md:23-35    score: 0.212  "The API team presented..."
[4] standup.md:8-15          score: 0.108  "Discussed API redesign..."
[5] api-v2-design.md:1-20    score: 0.053  "API v2 design document..."
```

The agent now has five ranked, diverse, recency-weighted results about the API redesign decision. Exactly what it needs to answer the user's question accurately.

---

## Performance Characteristics

Some real-world performance notes:

| Operation | Typical Latency |
|-----------|:-:|
| Embedding cache hit | < 1ms |
| Embedding generation (OpenAI) | 50-200ms |
| Embedding generation (local) | 10-50ms |
| SQLite vector search (1K chunks) | 5-15ms |
| SQLite FTS search (1K chunks) | 1-5ms |
| Hybrid merge + scoring | < 5ms |
| **Total search (cold embed)** | **~100-300ms** |
| **Total search (warm cache)** | **~10-30ms** |

The system is designed to be fast enough for real-time use. With embedding caching, most searches complete in under 30 milliseconds.

---

## Key Takeaways

1. **Vector search alone isn't enough** -- you need keyword search for exact matches, identifiers, and technical terms.

2. **Parallel execution** keeps latency low -- vector and FTS search run simultaneously, not sequentially.

3. **Temporal decay** is essential for a useful memory -- without it, six-month-old meeting notes compete equally with yesterday's decisions.

4. **MMR diversification** prevents result clustering -- your agent gets a broader view instead of five variations of the same memory.

5. **Corpus supplements** enable multi-source fusion -- wiki knowledge, custom databases, and any other registered source all merge seamlessly.

6. **Everything is configurable** -- weights, decay rates, MMR lambda, candidate multipliers. You can tune the system to match your use case.

---

**Next up:** [Part 4: Active Memory & Proactive Recall](./04-active-memory-and-proactive-recall.md) -- How a lightweight sub-agent anticipates your needs *before* you even ask.
