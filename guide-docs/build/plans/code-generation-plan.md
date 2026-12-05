# Code Generation Plan - Module 2

## Step 1: Implement `split_into_rules()` in `build_index.py`
- [x] Find all rule headings using `re.finditer(RULE_ID_PATTERN, text)`
- [x] For each match, extract rule_id (group 1) and title (group 2)
- [x] Calculate text boundaries: from end of current heading to start of next heading (or end of text)
- [x] Extract text substring and strip whitespace
- [x] Build full_content as f"{rule_id} {title}\n\n{text}"
- [x] Return list of dicts with keys: rule_id, title, text, full_content

**Why this order:** Parsing is independent and needed by the embedding step, so it comes first. Using `finditer()` gives us match positions, making it easy to find where each rule's text ends.

## Step 2: Implement `search()` in `handbook_search.py`
- [x] Call `embed_question(question)` to get the query embedding vector
- [x] Call `open_collection()` to get the ChromaDB collection
- [x] Query collection with `collection.query(query_embeddings=[embedding], n_results=TOP_K)`
- [x] Extract results: ids, distances, metadatas from the query response
- [x] For each result (zip ids, distances, metadatas), build a passage dict
- [x] Calculate score = max(0.0, min(1.0, 1.0 - distance)) for each passage
- [x] Add score to each passage dict along with metadata fields (rule_id, title, text, source)
- [x] Return the list of passages (already sorted best-first by ChromaDB)

**Why this order:** Search is the core RAG operation. We implement it second because it depends on the index being buildable (which needs split_into_rules), and because found_rule_ids needs search results to filter against.

## Step 3: Implement `found_rule_ids()` in `handbook_search.py`
- [x] Find all rule IDs in reply using `RULE_ID.findall(reply)`
- [x] Build a set of rule IDs from passages: `{p["rule_id"] for p in passages}`
- [x] Filter reply IDs to keep only those in the passages set
- [x] Deduplicate while preserving order: iterate through reply IDs, add to result list if not already present
- [x] Return the filtered, deduplicated list

**Why this order:** This function filters the search results, so it makes sense to implement it last. It's also the simplest function (pure string processing, no external calls).

## Step 4: Run tests and verify
- [x] Run `uv run pytest tests/test_module2.py` - all tests pass (live test skipped)
- [x] Run `uv run build_index.py` - ends with "Rules indexed: 12"
- [x] Run `uv run ask.py "What is my meal limit?" --as E012` - cites FIN-001
- [x] Run `uv run ask.py "What does rule FIN-099 say?" --as E012` - no citation for FIN-099
- [x] Run `uv run check.py` - all checks pass
- [x] Write test report with actual output

**Why this order:** We verify each function works through the full test suite rather than testing incrementally, since the functions are small and the tests are comprehensive.

## Technical Notes

**Regex matching:** `RULE_ID_PATTERN` has groups for ID and title. Use `match.start()` and `match.end()` to find character positions for text extraction.

**ChromaDB query structure:** The `collection.query()` returns a dict with keys `ids`, `distances`, `metadatas`, each containing a list (one per query). Since we query one question at a time, we access index 0: `ids[0]`, `distances[0]`, `metadatas[0]`.

**Score clamping:** While cosine distance should be in [0, 2], we clamp to [0, 1] after calculating 1 - distance to handle any edge cases or floating-point precision issues.

**Deduplication pattern:** Use a seen set while iterating: `seen = set(); result = []; for id in ids: if id not in seen: seen.add(id); result.append(id)`
