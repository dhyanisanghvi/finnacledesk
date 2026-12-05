# Test Report - Module 1

## Unit Tests: `uv run pytest tests/test_module1.py`

**Result:** ✅ All tests passed

```
......s                                                                  [100%]
6 passed, 1 skipped in 4.91s
```

**Tests passed:**
- `test_it_returns_the_answer` - Verifies reply text is extracted correctly
- `test_it_returns_the_real_token_counts` - Verifies exact token counts (input: 12, output: 5, total: 17) match the response
- `test_it_sends_the_question_and_the_instruction` - Verifies correct model, contents, and system instruction are sent
- `test_it_reports_how_long_the_call_took` - Verifies duration is a non-negative number
- `test_a_failure_is_retried` - Verifies a single failure triggers retry and succeeds on second attempt
- `test_it_gives_up_after_three_attempts` - Verifies 3 failures raise GeminiAPIError and only 3 attempts are made

**Skipped:**
- `test_live_gemini_answers` - Requires `RUN_LIVE=1` environment variable

## CLI Test: `uv run ask.py "What is FinnacleDesk?" --as E012`

**Result:** ✅ Success with retry demonstration

The API call encountered rate limiting (429 errors) on the first two attempts, demonstrating the retry mechanism working correctly with exponential backoff:
- Attempt 1: Failed at ~1.9s with 429
- Attempt 2: Failed at ~3.1s with 429 (1 second wait)
- Attempt 3: Succeeded at ~6.3s (2 second wait)

**Output:**
```json
{
  "reply": "I am FinnacleDesk, the FinWorks employee service desk assistant. I'm here to help you with HR, IT, and internal support inquiries. How can I assist you today?",
  "steps": [
    {
      "kind": "ai",
      "title": "Asked Gemini",
      "seconds": 4.83,
      "tokens": 82
    }
  ],
  "usage": {
    "ai_calls": 1,
    "input_tokens": 44,
    "output_tokens": 38,
    "total_tokens": 82,
    "seconds": 4.83
  }
}
```

**Verification:**
- ✅ Reply text is present and coherent
- ✅ Token counts are real, non-zero numbers: 44 input + 38 output = 82 total
- ✅ Duration of 4.83s includes all retry attempts
- ✅ Retry mechanism worked: 2 failures, then success on attempt 3

## System Checks: `uv run check.py`

**Result:** ✅ All 7 checks passed

```
============================================================
FinnacleDesk Module 1 - Setup Verification
============================================================
PASS: All .env settings have values
PASS: GET / returns the chat page
PASS: GET /api/employees returns staff list
PASS: POST /api/chat returns reply, steps, usage
PASS: Gemini answers test question
PASS: LangSmith tracing is configured
PASS: handle() returns a reply
============================================================
Results: 7/7 checks passed
✓ All checks passed! FinnacleDesk is ready to use.
```

**All checks verified:**
1. Environment variables are configured (GEMINI_API_KEY, LANGSMITH_API_KEY, etc.)
2. Chat page loads successfully
3. Employee API endpoint works
4. Chat API endpoint returns complete response with usage data
5. Gemini API responds to test questions
6. LangSmith tracing is active
7. Handler function processes messages correctly

## Implementation Summary

The `call_gemini()` function was implemented with:
- **Retry logic:** Inner `_call_with_retry()` function decorated with `@retry(stop=stop_after_attempt(3), wait=wait_exponential(multiplier=1, min=1, max=4))`
- **Duration tracking:** Total time measured from start to end, including all retry attempts
- **Data extraction:** Reply text via `getattr(response, 'text', '')` and token counts from `response.usage_metadata`
- **Error handling:** Any exception after 3 attempts raises `GeminiAPIError("Failed to reach Gemini after 3 attempts")`
- **Return structure:** Dict with `reply`, `usage_metadata` (input/output/total tokens), and `duration`

The implementation passes all tests and successfully demonstrates retry behavior under real-world conditions (API rate limiting).
