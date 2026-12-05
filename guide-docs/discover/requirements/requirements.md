# Requirements - Module 1: Gemini Client Call

## Goal
Implement `call_gemini(message_text, system_instruction)` in `gemini_client.py` to send user questions to Google's Gemini AI and return the answer with accurate token usage data. This enables FinnacleDesk to answer employee questions reliably while tracking the cost of each AI call.

## Functional Requirements

### FR1: AI Response Delivery
`call_gemini()` must send the user's message and system instruction to Gemini using the Google GenAI SDK and return the AI's answer text.

**Implementation:**
- Create a `genai.Client` with the API key from the environment variable `GEMINI_API_KEY`
- Call `client.models.generate_content()` with:
  - `model=MODEL_NAME` (the constant already defined in the module)
  - `contents=message_text` (the user's question)
  - `config=types.GenerateContentConfig(system_instruction=system_instruction)` (the desk's persona)
- Extract the answer from `response.text`, returning an empty string `""` if no text is present

**Test:** `test_it_returns_the_answer()` and `test_it_sends_the_question_and_the_instruction()` verify the answer is returned and parameters are sent correctly.

### FR2: Accurate Token Reporting
`call_gemini()` must return the exact token counts that Gemini reports in its response. These numbers determine the cost LangSmith records.

**Implementation:**
- Read three counts from `response.usage_metadata`:
  - `prompt_token_count` → returned as `input_tokens`
  - `candidates_token_count` → returned as `output_tokens`
  - `total_token_count` → returned as `total_tokens`
- Never estimate, calculate, or invent token counts; always use Gemini's numbers

**Test:** `test_it_returns_the_real_token_counts()` verifies the exact counts from the response are returned.

### FR3: Retry on Failure
If Gemini returns an error (network issue, overload, etc.), `call_gemini()` must retry the request automatically with exponential backoff, up to 3 attempts total.

**Implementation:**
- Use tenacity's `@retry` decorator on the internal call with:
  - `stop_after_attempt(3)` - maximum 3 attempts
  - `wait_exponential(multiplier=1, min=1, max=4)` - wait 1s, 2s, 4s between retries
- Wrap only the `generate_content()` call, not the whole function
- If all 3 attempts fail, raise `GeminiAPIError` with the message: "Failed to reach Gemini after 3 attempts"

**Test:** `test_a_failure_is_retried()` verifies a single failure triggers a retry, and `test_it_gives_up_after_three_attempts()` verifies 3 failures raise `GeminiAPIError`.

### FR4: Duration Tracking
`call_gemini()` must report how long the entire operation took, including all retry attempts and waits.

**Implementation:**
- Record start time before the call
- Record end time after getting the response (or after final retry fails)
- Return `duration` in seconds as a float

**Test:** `test_it_reports_how_long_the_call_took()` verifies duration is a non-negative number.

## Guardrails

### G1: API Key Security
The Gemini API key must never appear in logs, error messages, or any file except `.env`.

**Enforcement:**
- Read the key only via `os.getenv("GEMINI_API_KEY")`
- Do not log the key, the full message text, or the API response content
- The module's existing logger is configured; use it only for high-level events ("Calling Gemini", retry notifications)

**Test:** Manual check at Finish stage runs `git diff --cached --name-only | xargs grep -lsE "AIza[0-9A-Za-z_-]{30}|lsv2_[a-z]{2}_"` on staged files. This must find nothing.

### G2: LangSmith Integration Preserved
The existing `@traceable` decorator must remain unchanged so LangSmith automatically records each call's model, tokens, and cost.

**Enforcement:**
- Do not modify the `@traceable` line above `call_gemini()`
- Return the dict structure the decorator expects: `{"reply": str, "usage_metadata": dict, "duration": float}`

**Test:** Visual inspection confirms the `@traceable` line is unchanged. `uv run check.py` verifies LangSmith tracing is active.

### G3: No Changes to Given Files
Only `gemini_client.py` may be modified. The handler, server, CLI, tests, and UI must remain as given.

**Enforcement:**
- Modify only the body of `call_gemini()` in `gemini_client.py`
- Do not change imports, constants, or the `GeminiAPIError` class
- Do not modify `tests/test_module1.py` (it's locked)

**Test:** Visual inspection during code review. Git diff shows changes only in `gemini_client.py`.

## Success Criteria

The module is complete when:

1. **All unit tests pass:** `uv run pytest tests/test_module1.py` shows all tests passed (live test skipped without `RUN_LIVE=1`)
2. **CLI call works with real Gemini:** `uv run ask.py "What is FinnacleDesk?" --as E012` prints a JSON response with a reply and `usage` showing non-zero token counts
3. **All system checks pass:** `uv run check.py` prints PASS for every check

Each criterion will be verified with real command output, not estimates.
