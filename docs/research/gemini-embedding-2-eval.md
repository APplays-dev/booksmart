# `gemini-embedding-2` against `gemini-embedding-001` — findings

> Research notes answering
> [#42](https://github.com/dworznik/booksmart/issues/42): how does
> `gemini-embedding-2` compare with `gemini-embedding-001` for booksmart's
> retrieval, and what does it need from a caller?
>
> **Frozen** (2027-01-01), against the code at `1bec288`. Every score and every
> Limit below is a live-API observation made on that date through the route
> booksmart uses; vendor facts are quoted from the pages linked beside them as
> they read on that date. Nothing here is refreshed when the models, the prices
> or the fixture move — a later question gets a new run and a new note.
>
> Findings only. This note changes no code and does not choose a default model;
> that is a separate decision.

## Summary

- **On the checked-in eval the two models are indistinguishable once
  `gemini-embedding-2` is given the prefixes its vendor documents, and
  `gemini-embedding-2` is slightly worse when sent bare text, which is what
  booksmart sends today.** Bare, it loses one conceptual query's first place
  (dense-only MRR 0.972 against 1.000). Prefixed, it matches
  `gemini-embedding-001` exactly: dense-only 1.000, Hybrid search 0.917.
- **The eval cannot show an advantage for either model.** `gemini-embedding-001`
  already scores a perfect dense-only MRR on this 22-record corpus, so there is
  no headroom for a better model to use. Every difference in the table is one
  or two queries moving one rank.
- **Dense-only still beats Hybrid search for both models**, by the same
  mechanism the 2026-08-03 eval described. Changing the model does not change
  that finding.
- **Through the OpenAI-compatible endpoint `gemini-embedding-2` behaves like
  `gemini-embedding-001` in every respect booksmart depends on**: 3072
  dimensions, one Dense vector per input in input order, at most 100 inputs per
  request, unit-normalised vectors, no `usage`. The vendor's warning that
  `gemini-embedding-2` aggregates a list of inputs into one vector does **not**
  apply on this route.
- **Both models truncate silently at their input-token Limit** — 2,048 tokens
  for `gemini-embedding-001`, 8,192 for `gemini-embedding-2` — and answer 200.
  Neither returns an error, so nothing tells a caller that the tail of a text
  was not embedded.
- `gemini-embedding-2` costs a third more ($0.20 against $0.15 per 1M input
  tokens) and has no announced shutdown date; `gemini-embedding-001` shuts down
  on 2028-05-14.

## Scores

`hit@5` and MRR over all 18 queries, in the shape of the table in
[`hybrid-search-eval.md`](./hybrid-search-eval.md).

| model | text sent | mode | hit@5 | MRR |
| --- | --- | --- | --- | --- |
| `gemini-embedding-001` | bare | hybrid | 1.00 | 0.917 |
| `gemini-embedding-001` | bare | dense-only | 1.00 | **1.000** |
| `gemini-embedding-2` | bare | hybrid | 1.00 | 0.875 |
| `gemini-embedding-2` | bare | dense-only | 1.00 | **0.972** |
| `gemini-embedding-2` | prefixed | hybrid | 1.00 | 0.917 |
| `gemini-embedding-2` | prefixed | dense-only | 1.00 | **1.000** |

The exact-term (n=7) and mixed (n=5) slices score 1.000 in every row. All
movement is in the conceptual slice (n=6):

| model | text sent | mode | conceptual MRR |
| --- | --- | --- | --- |
| `gemini-embedding-001` | bare | hybrid | 0.750 |
| `gemini-embedding-001` | bare | dense-only | 1.000 |
| `gemini-embedding-2` | bare | hybrid | 0.625 |
| `gemini-embedding-2` | bare | dense-only | 0.917 |
| `gemini-embedding-2` | prefixed | hybrid | 0.750 |
| `gemini-embedding-2` | prefixed | dense-only | 1.000 |

### What actually moved

One query accounts for the whole dense-only difference. Sent bare,
`gemini-embedding-2` puts both expected records below first place; with the
prefixes, one of them reaches it:

```
Q: make the awkward path just another ordinary path   (expects ch-exceptions, ko-exception-masking)
  gemini-embedding-001, bare     dense: ch-exceptions @1, ko-exception-masking @4
  gemini-embedding-2,   bare     dense: ch-exceptions @3, ko-exception-masking @2
  gemini-embedding-2,   prefixed dense: ch-exceptions @3, ko-exception-masking @1
```

The other five conceptual queries rank an expected record first, dense-only,
under both models and both forms of text. Under Hybrid search the sparse
Branch pushes the same three other conceptual queries from rank 1 to rank 2
for both models; bare `gemini-embedding-2` additionally answers the query
above at rank 4 (`ko-exception-masking`) where `gemini-embedding-001` answers
it at rank 1.

### Partial prefixes

Measured because a caller could adopt one half without the other. The vendor
says the task format must be used consistently; on this corpus the halves were
not harmful, but the sample is far too small to read a preference into.

| `gemini-embedding-2`, text sent | mode | hit@5 | MRR |
| --- | --- | --- | --- |
| query prefix and `title: {title}` document prefix (the "prefixed" rows above) | hybrid | 1.00 | 0.917 |
| | dense-only | 1.00 | 1.000 |
| query prefix and `title: none` document prefix | hybrid | 1.00 | 0.917 |
| | dense-only | 1.00 | 1.000 |
| query prefix only, documents bare | hybrid | 1.00 | 0.944 |
| | dense-only | 1.00 | 1.000 |
| document prefix only, queries bare | hybrid | 1.00 | 0.917 |
| | dense-only | 1.00 | 1.000 |

### How far to trust these numbers

- **The corpus is saturated.** A model cannot score above 1.000, and
  `gemini-embedding-001` is already there. The eval can show that
  `gemini-embedding-2` is not worse; it cannot show that it is better.
- **The differences are single rank moves.** 0.972 against 1.000 is one query
  of 18 answering at rank 2 instead of rank 1. Hybrid's 0.917 and 0.944 are
  three and two conceptual queries demoted from rank 1 to rank 2; its 0.875 is
  those three plus the one query above at rank 4.
- **The runs are repeatable.** The same input returned a bit-identical vector
  on a second request for both models, and the harness run and the script run
  of each bare configuration agree to every digit, so the table is not
  sampling noise — but it is still 18 queries.
- **These numbers are not comparable with the 2026-08-03 table.** The fixture's
  coined terms were reworded after that eval was frozen, so the corpus and
  queries measured here are not the ones measured then. `gemini-embedding-001`
  under Hybrid search scores 0.917 here and 0.944 there for that reason; its
  dense-only 1.000 is unchanged.
- **The eval embeds record text only.** The harness embeds each fixture
  record's `text` and nothing else, where the embeddings Stage composes its own
  text for some record types. The prefixed runs are therefore the first time a
  record's title reached the model at all, so the `title: {title}` row mixes
  two effects: the prefix format and the extra words. The `title: none` row
  isolates the format, and scored the same.

## Method

Two routes, both using the checked-in corpus, queries and scoring
(`packages/core/tests/hybrid_eval.py`) without modification.

**Bare text — the harness as it stands.** The harness already selects the model
through `BOOKSMART_EVAL_EMBEDDING_MODEL`:

```bash
BOOKSMART_EVAL_EMBEDDING_PROVIDER=gemini BOOKSMART_EVAL_API_KEY=$GEMINI_API_KEY \
BOOKSMART_EVAL_EMBEDDING_MODEL=gemini-embedding-2 \
  uv run pytest packages/core/tests/test_hybrid_eval.py -k RealEval -s
```

and the same with `gemini-embedding-001`. `gemini-embedding-2` is not in
`_GEMINI_EMBEDDING_LIMITS`, so `resolve_limits()` logged its "unknown gemini
model" warning and used `_GEMINI_EMBEDDING_DEFAULT` (`max_batch=100`, dimensions
unknown). The run completed; the fallback values happen to be right (see below).

