# Requirements - Module 2: RAG over the Handbook

## Goal

Enable FinnacleDesk to answer Finance policy questions by searching the handbook and showing verifiable sources. The desk must find relevant rules, give them to Gemini as context, and show only the rules that the search actually found—never made-up rule IDs.

## Functional Requirements

### FR1: Parse handbook into searchable rules
**Requirement:** Split the handbook markdown into 12 separate rules, extracting each rule's ID, title and text.

**Detail:** Use the given `RULE_ID_PATTERN` regex (`### \*\*([A-Z]+-\d{3}) (.+?)\*\*`) to find rule headings. Each rule's text runs from the end of its heading line to the start of the next rule's heading (or end of file for the last rule).

**Test:** `test_the_handbook_splits_into_its_12_rules()` checks we get exactly 12 rules with valid IDs. `test_each_rule_has_its_id_title_and_text()` verifies FIN-001 has title "Meals", contains "2,500", and doesn't include FIN-003's text.

### FR2: Search by semantic similarity
**Requirement:** Given a question, return the TOP_K (5) most relevant handbook passages, ordered best-match first, each with a similarity score from 0 to 1.

**Detail:** Embed the question using `embed_question()` (Gemini with RETRIEVAL_QUERY task type), query the ChromaDB collection with cosine distance, and calculate score = max(0, min(1, 1 - distance)).

**Test:** `test_the_closest_rule_comes_first()` uses a fake embedder pointing at FIN-003 and verifies it ranks first with score > 0.99. `test_passages_are_best_first_with_all_their_fields()` checks descending score order, 0-1 range, and all required fields (rule_id, title, text, source, score).

### FR3: Filter citations to verified sources only
**Requirement:** Return only the rule IDs that (1) Gemini's reply mentions AND (2) the search actually found, in the order the reply first mentions them, deduplicated.

**Detail:** Use `RULE_ID` regex (`\b[A-Z]+-\d{3}\b`) to find all rule IDs in the reply text. Keep only those whose rule_id appears in the passages list. Preserve first-mention order and remove duplicates.

**Test:** `test_only_rule_ids_the_search_found_are_kept()` checks that if search found [FIN-001, FIN-003] but reply mentions "FIN-099 and FIN-001", only FIN-001 is returned. `test_a_made_up_rule_is_never_shown_as_a_source()` integrates with handler: when Gemini mentions FIN-099 but search only found FIN-001 and FIN-011, citations show only FIN-001.

## Guardrails

### G1: No hallucinated sources
**What must never happen:** A rule ID that the search didn't find (like FIN-099 when it doesn't exist) appears in the citations list.

**How code enforces it:** `found_rule_ids()` acts as a filter: it only returns IDs present in the `passages` list. The handler uses this filtered list to build citations, so made-up IDs are blocked.

**Test:** `test_a_made_up_rule_is_never_shown_as_a_source()` verifies FIN-099 is not in citations even though Gemini mentioned it.

### G2: Preserve rule boundaries
**What must never happen:** One rule's text includes the next rule's heading or content, causing retrieval of the wrong information.

**How code enforces it:** `split_into_rules()` stops each rule's text at the character position where the next heading starts (using regex match positions), ensuring clean boundaries.

**Test:** `test_each_rule_has_its_id_title_and_text()` checks FIN-001's text doesn't contain "FIN-003", proving boundaries are correct.

### G3: Scores reflect actual similarity
**What must never happen:** Scores outside [0, 1] range, or scores that don't reflect ChromaDB's distance (best match first).

**How code enforces it:** Calculate score = 1 - distance, then clamp with `max(0, min(1, score))`. Return passages in ChromaDB's result order (already sorted by distance).

**Test:** `test_passages_are_best_first_with_all_their_fields()` asserts `0.0 <= s <= 1.0` for all scores and that scores are in descending order.

## How Requirements Are Tested

| Requirement | Test | Pass Criteria |
|-------------|------|---------------|
| FR1 | `test_the_handbook_splits_into_its_12_rules()` | Exactly 12 rules, each with valid ID format |
| FR1 | `test_each_rule_has_its_id_title_and_text()` | FIN-001 title is "Meals", text contains "2,500", excludes "FIN-003" |
| FR2 | `test_the_closest_rule_comes_first()` | Fake query returns FIN-003 first with score > 0.99 |
| FR2 | `test_passages_are_best_first_with_all_their_fields()` | Scores descending, all in [0,1], has required fields, length ≤ TOP_K |
| FR3 | `test_only_rule_ids_the_search_found_are_kept()` | Returns ["FIN-001"] when search found [FIN-001, FIN-003] and reply says "FIN-099 and FIN-001" |
| FR3, G1 | `test_a_made_up_rule_is_never_shown_as_a_source()` | Citations list excludes FIN-099 even though reply mentions it |
| G2 | `test_each_rule_has_its_id_title_and_text()` | FIN-001 text stops before FIN-003 |
| G3 | `test_passages_are_best_first_with_all_their_fields()` | Scores in [0,1] and descending order |
| Integration | `uv run build_index.py` | Ends with "Rules indexed: 12" |
| Integration | `uv run ask.py "What is my meal limit?" --as E012` | Cites FIN-001; citations list only contains rules reply mentions |
| Integration | `uv run check.py` | All checks PASS |
