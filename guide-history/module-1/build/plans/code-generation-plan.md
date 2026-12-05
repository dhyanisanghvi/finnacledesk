# Code Generation Plan - Module 1

## Implementation Steps

### Step 1: Create the retry-wrapped API call helper
- [x] Define inner function `_call_with_retry()` inside `call_gemini()`
- [x] Apply `@retry` decorator with `stop=stop_after_attempt(3)` and `wait=wait_exponential(multiplier=1, min=1, max=4)`
- [x] Inside helper: instantiate `genai.Client(api_key=os.getenv("GEMINI_API_KEY"))`
- [x] Call `client.models.generate_content()` with:
  - `model=MODEL_NAME`
  - `contents=message_text`
  - `config=types.GenerateContentConfig(system_instruction=system_instruction)`
- [x] Return the response object

**Why a helper function:** This isolates the retry logic to only the network call. Duration tracking and data extraction happen outside the retry loop, so they don't get repeated unnecessarily.

### Step 2: Implement duration tracking
- [x] Record start time using `time.time()` before calling `_call_with_retry()`
- [x] Store the response from `_call_with_retry()`
- [x] Record end time using `time.time()` after the call succeeds
- [x] Calculate `duration = end_time - start_time`

**Why track outside the helper:** Duration should include all retry attempts and waits, giving an accurate picture of how long the user waited.

### Step 3: Extract response data
- [x] Extract reply text: `response.text` or empty string `""` if not present (use `getattr(response, 'text', '')`)
- [x] Extract token counts from `response.usage_metadata`:
  - `input_tokens = response.usage_metadata.prompt_token_count`
  - `output_tokens = response.usage_metadata.candidates_token_count`
  - `total_tokens = response.usage_metadata.total_token_count`
- [x] Build `usage_metadata` dict with the three token counts

**Why use getattr for text:** Protects against missing text attribute, returning empty string as specified in requirements.

### Step 4: Handle retry exhaustion
- [x] Wrap the call to `_call_with_retry()` in try-except
- [x] Catch any exception (tenacity raises the last exception after all retries fail)
- [x] Log the failure at ERROR level (without exposing the key or message content)
- [x] Raise `GeminiAPIError("Failed to reach Gemini after 3 attempts")`

**Why catch all exceptions:** Network issues, API errors, and timeouts can manifest as different exception types. Any failure should trigger the same user-friendly error.

### Step 5: Return the result
- [x] Return dict with three keys:
  - `"reply": str` - the answer text
  - `"usage_metadata": dict` - with `input_tokens`, `output_tokens`, `total_tokens`
  - `"duration": float` - total seconds including retries

**Why this structure:** The `@traceable` decorator expects this exact structure to send token counts to LangSmith, and `handler.py` expects these fields to build the response.

## Verification After Implementation

- [x] Run `uv run pytest tests/test_module1.py` - expect all 6 tests to pass (live test skipped)
- [x] Run `uv run ask.py "What is FinnacleDesk?" --as E012` - expect JSON with reply and token counts
- [x] Run `uv run check.py` - expect 7 PASS lines

## Code Structure Preview

```python
def call_gemini(message_text: str, system_instruction: str) -> dict:
    """Ask Gemini one question and return its answer with the real token counts."""
    
    @retry(stop=stop_after_attempt(3), wait=wait_exponential(multiplier=1, min=1, max=4))
    def _call_with_retry():
        # Create client and call Gemini
        client = genai.Client(api_key=os.getenv("GEMINI_API_KEY"))
        return client.models.generate_content(
            model=MODEL_NAME,
            contents=message_text,
            config=types.GenerateContentConfig(system_instruction=system_instruction)
        )
    
    start_time = time.time()
    
    try:
        # Make the call with automatic retries
        response = _call_with_retry()
        
        # Extract data
        reply = getattr(response, 'text', '')
        usage = response.usage_metadata
        
        # Calculate duration
        duration = time.time() - start_time
        
        # Return structured result
        return {
            "reply": reply,
            "usage_metadata": {
                "input_tokens": usage.prompt_token_count,
                "output_tokens": usage.candidates_token_count,
                "total_tokens": usage.total_token_count
            },
            "duration": duration
        }
    
    except Exception as e:
        logger.error("Gemini call failed after 3 attempts")
        raise GeminiAPIError("Failed to reach Gemini after 3 attempts")
```