**Prefixed text — a throwaway script, not checked in.** The harness has no way
to add a prefix, and the `EmbeddingProvider` Protocol has one method,
`embed(texts)`, that cannot tell a query from a document. Rather than change
either, a script outside the repository wrapped `GeminiEmbeddingProvider` in an
object that rewrites each text before passing it on — a text that is a fixture
record's `text` gets the document format with that record's `title`, a text
that is a fixture query gets the query format — and then called the harness's
own `populate()`, `compare()` and `summarise()` against an in-memory Qdrant and
a temporary SQLite database, as `TestRealEval` does. Run with no prefixes, the
script reproduced the harness's numbers for both models exactly, which is the
check that it measures the same thing.

Only the dense Branch saw a prefix. Under Hybrid search the sparse Branch
embeds the query itself and received it bare in every run.

Sparse Recipe in every run:
`Qdrant/bm25(k=1.2,b=0.75,avg_len=256.0,language=english)`; limit=10;
`openai` 2.44.0, `qdrant-client` 1.18.0, `fastembed` 0.8.0.

### The prefixes

From <https://aistudio.google.com/docs/embeddings#task-types-embeddings-2>,
"Retrieval use cases (Asymmetric format)", row "Search query":

| | format |
| --- | --- |
| query | `task: search result \| query: {content}` |
| document | `title: {title} \| text: {content}` |

