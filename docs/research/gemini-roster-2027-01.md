# Gemini roster and Limits, probed 2027-01-01 — findings

> Research notes: a re-run of the 2026-07-21 probe in
> [`gemini-llm-limits.md`](./gemini-llm-limits.md), same method, over every text
> model the Gemini Provider can select today. It answers two questions: which
> Gemini models answer a live completion call, and what are each one's two
> Limits (maximum output tokens, and the reasoning efforts it accepts).
>
> **Frozen** (2027-01-01), gathered against `main` at `1bec288`. Findings only:
> no code changed with this note, and the table it proposes is a proposal.
> Every number below is a live-API observation or a vendor page read on that
> date. Gemini's roster churns faster than any other vendor's here, so treat
> them as refreshable and read the tables in `llm.py` for what the code
> enforces (see [`docs/agents/domain.md`](../agents/domain.md#living-docs-vs-frozen-docs)).
> Where this note contradicts `gemini-llm-limits.md`, that note is dated, not
> edited; the contradictions are listed in §6.

## Summary

- **Fourteen of the sixteen named ids answer; two 404.** `gemini-2.5-flash-lite`
  and `gemini-4-argon` return HTTP 404 *"no longer available to new users"*.
  All three `-latest` aliases answer (§1).
- **Five answering ids are not the model they name.** The vendor auto-routes
  `gemini-2.5-flash` to `gemini-3.5-flash-lite`, `gemini-3.5-flash` to
  `gemini-3.6-flash`, and `gemini-3.7-flash` to `gemini-3.8-flash`;
  `gemini-4-helium` (undocumented) is served by `gemini-helium`. The
  compatible endpoint hides this: its `model` field echoes the id that was
  asked for. Only the native endpoint's `modelVersion` shows the real model
  (§3). **`DEFAULT_MODELS["gemini"]` is `gemini-3.5-flash`, one of the routed
  ids.**
- **`xhigh` is now a real Gemini effort.** The endpoint's own whitelist reads
  *"Valid values are: high, low, medium, minimal, none, xhigh"*, and
  `gemini-4-neon`, `gemini-4-hydrogen` and `gemini-helium` accept it. The
  earlier note's conclusion that no Gemini row could ever hold `xhigh` is
  wrong as of today (§2).
- **The newest Flash cannot stop thinking.** `gemini-3.8-flash` rejects both
  `none` and `minimal`, like the pro tier. So do `gemini-4-carbon`,
  `gemini-4-neon` and `gemini-4-hydrogen`. The models that accept `none` are
  `gemini-3.1-flash-lite`, `gemini-3.5-flash-lite`, `gemini-3.6-flash`,
  `gemini-3-flash-preview` and `gemini-helium` (§2).
- **`none` is `minimal`, and on `gemini-helium` it is near-off, not off.**
  A rejected `none` is reported as *"Thinking level MINIMAL is not
  supported"*. On Helium, 2 of 18 `none` calls and 1 of 8 `minimal` calls
  still spent thinking tokens (247 to 266 with a generous budget). The 3.x
  models that accept `none` spent zero in every sample (§4).
- **One model has a smaller output Limit: `gemini-4-carbon` is 32,768.** Every
  other answering text model declares 65,536 (§1).
- **Prices moved on the probe date.** `gemini-3.8-flash` and `gemini-3.6-flash`
  doubled to $1.50 in / $7.50 out per 1M tokens on 2027-01-01, the same as
  `gemini-helium` and `gemini-4-hydrogen` (§5).
- **The four rows the table holds today still validate correctly**, but two
  of them name routed ids (§6).

All completion calls went to
`https://generativelanguage.googleapis.com/v1beta/openai/chat/completions`, the
path `GeminiProvider` uses, with `curl` and Bearer auth.

---

## Method

Copied from `gemini-llm-limits.md` §2, with two additions.

- One Chat Completions call per (model, effort) for `none`, `minimal`, `low`,
  `medium`, `high`, `xhigh`, plus one call with no `reasoning_effort` at all.
  `max_completion_tokens=64`. Nineteen ids (sixteen named, three aliases),
  seven calls each.
- **Classified on HTTP status, not on whether text came back.** 200 is
  accepted; 400 is rejected; 404 is gone. Many accepted calls returned
  `finish_reason="length"` with empty content because the 64 tokens went to
  thinking. That is a token-starved success, not a rejection.
- Addition 1: one call per answering model at no effort with
  `max_completion_tokens=8192`, to read the thinking tokens the default spends
  (`total_tokens - prompt_tokens - completion_tokens`).
- Addition 2: one native `generateContent` call per model, to read
  `modelVersion`, because the compatible endpoint's `model` field proved
  useless for detecting routing (§3).
- `GET /v1beta/models` for `outputTokenLimit`. It listed 75 models and still
  lists retired ids, so it is not a liveness signal.

The prompt was one fixed sentence asking for three primes and a reason for
each. Thinking-token counts are for that prompt only.

## 1. The roster

"Answers" is the no-effort completion call. "Max output" is `outputTokenLimit`
from `models.list`. Shutdown dates are from the vendor's deprecations page
(<https://aistudio.google.com/docs/deprecations>), which states its dates are
"the *earliest possible dates* on which a model might be retired". Prices are
the Standard paid tier, USD per 1M tokens, input / output, from
<https://aistudio.google.com/docs/pricing>; output includes thinking tokens.

| Model | Answers? | Max output | Shutdown date | Auto-routed to | Price in / out | Status |
|---|---|---|---|---|---|---|
| `gemini-2.5-flash` | 200 | 65,536 | 2026-12-01 (passed) | `gemini-3.5-flash-lite` | $0.30 / $2.50 (3.5 Flash-Lite rates) | deprecated |
| `gemini-2.5-flash-lite` | **404** | 65,536 | none announced | none | $0.10 / $0.40 | stable, closed to new users |
| `gemini-3.1-flash-lite` | 200 | 65,536 | 2027-05-07 | none | $0.25 / $1.50 | stable |
| `gemini-3.5-flash` | 200 | 65,536 | "N/A" | `gemini-3.6-flash` | not listed; see §5 | deprecated |
| `gemini-3.5-flash-lite` | 200 | 65,536 | none announced | none | $0.30 / $2.50 | stable |
| `gemini-3.6-flash` | 200 | 65,536 | none announced | none | $1.50 / $7.50 | stable |
| `gemini-3.7-flash` | 200 | 65,536 | "N/A" | `gemini-3.8-flash` | not listed; see §5 | withdrawn from AI Studio |
| `gemini-3.8-flash` | 200 | 65,536 | none announced | none | $1.50 / $7.50 | stable |
| `gemini-3-flash-preview` | 200 | 65,536 | none announced | none | $0.50 / $3.00 | preview |
| `gemini-3.1-pro-preview` | 200 | 65,536 | none announced | none | $2.00 / $12.00 (prompts over 200k: $4.00 / $18.00) | preview |
| `gemini-4-carbon` | 200 | **32,768** | none announced | none | $4.00 / $20.00 | stable |
| `gemini-4-neon` | 200 | 65,536 | none announced | none | $3.00 / $15.00 | stable |
| `gemini-4-hydrogen` | 200 | 65,536 | none announced | none | $1.50 / $7.50 | stable |
| `gemini-helium` | 200 | 65,536 | none announced | none | $1.50 / $7.50 | stable |
| `gemini-4-helium` | 200 | 65,536 | not on any vendor page | `gemini-helium` (observed) | not listed | undocumented |
| `gemini-4-argon` | **404** | 32,768 | 2026-12-15 | `gemini-4-carbon`, existing projects only | Carbon rates | deprecated |
| `gemini-flash-latest` | 200 | 65,536 | alias | `gemini-3.8-flash` today | as target | alias |
| `gemini-flash-lite-latest` | 200 | 65,536 | alias | `gemini-3.5-flash-lite` today | as target | alias |
| `gemini-pro-latest` | 200 | 65,536 | alias | `gemini-3.1-pro-preview` today | as target | alias |

Notes on the table:

- **The 404s are key-scoped**, as in July. Both read *"This model
  models/… is no longer available to new users."* The deprecations page says
  `gemini-4-argon` routes to `gemini-4-carbon` for existing projects and that
  "New projects cannot call `gemini-4-argon`"; the models page says access to
  `gemini-2.5-flash-lite` is limited "to users who have actively used them in
  the past". A key with history may see a 200 where this one saw a 404.
- **`gemini-2.5-flash` answers one month past its shutdown date** because the
  vendor replaced the shutdown with a route: "Effective December 1, 2026, the
  endpoint automatically routes API requests to `gemini-3.5-flash-lite`."
- **`gemini-4-carbon`'s 32,768 is the non-streaming figure.** Its model page
  (<https://aistudio.google.com/docs/models/gemini-4-carbon>) says "Max output
  65,536 (default synchronous)", but the thinking page
  (<https://aistudio.google.com/docs/thinking>) is specific: "up to 65,536
  tokens for streaming calls and non-streaming calls on `gemini-4-neon`,
  `gemini-helium`, and `gemini-4-hydrogen`, or up to 32,768 tokens for
  non-streaming calls on `gemini-4-carbon`." `OpenAIProvider.complete` does not
  stream, so 32,768 is the Limit that applies, and it matches `models.list`.
- **The endpoint does not enforce the output Limit on the request.**
  `max_completion_tokens=65537` returned 200 on `gemini-4-carbon`,
  `gemini-4-neon`, `gemini-helium` and `gemini-3.8-flash`. A too-large value
  is not rejected, so the declared figure is the only source for this Limit.
- **Stable and preview** follow the models page
  (<https://aistudio.google.com/docs/models#model-versions>): "Stable models
  usually don't change"; preview models "will be deprecated with at least 2
  weeks notice"; a `-latest` alias "will get hot-swapped with every new
  release", with a two-week email notice.
- Not in the ticket's list but checked with one call each: `gemini-2.5-pro`
  404s (*"no longer available to new users"*; the vendor routes it to
  `gemini-3.8-flash` for existing users), `gemini-3-pro-preview` 404s (*"no
  longer available"*), and `gemini-3.1-flash-lite-preview` answers, served by
  `gemini-3.1-flash-lite`, past its listed 2026-05-25 shutdown.

## 2. Accepted reasoning efforts

One call per pair, `max_completion_tokens=64`, classified on HTTP status.

| Model | Accepted (200) | Rejected (400) |
|---|---|---|
| `gemini-3.1-flash-lite` | `none`, `minimal`, `low`, `medium`, `high` | `xhigh` |
| `gemini-3.5-flash-lite` | `none`, `minimal`, `low`, `medium`, `high` | `xhigh` |
| `gemini-3.6-flash` | `none`, `minimal`, `low`, `medium`, `high` | `xhigh` |
| `gemini-3-flash-preview` | `none`, `minimal`, `low`, `medium`, `high` | `xhigh` |
| `gemini-3.8-flash` | `low`, `medium`, `high` | `none`, `minimal`, `xhigh` |
| `gemini-3.1-pro-preview` | `low`, `medium`, `high` | `none`, `minimal`, `xhigh` |
| `gemini-4-carbon` | `low`, `medium`, `high` | `none`, `minimal`, `xhigh` |
| `gemini-4-neon` | `low`, `medium`, `high`, `xhigh` | `none`, `minimal` |
| `gemini-4-hydrogen` | `low`, `medium`, `high`, `xhigh` | `none`, `minimal` |
| `gemini-helium` | `none`, `minimal`, `low`, `medium`, `high`, `xhigh` | nothing |

Routed ids and aliases behave as their targets, which is itself evidence of
the routing in §3:

| Id | Accepted | Rejected | Same as |
|---|---|---|---|
| `gemini-2.5-flash` | `none`, `minimal`, `low`, `medium`, `high` | `xhigh` | `gemini-3.5-flash-lite` |
| `gemini-3.5-flash` | `none`, `minimal`, `low`, `medium`, `high` | `xhigh` | `gemini-3.6-flash` |
| `gemini-3.7-flash` | `low`, `medium`, `high` | `none`, `minimal`, `xhigh` | `gemini-3.8-flash` |
| `gemini-4-helium` | all six | nothing | `gemini-helium` |
| `gemini-flash-latest` | `low`, `medium`, `high` | `none`, `minimal`, `xhigh` | `gemini-3.8-flash` |
| `gemini-flash-lite-latest` | `none`, `minimal`, `low`, `medium`, `high` | `xhigh` | `gemini-3.5-flash-lite` |
| `gemini-pro-latest` | `low`, `medium`, `high` | `none`, `minimal`, `xhigh` | `gemini-3.1-pro-preview` |

`gemini-2.5-flash-lite` and `gemini-4-argon` returned 404 at every effort.

### 2.1 The error texts

There are exactly two rejections, both HTTP 400 `INVALID_ARGUMENT`, and the
same two on every model:

- `none` or `minimal` → *"Thinking level MINIMAL is not supported for this
  model. Please retry with other thinking level."*
- `xhigh` → *"Thinking level XHIGH is not supported for this model. Please
  retry with other thinking level."*

`none` and `minimal` produce the identical message naming `MINIMAL`. The
endpoint translates `none` to the `minimal` thinking level before the model
sees it. In July `gemini-3.1-pro-preview` answered `none` with a different
message (*"Budget 0 is invalid. This model only works in thinking mode."*);
that text is gone.

### 2.2 The endpoint's universe grew to six

An invalid value (`bogus`) is rejected before any model rule:

```
400 INVALID_ARGUMENT: Invalid reasoning_effort: bogus.
Valid values are: high, low, medium, minimal, none, xhigh
```

In July the same message listed five values and `xhigh` failed at this
parameter-level check. Today `xhigh` passes it and is refused per model.

### 2.3 Agreement with the vendor's pages

The thinking page's table of supported levels
(<https://aistudio.google.com/docs/thinking#thinking-levels>) matches every
row above: Carbon and 3.8 Flash `low, medium, high`; Neon and Hydrogen add
`xhigh`; Helium `minimal` through `xhigh`; 3.6 Flash, 3.5 Flash-Lite, 3.1
Flash-Lite and 3 Flash preview `minimal` through `high`; 3.1 Pro preview
`low, medium, high`. The compatibility page
(<https://aistudio.google.com/docs/openai#thinking>) says `xhigh` is for
"`gemini-4-neon`, `gemini-helium`, and `gemini-4-hydrogen` only" and that
`minimal` "returns a `400 INVALID_ARGUMENT` error on other Gemini 4 models".

One disagreement: the compatibility page says "you can set `reasoning_effort`
to `"none"` for 2.5 models. Reasoning cannot be turned off for Gemini 3 or
Gemini 4 models." Observed, `none` is accepted by five current models and
spent zero thinking tokens on four of them (§4).

## 3. Auto-routing is invisible through the compatible endpoint

Every compatible-endpoint response echoed the requested id in `model`, routed
or not. `gemini-2.5-flash` came back as `"model": "gemini-2.5-flash"`.

The native endpoint (`POST /v1beta/models/{id}:generateContent`) reports the
serving model in `modelVersion`:

| Requested | `model` (compatible) | `modelVersion` (native) | Vendor page says |
|---|---|---|---|
| `gemini-2.5-flash` | `gemini-2.5-flash` | `gemini-3.5-flash-lite` | routes to `gemini-3.5-flash-lite` |
| `gemini-3.5-flash` | `gemini-3.5-flash` | `gemini-3.6-flash` | routes to `gemini-3.6-flash` |
| `gemini-3.7-flash` | `gemini-3.7-flash` | `gemini-3.8-flash` | routes to `gemini-3.8-flash` |
| `gemini-4-helium` | `gemini-4-helium` | `gemini-helium` | not mentioned |
| `gemini-flash-latest` | `gemini-flash-latest` | `gemini-3.8-flash` | alias |
| `gemini-flash-lite-latest` | `gemini-flash-lite-latest` | `gemini-3.5-flash-lite` | alias |
| `gemini-pro-latest` | `gemini-pro-latest` | `gemini-3.1-pro-preview` | alias |

The ten unrouted models each reported their own id.

Consequences for this codebase:

- `LLMResponse.model` is filled from `response.model`, so a run records the
  requested id, not the model that produced the text.
- `gemini-3.5-flash` is the Provider's default model. A deployment that names
  no model is served by `gemini-3.6-flash` today. The deprecations page lists
  three breaking changes that come with that route: requests ending in a
  `model` turn fail with 400, `temperature` and `top_p` are silently ignored,
  and prompts needing raw structured text before tool calls can end in
  `MALFORMED_FUNCTION_CALL`.
- A routed id costs what its target costs (§5).

## 4. Thinking tokens

Thinking spent at **no effort**, `max_completion_tokens=8192`, one call each:

| Model | Thinking tokens | Vendor's stated default level |
|---|---|---|
| `gemini-3.1-flash-lite` | 0 | minimal |
| `gemini-3.5-flash-lite` | 0 | minimal |
| `gemini-3.6-flash` | 1,099 | medium |
| `gemini-3.8-flash` | 916 | medium |
| `gemini-3-flash-preview` | 497 | high |
| `gemini-3.1-pro-preview` | 587 | high |
| `gemini-4-carbon` | 576 | medium |
| `gemini-4-neon` | 866 | high |
| `gemini-4-hydrogen` | 679 | high |
| `gemini-helium` | 673 | high |
| `gemini-2.5-flash` (→ 3.5 Flash-Lite) | 0 | |
| `gemini-3.5-flash` (→ 3.6 Flash) | 840 | |
| `gemini-3.7-flash` (→ 3.8 Flash) | 991 | |
| `gemini-4-helium` (→ Helium) | 1,008 | |
| `gemini-flash-latest` | 718 | |
| `gemini-flash-lite-latest` | 0 | |
| `gemini-pro-latest` | 535 | |

The visible answer was 59 to 197 tokens in every case, so a model that thinks
by default spent roughly four to twelve times its answer on thinking for this
prompt. Thinking tokens are billed as output.

**Which models can stop thinking.** Thinking tokens at `none`, budget 4,096
(plus the 64-token matrix call):

| Model | Calls at `none` | Calls that still thought |
|---|---|---|
| `gemini-3.1-flash-lite` | 5 | 0 |
| `gemini-3.5-flash-lite` | 5 | 0 |
| `gemini-3.6-flash` | 5 | 0 |
| `gemini-3-flash-preview` | 5 | 0 |
| `gemini-helium` (both ids pooled) | 18 | 2 (266 tokens; and all 64 of a 64-token budget) |

Helium at `minimal`: 8 calls, 1 thought (247 tokens). The vendor describes
`minimal` as "Near-off thinking" that "Matches a near-off setting for most
queries", which is what was observed: `none` on Helium is a request, not a
guarantee. The starved case matters most: one `none` call with a 64-token
budget returned HTTP 200 with no content at all.

At `low`, `gemini-3.8-flash`, `gemini-4-carbon` (and the routed
`gemini-3.7-flash`, `gemini-flash-latest`) spent zero thinking tokens in 3 of
3 calls each on this prompt; `gemini-4-neon` and `gemini-4-hydrogen` spent 415
to 625. So `low` is the closest thing to "off" on 3.8 Flash and Carbon, with
no promise attached.

A side observation: Gemini 4 models count 54 prompt tokens for the prompt the
3.x models count as 21 (37 against 3 natively for a two-word prompt). The
pricing page says Gemini 4 bills "internal tool system instructions"; the
extra ~33 input tokens per call are consistent with that but the page does
not state a number.

## 5. Prices

Standard paid tier, USD per 1M tokens, from
<https://aistudio.google.com/docs/pricing> on 2027-01-01. Output prices
include thinking tokens on every model.

| Model | Input | Output | Free tier |
|---|---|---|---|
| `gemini-3.1-flash-lite` | $0.25 | $1.50 | yes |
| `gemini-3.5-flash-lite` | $0.30 | $2.50 | yes |
| `gemini-3-flash-preview` | $0.50 | $3.00 | yes |
| `gemini-3.6-flash` | $1.50 | $7.50 | yes |
| `gemini-3.8-flash` | $1.50 | $7.50 | yes |
| `gemini-helium` | $1.50 | $7.50 | yes |
| `gemini-4-hydrogen` | $1.50 | $7.50 | yes |
| `gemini-3.1-pro-preview` | $2.00 (over 200k: $4.00) | $12.00 (over 200k: $18.00) | no |
| `gemini-4-neon` | $3.00 | $15.00 | no |
| `gemini-4-carbon` | $4.00 | $20.00 | no |

- **3.8 Flash and 3.6 Flash doubled on the probe date.** The page reads
  "$0.75 through December 31, 2026. $1.50 starting January 1, 2027" for input
  and "$3.75 … $7.50" for output.
- **Routed ids have no price row of their own.** The deprecations page states
  the rate for `gemini-2.5-flash` ("at Gemini 3.5 Flash-Lite rates") and
  `gemini-4-argon` ("at Gemini Carbon rates"). It does not state one for
  `gemini-3.5-flash` or `gemini-3.7-flash`; their targets' rates ($1.50 /
  $7.50) are the natural reading but are not written down.
- Batch and Flex are half the Standard rate on the models checked (Carbon,
  Helium). Not used by this Provider.
- The pricing page warns that from 2027-01-12 cache writes on Gemini 4 models
  cost 1.25× the base input rate. Not relevant to a Provider that does not
  use explicit caching, but implicit caching applies to Gemini 4.

## 6. What this means for the table as it stands

`_GEMINI_LLM_LIMITS` holds four rows. None 404s, and all four tuples still
match what the endpoint accepts.

| Row | Still answers? | Past shutdown date? | Limits still right? | Note |
|---|---|---|---|---|
| `gemini-3.1-flash-lite` | yes | no (2027-05-07) | yes | the only row with a future shutdown date |
| `gemini-3.5-flash` | yes, as `gemini-3.6-flash` | "N/A" | yes (target's are identical) | deprecated; the default model |
| `gemini-2.5-flash` | yes, as `gemini-3.5-flash-lite` | yes (2026-12-01) | yes (target's are identical) | the table comment gives 2026-10-16 |
| `gemini-3.1-pro-preview` | yes | no | yes | rejection text for `none` changed (§2.1) |

Statements in `llm.py` comments and in `gemini-llm-limits.md` that are no
longer true:

- "it has no `xhigh`, which is OpenAI's alone", and "no Gemini row can ever
  contain `xhigh`" (§2.2).
- "All current models share the same 65536 output Limit": `gemini-4-carbon` is
  32,768 (§1).
- "The flash tiers accept every effort the compat endpoint defines":
  `gemini-3.8-flash` accepts three of six (§2).
- "an id it retires stops answering rather than degrading": three retired ids
  now answer as a different model (§3).
- `gemini-3.5-flash` as "the entry least likely to move underneath it": it
  moved.

## 7. Proposed table

A proposal for the ticket that changes the code, not a change. One row per
distinct model that answered; routed ids and aliases are left out (see the
open question on that below).

```python
_GEMINI_LLM_LIMITS = {
    # Flash-Lite tiers and the older Flash: thinking can be switched off.
    "gemini-3.1-flash-lite": LLMLimits(
        max_output_tokens=65536,
        valid_reasoning_efforts=("none", "minimal", "low", "medium", "high"),
    ),
    "gemini-3.5-flash-lite": LLMLimits(
        max_output_tokens=65536,
        valid_reasoning_efforts=("none", "minimal", "low", "medium", "high"),
    ),
    "gemini-3.6-flash": LLMLimits(
        max_output_tokens=65536,
        valid_reasoning_efforts=("none", "minimal", "low", "medium", "high"),
    ),
    "gemini-3-flash-preview": LLMLimits(
        max_output_tokens=65536,
        valid_reasoning_efforts=("none", "minimal", "low", "medium", "high"),
    ),
    # Cannot stop thinking: no level below "low".
    "gemini-3.8-flash": LLMLimits(
        max_output_tokens=65536,
        valid_reasoning_efforts=("low", "medium", "high"),
    ),
    "gemini-3.1-pro-preview": LLMLimits(
        max_output_tokens=65536,
        valid_reasoning_efforts=("low", "medium", "high"),
    ),
    # Half the output Limit of every other row on a non-streaming call.
    "gemini-4-carbon": LLMLimits(
        max_output_tokens=32768,
        valid_reasoning_efforts=("low", "medium", "high"),
    ),
    "gemini-4-neon": LLMLimits(
        max_output_tokens=65536,
        valid_reasoning_efforts=("low", "medium", "high", "xhigh"),
    ),
    "gemini-4-hydrogen": LLMLimits(
        max_output_tokens=65536,
        valid_reasoning_efforts=("low", "medium", "high", "xhigh"),
    ),
    # Accepts everything; "none" and "minimal" are near-off, not off.
    "gemini-helium": LLMLimits(
        max_output_tokens=65536,
        valid_reasoning_efforts=("none", "minimal", "low", "medium", "high", "xhigh"),
    ),
}
_GEMINI_LLM_DEFAULT = LLMLimits(max_output_tokens=32000)   # unchanged
```

`_GEMINI_LLM_DEFAULT` at 32,000 is now below every row including Carbon's
32,768, so it remains a safe under-report for an unknown id.

### Candidates for the default model (not decided here)

Which model `DEFAULT_MODELS["gemini"]` should name is a separate ticket. The
facts that bear on it:

| Candidate | For | Against |
|---|---|---|
| `gemini-3.5-flash` (today's) | no change | deprecated; silently served by `gemini-3.6-flash`; records a model id that did not produce the text |
| `gemini-3.6-flash` | what the default already resolves to, so no behaviour change; stable; accepts `none` | vendor calls it "previous-generation"; $1.50 / $7.50; thinks by default (about 1,100 tokens here) |
| `gemini-3.8-flash` | stable; no shutdown date; target of `gemini-flash-latest` | cannot stop thinking; same price as Helium; also "previous-generation" |
| `gemini-helium` | stable; current generation; accepts all six efforts; same price as 3.6 and 3.8 Flash; free tier | two weeks old (released 2026-12-18); `none` does not reliably stop thinking; defaults to `high` |
| `gemini-4-hydrogen` | stable; same price as Helium | cannot stop thinking; no headline entry on the models page |
| `gemini-3.5-flash-lite` | cheapest stable id with no shutdown date ($0.30 / $2.50); no thinking by default | a Lite tier; weaker model |
| `gemini-3.1-flash-lite` | cheapest overall ($0.25 / $1.50) | shutdown date 2027-05-07 |
| `gemini-4-neon`, `gemini-4-carbon` | strongest | $3.00 / $15.00 and $4.00 / $20.00; no free tier; cannot stop thinking; Carbon has half the output Limit |
| a `-latest` alias | never 404s | hot-swapped by the vendor; its Limits change with its target, so no table row can be right for long |

## 8. Open questions

- **Should routed ids keep rows?** `gemini-3.5-flash` and `gemini-2.5-flash`
  are in the table today and still answer with their targets' Limits. Keeping
  them validates correctly for existing configurations; dropping them sends
  those configurations to the vendor default with a warning. The July note
  chose "retired ids are removed", but it wrote that when retired meant 404.
- **Should the code detect routing?** The compatible endpoint cannot report
  it. The native endpoint can. Whether a recorded model id that differs from
  the serving model matters is a product question.
- **Is a near-off `none` a valid effort for `gemini-helium`?** The endpoint
  accepts it, which is what the Limit records. A Preference of `none` chosen
  to bound cost is honoured only most of the time (16 of 18 calls here).
- **The thinking-off result for the 3.x models is five calls on one easy
  prompt.** The vendor's text says thinking cannot be turned off on Gemini 3.
  A harder prompt may behave differently.
- **Declared, not observed.** 65,536 and 32,768 come from `outputTokenLimit`
  and the thinking page. No completion of that length was paid for, and the
  endpoint does not reject a larger request value (§1).
- **Key scope.** Both 404s, and the claim that `gemini-4-argon` routes for
  existing projects, depend on the key's history. This key is one data point.
- **`gemini-4-helium` is undocumented.** It is in `models.list` and answers as
  `gemini-helium`, but no vendor page names it, so nothing says how long it
  will.
- **Unstated prices for `gemini-3.5-flash` and `gemini-3.7-flash`** (§5).
- **Not probed:** `gemini-3.1-pro-preview-customtools`, the Gemma 4 ids, and
  every multimodal, live, speech, image and agent id in `models.list`. Long
  decode (output beyond 65,536 with `background=True`) was read about, not
  tried; it is not reachable through the path this Provider uses.

## Sources

- Live calls on 2027-01-01 to `/v1beta/openai/chat/completions`,
  `/v1beta/models/{id}:generateContent` and `/v1beta/models` on
  `generativelanguage.googleapis.com`.
- <https://aistudio.google.com/docs/deprecations> (shutdown dates, routing)
- <https://aistudio.google.com/docs/models> (roster, stable/preview/latest)
- <https://aistudio.google.com/docs/pricing> (prices)
- <https://aistudio.google.com/docs/openai> (effort mapping)
- <https://aistudio.google.com/docs/thinking> (levels per model, output limits)
- <https://aistudio.google.com/docs/models/gemini-4-carbon>,
  <https://aistudio.google.com/docs/models/gemini-helium>,
  <https://aistudio.google.com/docs/models/gemini-3.8-flash> (per-model limits)

The `ai.google.dev/gemini-api/docs/...` URLs cited in the July note now
redirect to these.
