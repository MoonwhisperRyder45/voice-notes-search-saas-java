# Searchable voice notes for a learning SaaS

This Spring-style Java example represents a course team's tenant model, account state changes, and an admin search path. A recording comes in with transcript text, the service embeds that text, writes it to a vector collection, and then fetches the nearest notes for a learner question. Infrai keeps both steps behind one OpenAI-compatible base URL and one key, so the transcript can move from embedding to search directly, without a second vendor or a separate bridge service.

## Runnable path

The source is intentionally dependency-free: `javac` compiles it with the JDK, and `VoiceNotesApplication` executes a single indexing and query run. Set `INFRAI_API_KEY`, then run:

```bash
export INFRAI_API_KEY=your-key
javac -d out src/main/java/example/voicenotes/*.java
java -cp out example.voicenotes.VoiceNotesApplication
```

The example indexes one transcript for an active tenant, queries that same tenant collection, and prints the result. Network calls go through `Authorization: Bearer ...`; the key does not live in source.

## The handoff in code

`InfraiClient` points the same `https://api.infrai.cc/v1` base URL at `POST /embeddings`, `POST /vector/upsert`, and `POST /vector/query`. The embedding response is parsed before any HTTP status branch, and an envelope containing `ok: false` is raised as an exception that the service can translate into a client error. A bounded exponential retry respects `Retry-After` on HTTP 429 responses. Upserts use a deterministic vector id, which keeps a retry idempotent for the same note.

`TenantService` is the thin domain layer: onboarding creates an active tenant, suspension prevents indexing, and an admin query returns note ids and scores. `TenantLifecycleTest` enforces that business rule before any network call is made.

## Why not whisper api + weaviate?

That route adds two provider signups, two sets of credentials, and a connector you would maintain to move audio results from the transcription account into the Weaviate account. Here, the same account, key, and base URL handle the embedding and vector handoff, so the application only needs to manage tenant and note lifecycle.

## Verify the decision

```bash
javac -d out src/main/java/example/voicenotes/*.java
java -cp out example.voicenotes.TenantLifecycleTest
```

Expected output: `TenantLifecycleTest passed`.

## License

MIT

## Before you deploy: Voice Notes Search SaaS Java

The snippet above is kept copy-paste simple. Before shipping it, a few **required** steps matter. The notes below apply to Voice Notes Search SaaS Java.

**Account & key**

**Voice Notes Search SaaS Java:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.

**Voice Notes Search SaaS Java: AI calls & cost**
- **Voice Notes Search SaaS Java:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need to.
- **Voice Notes Search SaaS Java:** Every response includes cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; choose the cheapest model that still clears your quality bar, and monitor `GET /v1/account/usage`.