> For text-only tasks with `gemini-embedding-2`, we strongly recommend you add
> the task instruction in your prompt. This can be done by formatting the query
> and the document with the correct task prefix.

> If there is no title, use `title: none`.

> It is important that the task is used consistently.

The same page gives other query prefixes for other tasks (`task: question
answering`, `task: fact checking`, `task: code retrieval`), each with the same
document format. Only `task: search result` was measured.

`gemini-embedding-001` takes its task as a `task_type` request parameter
instead, and the page says `task_type` "is not supported" for
`gemini-embedding-2`. booksmart sends `gemini-embedding-001` no `task_type`
today, and whether the OpenAI-compatible endpoint would accept one was not
tested.

## Limits observed

All through `POST https://generativelanguage.googleapis.com/v1beta/openai/embeddings`
with Bearer authentication — `GEMINI_BASE_URL`, the route
`GeminiEmbeddingProvider` uses.

| | `gemini-embedding-001` | `gemini-embedding-2` |
| --- | --- | --- |
| Dimensions (default) | 3072 | 3072 |
| A list of N inputs returns | N vectors, in input order | N vectors, in input order |
| Vector for a text in a list vs. the same text sent alone | bit-identical | bit-identical |
| Maximum inputs per request | 100 (101 and 250 → 400) | 100 (101 and 250 → 400) |
| Input-token Limit (`models.get` `inputTokenLimit`) | 2,048 | 8,192 |
| Input over the token Limit | 200, silently truncated at 2,048 | 200, silently truncated at 8,192 |
| Vector norm at 3072 dimensions | 1.0 | 1.0 |
| Vector norm with `dimensions=768` | 0.585 (not normalised) | 1.0 (normalised) |
| `usage` in the response | absent | absent |
| `index` on the first item | absent | absent |
| 100 inputs of 2,000 tokens each in one request (200,000 tokens) | 200, 100 vectors | 200, 100 vectors |

Detail behind the rows that are not self-explanatory:

