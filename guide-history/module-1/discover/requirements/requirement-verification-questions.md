# Requirement Verification Questions - Module 1

## Question 1: Response Text Handling
When Gemini's response has no text (empty or missing), what should `call_gemini()` return?

- **A) Return empty string "" in the reply field** (Recommended)
- B) Return None in the reply field
- C) Raise GeminiAPIError
- D) Other (please describe)

**Why A is recommended:** The docstring says `reply: the answer's text ("" if there is none)`, and the handler expects a string it can display. An empty string is safe and consistent.

[Answer]: A

---

## Question 2: Retry Scope
Should the retry logic wrap just the `generate_content()` call, or the entire function including token extraction?

- **A) Wrap only the generate_content() call** (Recommended)
- B) Wrap the entire function body
- C) Other (please describe)

**Why A is recommended:** Token extraction shouldn't fail if the response is valid. Only the network call needs retry. This keeps timing accurate (retries add to duration, but post-processing doesn't retry unnecessarily).

[Answer]: A

---

## Question 3: Error Message Content
When all 3 retry attempts fail, what message should `GeminiAPIError` contain?

- A) The original exception's message
- **B) A generic message like "Gemini unavailable after 3 attempts"** (Recommended)
- C) A detailed technical message with all retry errors
- D) Other (please describe)

**Why B is recommended:** The handler converts this to a user-friendly message, and the prompt says "raise GeminiAPIError with a short message." A simple, consistent message is enough.

[Answer]: D. A short message such as 'Failed to reach Gemini after 3 attempts'; handler.py turns it into the friendly reply. Nothing logs the key or the settings.

---

## Question 4: Duration Measurement
Should `duration` include only the successful call's time, or the total time including all retries?

- A) Only the successful call
- **B) Total time including all retries and waits** (Recommended)
- C) Other (please describe)

**Why B is recommended:** The docstring says "the seconds the call took, including any retries." This gives the desk an accurate picture of how long the user waited.

[Answer]: B

---

## Question 5: Tenacity Configuration
The prompt specifies `wait_exponential(multiplier=1, min=1, max=4)`. Should any other tenacity settings be used?

- **A) Use only stop_after_attempt(3) and the given wait_exponential** (Recommended)
- B) Add reraise=True explicitly
- C) Add other settings (specify)
- D) Other (please describe)

**Why A is recommended:** The prompt gives the exact retry strategy. `tenacity.retry` raises the last exception by default, so `reraise=True` is redundant. Keeping it simple matches the module's scope.

[Answer]: A

---

## Question 6: Client Instantiation
Should the `genai.Client` be created once and reused, or created fresh for each call?

- A) Create once as a module-level variable
- **B) Create fresh inside call_gemini() for each call** (Recommended)
- C) Other (please describe)

**Why B is recommended:** The prompt shows the call pattern inline: `genai.Client(api_key=...).models.generate_content(...)`. Creating it per-call keeps the function self-contained and avoids shared state between requests.

[Answer]: B

---

## Assumptions

1. **The response object structure**: I assume `response.text` holds the answer text and `response.usage_metadata` has attributes `prompt_token_count`, `candidates_token_count`, and `total_token_count`, as shown in the test file's `FakeClient`.

2. **Exception handling**: I assume any exception during `generate_content()` should trigger a retry, not just specific exception types. The tests show `RuntimeError` being retried.

3. **LangSmith integration**: The `@traceable` decorator automatically reads `usage_metadata` from the returned dict. I won't add extra LangSmith calls.

4. **Logger usage**: The logger is already configured in the module. I'll add minimal INFO-level logging (e.g., "Calling Gemini", "Retry X/3") for debugging, but won't log the API key or full message content.

5. **Response validation**: I assume if `generate_content()` returns without raising an exception, the response is valid enough to extract tokens from, even if `text` is empty.
