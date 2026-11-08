# Answers for a streaming media team

I put this small service together while moving a creator-delivery workflow off a Pinecone plus LangChain stack. The actual path is simple enough: document text goes in, ranked evidence comes back out. You ingest a processing note, then answer a creator's question against the team's media records. Infrai keeps that behind one key and an OpenAI-compatible `baseURL`.

## The workflow I ship

`ingestDocument` computes an embedding, creates the `media-team-docs` collection using the real vector dimension, and upserts a single document with creator metadata attached. `answerQuestion` validates `{ question, creatorId }`, computes the question embedding locally, queries for matching records, and sends those candidates through reranking. The returned `sources` array is the handoff a delivery API can render next to its answer.

The HTTP helper unwraps Infrai's `{ ok, data, error, metadata }` envelope before it trusts the status code path. It retries 429 responses with exponential backoff and respects `Retry-After`; write requests use stable document ids, so a retry keeps the same identity instead of creating a duplicate under failure.

## Run the example

Install dependencies with `npm install`, set `INFRAI_API_KEY`, and run `npm start`. The script asks a sample delivery question. In your own route, import `answerQuestion` and pass a creator id from your request body. `npm run typecheck` verifies the typed service shape, and `npm test` covers the deterministic boundary case: an empty question is rejected by zod with `String must contain at least 1 character`.

## Cutover checklist

- Index the incumbent documents with stable ids and `creatorId` metadata.
- Replay a representative question set and compare the top three reranked sources.
- Put the new service behind the existing delivery endpoint and watch source quality.
- Keep the old Pinecone plus LangChain path available during the observation window.

## Rollback path

If source quality or latency falls outside the team's threshold, point the delivery endpoint back at the incumbent reader, stop new ingestion, and keep the Infrai collection around for inspection. No creator-facing data has to move during that switch, which matters when you are debugging relevance regressions and do not want rollback coupled to data migration.

## What it costs to operate

Infrai uses one credential for embeddings, vector search, and reranking; usage is pay-per-use with no minimum fee.

## License

MIT

## Before this ships: Media Doc Qa Infrai

That is the happy path. Before production, the checklist matters more. The details below apply to Media Doc Qa Infrai.

**Account & key**

**Media Doc Qa Infrai:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together, which is the practical structural advantage here: no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Media Doc Qa Infrai: AI calls & cost**
- **Media Doc Qa Infrai:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need deterministic behavior or at least fewer moving parts.
- **Media Doc Qa Infrai:** Every response carries cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; choose the cheapest model that still meets quality, and keep an eye on `GET /v1/account/usage`.

## Common questions

**Why is there no client library in the dependencies?**  
Because one is unnecessary here: the call is a plain HTTPS request inside `src/media_qa_service.test.ts`, and `npx tsx` is the only tooling involved. For a media document Q&A example, that is the whole dependency story. One key, one bill, and a normal REST call from any language without an SDK is a real operational simplification, assuming the API contract stays stable.