- **One vector per input.** Two unrelated texts in one request returned two
  vectors with cosine 0.566 between them (`gemini-embedding-2`), and each was
  bit-identical to the vector returned when that text was sent alone. The
  vendor's page warns that "Gemini Embedding 2 produces a single aggregated
  embedding for multiple inputs"
  (<https://aistudio.google.com/docs/embeddings>); that describes the native
  `embedContent` method with several parts in one `contents`. The
  OpenAI-compatible endpoint does not do this — the error below shows it
  translating the list into a native batch of separate requests.
- **Batch Limit.** 100 inputs returned 100 vectors with `index` values 0–99 in
  order. 101 and 250 both returned 400 `INVALID_ARGUMENT`:
  `BatchEmbedContentsRequest.requests: at most 100 requests can be in one
  batch`. Identical for both models, and equal to the `max_batch=100` in
  `_GEMINI_EMBEDDING_LIMITS` and `_GEMINI_EMBEDDING_DEFAULT`.
- **Truncation, and where it cuts.** Two texts sharing their first *k* tokens
  and differing in the next 300 were embedded, using a vocabulary that
  `countTokens` confirmed is one token per word. For *k* just under the Limit
  (2,028 and 8,172) the two vectors differed; for *k* equal to the Limit (2,048
  and 8,192) and above they were bit-identical, and identical to the vector for
  the shared part alone. So each model reads exactly its `inputTokenLimit`
  tokens and ignores the rest. Texts of 12,288 tokens (for
  `gemini-embedding-001`) and 49,152 tokens (for `gemini-embedding-2`), six
  times each Limit, also returned 200. No request in this investigation was
  refused for the length of one input. The vendor documents the behaviour for
  `gemini-embedding-2`: "The system silently truncates inputs that exceed this
  limit."
- **Normalisation.** Every 3072-dimension vector observed had Euclidean norm
  1.0 (to six decimal places), including those of truncated inputs. The
  `dimensions` request field is honoured by both models; at 768,
  `gemini-embedding-2` returns a unit vector and `gemini-embedding-001` does
  not, matching the vendor's statement that `gemini-embedding-2`
  "auto-normalizes truncated dimensions" while `gemini-embedding-001` needs
  manual normalisation. booksmart requests no `dimensions` and compares by
  cosine, so neither fact affects it today.
- **Response shape.** Top-level keys are `data`, `model`, `object` only. The
  first item carries no `index` and there is no `usage`, for both models —
  the proto3 default-omission `OpenAIEmbeddingProvider.embed` already handles.
  `EmbeddingResponse.input_tokens` is therefore `None` for either model; the
  endpoint reports nothing to cost a run by.
- **Per-request token ceiling.** Not found. 200,000 tokens in one request
  succeeded for both models; larger requests were not sent, to keep the spend
  small.

## Shutdown dates and prices

Shutdown dates, from <https://aistudio.google.com/docs/deprecations#embedding-models>:

| model | released | shutdown | recommended replacement |
| --- | --- | --- | --- |
| `gemini-embedding-2` | 2026-04-22 | none announced | — |
| `gemini-embedding-001` | 2025-07-14 | **2028-05-14** | `gemini-embedding-2` |

The same page lists `gemini-embedding-2-preview` as shut down on 2026-11-06,
with requests to it routed to `gemini-embedding-2` from that date.

Prices, paid tier, USD per 1M input tokens, from
<https://aistudio.google.com/docs/pricing#gemini-embedding-2> and
<https://aistudio.google.com/docs/pricing#gemini-embedding>:

| model | standard | Batch API | free tier |
| --- | --- | --- | --- |
| `gemini-embedding-2` (text input) | $0.20 | $0.10 | free of charge (standard only) |
| `gemini-embedding-001` | $0.15 | $0.075 | free of charge (standard only) |

`gemini-embedding-2` also prices image, audio and video input; booksmart sends
text only. The Batch API is a different, asynchronous route that booksmart does
not use. The prefixes are input tokens like any other and are billed as such:
roughly ten tokens per query and ten plus the title per document.

## What a switch requires of a caller

1. **A migration, not a setting change.** The vendor states the two embedding
   spaces "are **incompatible**" and that "you must re-embed all of your
   existing data". This is the case ADR 0001 exists for, and its most dangerous
   form: both models return 3072 dimensions, so a dimension check would pass.
   The Model lock refuses the collection under the other model name; switching
   means dropping the collection and reprocessing embeddings for every book.
2. **A Limits entry.** `gemini-embedding-2` is absent from
   `_GEMINI_EMBEDDING_LIMITS`, so it runs today on the vendor default with a
   warning per Provider construction and `embedding_dimensions=None`. The
   observed values for an entry are `max_batch=100` and
   `embedding_dimensions=3072`.
3. **A decision on prefixes, and somewhere to apply them.** To follow the
   vendor's recommendation a caller must format queries and documents
   differently. The `EmbeddingProvider` Protocol's single `embed(texts)` does
   not say which it is being given, and the search path and the embeddings
   Stage both call it the same way. The document format also wants a title,
   which a Passage does not have of its own (`title: none` is the documented
   form for that case).
4. **Nothing for batching or response handling.** Batch size, ordering, the
   missing `index` and the missing `usage` are the same as for
   `gemini-embedding-001`, and the existing code paths handle them.
5. **Awareness that over-long text is cut, not refused** — true of the current
   model too, with a Limit four times smaller. A text over the Limit is
   embedded as its first 2,048 (or 8,192) tokens and the call succeeds. A
   prefix counts against the same Limit.
6. **A third more per token**, and a re-embedding of every book to pay for
   once.

## Open questions

- **Is `gemini-embedding-2` better on a corpus where there is room to be?** This
  eval is saturated by `gemini-embedding-001`. The conditions the 2026-08-03
  note listed as untested — several books, and queries made of proper nouns and
  identifiers — are also the conditions under which two embedding models could
  be told apart.
- **Does the prefix belong under the Model lock?** Vectors made from prefixed
  text and from bare text under the same model name are different vectors, in
  the way two sparse Recipes under one sparse model name are. The Model lock
  records the embedding model's name only, so a change of prefix would not be
  refused. Not measured here: how badly retrieval degrades when documents and
  queries disagree about prefixes on a larger corpus (on this one, it did not).
- **Which task prefix suits booksmart's queries?** Only `task: search result`
  was measured. `task: question answering` is documented for the same document
  format, and the fixture's conceptual queries are closer to questions than to
  keyword searches.
- **Does the title help, or only the format?** `title: {title}` and
  `title: none` scored identically here.
- **Is there a per-request token ceiling on this route?** None was reached at
  200,000 tokens. `_GEMINI_EMBEDDING_LIMITS` declares no `max_batch_tokens`;
  whether one is needed at `gemini-embedding-2`'s larger per-input Limit (100
  inputs of 8,192 tokens is 819,200 tokens) is unknown.
- **Should silent truncation be surfaced?** Neither model reports it and the
  endpoint returns no `usage` to infer it from. Whether any text booksmart
  embeds today exceeds 2,048 tokens was not checked.
- **Does the free tier behave the same?** Rate limits were not probed; no
  request in this investigation was rate-limited.
