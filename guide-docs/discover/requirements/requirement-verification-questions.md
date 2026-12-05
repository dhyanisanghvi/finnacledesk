# Requirement Verification Questions - Module 2

## Question 1: Rule text boundaries
When splitting the handbook into rules, where should each rule's text end?

A. At the next rule's heading (the line that starts with `###`)  
B. At the next rule's heading, including that heading line  
C. At the end of the file or section  
D. Other (please describe)

**Recommended:** A  
**Reason:** The task says "A rule's text runs from the end of its heading to the start of the next heading, so no rule swallows the next one."

[Answer]:A

---

## Question 2: Score calculation from ChromaDB distance
ChromaDB returns a cosine distance. How should we convert this to a score between 0 and 1?

A. score = 1 - distance, clamped between 0 and 1  
B. score = distance (use it directly)  
C. score = 1 / (1 + distance)  
D. Other (please describe)

**Recommended:** A  
**Reason:** The task explicitly states "The score is 1 minus the cosine distance that Chroma returns, kept between 0 and 1."

[Answer]:A

---

## Question 3: Order of rule IDs in found_rule_ids()
When the reply mentions multiple rule IDs that the search found, in what order should they be returned?

A. In the order they first appear in the reply text  
B. In descending order by search score (best match first)  
C. In alphabetical order by rule ID  
D. Other (please describe)

**Recommended:** A  
**Reason:** The task says "in the order the reply first names them"—this preserves the narrative flow of Gemini's answer.

[Answer]:A

---

## Question 4: Handling rule IDs mentioned multiple times
If the reply mentions the same rule ID multiple times (e.g., "FIN-001... see also FIN-003... FIN-001 again"), should we include it multiple times in the result?

A. Include each rule ID only once (deduplicate)  
B. Include it every time it appears  
C. Count occurrences and sort by frequency  
D. Other (please describe)

**Recommended:** A  
**Reason:** The function returns a list of "the rule IDs," implying a set. Citations typically show each source once, and the handler uses these to build a citations list.

[Answer]:A

---

## Question 5: What if ChromaDB returns fewer than TOP_K results?
If the handbook index has only 12 rules but TOP_K is 5, and the query returns fewer results, what should search() return?

A. Return all results ChromaDB provides, even if fewer than TOP_K  
B. Pad with empty results to reach TOP_K  
C. Raise an error  
D. Other (please describe)

**Recommended:** A  
**Reason:** The test says `assert len(passages) <= handbook_search.TOP_K`, allowing for fewer results. This is normal behavior when the collection is small.

[Answer]:A

---

## Assumptions

1. **Rule ID pattern:** The handbook uses headings like `### **FIN-001 Meals**` with the rule ID and title in bold markers. The given `RULE_ID_PATTERN` already matches this format, so we'll use `re.finditer()` to find all matches.

2. **Full content format:** Each rule's `full_content` field (what gets embedded) should be `"{rule_id} {title}\n\n{text}"` as shown in the docstring.

3. **Metadata preservation:** When searching, we'll return all metadata fields ChromaDB stored (rule_id, title, text, source) plus the calculated score.

4. **Case sensitivity:** Rule IDs like FIN-001 are uppercase and hyphenated. The regex `\b[A-Z]+-\d{3}\b` in `handbook_search.py` will find them in the reply text.

5. **No partial matches:** A rule ID must match the full pattern (e.g., "FIN-01" or "FIN-0001" won't match, only "FIN-001").

6. **Empty reply handling:** If the reply mentions no rule IDs, `found_rule_ids()` returns an empty list.
