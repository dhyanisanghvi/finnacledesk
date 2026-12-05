# Execution Plan - Module 1

## Overview
Fill the body of `call_gemini(message_text, system_instruction)` in `gemini_client.py` to call Google's Gemini API with retry logic and return accurate token counts.

## Files to Modify

### 1. `gemini_client.py`
**Changes:**
- Replace the `raise NotImplementedError(...)` line in `call_gemini()` with working implementation
- Add a helper function decorated with `@retry` to handle the API call with exponential backoff
- Extract response text and token counts from Gemini's response
- Track total duration including retries
- Catch all exceptions after 3 failed attempts and raise `GeminiAPIError`

**Lines affected:** Approximately lines 42-44 (the function body), adding ~30 lines of implementation

**What stays unchanged:**
- All imports (already correct)
- `MODEL_NAME` constant
- `GeminiAPIError` class definition  
- `@traceable` decorator line above `call_gemini()`
- Function signature

## Tests to Write

No new test files needed. The existing `tests/test_module1.py` is locked and contains all required tests:
- `test_it_returns_the_answer()` - verifies reply text extraction
- `test_it_returns_the_real_token_counts()` - verifies token count accuracy
- `test_it_sends_the_question_and_the_instruction()` - verifies correct API parameters
- `test_it_reports_how_long_the_call_took()` - verifies duration tracking
- `test_a_failure_is_retried()` - verifies retry behavior
- `test_it_gives_up_after_three_attempts()` - verifies max retry limit
- `test_live_gemini_answers()` - manual test with real API (skipped by default)

All tests will pass once implementation is complete.

## Tests to Run

After implementation:
1. `uv run pytest tests/test_module1.py` - all tests pass (live test skipped)
2. `uv run ask.py "What is FinnacleDesk?" --as E012` - real Gemini call with token counts
3. `uv run check.py` - all 7 checks pass

## What We Will Not Do

- **No changes to given files:** `handler.py`, `main.py`, `ask.py`, `check.py`, `ui/` directory, or `tests/test_module1.py` remain untouched
- **No new dependencies:** All required libraries (`google-genai`, `tenacity`, `langsmith`, `python-dotenv`) are already in `pyproject.toml`
- **No LangSmith setup:** Tracing is already configured via the `@traceable` decorator and environment variables
- **No conversation history:** Module 1 handles single messages only; history support comes in Module 3
- **No image handling:** Module 1 is text-only; `handler.py` already rejects images
- **No logging configuration:** Logger is already set up at module level
- **No error handling in handler:** `handler.py` already catches `GeminiAPIError` and shows a friendly message

## Implementation Strategy

The implementation will:
1. Create an inner function `_call_with_retry()` decorated with `@retry(stop=stop_after_attempt(3), wait=wait_exponential(multiplier=1, min=1, max=4))`
2. Inside the retry function: instantiate `genai.Client`, call `generate_content()`, return the response
3. In the main function body: record start time, call `_call_with_retry()`, extract data, record end time
4. Use try-except to catch final retry failure and raise `GeminiAPIError` with the message "Failed to reach Gemini after 3 attempts"
5. Return dict with keys: `reply`, `usage_metadata` (dict with `input_tokens`, `output_tokens`, `total_tokens`), and `duration`

This keeps the retry logic isolated and ensures accurate duration tracking across all attempts.
