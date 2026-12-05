# Execution Plan - Module 2

## Files to Change

### 1. `build_index.py` - Add `split_into_rules()` implementation
**What changes:** Fill in the `split_into_rules()` function (currently raises `NotImplementedError`).

**Why:** This function parses the cleaned handbook markdown into individual rule passages. The rest of the file (download, clean, embed, store) already works.

**How it works:** Use `re.finditer()` with the given `RULE_ID_PATTERN` to find all rule headings. For each match, extract:
- `rule_id`: group 1 of the regex match (e.g., "FIN-001")
- `title`: group 2 of the regex match (e.g., "Meals")
- `text`: from the end of the heading line to the start of the next heading (or end of file)
- `full_content`: f"{rule_id} {title}\n\n{text}" (this is what gets embedded)

Return a list of dicts in handbook order.

### 2. `handbook_search.py` - Add `search()` implementation
**What changes:** Fill in the `search()` function (currently raises `NotImplementedError`).

**Why:** This function performs the vector similarity search, which is the core of RAG retrieval.

**How it works:**
1. Call `embed_question(question)` to get the question's embedding vector
2. Call `open_collection()` to get the ChromaDB collection
3. Query the collection with `collection.query(query_embeddings=[embedding], n_results=TOP_K)`
4. For each result, build a dict with metadata fields plus `score = max(0, min(1, 1 - distance))`
5. Return the list (already sorted best-first by ChromaDB)

### 3. `handbook_search.py` - Add `found_rule_ids()` implementation
**What changes:** Fill in the `found_rule_ids()` function (currently raises `NotImplementedError`).

**Why:** This function filters out hallucinated rule IDs, ensuring we only cite sources the search actually found.

**How it works:**
1. Use the `RULE_ID` regex to find all rule IDs in the reply text
2. Build a set of rule IDs from the passages list for fast lookup
3. Filter the reply's IDs to keep only those in the passages set
4. Deduplicate while preserving first-mention order
5. Return the filtered list

## Tests to Run

### Unit tests
- `uv run pytest tests/test_module2.py` - All tests must pass (the live test will be skipped without RUN_LIVE=1)

### Integration tests
- `uv run build_index.py` - Should end with "Rules indexed: 12"
- `uv run ask.py "What is my meal limit?" --as E012` - Should cite FIN-001
- `uv run ask.py "What does rule FIN-099 say?" --as E012` - Should show no citation for FIN-099

### Code quality
- `uv run check.py` - All checks must pass

## What We Will NOT Do

- **Not changing:** The download, clean, embed, and store logic in `build_index.py`
- **Not changing:** `open_collection()` and `embed_question()` in `handbook_search.py`  
- **Not changing:** `handler.py`, `main.py`, `ui/` or any frontend code
- **Not changing:** `tests/test_module2.py` (it's locked)
- **Not adding:** New dependencies (chromadb stays at 1.5.9)
- **Not adding:** Caching, optimization, or error handling beyond what's already there
- **Not adding:** New features like fuzzy matching, re-ranking, or query expansion

## Implementation Order

1. Implement `split_into_rules()` - Parse the handbook
2. Implement `search()` - Perform vector search  
3. Implement `found_rule_ids()` - Filter citations
4. Run tests and verify all success criteria

This is one unit of work: three simple functions with clear inputs and outputs, fully specified by the existing docstrings and tests.
