# Gemini: the compatible endpoint against the native API — findings

> Research notes for [#41](https://github.com/dworznik/booksmart/issues/41):
> booksmart reaches Gemini only through Google's OpenAI-compatible endpoint
> (`GEMINI_BASE_URL`, `packages/core/src/booksmart_core/llm.py`) with the `openai`
> SDK. This records what that route hides, changes or gets wrong compared with
> Google's native endpoints and SDK, for the two calls booksmart makes: a
> non-streaming text completion with an optional system prompt, and batched text
> embeddings. **Findings only** — whether to stay or move is another ticket's
> decision; §5 lays out what each choice buys.
>
> **Frozen** (2027-01-01), gathered against commit `1bec288` (`openai` locked at
> 2.44.0). Every "observed" below is a live call made on that date with one paid
> API key against `generativelanguage.googleapis.com/v1beta`; vendor pages were
> read the same day. Gemini's roster and docs churn quickly, so treat all of it
> as refreshable and read `llm.py` for what the code enforces (see
> [`docs/agents/domain.md`](../agents/domain.md#living-docs-vs-frozen-docs)).

Terms: **compat** is `…/v1beta/openai/chat/completions` and `…/v1beta/openai/embeddings`
(Bearer auth). **Native** is `…/v1beta/models/<model>:generateContent`,
`:embedContent` and `:batchEmbedContents` (`x-goog-api-key`). **Provider**,
**Limit** and **Preference** are used as `CONTEXT.md` defines them.

## 1. Summary

- **Completions lose nothing they cannot get back, but booksmart records the
  wrong number.** Compat's `usage.completion_tokens` excludes thinking tokens;
  they appear only inside `total_tokens`. Native reports them as
  `thoughtsTokenCount`. The vendor bills thinking as output, so the
  `output_tokens` a Gemini `LLMResponse` carries undercounts — 2 recorded
  against 147 billed in one probe (§3.1).
- **Thinking control is fully reachable through compat.** `reasoning_effort`
  maps onto native thinking levels, and a native `thinking_config` (level or
  budget) is accepted through a documented `extra_body.google` passthrough.
  Nothing here requires the native route (§3.2).
- **Embeddings are where compat is genuinely narrower.** It cannot send a task
  type at all. For `gemini-embedding-001` — the default embedding model — that
  means every text is embedded as a *query*: the native default and
  `RETRIEVAL_QUERY` produced identical vectors, while `RETRIEVAL_DOCUMENT`
  produced a different one (cosine 0.84 to it). Compat offers no way to ask for
  the document form (§3.3).
- **`gemini-embedding-2` needs nothing compat lacks.** Its task instructions are
  text prefixes, which pass through compat unchanged and give vectors identical
  to native. It does not *reject* `taskType` natively, as the docs imply — it
  accepts and silently ignores it (§3.3).
- **Embedding usage is missing on compat for both models, and missing natively
  for `gemini-embedding-001` too.** Only `gemini-embedding-2` on the native route
  reports `usageMetadata`. A move buys token counts for one model, not both
  (§3.1).
- **The batch Limit is the same on both routes: 100 inputs.** 101 and 250 fail
  identically, with the native backend's own message. No per-request token
  Limit was found up to 180,000 tokens. Over-long inputs are **silently
  truncated** on both routes (§3.4).
- **Structured output is at parity**, and booksmart uses neither form (§3.6).
- **Compat errors are not OpenAI-shaped.** Chat errors arrive as a JSON *array*
  wrapping Google's error object, so the `openai` SDK's `e.code`/`e.type` are
  `None`; an invalid key is a 400, not a 401 (§3.7).
- **The native Python SDK has a trap of its own.** `google-genai` 3.12.0, given
  a plain list of strings for `gemini-embedding-2`, returns **one** aggregated
  vector for the whole list, and its `models.*` calls do **not retry by
  default** although a vendor page says they do (§3.5, §3.8).
- **Vendor status:** compat is "still in beta"; `generateContent` "remains fully
  supported" but is no longer the recommended interface; the Interactions API is
  GA and recommended "for all new projects" — and it has no embeddings (§3.9).
- **A native dependency** means `google-genai` (Apache-2.0) plus 11 packages not
  in today's lockfile, about 35 MB installed (§4).

## 2. Side by side

| Capability | Compat (`/v1beta/openai/`) | Native (`/v1beta/models/…`) |
| --- | --- | --- |
| Completion usage | `prompt_tokens`, `completion_tokens` (visible text only), `total_tokens` (includes thinking). No `completion_tokens_details`. | `promptTokenCount`, `candidatesTokenCount`, `thoughtsTokenCount`, `totalTokenCount`, per-modality details, `serviceTier`. |
| Embedding usage | None, either model. | `usageMetadata.promptTokenCount` for `gemini-embedding-2` only; none for `gemini-embedding-001`. `:countTokens` works for both. |
| Thinking control | `reasoning_effort` (`none`/`minimal`/`low`/`medium`/`high`), **or** `extra_body.google.thinking_config` with `thinking_level` or `thinking_budget`. Not both. | `generationConfig.thinkingConfig` with `thinkingLevel` **or** `thinkingBudget`. Not both. |
| Thought summaries | `include_thoughts` works but splices `<thought>…</thought>` into `message.content`. | Separate parts flagged `thought: true`. |
| Embedding task type | Cannot be sent. `gemini-embedding-001` gets the default, which equals `RETRIEVAL_QUERY`. | `taskType` (and `title`) honoured by `gemini-embedding-001`; accepted and ignored by `gemini-embedding-2`. |
| Embedding prefixes (`gemini-embedding-2`) | Pass through as plain text; vectors identical to native. | Same. |
| One vector per input | Yes, both models. First item omits `index`. | `:batchEmbedContents`: yes, both models. `:embedContent`: one vector per call (multiple parts aggregate). |
| Embedding batch Limit | 100 inputs; 101 → 400. | 100 requests; 101 → 400 (same message). |
| Per-request token Limit | None found up to 180,000 tokens. | Same. |
| Per-input token Limit | 2,048 / 8,192; excess silently truncated. | Same; no `autoTruncate` switch. |
| Output dimensionality | `dimensions` works, both models. | `outputDimensionality`, same vectors. |
| Structured output | `response_format` `json_object` and `json_schema`. | `responseMimeType` with `responseJsonSchema` or `responseSchema`. |
| Error body | Chat: `[{"error": {code, message, status}}]` (array). Embeddings: `{"error": {...}}`. | `{"error": {code, message, status, details}}`. |
| Model actually served | `model` echoes the requested id. | `modelVersion` names the model that answered. |
| Unknown request fields | Rejected with 400 (`seed`, `logprobs`, `store`, `n>1`). | n/a |
| Vendor status | "still in beta". | `generateContent` "remains fully supported"; not the recommended interface. |

## 3. Evidence

Model used for completions unless stated: `gemini-3.5-flash`, the current
`DEFAULT_MODELS["gemini"]`.

### 3.1 Usage reporting

**Completions.** Same prompt, one system prompt, highest thinking setting on
each route:

| Route | Prompt | Visible output | Thinking | Total |
| --- | --- | --- | --- | --- |
| compat, `reasoning_effort: "high"` | `prompt_tokens` 39 | `completion_tokens` 2 | not reported | `total_tokens` 186 |
| native, `thinkingLevel: "high"` | `promptTokenCount` 38 | `candidatesTokenCount` 2 | `thoughtsTokenCount` 184 | `totalTokenCount` 224 |

With no thinking setting at all the two routes agreed exactly on a second
prompt: compat `{prompt 34, completion 2, total 317}`, native
`{prompt 34, candidates 2, thoughts 281, total 317}`. So on compat the thinking
count is `total_tokens − prompt_tokens − completion_tokens`, and nothing else
carries it: parsed by `openai` 2.44.0, `usage.completion_tokens_details` and
`usage.prompt_tokens_details` are both `None`.

`OpenAIProvider.complete` stores `usage.completion_tokens` as `output_tokens`
and never reads `total_tokens`, so a Gemini `LLMResponse` omits thinking. The
vendor bills it: "When thinking is turned on, response pricing is the sum of
output tokens and thinking tokens"
([thinking](https://aistudio.google.com/docs/thinking)).

The compat prompt count was one token higher than native when a system prompt
was present (39 against 38) and equal without one. Not investigated further.

**Embeddings.**

| Route | `gemini-embedding-001` | `gemini-embedding-2` |
| --- | --- | --- |
| compat `/embeddings` | no `usage` | no `usage` |
| native `:batchEmbedContents` | no `usageMetadata` | `usageMetadata.promptTokenCount` (6 for three short texts; 490 for 100) |
| native `:embedContent` | no `usageMetadata` | `usageMetadata.promptTokenCount` |

Native `:countTokens` answered for both embedding models, so a count for
`gemini-embedding-001` costs a second request per batch on either route. The
native count for `gemini-embedding-2` is of the text as sent, not as embedded:
a 10,000-token input against an 8,192-token limit reported 10,000.

Compat also omits `index` on the first item (`[None, 1, 2]` as the SDK parses
it); items 1 onward carried correct indices across a 100-item batch. This is
what `OpenAIEmbeddingProvider.embed` already works around.

### 3.2 Thinking control

Vendor statement ([openai](https://aistudio.google.com/docs/openai)):
`reasoning_effort` maps to `thinking_level` on Gemini 3 and later and to
`thinking_budget` on 2.5 models, and "`reasoning_effort` and
`thinking_level`/`thinking_budget` overlap functionality, so they can't be used
at the same time."

Observed on compat:

| Request body | Result |
| --- | --- |
| `reasoning_effort: "none"` | 200; `total_tokens` 36 = prompt 34 + completion 2, so no thinking |
| `reasoning_effort: "xhigh"` | 400 "Thinking level XHIGH is not supported for this model." |
| `extra_body: {google: {thinking_config: {thinking_level: "low"}}}` | 200; thinking reduced |
| `extra_body: {google: {thinking_config: {thinking_budget: 512}}}` | 200; `total_tokens` 177 |
| `extra_body: {google: {thinking_config: {thinking_budget: 0}}}` | 200; `total_tokens` 36, no thinking |
| `reasoning_effort` together with `thinking_config` | 400 "Expected one of either `reasoning_effort` or custom `thinking_config`; found both." |
| top-level `google: {...}` or top-level `thinking_config` | 400 "Unknown name … Cannot find field." |

The passthrough key is a literal top-level JSON field named `extra_body`. From
the `openai` Python SDK that is
`extra_body={"extra_body": {"google": {"thinking_config": {...}}}}`, because the
SDK's own `extra_body` argument merges its contents into the top level.
Confirmed with `openai` 2.44.0.

Observed on native: `thinkingLevel` `minimal`/`low`/`medium`/`high` gave 0 / 82 /
246 / 290 thinking tokens on one prompt; `thinkingBudget: 0` gave none and
`512` gave 200; sending both returned 400 "You can only set only one of thinking
budget and thinking level."

Two things worth knowing:

- `include_thoughts: true` through compat returns the summary **inside**
  `message.content` as `<thought>…</thought>` ahead of the answer. Native
  returns it as a separate part with `thought: true`. A Stage that parses the
  completion as JSON would break on the compat form.
- The compat page says thinking "cannot be turned off" on Gemini 3 models, yet
  `none` and `thinking_budget: 0` both produced zero thinking tokens on
  `gemini-3.5-flash`. On `gemini-3.8-flash`, `none` failed with "Thinking level
  MINIMAL is not supported for this model" — compat translates `none` to
  `minimal`, and the set a model accepts remains a per-model Limit.

### 3.3 Embedding task types and prefixes

Vendor statement ([embeddings](https://aistudio.google.com/docs/embeddings)):
`gemini-embedding-001` takes a `task_type`; "You cannot use the `task_type`
field for the `gemini-embedding-2` model", which instead expects the task in
the text: `task: search result | query: {content}` for a search query and
`title: {title} | text: {content}` (or `title: none`) for a document. The compat
page shows only `model` and `input` for embeddings.

Observed, one text embedded five ways natively and once through compat
(cosine similarity; all vectors unit length):

| Model | default vs `RETRIEVAL_QUERY` | default vs `RETRIEVAL_DOCUMENT` | default vs `SEMANTIC_SIMILARITY` | compat vs native default |
| --- | --- | --- | --- | --- |
| `gemini-embedding-001` | 1.0 | 0.840 | 0.810 | 1.0 |
| `gemini-embedding-2` | 1.0 | 1.0 | 1.0 | 1.0 |

- For `gemini-embedding-001`, omitting the task type is the same as asking for
  `RETRIEVAL_QUERY` (identical on both texts tried), and compat always omits it.
- For `gemini-embedding-2`, `taskType` and `title` are accepted with HTTP 200
  and change nothing. Only an unknown enum value is rejected (400 "Invalid
  value at 'requests[4].task_type'"). "Cannot use" means "has no effect".
- Compat refuses every spelling of a task type: top-level `task_type` → 400
  "Unknown name \"task_type\""; `extra_body.google.task_type` → 400 "Unknown
  name \"extra_body\"". The `extra_body` passthrough exists on chat completions
  only.
- The `gemini-embedding-2` prefixes sent through compat gave vectors identical
  to the same strings sent natively (cosine 1.0 for both the query and the
  document form).

A list of inputs returned one vector per input on compat for both models, and
on native `:batchEmbedContents` for both models. Native `:embedContent` takes
one `content`; three parts in it returned one vector, on both models.

### 3.4 Embedding batch and token Limits

| Inputs per request | compat, either model | native `:batchEmbedContents`, either model |
| --- | --- | --- |
| 100 | 200, 100 vectors | 200, 100 vectors |
| 101 | 400 | 400 |
| 250 | 400 | 400 |

Both routes answer with the same text — "BatchEmbedContentsRequest.requests: at
most 100 requests can be in one batch" — so compat is a translation onto
`:batchEmbedContents` and inherits its Limit. This matches `max_batch=100` in
`_GEMINI_EMBEDDING_LIMITS`. The vendor embeddings page states no batch size.

Per-request tokens: 12, 20 and 100 inputs of 1,800 tokens each (up to 180,000
tokens in one request) all returned 200 on both routes for
`gemini-embedding-001`. No per-request token Limit was found; none is
documented. `max_batch_tokens` being unset for Gemini is consistent with this.

Per-input tokens: the Models API reports `inputTokenLimit` 2,048 for
`gemini-embedding-001` and 8,192 for `gemini-embedding-2`. Inputs of 3,000 and
10,000 tokens returned 200 on both routes, and the vector equalled (cosine 1.0)
that of the same text cut at the limit. Truncation is silent, and the native
API rejects `autoTruncate` as an unknown field, so neither route can turn it
into an error.

Output dimensionality: compat `dimensions: 256` and native
`outputDimensionality: 256` returned the same 256-value vectors. For
`gemini-embedding-001` the result is not unit length (norm 0.37); for
`gemini-embedding-2` it is renormalised (norm 1.0). Both match the vendor page.
Compat also honoured `encoding_format: "base64"`, which the `openai` SDK
requests by default.

### 3.5 The native SDK's embedding call

`google-genai` 3.12.0, `client.models.embed_content(model=…, contents=[a, b, c])`
with three strings, observed:

| Model | `contents` as `list[str]` | `contents` as three `Content` objects |
| --- | --- | --- |
| `gemini-embedding-001` | 3 vectors | 3 vectors |
| `gemini-embedding-2` | **1 vector** | 3 vectors |

The SDK treats any `gemini` embedding model other than `gemini-embedding-001`
as multimodal and folds consecutive strings into one `Content`
(`t_is_multimodal_embedding_model` and `t_contents` in `_transformers.py`). The
vendor page documents it: "Gemini Embedding 2 produces a single aggregated
embedding for multiple inputs." Compat has no such trap — it returned one vector
per input for both models.

### 3.6 Structured output

| Route | Request | Result |
| --- | --- | --- |
| compat | `response_format: {type: "json_object"}` | 200, bare JSON, no fences |
| compat | `response_format: {type: "json_schema", json_schema: {strict: true, schema}}` | 200, conforms to schema |
| compat | same with an invalid schema type | 400 "unrecognized type 'objekt' at top-level" |
| native | `responseMimeType: "application/json"` | 200, bare JSON |
| native | plus `responseJsonSchema` (JSON Schema) | 200, conforms |
| native | plus `responseSchema` (OpenAPI subset) | 200, conforms |

The compat page lists structured output as supported, via the SDK's `parse`
helper. No difference was found for the shapes tried. booksmart uses neither:
`extraction.py` and `summaries.py` ask for JSON in the prompt, then apply
`strip_fences` and `json.loads`.

Truncation is reported on both: `finish_reason: "length"` on compat,
`finishReason: "MAX_TOKENS"` on native.

### 3.7 Errors, and what the `openai` SDK does with them

Observed shapes:

| Case | compat | native |
| --- | --- | --- |
| bad thinking level | 400, body `[{"error": {...}}]` | 400, `{"error": {...}}` |
| unknown model | 404, array-wrapped; message names API version `v1main` | 404, object; `v1beta` |
| retired model | 404, array-wrapped | 404, object, same message |
| invalid API key | **400** `INVALID_ARGUMENT` "Please pass a valid API key" | **400** `INVALID_ARGUMENT`, with `details[].reason: "API_KEY_INVALID"` |
| 101 embedding inputs | 400, plain object | 400, plain object |

Consequences in `openai` 2.44.0 (read from `_client.py` and `_base_client.py`,
and confirmed by raising each error):

- The SDK unwraps `body["error"]` only when the body is a mapping. Compat chat
  errors are a list, so `e.body` is the list and `e.code`, `e.type`, `e.param`
  are `None`; the text survives only inside `str(e)`. Compat embedding errors
  are a mapping and unwrap normally. Neither carries OpenAI's string codes.
- Exception classes follow the HTTP status, so an invalid key raises
  `BadRequestError`, never `AuthenticationError`.
- Retries: the SDK retries 408, 409, 429 and every status ≥ 500, plus
  connection errors. It waits for `retry-after-ms` or `retry-after` when the
  header is present and at most 60 s; otherwise 0.5 s doubling to a cap of 8 s,
  with jitter. None of the compat responses seen carried a `retry-after`
  header. With `CLIENT_MAX_RETRIES = 4` the whole backoff is about
  0.5 + 1 + 2 + 4 s.
- `OpenAIEmbeddingProvider` builds its client without `max_retries`, so
  embeddings get the SDK default of 2 retries, not the 4 that completions get.

**Not verified live:** no 429 or 503 could be provoked with a paid key without
a request burst, so the body and headers of a real Gemini rate-limit response
on either route were not observed. The vendor says only that exceeding a limit
"will trigger a rate limit error", that limits "are applied per project, not
per API key", and to "wait and retry with exponential backoff"
([rate-limits](https://aistudio.google.com/docs/rate-limits),
[troubleshooting](https://aistudio.google.com/docs/troubleshooting)); no page
read mentions a `Retry-After` header or says whether limits differ by route.

### 3.8 The `google-genai` SDK's retry behaviour

Read from the 3.12.0 wheel (`_api_client.py`, `types.py`) and checked on a live
client:

- `Client()` has `http_options.retry_options = None`, and `retry_args(None)`
  returns `stop_after_attempt(1)`: **`client.models.*` calls do not retry by
  default.** A 404 surfaced immediately as `errors.ClientError` (code 404,
  status `NOT_FOUND`).
- Passing `HttpRetryOptions()` turns retries on with defaults of 5 attempts,
  1 s initial delay doubling to a 60 s cap, jitter, on 408, 429, 500, 502, 503,
  504 and 529, via `tenacity`. There is no `Retry-After` handling in the code.
- This contradicts the vendor troubleshooting page, which says the official
  Python SDK retries transient errors up to four times by default. That is true
  only once retry options are supplied.
- `client.interactions` is a separate generated client with its own
  `DEFAULT_MAX_RETRIES = 2`.
- `http_options.timeout` is `None` by default; what the transport then applies
  was not checked. (`openai` defaults to 600 s, 5 s to connect.)
- Errors are `errors.APIError` with `ClientError` (4xx) and `ServerError` (5xx)
  subclasses carrying `code`, `status` and `message`.

### 3.9 Status of each route, and the Interactions API

- **Compat:** "Support for the OpenAI libraries is still in beta while we extend
  feature support", and "If you aren't already using the OpenAI libraries, we
  recommend that you call the Gemini API directly"
  ([openai](https://aistudio.google.com/docs/openai)).
- **Interactions API:** `POST /v1beta/interactions`; the page says it "is
  Generally Available" (June 2026) and is "the recommended interface for all
  new projects", while `generateContent` "remains fully supported"
  ([interactions](https://aistudio.google.com/docs/interactions)). One live
  call with `store: false` returned `steps[]` (a `thought` step, then
  `model_output`) and a usage block of `total_input_tokens`,
  `total_output_tokens`, `total_thought_tokens`, `total_tokens`. Thinking is set
  with `generation_config.thinking_level`.
- **It stores by default.** `store` defaults to true, with retention of 55 days
  on the paid tier and 1 day on the free tier; `store: false` opts out.
- **It has no embeddings.** The page does not mention them, so embeddings stay
  on `:embedContent` / `:batchEmbedContents` (or compat) whatever completions
  use.
- **The "use the Interactions API" error text is not compat-specific.** It is
  the retired-model 404 ("…no longer available to new users… We recommend you
  to use the Interactions API"), and native `generateContent` returns the same
  sentence.
- **Vendor docs have moved to the Interactions shape.** The thinking page
  documents `thinking_level`, `thinking_summaries` and `total_thought_tokens`
  and no longer mentions `thinking_budget` or `thoughtsTokenCount`, though both
  still work on `generateContent`. The errors page
  ([api-errors](https://aistudio.google.com/docs/api-errors)) describes
  snake_case string codes that apply to Interactions, not to the shapes in §3.7.
- **SDK:** `google-genai` is GA (May 2025); the older `google-generativeai` is
  deprecated as of 2025-11-30
  ([libraries](https://aistudio.google.com/docs/libraries)).

One further difference: the native response names the model that answered.
A request for `gemini-3.5-flash` returned `modelVersion: "gemini-3.6-flash"` on
`generateContent` and `model: "gemini-3.6-flash"` on Interactions, while compat
echoed `gemini-3.5-flash`. `LLMResponse.model` is filled from the compat echo.

## 4. What a native dependency adds

From [PyPI](https://pypi.org/project/google-genai/) metadata and a resolution
for Python 3.12 on the research date:

| | |
| --- | --- |
| Package | `google-genai` 3.12.0, uploaded 2026-12-18 |
| Licence | Apache-2.0 (`License-Expression`) |
| Python | `>=3.11` (booksmart requires `>=3.12`) |
| Clients | synchronous `genai.Client`, async under `client.aio` |
| Required dependencies | `anyio`, `google-auth[requests]`, `httpx2`, `pydantic`, `requests`, `tenacity`, `websockets`, `typing-extensions`, `distro`, `sniffio` |

Resolved against today's `uv.lock`, 12 packages are new: `google-genai`,
`google-auth`, `httpx2`, `httpcore2`, `tenacity`, `websockets`, `cryptography`,
`cffi`, `pycparser`, `pyasn1`, `pyasn1-modules`, `truststore`. Installed they
take roughly 35 MB, of which `cryptography` (a compiled wheel) is about 16 MB
and `google-genai` about 11 MB. `anyio`, `pydantic`, `requests`,
`typing-extensions`, `distro` and `sniffio` are already locked.

The HTTP stack would be duplicated: `google-genai` requires `httpx2`, while the
locked `openai` 2.44.0 and `anthropic` use `httpx` 0.28.1.

The alternative with no new dependency is calling the native REST endpoints
directly: both are single JSON POSTs with an API-key header, as every probe in
this document did with `curl`.

## 5. What each choice buys

**Staying on compat** keeps one SDK and one code path for two vendors, and every
gap on the completion side can be closed in place:

- thinking tokens by reading `total_tokens` (subtraction, §3.1);
- thinking levels or budgets through `extra_body.google.thinking_config` (§3.2);
- structured output through `response_format` (§3.6);
- `gemini-embedding-2`'s prefixes as plain text (§3.3).

What staying cannot provide: a task type for `gemini-embedding-001`; embedding
token counts for any model; the identity of the model that actually answered;
OpenAI-shaped error codes. It also keeps booksmart on a layer the vendor calls
beta and advises against for code not already using OpenAI's libraries.

**Moving completions to native** buys an explicit `thoughtsTokenCount`,
`modelVersion`, thought summaries as separate parts, and an error body with
`status` and `details`. It costs a second request/response mapping in the
Provider (system prompt to `systemInstruction`, effort to `thinkingLevel`,
`finishReason` and empty-candidate handling), a new error mapping, and a retry
policy to choose — the SDK supplies none by default (§3.8). The
`valid_reasoning_efforts` Limit table is written in compat's vocabulary
(`none` is compat's word; native has `minimal` or a zero budget) and would need
restating.

**Moving embeddings to native** buys `taskType` for `gemini-embedding-001` and
token counts for `gemini-embedding-2`. It does not buy token counts for
`gemini-embedding-001` (§3.1), a larger batch (§3.4), or an error on over-long
input (§3.4). Through the SDK it adds the aggregation trap of §3.5; each text
must be wrapped in its own `Content`. Changing the task type changes the
vectors (cosine 0.84 between query and document form), so existing
`gemini-embedding-001` vectors would not be comparable with new ones.

**Moving to the Interactions API** follows the vendor's recommendation for
completions but covers no embeddings, stores requests by default, and needs
`google-genai` or a third hand-written mapping. `generateContent` is described
as fully supported, so nothing forces this today.

The two calls are independent: completions and embeddings already use separate
Provider classes and could sit on different routes.

## 6. Open questions

1. **What does a real Gemini 429 or 503 look like on each route** — body shape,
   any `retry-after` header, any retry delay in `details`? Not observed (§3.7).
   It decides whether the `openai` SDK's 8 s backoff cap is adequate.
2. **Does the `RETRIEVAL_DOCUMENT` / `RETRIEVAL_QUERY` split improve retrieval
   for booksmart's records** compared with embedding everything as a query? The
   vectors differ; whether search quality does was not measured here.
3. **Is the equality of the native default and `RETRIEVAL_QUERY` for
   `gemini-embedding-001` a stable contract?** It was observed on two texts and
   is not documented.
4. **Why does compat count one more prompt token than native when a system
   prompt is present?** (§3.1)
5. **What timeout does `google-genai` apply when `http_options.timeout` is
   unset?** (§3.8)
6. **Will `generateContent` keep receiving new parameters**, given that the
   vendor's thinking and error pages now document only the Interactions shape?
7. **Is the 35 MB, 12-package cost acceptable for a published library**, or is
   direct REST the only native form worth weighing? (§4)
