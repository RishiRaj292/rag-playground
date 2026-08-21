# RAG — Working Notes

Principles to follow while building. Update these as reality corrects them.

---

## 1. Always log what you retrieved

RAG fails **silently**. There's no exception, no stack trace — just a confident,
plausible, wrong answer. If you only look at the final output, you'll blame the
LLM when the real problem was retrieval.

Every query should print:

- the question
- the top-k chunks that came back
- their similarity scores
- the final answer

Non-negotiable. Skip this and building teaches you almost nothing.

## 2. Build a small eval set early

~20 questions against your own docs, each paired with the chunk you *know*
should be retrieved.

Then measure one number: **how often is the correct chunk in the top-k?**

This turns chunking and top-k from vibes into tuning. ~30 lines of code.

## 3. Permission filtering goes inside the query

ACL metadata lives on the chunk. Filter in the same query as the similarity
search — never after retrieval.

```sql
SELECT text, doc_id
FROM chunks
WHERE allowed_groups && ARRAY['engineering', 'all-employees']
ORDER BY embedding <=> :query_embedding
LIMIT 5;
```

Two reasons:

- Post-filtering silently shrinks your result set (ask for 5, get 1).
- Miss the filter once and restricted content lands in the prompt. Prompt
  instructions are **not** a security boundary.

Groups come from the authenticated principal. Never from the request body.

## 4. Chunk size and top-k are one decision

They share a budget: the context window.

```
context window
  - system prompt
  - conversation history
  - room for the answer
  = what's left for retrieved chunks
```

500-token chunks × top-5 = 2,500 tokens. Top-10 = 5,000. Decide both together,
against the number.

Log the token count of every prompt you build. Makes the abstraction physical.

## 5. Vector search is bad at exact matches

Ask for `policy HR-2026-14` and semantic similarity cheerfully returns four
*other* policies. IDs, codes, error strings, proper nouns — all weak spots.

That's the signal for **hybrid search**: keyword + vector, merged.

---

## Things that will bite (expect these)

- **Similarity scores are relative, not absolute.** The top result always has a
  score, even when nothing relevant exists in the corpus. Needs a threshold
  below which the honest answer is "I don't know."
- **Chunk boundaries split answers.** When the answer straddles two chunks you
  get half of it. This is what overlap is for.
- **Same embedding model on both sides.** Documents at index time, query at
  query time — same model, same vector space. Changing the model means
  reindexing everything.
- **Stale index = stale answers.** Documents change; embeddings must follow.
  Content going stale is a quality bug. *Permissions* going stale is a security
  incident. Same sync problem, different severity.

---

## Build order

1. **Playground (Python).** ~20 docs, one file, in-memory or FAISS. Allowed to
   be ugly. This is where the learning happens.
2. **NoteGo (Spring Boot).** `POST /ingest`, `POST /query`. Postgres + pgvector.
   `EmbeddingService` → `VectorRepository` → `RetrievalService`.
3. **The enterprise bit.** `allowed_groups` column + overlap filter in the
   similarity query. ~1 hour. This is the part that isn't a demo.

---

## Log

Write down what actually surprised you. Theory is vocabulary; this is knowledge.

- _(first entry goes here)_
