# Plan: merge queued requests into bulk requests

Status: approved, not yet implemented.

## Goal

When several queued requests differ only in one array property of their JSON body, send them as one combined request. For example, `{ codes: ["X"] }` and `{ codes: ["Y"] }` become `{ codes: ["X", "Y"] }`. A helper supplied with the rule splits the combined response back into one result per original request, and fetchq resolves each original `fetch` call with its own result. This is similar to how duplicate calls in the queue are resolved today.

This reduces the number of calls a server receives, which helps with rate limits.

## Decisions

| | Decision |
|---|---|
| Combining | By default, the arrays at `bodyPath` are concatenated. A rule may pass its own `merge(bodies) => body`. |
| Splitting | `split` returns plain data, one item per request. fetchq wraps each item in a new `Response`. |
| When merging happens | When a request is queued: it joins the open batch with the same signature. |
| Repeated values | Not removed: `[X, Y]` + `[Y]` is sent as `[X, Y, Y]`. |
| Scope | Only requests that are already queued merge, because concurrency is full or the queue is paused. Requests that run at once are never merged. |
| Exact duplicates | A request whose body is identical to one already in the batch shares that request's result. |
| Headers and signals | Headers are part of the merge signature. Per-caller `signal`s are left off the combined fetch. A caller that aborts is rejected on its own, and its request is removed if the batch hasn't started. |
| Non-2xx response | `split` is skipped. Every caller gets its own copy of the response, with the same status and body. |
| `split` input | One `{ init, body, items }` per request: the original options, the parsed body, and the array at `bodyPath`. |
| Limit | `maxItems` caps the length of the merged array. When it isn't set, there is no limit. |
| Bodies that can't merge | Requests whose body isn't JSON, or whose `bodyPath` is missing, isn't an array or is empty, are queued as normal. |

## API

```ts
type MergeRequest<TBody> = { init: RequestInit; body: TBody; items: any[] };

type MergeRule<TBody = any, TData = any> = {
  pattern: RegExp | RegExp[];
  bodyPath: string; // e.g. "codes", "filter.codes"
  merge?: (bodies: TBody[]) => TBody;
  split: (combinedData: TData, requests: MergeRequest<TBody>[]) => any[] | Promise<any[]>;
  maxItems?: number; // undefined = unlimited
};

// FetchQueueConfig
mergeRules?: MergeRule[];
```

`split` must return what each request would have received on its own, because a batch holding a single request gets the raw response without calling `split`.

## Implementation

**Matching and keys**
- In `#f_fetch`, check merge rules before the existing duplicate check. That check replaces the queue entry, which would overwrite callers.
- If more than one rule matches a URL, the first wins. Reset `lastIndex` for regexes with the `g` flag.
- Build the merge signature separately from `keyBuilderParams`. It is made of the URL, the method, the normalized headers, and a deep clone of the body with `bodyPath` removed. The caller's object is never mutated.
- Keep a map from signature to the key of the open batch. Drop the entry when the batch is dequeued, or when adding a request would exceed `maxItems`.
- Each batch gets a unique queue key. It must still contain `url`, because `emptyQueue` parses it.

**Batches**
- A batch is a list of slots, one per distinct body after stringifying. Each slot holds its callers.

**Running a batch**
- Build the combined body when the batch is dequeued.
- The combined request uses the first caller's headers, with no `content-length` and no `signal`.
- If the response is not ok, give each caller its own copy of it.
- Otherwise:
  1. Parse the JSON and call `split`.
  2. Check that the result has one item per slot.
  3. Resolve each caller with `new Response(JSON.stringify(item), { status, statusText, headers, url })`. Remove `content-length`, `content-encoding` and `transfer-encoding` from the headers, and set `content-type: application/json`.
- Create a new `Response` for each caller, never a clone, because node-fetch v2 clones can stall when one of them is not read.

**Errors and guards**
- Reject every caller in the batch if the fetch fails, the response is ok but not JSON, `split` throws, or the result has the wrong length.
- Add a started/settled guard, so that a batch fetches once and settles each caller once.
- Fix an existing bug: `emptyQueue` loops over `#queueKeys` while an aborted `#run`'s `finally` synchronously calls `#emitRequestCompletedEvent`, which shifts the same array. Loop over a copy and use the guard.

**To document**
- If more than one rule matches, the first wins.
- URLs that bypass `queuingPatterns` never merge.
- `getQueueLength` counts batches, not callers.
- Pre hooks run once per batch, with the combined options.

## Tests

Mock `fetch` in all new tests.

**Merging and batches**
- Two queued requests merge, and each gets its own split result.
- Callers with the same signature don't overwrite each other.
- When `maxItems` would be exceeded, requests go to a second batch, and later joiners go to the open batch.
- Requests with different headers or signatures don't merge.
- A custom `merge` function is used when given.
- A nested `bodyPath` works.
- Overlapping values are kept.
- An exact duplicate shares its slot.
- A batch with a single request gets the raw response.
- Requests that run at once are not merged.

**Errors**
- One caller aborts, and the others complete.
- A non-2xx response is passed to every caller.
- An ok response that isn't JSON rejects all callers.
- `split` throwing, or returning the wrong length, rejects all callers.
- An empty, non-array or missing `bodyPath`, and a body that isn't JSON, fall back to normal queueing.

**Responses and queue state**
- `content-length` is removed from each caller's headers.
- All callers can call `.json()` at the same time.
- A paused queue merges, then `startQueue` runs the batch.
- `emptyQueue`, with and without a pattern, results in one fetch and one settle per caller.
- `activeRequests` returns to 0 after a batch.

## Docs

Add `mergeRules` to the README options table with an example, and run `npm run docs`.
