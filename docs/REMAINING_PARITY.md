# Kronikol4J — Remaining Parity Roadmap

> ## ✅ COMPLETE — incl. 2 audit-found gaps now fixed (2026-06-28)
> An independent re-audit against the .NET source (not trusting this ledger) **confirmed** the dead-config /
> boundary closes were correct and the full `ReportConfigurationOptions` surface is covered — and found **two
> real gaps that had been wrongly closed, now fixed:**
> 1. **Standalone `ComponentDiagram.html` report** — `.NET ReportGenerator` emits a *separate* component-diagram
>    HTML file (gated by `GenerateComponentDiagram`, default true); its `useBrowserJs` path is in-scope. **Fixed:**
>    new `io.kronikol.report.ComponentDiagramReportGenerator` (browserJs self-contained page, reusing the
>    golden-proven assets), written by `ReportFinalizer`, and **byte-for-byte golden-proven** vs real .NET
>    (`ComponentDiagramReportGoldenTest`, captured via a new `CaptureComponentDiagramReport` harness case). Flag
>    semantics realigned: `generateComponentDiagram` → standalone file; `embedInTestRunReport` → embedding.
> 2. **`GenerateTestRunReport`** (HTML master switch, default true). **Fixed:** added to `ReportControlOptions`;
>    `ReportFinalizer` skips `TestRunReport.html` when off (data/specs/component still run). Proven by
>    `ReportFinalizerTest`.
>
> **Byte-parity — capture side (updated after audit follow-up):** report *rendering* is golden byte-proven.
> Capture-side parity is now also being byte-proven cross-runtime, not just unit-tested:
> - **Classifiers (env-free):** `SqlClassificationParityTest` (19 cases) and `RedisClassificationParityTest`
>   (15 cases, incl. cache hit/miss) byte-diff the Java classifiers against goldens captured from the **real
>   .NET classifiers** (`parity-harness/dotnet-capture`). Both pass.
> - **End-to-end vs a live service:** `RedisInteractionParityTest` drives the **real Jedis adapter** against a
>   running Redis and byte-diffs the emitted `RequestResponseLog`s against the **real .NET StackExchange
>   adapter** driven against a live Redis (golden `redis-interactions.txt`, harness `KRON_REDIS_E2E=1`).
>   **Result:** `type | method-label | uri | status` are byte-identical on every line, and read-op content
>   (hit value / miss null) matches. This **found real differences** the fake-proxy unit tests miss:
>   write-op response content differs by client library (Jedis `SET`→`OK`/`DEL`→count vs StackExchange→bool),
>   and a genuine **Java gap** — the Jedis `HashSet` tracker captured no `field=value` request content where
>   .NET captures `f=v` (**now fixed**: `RedisInteractionRecorder.requestContent` for both Jedis + Lettuce
>   trackers; the e2e test asserts full request-content parity).
> - **End-to-end SQL vs a live Postgres:** `SqlInteractionParityTest` drives the **real JDBC adapter**
>   (`TrackingDataSource`) against a Testcontainers Postgres and byte-diffs against the **real .NET Npgsql
>   adapter** (golden `sql-interactions.txt`, harness `KRON_PG_E2E=1`). **Result:** byte-identical on every line
>   (operation+table label, `postgresql://HOST/db/table` URI, response URI, status, request SQL text, AND the
>   response row summaries — `1 rows affected`, `1 row [id, name]`) **except one cell:** the DDL `CREATE TABLE`
>   affected-rows (ADO.NET `ExecuteNonQuery`→`-1` vs JDBC `executeUpdate`→`0`, an inherent driver-API
>   convention, pinned not hidden).
> - **End-to-end MongoDB vs a live Mongo:** `MongoInteractionParityTest` drives the **real
>   `KronikolMongoCommandListener`** against a Testcontainers `mongo:7` (insert/find/update/delete) and byte-diffs
>   against the **real .NET `MongoDbTrackingSubscriber`** (golden `mongo-interactions.txt`, harness case
>   `CaptureMongoInteractions`, `KRON_MONGO_E2E=1`). **Result:** `type | label (Insert →/Find ←/…) |
>   mongodb:///db/coll | status` byte-identical on every line, response metadata (`n=1`, `n=1, nModified=1`)
>   identical; the sole divergence is the BSON→JSON dialect of the `find` filter/preview (.NET `MongoDB.Bson`
>   shell-style `{ "_id" : 1 }` vs Java `org.bson` compact `{"_id": 1}`) — inherent driver serialization, pinned.
>
> - **Kafka — DECISION NEEDED (parity gap characterised, fix deferred):** unlike the other adapters, the Java
>   Kafka wrappers (`TrackingKafkaProducer`/`TrackingKafkaConsumer`, `kronikol4j-messaging`) do **not** mirror the
>   .NET `KafkaTracker` emission — they reuse the generic `MessageTracker`, which diverges on observable output:
>   (a) **response status** — Java produce→`"Sent"`, consume→`"Ack"`; .NET emits **null** status on both;
>   (b) **request content** — Java serialises the value only; .NET emits `Key: <k>, Value: <v>`
>   (gated by `LogMessageKey`/`LogMessageValue`); (c) **participant direction** — .NET `LogIncoming` swaps
>   caller/service for consume (message flows broker→app); Java sets `serviceName=consumerName`. (a)+(b) are in
>   the `type|method|uri|content|status` projection; (c) is diagram-only. These are genuine port-fidelity gaps
>   (the Java code comments even state the intent was to "mirror the .NET KafkaTracker"), **not** inherent client
>   differences — so they must be *fixed*, not pinned. The fix is **output-changing** (removes the `Sent`/`Ack`
>   arrow labels, reformats note content, flips consume participant direction) and rewrites the deliberately-
>   written `TrackingKafkaProducerTest`/`TrackingKafkaConsumerTest` assertions. Because it alters rendered diagram
>   output for every Kafka user, it is **flagged for an explicit go-ahead** before landing (broker setup itself is
>   solved: single-node KRaft `confluentinc/cp-kafka:7.6.1`, host `localhost:19092`; at Detailed verbosity the
>   projection is broker-independent — no partition/offset — so the golden is deterministic). Recommended
>   direction: fix Java to match .NET (the project's faithful-port mandate).
>
> - **End-to-end Elasticsearch vs a live ES:** `ElasticsearchInteractionParityTest` drives the **real
>   `KronikolElasticsearchInterceptor`** on the low-level ES `RestClient` against a Testcontainers ES `9.0.4`
>   (index/get/search/delete) and byte-diffs against the **real .NET `ElasticsearchTrackingCallbackHandler`**
>   (golden `elasticsearch-interactions.txt`, harness case `CaptureElasticsearchInteractions`, `KRON_ES_E2E=1`;
>   ES major matched to 9.x so the .NET v9 client's compat headers are accepted). **Result:** `type | label
>   (Index →/Get ←/Search →/Delete) | host-less elasticsearch:///<index> | response-half status` byte-identical
>   on every line. **Two divergences pinned + flagged (genuine Java interceptor-hook limitations, NOT inherent
>   client differences — a deferred, output-changing enhancement awaiting go-ahead):** (a) **request-half
>   status** — .NET stamps the HTTP status on both halves, Java's `Interactions.recordPair` leaves the request
>   half null; (b) **body content** — .NET (`DisableDirectStreaming`) captures request/response bodies, the
>   Apache HttpCore `HttpResponseInterceptor` has no buffered entity so Java captures none. The golden records
>   body *presence* (`<body>` vs `~null~`), not raw bytes. To capture bodies + request status in Java would need
>   a different transport hook and changes rendered note/status output — flagged like Kafka.
>
> - **End-to-end MySQL vs a live MySQL:** `MySqlInteractionParityTest` (`kronikol4j-jdbc`) drives the **same
>   generic `TrackingDataSource`** already proven against Postgres — now against a Testcontainers `mysql:8.4`,
>   configured `uriScheme=mysql` — and byte-diffs against the **real .NET MySqlConnector adapter** (golden
>   `mysql-interactions.txt`, harness case `CaptureMySqlInteractions`, `KRON_MYSQL_E2E=1`). **Result:**
>   byte-identical on EVERY field of EVERY line — including the DDL response (`0 rows affected` on both, since
>   MySqlConnector returns `0` for DDL, unlike Npgsql's `-1`). So MySQL has **no divergence at all** — the
>   cleanest adapter. (host normalised to `HOST`; `mysql://HOST/test/orders` request URI, `mysql:///` response.)
>
> - **Cassandra — N/A (no cross-runtime parity possible):** there is **no .NET Cassandra extension** in
>   `c:\Code\Kronikol\src` (nothing matching `Kronikol.Extensions.*assandra*`), so there is no real .NET adapter
>   to drive for a golden. The Java side (`kronikol4j-cassandra`, single class `CassandraTracking`) is a
>   **manual, driver-agnostic direct-log helper** — `record(options, operation, table, statement, summary)` that
>   the user calls by hand — not a driver-integrated capture adapter (no CQL `RequestTracker`/session hook, no
>   driver dependency). With no .NET counterpart AND no live-service interception on the Java side, Layer-B
>   cross-runtime capture parity does not apply. (Its direct-log shape is already unit-tested in-module.)
>
> - **End-to-end ClickHouse vs a live ClickHouse:** `ClickHouseInteractionParityTest` (`kronikol4j-clickhouse`)
>   drives the **same generic JDBC `TrackingDataSource`** (via `ClickHouseTracking`, `uriScheme=clickhouse`)
>   against a Testcontainers `clickhouse/clickhouse-server:24.8` (create/insert/select) and byte-diffs against
>   the **real .NET ClickHouse adapter** (`TrackingClickHouseConnection`, golden `clickhouse-interactions.txt`,
>   harness case `CaptureClickHouseInteractions`, `KRON_CH_E2E=1`). **Result:** byte-identical on type, label,
>   `clickhouse://HOST/default/orders` request URI, `clickhouse:///` response URI, status, request SQL text, and
>   the SELECT summary (`1 row [id, name]`) — **except one cell:** the INSERT affected-rows (ClickHouse JDBC
>   `executeUpdate`→`1` vs ClickHouse.Client `ExecuteNonQuery`→`0`, an inherent driver-API convention, pinned).
>   (Test sets `compress=false` to skip the optional LZ4 native lib + `CLICKHOUSE_SKIP_USER_SETUP=1`.)
>
> - **End-to-end AWS S3 vs LocalStack:** `S3InteractionParityTest` (`kronikol4j-aws`) drives the **real
>   `AwsExecutionInterceptor`** on an AWS SDK v2 `S3Client` against a Testcontainers `localstack/localstack:3`
>   (putObject/getObject/deleteObject on a pre-created bucket) and byte-diffs against the **real .NET
>   `S3TrackingMessageHandler`** (golden `s3-interactions.txt`, harness case `CaptureS3Interactions`,
>   `KRON_S3_E2E=1`). **Result:** byte-identical on type, label (`PutObject/GetObject/DeleteObject`), host-less
>   `s3://bucket/key` clean URI, response-half status (200/200/204), and request content. **One divergence pinned
>   + flagged** (the same interceptor-hook limitation as ES): the `GetObject` *response body* — .NET reads it in
>   the `DelegatingHandler`; the Java `ExecutionInterceptor` runs after the SDK consumed the response stream, so
>   it captures none. Two cross-SDK notes: `CreateBucket` is untracked setup (the SDKs marshal it differently —
>   .NET's handler sees the PUT before the bucket lands in the path); the Java side targets
>   `s3.localhost.localstack.cloud` so its host-based `detectService` routes to S3 (the .NET handler is
>   S3-specific). Content projected as a presence token (`<body>`/`~null~`); status numeric on both.
>
> **Per-adapter Layer-B (live-service) checklist** — drive REAL .NET vs REAL Java against a containerised service:
> `[x]` Redis · `[x]` SQL/Postgres · `[x]` MongoDB · `[!]` Kafka (decision needed) ·
> `[~]` Elasticsearch (classification proven; body+req-status capture flagged) · `[x]` MySQL ·
> `[—]` Cassandra (N/A — no .NET extension; Java is a manual helper) · `[x]` ClickHouse ·
> `[~]` AWS S3 (classification proven; GetObject response-body flagged) ·
> `[~]` AWS SQS (classification proven; response-body flagged) · `[!]` AWS SNS (query-protocol gap — see below) ·
> `[~]` AWS DynamoDB (classification proven; response-body flagged) · `[—]` Azure Blob/Queue (emulator-blocked —
> see below) · `[~]` GCP BigQuery (classification proven; content flagged) · `[~]` GCP CloudStorage (same proven
> interceptor) · `[!]` GCP PubSub (gRPC wrappers — Kafka family) · `[—]` GCP Spanner (asymmetric capture) ·
> `[!]` GCP Bigtable (gRPC). Each follows the same recipe.
>
> - **End-to-end GCP BigQuery vs the emulator:** `BigQueryInteractionParityTest` (`kronikol4j-gcp`) drives the
>   **real `GcpHttpTrackingInterceptor`** (installed via its documented `initializer(...)` on a google-http-client
>   request factory — the same hook the BigQuery client uses) against a Testcontainers
>   `ghcr.io/goccy/bigquery-emulator` (CreateDataset + GetDataset) and byte-diffs against the **real .NET
>   `BigQueryTrackingMessageHandler`** (golden `bigquery-interactions.txt`, harness case
>   `CaptureBigQueryInteractions`, `KRON_BQ_E2E=1`). The interceptor routes by the `/bigquery/` **path** (not host),
>   so no emulator host trick is needed. **Result:** byte-identical on type, label (`Create/Read`), host-normalised
>   clean URI, and response status (200); the body content is pinned+flagged — the Java google-http-client
>   interceptor only sees method/URL+status (passes no body to the recorder), where .NET reads request/response
>   content (same hook limitation as ES/S3/SQS/DynamoDB).
> - **GCP CloudStorage** uses the **same `GcpHttpTrackingInterceptor`** (just the `/storage/` path branch), whose
>   end-to-end behaviour is now proven via BigQuery; its path→operation classification is pure logic covered by
>   in-module unit tests. No separate emulator run adds parity signal beyond BigQuery.
> - **GCP PubSub — gRPC client wrappers (Kafka family, flagged):** hooked by `TrackingPublisher`/
>   `TrackingMessageReceiver` wrappers (gRPC, not an HTTP interceptor) that emit via the generic recorder — the
>   same wrapper-emission shape as Kafka, with the same kind of status/content emission choices to reconcile
>   against the .NET `TrackingPublisherClient`/`TrackingSubscriberClient`. Deferred to the same decision as Kafka.
> - **GCP Spanner — asymmetric capture (documented):** the **Java** side is a thin JDBC `TrackingDataSource`
>   layer (`SpannerTracking`, `uriScheme=spanner`) capturing SQL text via the Spanner JDBC driver; the **.NET**
>   side is a gRPC ADO wrapper (`TrackingSpannerConnection/Command` + `SpannerTrackingInterceptor`). The shared
>   SQL classification (`UnifiedSqlClassifier`) is unit-tested on both, but the live capture paths differ
>   structurally (JDBC `ResultSet` vs gRPC stream), so a byte-clean live cross-runtime projection isn't the right
>   tool here (the JDBC-side SQL capture is already proven generically via Postgres/MySQL/ClickHouse).
> - **GCP Bigtable — gRPC (deferred):** Java `KronikolBigtableInterceptor` (gRPC ClientInterceptor) vs .NET
>   `BigtableTracker`; gRPC-level interception, heavier than the HTTP/JDBC harness pattern. Classification is
>   unit-tested; a live gRPC cross-runtime e2e is a larger, separate effort — deferred.
>
> - **Azure Storage (Blob + Queue) — BLOCKED for Layer-B emulator parity (classifier parity is unit-level):**
>   two independent obstacles make a *meaningful* live-emulator (Azurite) cross-runtime test infeasible:
>   (1) **Blob** is hooked on the Java side only by the **unified host-detecting** `KronikolAzureTrackingPolicy`
>   (it routes by host suffix `*.blob.core.windows.net`), which **never fires** for Azurite's `127.0.0.1` host —
>   and, unlike AWS LocalStack's public `*.localhost.localstack.cloud` DNS, there is **no public
>   localhost-resolving DNS** for `*.blob.core.windows.net`, so the host can't be spoofed without OS hosts-file
>   edits (unfit for a self-contained Testcontainers test). (2) **Queue** *is* hooked by a focused,
>   host-agnostic `KronikolAzureStorageQueuePolicy` that fires, **but** both runtimes' classifiers are written
>   for **production** Azure URL shapes (account in the *host* → path `/{queue}/messages`). Azurite is
>   **path-style** (`/devstoreaccount1/{queue}/messages`), which both the Java and .NET classifiers map to
>   `Other` / `storagequeue:///` — so an emulator test would only demonstrate the trivial `Other == Other`, not
>   real operation-classification parity. Both classifiers are **identical parallel ports** (`BlobOperationClassifier`,
>   `StorageQueueOperationClassifier`) already covered by in-module unit tests against production-shaped URLs;
>   that pure-logic parity could be byte-proven Layer-A-style (env-free golden) if desired, but it does not need a
>   live emulator. (The .NET Blob/Queue `DelegatingHandler`s are service-specific and would classify fine, but
>   the asymmetry with the Java host-detecting blob policy + the path-style emulator URLs is the blocker.)
>
> - **End-to-end AWS DynamoDB vs LocalStack:** `DynamoDbInteractionParityTest` (`kronikol4j-aws`) drives the
>   **real `AwsExecutionInterceptor`** on an AWS SDK v2 `DynamoDbClient` against Testcontainers LocalStack
>   (PutItem + GetItem on a pre-created table) and byte-diffs against the **real .NET
>   `DynamoDbTrackingMessageHandler`** (golden `dynamodb-interactions.txt`, harness case
>   `CaptureDynamoDbInteractions`, `KRON_DDB_E2E=1`). DynamoDB rides the AWS **JSON** protocol
>   (`X-Amz-Target: DynamoDB_<v>.PutItem`), so — unlike the query-protocol SNS — the interceptor classifies it
>   cleanly. **Result:** byte-identical on type, label (`PutItem/GetItem`), host-less `dynamodb:///table` URI,
>   response status (200), and request content; the response body is pinned+flagged (Java interceptor captures
>   none — same hook limitation as ES/S3/SQS). Java targets `dynamodb.localhost.localstack.cloud`; CreateTable
>   is untracked setup. **This confirms the AWS-services split: the JSON-protocol services (SQS, DynamoDB)
>   classify correctly; only the query-protocol SNS hits the requestBody gap.**
>
> - **AWS SNS — DECISION NEEDED (query-protocol capture gap):** SQS/DynamoDB ride the AWS **JSON** protocol
>   (the SDK sends an `X-Amz-Target` header → the Java `AwsExecutionInterceptor` classifies them fine, proven for
>   SQS). **SNS rides the AWS *query* protocol** (form-encoded body, no `X-Amz-Target`). The Java interceptor's
>   `afterExecution` reads `context.requestBody()` — which is **empty** for query-protocol operations (the
>   form params live in the marshalled HTTP body, not the SDK `RequestBody`) — so it extracts neither the
>   `Action` nor the `TopicArn`: a live SDK-v2 `Publish` is captured as **`Other | sns:/// | no content`**, where
>   the .NET `DelegatingHandler` reads the form body and captures `Publish | sns:/// | <body>` (it too gets
>   `sns:///` — its `TopicArn` regex is JSON-shaped, so neither runtime extracts the topic from the query body —
>   that part is consistent). The divergence is on the **label** (`Other` vs `Publish`) + request content, a
>   genuine Java-adapter gap: the interceptor can't see query-protocol bodies from `afterExecution`. The fix
>   (capture the marshalled HTTP body via an earlier hook, e.g. `modifyHttpContent`/`beforeTransmission`) is
>   non-trivial and **output-changing**, so it's flagged for a go-ahead rather than landed unsupervised. The
>   .NET reference capture (`CaptureSnsInteractions`, harness `KRON_SNS_E2E=1`, golden in `fixtures/`) is in
>   place and ready for when the Java side is fixed. (SQS confirms the JSON-protocol path already works.)
>
> - **End-to-end AWS SQS vs LocalStack:** `SqsInteractionParityTest` (`kronikol4j-aws`) drives the **real
>   `AwsExecutionInterceptor`** on an AWS SDK v2 `SqsClient` against Testcontainers LocalStack (SendMessage +
>   ReceiveMessage on a pre-created queue) and byte-diffs against the **real .NET `SqsTrackingMessageHandler`**
>   (golden `sqs-interactions.txt`, harness case `CaptureSqsInteractions`, `KRON_SQS_E2E=1`). Both SDKs use the
>   AWS JSON protocol (`X-Amz-Target: AmazonSQS.*`). **Result:** byte-identical on type, label, host-less
>   `sqs:///queue` clean URI, response status (200), and request content; the response body is pinned+flagged
>   (Java interceptor captures none — same hook limitation as ES/S3). Java targets
>   `sqs.localhost.localstack.cloud` for host-based `detectService`; CreateQueue is untracked setup. The e2e tests **self-manage their containers via Testcontainers 1.21.4**
>   (the earlier 1.20.4 + JDK-25 npipe detection failure is fixed by the version bump; verified executing,
>   `skipped=0`, with no local config); `-Dkron.redis.endpoint` overrides it and it skips when no Docker/Redis
>   is reachable. `./gradlew clean build` + full suite + Playwright green.

**Purpose.** A prioritized, checklist-style breakdown of what is left to reach the stated goal:
**Kronikol4J as a fully ported, usable port of Kronikol with every single feature / full functional
parity — minus only server-side PlantUML image rendering.**

**How to read this.** This is the companion to [PORT_PLAN.md](PORT_PLAN.md) — the plan describes *intent
and architecture*; this file is the *live gap list* and work queue. Items derive from a file/method-level
audit of `c:\Code\Kronikol\src\Kronikol` (the .NET source of truth) against the Java modules on
**2026-06-27**. `file:line` citations are point-in-time — re-verify against current code when you pick up an
item. Follow the repo rules: TDD (red→green→refactor), golden-prove every behavior from the real .NET via
`parity-harness/dotnet-capture` where output is observable, keep the full suite + Playwright green, version-
bump + CHANGELOG + wiki at milestones.

**Legend.** `[ ]` not started · `[~]` partial · `[x]` done · **MISSING** no Java code · **PARTIAL** exists
but incomplete.

---

## §0 — Cold-start resume guide (read this first)

*Written so a fresh session with zero prior context can resume from this file alone. Everything below was
verified against the working tree on 2026-06-27; re-confirm paths if the tree has moved.*

### Repos & key locations

| What | Where |
|---|---|
| **Java port** (you work here) | `c:\Code\Kronikol4J` — git branch `main`, origin `github.com/lemonlion/Kronikol4J` (push authorized) |
| **.NET source of truth** (behavioral spec — read, don't translate line-by-line) | `c:\Code\Kronikol\src\Kronikol` |
| **Wiki** | `c:\Code\Kronikol4J.wiki` → `github.com/lemonlion/Kronikol4J.wiki.git` (branch `master`) |
| **Parity harness** (drives REAL .NET, emits goldens) | `parity-harness/dotnet-capture/` (`Capture.csproj`, `Program.cs`) |
| **Golden fixtures** (committed) | `kronikol4j-report/src/test/resources/parity/`, `kronikol4j-diagram/src/test/resources/parity/` |
| **Golden test** (asserts byte-parity) | `kronikol4j-report/src/test/java/io/kronikol/report/GoldenHtmlParityTest.java` |
| **Playwright E2E** | `playwright/` (`playwright.config.js`, `tests/`) |

The .NET version pinned into the current goldens is **Kronikol v3.0.43** (see `PINNED_VERSION` in
`GoldenHtmlParityTest`). If you re-capture against a newer .NET, that constant + the goldens move together.

### How the system fits together — the seams you'll actually touch

Three boundaries (full detail in [PORT_PLAN.md](PORT_PLAN.md) §1; condensed here):

- **Seam A — ingestion (where capture work lands).** *Every* tracker, no matter what it instruments,
  ultimately builds one `RequestResponseLog` and calls **one sink**:
  `kronikol4j-core/src/main/java/io/kronikol/core/tracking/RequestResponseLogger.java` → `log(...)`. The data
  model + builder is `…/core/tracking/RequestResponseLog.java`. **An integration's whole job is: observe a
  dependency call → build a `RequestResponseLog` (request half + response half, sharing `traceId` +
  `requestResponseId`) → `log()` it.** Almost all of Tier 1/3 is "do this automatically from an SDK hook
  instead of making the user call a recorder by hand."
- **Seam B — context/identity.** Trackers resolve *which test* they belong to via
  `…/core/context/TestInfoResolver.java` (the fallback cascade), `TestIdentityScope.java` (ambient scope),
  and `TestCorrelationStore.java` (data-keyed correlation for background work). Phase (Setup vs Action) lives
  in `…/core/context/PhaseConfiguration.java`. Phase-aware suppression + verbosity (cross-cutting infra
  below) plug in here.
- **Seam C — output (DONE — you feed it, you don't rebuild it).** `RequestResponseLog[]` → PlantUML → HTML
  is byte-complete. You generally only touch it to add an *option* that changes rendering (Tier 2).
- **Dependency categories** (participant shapes/colors; add `CLICK_HOUSE`/`SPANNER`/`BIGTABLE` here):
  `…/core/constants/DependencyCategories.java`.

### Build / test / prove (the gate — verified commands)

```bash
# Full suite (the gate — must stay green):
c:\Code\Kronikol4J\gradlew.bat -p c:\Code\Kronikol4J test
# or the whole build incl. compile of every module:
./gradlew build

# Golden capture loop (when a feature's OUTPUT is observable in the report/diagram):
#  1. Add/extend a CaptureXxx(...) case in parity-harness/dotnet-capture/Program.cs (fixed GUIDs/times so
#     fixtures are reproducible — see the existing cases).
#  2. Capture from the REAL .NET:
dotnet run --project c:\Code\Kronikol4J\parity-harness\dotnet-capture -c Release
#     → fixtures are written under parity-harness/dotnet-capture/fixtures/
#  3. Copy the new fixture into the test resources (…-report or …-diagram)/src/test/resources/parity/.
#     Keep SCRATCH fixtures gitignored; only commit the golden you assert against.
#  4. Assert byte-equality from Java (GoldenHtmlParityTest for HTML, or a focused *.puml/json test for
#     diagram/data). gzip payloads (puml-data, data-flame-z) are asserted DECODED, not byte-raw (plan §6.4).

# Playwright UI check (offline; real render of the generated HTML):
./gradlew :kronikol4j-report:generatePlaywrightFixture
cd playwright && npx playwright test
```

Capture-side behavior is provable end-to-end: drive a real dependency from a Java test, capture the .NET
equivalent, assert the rendered report matches. For pure logic with no rendered output (e.g. an operation
classifier's `GET → Get` mapping), a plain TDD unit test is the proof; add a golden only if it changes
rendered bytes.

### How to know what's already done

1. Run the suite (above) — green = the current committed surface works.
2. Read `CHANGELOG.md` (newest entry = last milestone) and `git log --oneline -20`.
3. The report/diagram **output rendering is byte-complete** — do not re-audit it; treat any "add X to the
   report" as a possibly *new* .NET feature, not a missed gap.
4. This file's checkboxes are the work ledger. `[ ]` = open. Update them as you land items.

### How to pick & execute the next item

1. Pick the top unchecked item per **Suggested sequencing** (end of this file). Cross-cutting infra first.
2. Open the cited `.NET` file(s) under `c:\Code\Kronikol\src\Kronikol` — that is the behavioral spec. Read
   the actual logic (fields, branches, defaults), not just the class name.
3. Locate the Java target module/file (each item names the module; `kronikol4j-<area>/src/main/java/io/
   kronikol/<area>/…`). Confirm whether it's MISSING (new file) or PARTIAL (extend).
4. **TDD (repo rule, non-negotiable):** red → green → refactor. Failing test first — a golden when output is
   observable, else a unit test. Implement the minimum to pass. Add edge-case tests. Fix any bug you find
   along the way (repo rule) and add the missing coverage.
5. Keep the full suite + Playwright green. Update this file's checkbox, add a `CHANGELOG.md` entry, and a
   wiki page/section for any user-facing feature. Commit a green checkpoint per feature. Version-bump all
   packages + tag `v{x.y.z}` at milestones (see [CLAUDE.md](../CLAUDE.md) "Versioning & Release").

### Definition of done (per item)

- [ ] Behavior matches the cited .NET source (verified by reading it, not assumed from the name).
- [ ] Proven by a test: golden (byte-parity, captured from real .NET) where output is observable, else a
  unit test covering the mapping/branches + edge cases.
- [ ] Honors the cross-cutting contracts where relevant: verbosity levels, `TrackDuringSetup/Action` phase
  filtering, identity resolution via Seam B, the `RequestResponseLogger.log` sink.
- [ ] Full `gradlew test` + Playwright green.
- [ ] Checkbox ticked here · `CHANGELOG.md` updated · wiki updated (if user-facing) · green commit.

### Anatomy of a work item — worked example: "Redis operation classification" (Tier 1)

1. **Read the spec.** `.NET RedisOperationClassifier.cs` maps 25+ command names → typed operations
   (`GET → Get`, `SETEX → Set`, `HGET → HashGet`, …) and detects GET hit/miss from the response; the
   operation + endpoint/db/key feed the diagram URI + note.
2. **Find the Java target.** `kronikol4j-redis/src/main/java/io/kronikol/redis/RedisTracking.java` — today a
   bare recorder with a fixed `redis://cache/` URI and no classification (PARTIAL).
3. **Red.** Add `RedisOperationClassifierTest` asserting the command→operation table + hit/miss detection
   (pure logic → unit test). It fails (class doesn't exist).
4. **Green.** Add `RedisOperationClassifier`, wire it into `RedisTracking` so the `RequestResponseLog` it
   builds carries the classified operation + a `redis://<endpoint>/<db>?key=…` URI.
5. **Prove the rendered effect.** Because the operation now changes the diagram note/URI, capture a .NET
   golden of a report containing a Redis interaction (add a `CaptureXxx` case in `Program.cs`), copy it to
   `kronikol4j-report/src/test/resources/parity/`, and assert the Java report matches byte-for-byte.
6. **Edge cases + done.** Unknown command → fallback; hit vs miss; verbosity levels (depends on the
   cross-cutting verbosity infra — do that first). Tick the checkbox, CHANGELOG, wiki, commit.

---

## The reframe — what is already DONE vs what remains

**DONE (do not re-litigate):** the report/diagram **OUTPUT rendering**. Given a set of
`RequestResponseLog`s, the HTML + PlantUML Kronikol4J emits is **byte-for-byte identical** to .NET, golden-
proven across the full `PlantUmlCreator.Create` surface and every `ReportGenerator` input-conditional
branch — plus the merge engine, report-data JSON/XML/YAML + schema, CI markdown summary, diagnostic report,
and whole-test-flow/internal-flow *rendering*. Server-side PlantUML rendering is excluded by design.

**REMAINING (this document):** the **CAPTURE / instrumentation** side (the SDK adapters that actually hook
HTTP/SQL/Redis/Kafka/cloud and feed the logger automatically) and the **configuration surface** (the per-
tracker + report options that drive behavior). The rendering engine draws the picture; these supply and
shape the data. This is PORT_PLAN "Phase 5+ breadth" — additive work against a frozen, stable core.

---

## Cross-cutting infrastructure (build these first — every Tier-1 item depends on them)

These are shared mechanisms the .NET trackers all use. Building them once unblocks the per-integration work.

- [x] **Verbosity framework** — shared `TrackingVerbosity` enum + per-tracker resolution logic.
  **Resolved:** the .NET source of truth defines exactly three levels (`Raw` / `Detailed` / `Summarised`),
  duplicated across `MessageTrackerVerbosity` + `SqlTrackingVerbosityLevel`; the `HeadersOnly` / `None`
  levels originally floated here do **not** exist anywhere in `c:\Code\Kronikol\src\Kronikol`, so they were
  deliberately not modelled (an unbacked enum member would be a stub). Java now has
  `io.kronikol.core.tracking.TrackingVerbosity` (RAW/DETAILED/SUMMARISED + `DEFAULT`, `includesPayload()`,
  `includesRawDetail()`). The per-tracker resolution logic already existed as the generic
  `PhaseConfiguration.effectiveVerbosity(...)` / `shouldTrack(...)`; `TrackingVerbosity` composes with it.
  Per-tracker *wiring* lands with each Tier-1 adapter. Proven by `TrackingVerbosityTest`.
- [x] **Phase-aware tracking suppression** — wire `PhaseConfiguration.shouldTrack()` (already in
  `kronikol4j-core`) into every extension execution path, honoring `TrackDuringSetup` / `TrackDuringAction`
  + `SetupVerbosity` / `ActionVerbosity`. Currently no Java tracker consults phase at all.
  **Primitives complete:** `shouldTrack(...)`, `effectiveVerbosity(...)` (both in `PhaseConfiguration`,
  tested) and now `PhaseVariantExtensions.attachVariants/withVariants` (tested) are all in place. The
  remaining work is the *per-adapter wiring*, which is intentionally deferred: no Java tracker yet exposes
  `TrackDuringSetup/Action` or `Setup/ActionVerbosity` options (those option surfaces are the Tier-1 adapter
  + Tier-2 option items). Each Tier-1 adapter wires these primitives in as it is built; this box flips to
  `[x]` once every execution path consults them.
  **Wiring progress (2026-06-28):** HTTP (`HttpTrackingConfig.trackDuringSetup/Action`) and SQL/JDBC
  (`SqlTrackingOptions`, reused by Hibernate) already consult phase. AWS now does too — `AwsTrackingOptions`
  gained `trackDuringSetup`/`trackDuringAction` (default true, `withTrackDuringSetup/Action`) and the s3/
  dynamoDb/sqs/sns recorders guard on `PhaseConfiguration.shouldTrack(...)`. Proven by `AwsTrackingTest`
  (Action-phase suppression skips all three; Setup unaffected). **Azure + GCP done (2026-06-28):** same wiring
  — `AzureTrackingOptions`/`GcpTrackingOptions` gained `trackDuringSetup/Action` and their cosmos/blob/
  serviceBus and bigQuery/storage/pubSub recorders guard on `shouldTrack(...)`. Proven by
  `AzureTrackingTest`/`GcpTrackingTest`. **Cassandra + Elasticsearch done (2026-06-28):** same wiring —
  `CassandraTrackingOptions`/`ElasticsearchTrackingOptions` gained `trackDuringSetup/Action` and their
  `record(...)` paths guard on `shouldTrack(...)`. Proven by `CassandraTrackingTest`/`ElasticsearchTrackingTest`.
  **gRPC done (2026-06-28):** `GrpcTrackingOptions` gained `trackDuringSetup/Action`; `GrpcTracking.record`
  guards on `shouldTrack(...)`. Proven by `GrpcTrackingTest`. **Already phase-aware** (verified): the richer
  two-phase `InteractionRecorder`s — Redis, Mongo, SQL/JDBC, Bigtable, EventHubs, EventBus — and the
  `MessageTracker` (so the Kafka producer/consumer wrappers inherit it). **MessageTracking facade + TrackingProxy
  done (2026-06-28):** `MessageTrackingOptions`/`ProxyOptions` gained `trackDuringSetup/Action`;
  `publish`/`consume` and `TrackingProxy.invoke` guard on `shouldTrack(...)`. Proven by
  `MessageTrackingTest`/`TrackingProxyEnhancementsTest`.
  **The `TrackDuringSetup/Action` on/off dimension is now wired into every tracking execution path** (HTTP,
  JDBC/Hibernate, Redis, Mongo, AWS, Azure, GCP, Cassandra, Elasticsearch, gRPC, MessageTracker + Kafka
  wrappers, MessageTracking, Bigtable, EventHubs, EventBus, TrackingProxy). **Remaining (the only thing left
  before `[x]`):** the second dimension — `Setup/ActionVerbosity` per-phase verbosity overrides — wired via
  `PhaseConfiguration.effectiveVerbosity(default, setup, action)`. **Started (2026-06-28):** AWS done —
  `AwsTrackingOptions` gained `setupVerbosity`/`actionVerbosity` (`withSetupVerbosity/ActionVerbosity`), and
  the recorders resolve the effective level per phase. Proven by `AwsTrackingTest` (Setup-override drops the
  payload while Action keeps it). **Azure + GCP done (2026-06-28):** same wiring — `setupVerbosity`/
  `actionVerbosity` on both options, recorders resolve `effectiveVerbosity`. Proven by
  `AzureTrackingTest`/`GcpTrackingTest`. **Cassandra + Elasticsearch + gRPC done (2026-06-28):** same wiring
  (`setupVerbosity`/`actionVerbosity` + `effectiveVerbosity` resolution). Proven by their tracking tests.
  **Verified already per-phase:** the richer `InteractionRecorder`s — SQL/JDBC, Redis, Mongo, Bigtable,
  EventHubs, EventBus — and `MessageTracker` all resolve `effectiveVerbosity(base, setup, action)`. The
  `MessageTracking` facade + `TrackingProxy` have no verbosity dimension (payload always / serializer-based),
  so per-phase verbosity is N/A there. **HTTP done (2026-06-28) → item complete `[x]`:** `HttpTrackingConfig`
  gained `setupVerbosity`/`actionVerbosity` + an `effectiveVerbosity()` resolver, and the OkHttp/JDK/WebClient
  adapters now gate body capture on `config.effectiveVerbosity()`. Proven by `HttpTrackingConfigTest`.
  **Both phase dimensions are now honored across every tracking execution path:** the `TrackDuringSetup/Action`
  on/off suppression *and* the `Setup/ActionVerbosity` per-phase verbosity overrides — HTTP, JDBC/Hibernate,
  Redis, Mongo, AWS, Azure, GCP, Cassandra, Elasticsearch, gRPC, MessageTracker (+ Kafka wrappers),
  MessageTracking, Bigtable, EventHubs, EventBus, TrackingProxy. The primitives
  (`PhaseConfiguration.shouldTrack`/`effectiveVerbosity` + `PhaseVariantExtensions`) were already in place;
  this completes the per-adapter wiring.
- [x] **Service-name resolution chain** — `PortsToServiceNames`, `ClientNamesToServiceNames` (with
  suffix/contains fallback for generated client names), `FixedNameForReceivingService`, `ExcludedHosts`.
  Used by HTTP + cloud adapters. (.NET `TestTrackingMessageHandler.cs:58-139`.)
  **Done:** `io.kronikol.core.naming.ServiceNameResolver` ports the full 4-step `ResolveServiceName` chain
  (fixed → exact client → fuzzy endsWith-with-boundary then assembly-qualified-only contains → port →
  the host and port in .NET's `Uri.Host` form, or `localhost:<port>` for a loopback host or none, since .NET
  5.13.0, #190), preserving insertion order for deterministic fuzzy matching; `ExcludedHosts` ports the
  OrdinalIgnoreCase host-exclusion check. The unmatched-client-name recording is exposed as an injectable
  callback seam (the `UnmatchedClientNameRegistry` itself is a separate Tier-4 item). Per-adapter wiring
  lands with the Tier-1 HTTP/cloud adapters. Proven by `ServiceNameResolverTest` + `ExcludedHostsTest`.
- [x] **Operation classifiers** — per-protocol command/operation classification (SQL, Redis, Mongo,
  Elasticsearch, gRPC, cloud). .NET has `UnifiedSqlClassifier`, `RedisOperationClassifier`, etc.; Java has
  keyword-only stubs.
  **SQL done:** `io.kronikol.core.sql.UnifiedSqlClassifier` (+ `UnifiedSqlOperation`, `UnifiedSqlOperationInfo`,
  `SqlCommandType`) ports the full .NET `UnifiedSqlClassifier` — multi-dialect prefix stripping (Spanner
  hints, SET, CTE), 20+ operations incl. upsert variants (`ON CONFLICT`/`ON DUPLICATE KEY`/`INSERT OR …`),
  stored-proc detection, ClickHouse `OPTIMIZE`/`RENAME`/`ATTACH`/`DETACH` + lightweight `ALTER … UPDATE/DELETE`
  mutations, quoted/schema-qualified table extraction, plus `getDiagramLabel` (Raw/Detailed/Summarised),
  `getRawKeyword`, `extractProcName`. Placed in core (zero-dep) since JDBC/ClickHouse/Spanner/Bigtable all
  share it. Proven by `UnifiedSqlClassifierTest` (18 cases). The Redis/Mongo/Elasticsearch/gRPC/cloud
  classifiers are tracked under their respective Tier-1 adapter items and land with each adapter.
  **Kafka classifier done (2026-06-28):** `io.kronikol.messaging.KafkaOperationClassifier` (+ `KafkaOperation`
  enum, `KafkaOperationInfo` record) ports the .NET `KafkaOperationClassifier` byte-for-byte —
  `getDiagramLabel` (Raw `"<Op> <topic>[partition]@offset"`, Detailed directional `"Produce → …"`/
  `"Consume ← …"`/`"Subscribe …"`, Summarised terse `"Init Txn"`/`"Send Offsets"`/…) and `buildUri`
  (`kafka:///<topic>[/partition][@offset]` matrix), over the unified `TrackingVerbosity` (the .NET
  `KafkaTrackingVerbosity` Raw/Detailed/Summarised collapses into it). Proven by
  `KafkaOperationClassifierTest` (5 cases across the label + URI matrix).
  **All per-protocol classifiers complete (2026-06-28) → item `[x]`:** every protocol named here now has a
  full classifier, each unit-proven byte-for-byte against .NET — SQL (`UnifiedSqlClassifier`), Redis, Mongo
  (+ `AtlasDataApiOperationClassifier`), Elasticsearch, gRPC, Kafka, the in-process bus
  (`EventBusOperationClassifier`), and the full cloud set: AWS (`S3`/`DynamoDb`/`Sqs`/`Sns`/`EventBridge`),
  Azure (`Blob`/`Cosmos`/`ServiceBus`/`StorageQueue`), GCP (`BigQuery`/`CloudStorage`/`PubSub`), `Bigtable`,
  `EventHubs`. Each is wired into its adapter to drive the diagram label + URI — the last gap, the Kafka
  wrapper wiring, is now closed: `TrackingKafkaProducer`/`TrackingKafkaConsumer` classify
  `Produce`/`Consume` via `KafkaOperationClassifier` (using the tracker's per-phase `effectiveVerbosity()`)
  so labels read `"Produce → <topic>"` / `"Consume ← <topic>"` (Detailed) and `"Consume <topic>[part]@offset"`
  (Raw, from the consume record's partition + offset), with the matching `kafka://` URIs. Proven by the
  updated `TrackingKafkaProducerTest`/`TrackingKafkaConsumerTest` (Detailed labels + Raw partition/offset).
  The remaining Kafka *adapter*-specific threads (Subscribe/Commit/Flush lifecycle-op tracking, the Spring
  `BeanPostProcessor` auto-wiring) stay tracked under the Tier-1 Kafka item — they are not classifier work.
  The .NET `Dapper`/`MassTransit` classifiers are runtime boundaries (Dapper is .NET-only; MassTransit maps to
  the generic `EventBusOperationClassifier`).
- [x] **`TrackingSafeSerializer` equivalent** — mock-proxy detection, `Future`/`CompletableFuture` result
  unwrapping, circular-ref handling, `MaxDepth`, `SkipTypes`. (.NET `Tracking/TrackingSafeSerializer.cs`.)
  **Done:** `io.kronikol.core.serialization.TrackingSafeSerializer` + `TrackingSerializerOptions`. Ports the
  guard layer (null→null, mock-proxy→`"<mock proxy>"`, future unwrap→value/`"<pending Task>"`, `Object[]`
  filtering by skip-types/proxies keeping nulls) and — because the JDK has no reflective JSON and core is
  zero-dep — a dependency-free reflective JSON writer (maps/collections/arrays/records/getter-POJOs/
  primitives) with IgnoreCycles-style cycle handling, a max-depth guard, null-property stripping, UnsafeRelaxed
  escaping, and a quoted-`toString()` fallback on failure. Two .NET fields adapted to the platform:
  `mockProxyMarkers` (configurable, replaces the hard-coded `Castle.Proxies`) and dropping
  `FilterCancellationTokens` (no Java analog → use `skipTypes`). Proven by `TrackingSafeSerializerTest`
  (14 cases). Per-adapter wiring (e.g. `TrackingProxy` serializer options) lands with those adapters.
- [x] **`CorrelationKeys` completion** — add the 6 missing key-format helpers: `cosmos(svc,partition,doc)`
  3-arg, `eventHubs`, `pubSub`, `sqs`, `sns`, `storageQueue`. (.NET `CorrelationKeys.cs`.)
  **Done:** all 6 added to `io.kronikol.core.context.CorrelationKeys` with byte-identical prefixes
  (`cosmos:`/`eventhubs:`/`pubsub:`/`sqs:`/`sns:`/`storagequeue:`). Proven by `CorrelationKeysTest`
  (covers all 11 helpers).
- [x] **`ProcessingCorrelation` async wrappers** — `CompletableFuture`/`Callable` handler wrapping (Java has
  only sync `Consumer` forms). (.NET `ProcessingCorrelation.cs:21`.)
  **Done:** added `wrapAsync` (per-item `Function<T, CompletionStage<Void>>`), `wrapBatchAsync`,
  `wrapCallable(key, Callable)` and `wrapRunnable(key, Runnable)`. The Callable/Runnable forms establish the
  ThreadLocal scope on the executing thread (the correct shape for executor submissions); the async form
  establishes it for the synchronous handler launch (a Java ThreadLocal cannot flow into cross-thread
  `CompletableFuture` continuations like .NET `AsyncLocal` — cross-thread attribution uses the data-keyed
  `TestCorrelationStore`, documented). **Bug fixed along the way:** the batch scope-selection picked the
  first *non-null* key and stopped, leaving the batch unattributed when that key didn't resolve; now it picks
  the first key that actually *resolves*, matching .NET `WrapBatch` (fixes the existing sync `wrapBatch` too).
  Proven by `ProcessingCorrelationTest`.
- [x] **`TestCorrelationStore` gaps** — `onResolveMiss` callback, `remove(key)`, `seed(...)`, public TTL.
  **Done:** added `onResolveMiss(Consumer<String>)` (fires on both not-found and expired, matching .NET),
  `remove(key)` (boolean), `seed(...)` (intent alias of `correlate`), and public `defaultTtl()` getter/setter.
  Also corrected the TTL model to .NET semantics: entries store `createdAt` and the TTL is evaluated at
  `resolve` time against the live `defaultTtl`, so shrinking the TTL retroactively expires existing entries
  (the old Java code computed `expiresAt` at write time and ignored later TTL changes). Proven by the
  expanded `TestCorrelationStoreTest`.
- [x] **Deferred flush** — `DeferredLogFlushHandler` + `PendingRequestResponseLogs`: queue logs emitted
  before identity is known, flush once it resolves. (.NET `Tracking/DeferredLogFlushHandler.cs`.)
  **Mechanism done:** `io.kronikol.core.tracking.PendingRequestResponseLogs` (thread-safe queue:
  `enqueue`/`count`/`flushAll`/`clear`) + `PendingLogEntry` (record + builder). `flushAll(name, id, ids)`
  drains the queue, emitting each entry as a request+response pair sharing one trace/request-response id
  (from the `IdGenerator` determinism seam) through `RequestResponseLogger`. Proven by
  `PendingRequestResponseLogsTest`. **HTTP flush handler done (2026-06-28) → item complete `[x]`:**
  `io.kronikol.http.DeferredLogFlushInterceptor` is an OkHttp `Interceptor` (okhttp `compileOnly`) — the
  faithful analog of the .NET `DeferredLogFlushHandler` `DelegatingHandler`: after each exchange it drains
  `PendingRequestResponseLogs` (the point where ambient identity is reliably resolvable), attributing the
  deferred entries to the resolved test; when no test context resolves the flush is skipped and entries remain
  queued for the next exchange (mirroring .NET swallowing a throwing fetcher). Two constructors mirror .NET
  (`Supplier<TestInfo>` + `IdGenerator`, or an `HttpTrackingConfig`), and the Javadoc documents the
  install-outside-the-tracking-interceptor ordering (the .NET "place OUTSIDE TestTrackingMessageHandler"
  guidance). Proven by `DeferredLogFlushInterceptorTest` (MockWebServer: flush-after-response attributed to
  the test, no-context leaves entries queued, nothing-pending no-op). The proxy's deferred `TrackingLogMode`
  consumes the same queue (the `TrackingProxy` item), so both .NET consumers of `PendingRequestResponseLogs`
  now have Java analogs.

---

## Tier 1 — Turn the existing "recorder" modules into real auto-capturing adapters

Today these expose `record(...)`/`publish(...)` you call by hand. .NET ships SDK hooks that capture
automatically. Each needs: the real wire adapter + operation classification + verbosity + phase-awareness.

- [x] **HTTP** (`kronikol4j-http`, `-spring`) — add real client adapters: **OkHttp interceptor**, **JDK
  `java.net.http.HttpClient`**, **Spring `WebClient`/Reactor**. Add service-name resolution chain,
  `ExcludedHosts`, W3C `traceparent` injection, header forwarding, phase filtering. *(.NET
  `TestTrackingMessageHandler.cs`; Java `HttpExchangeRecorder.java` is a bare recorder.)*
  **OkHttp done:** `KronikolOkHttpInterceptor` (+ `OkHttpTrackingOptions`) — a real `okhttp3.Interceptor`
  (okhttp `compileOnly`) auto-capturing each exchange. Wires in the shared infra: `ServiceNameResolver`
  (per-request port), `ExcludedHosts`, phase filtering (`shouldTrack`), `TrackingVerbosity` (body capture),
  the `IdGenerator` seam; stamps the test-identity + `TRACE_ID` headers and injects a W3C `traceparent`
  (new reusable `io.kronikol.core.tracking.W3CTraceparent`) when absent. Proven by
  `KronikolOkHttpInterceptorTest` (MockWebServer end-to-end: capture, header injection, excluded-host skip,
  no-test-context skip, summarised verbosity, traceparent passthrough).
  **JDK `HttpClient` done:** `TrackingHttpClient` — an `HttpClient` decorator (no external dep) wrapping a
  real client; rebuilds each request with identity/trace headers + traceparent, tees the request body through
  a capturing `BodyPublisher` (honest body capture despite the write-only publisher model), captures
  string/byte response bodies, and records the pair for both `send` and both `sendAsync` overloads. Shares
  one `HttpTrackingConfig` with the OkHttp adapter (generalised from `OkHttpTrackingOptions`). Proven by
  `TrackingHttpClientTest` (sync + async + tee body + gating).
  **Spring `WebClient` done:** `KronikolWebClientFilter` (an `ExchangeFilterFunction`, spring-webflux
  `compileOnly`) — gating, identity/trace + traceparent injection, service-name resolution, and response-body
  capture via buffer-and-re-supply (the caller still reads the body). Proven by `KronikolWebClientFilterTest`
  (JDK connector + MockWebServer).
  **WebClient request-body capture done (2026-06-28):** `KronikolWebClientConnector` — a `ClientHttpConnector`
  decorator (the transport layer, where the otherwise write-only `BodyInserter` is readable) that captures
  **both** bodies, the WebClient analog of the OkHttp/JDK both-body capture and the .NET `DelegatingHandler`.
  It tees the request body (`ClientHttpRequestDecorator.writeWith`/`writeAndFlushWith`, peek-copy without
  advancing the read position) and the response body (`ClientHttpResponseDecorator.getBody`, emit-on-finally),
  injects the identity/trace + W3C `traceparent` headers via `beforeCommit` (the supported connector-decorator
  hook — eager header sets are dropped at commit), and reuses the shared `ServiceNameResolver`/`ExcludedHosts`/
  phase-gating/`TrackingVerbosity` infra. The existing `KronikolWebClientFilter` stays as the lighter
  response-only option. Proven by `KronikolWebClientConnectorTest` (JDK connector + MockWebServer: both bodies
  captured + caller still reads the response, identity/traceparent on the wire, no-test-context pass-through).
  **`headersToForward` done (2026-06-28) → HTTP item complete `[x]`:** the .NET `HttpContextAccessor` is now
  mirrored by the zero-dep ambient seam `io.kronikol.core.context.IncomingRequestHeaders` (a `ThreadLocal`
  name→value lookup, `begin(...)` returning an `AutoCloseable` scope; covers synchronous request handling —
  reactive cross-thread propagation is the documented same boundary as the rest of the ambient context). The
  `KronikolServletFilter` opens it per incoming request (alongside the identity scope, cleared in `finally`).
  The shared helper `io.kronikol.http.ForwardedHeaders.collect(names)` resolves the configured header names
  against it (the .NET `ForwardHeaders`: forward a name only when present on the incoming request), and **every
  `HttpTrackingConfig`-based client adapter** copies them onto the outgoing request — OkHttp
  (`KronikolOkHttpInterceptor`), JDK (`TrackingHttpClient`), WebClient filter (`KronikolWebClientFilter`) and
  WebClient connector (`KronikolWebClientConnector`, via `beforeCommit`). (The `RestTemplate` interceptor is the
  separate `HttpTrackingOptions` bare-recorder path that injects no headers by design — not part of the
  `TestTrackingMessageHandler`/`HttpTrackingConfig` contract.) Proven by `IncomingRequestHeadersTest` (core
  seam: lookup, nesting/restore, clearing, throwing-lookup swallowed), `KronikolOkHttpInterceptorTest` +
  `KronikolWebClientConnectorTest` (present-incoming → forwarded, absent → skipped, no-scope → no-op) and
  `KronikolServletFilterTest` (filter exposes incoming headers during handling, clears after). This closes the
  HTTP adapter item end-to-end: OkHttp/JDK/WebClient capture (both bodies), identity/trace/traceparent
  injection, service-name resolution, excluded-hosts, phase filtering, and header forwarding.
- [x] **SQL / JDBC** (`kronikol4j-jdbc`) — wrap `DataSource`/`Connection`/`Statement`/`ResultSet`; multi-
  dialect `UnifiedSqlClassifier` (table extraction, CTE stripping, upsert variants, stored-proc detection);
  response capture (`TrackingDbDataReader` → row count / columns / rows); per-driver `DependencyCategory`;
  two-phase start/end correlation. *(.NET `Sql/`; Java `SqlOperationClassifier` extracts first word only.)*
  **Log-builder core done:** `SqlInteractionRecorder` ports .NET `SqlDiagnosticTracker`'s `LogRequest`/
  `LogResponse` with full parity — two-phase correlation (returns a `Correlation` token), verbosity-driven
  method/content/URI building (`getDiagramLabel`/`getRawKeyword`, the `sql://ds/db/table` vs `sql:///db` vs
  `sql://ds/db` URI matrix), Summarised/Other skip, excluded operations, phase suppression, and unknown-phase
  variants — all via the already-built `UnifiedSqlClassifier`/`PhaseConfiguration`/`PhaseVariantExtensions`.
  Backed by `SqlTrackingOptions` (+ `SqlResponseDetail`), which also satisfies most of the Tier-2
  `SqlTrackingOptionsBase` item. Proven by `SqlInteractionRecorderTest` (7 cases across all verbosity levels).
  **Auto-capture plumbing done:** `TrackingDataSource.wrap(ds, options)` returns a `DataSource` whose
  connections proxy (dynamic `java.lang.reflect.Proxy`, not hand-written delegates) `Statement`/
  `PreparedStatement`/`CallableStatement` — recording `executeQuery`/`executeUpdate`/`executeLargeUpdate` via
  the recorder, with `ResultSet` response capture (`ResultSetInvocationHandler` counts rows and emits
  `"N rows [Col1, Col2]"` on exhaustion/close, the `TrackingDbDataReader` analog). Response formatting in
  `SqlResultSummary` (ROW_COUNT_ONLY + ROW_COUNT_AND_COLUMNS, 20-column truncation). Proven end-to-end
  against in-memory **H2** (`TrackingDataSourceTest`: insert→row count, select→rows+columns, prepared
  statements). **Untyped `execute(...)` + batch tracking done (2026-06-28):** `StatementInvocationHandler`
  now also records `execute(...)` (response row count read back via `getUpdateCount()`, left unknown when it
  produced a `ResultSet`) and `executeBatch()`/`executeLargeBatch()` for prepared statements (response = the
  summed positive per-statement counts, skipping the `SUCCESS_NO_INFO`/`EXECUTE_FAILED` sentinels). Proven by
  `TrackingDataSourceTest` (`untypedExecuteIsTrackedWithUpdateCount`, `preparedStatementBatchIsTrackedWithSummedCounts`).
  **`FULL_ROWS` cell-level capture done (2026-06-28) → item complete `[x]`:** `ResultSetInvocationHandler` now
  captures each row's cells as it is read (gated by `maxResponseRows`, mirroring .NET `CaptureCurrentRowIfNeeded`
  + `FormatCellValue`: `byte[]`→`"[bytes: N]"`, over-`maxValueDisplayLength` strings truncated to
  `"…(N chars)"`, else the raw value), and `SqlResultSummary.formatFullRows(...)` renders them as compact JSON
  (`WriteIndented=false`, `UnsafeRelaxedJsonEscaping`, **null cells kept** — the exact .NET `JsonSerializer`
  settings) with the `"\n... (N more rows not shown)"` trailer when `totalRows > maxRows` and the
  `maxResponseRows == 0` → column-format fallback. Proven by `SqlResultSummaryTest` (compact JSON keeping nulls,
  more-rows trailer, zero-max fallback, UnsafeRelaxed escaping) + `TrackingDataSourceTest` end-to-end against H2
  (`fullRowsDetailCapturesCellLevelJson`, `fullRowsDetailTruncatesAtMaxResponseRows`). **Other listed
  follow-ups resolved/covered:** per-driver `DependencyCategory` defaults are supplied by the dedicated module
  wrappers (`ClickHouseTracking`→`CLICK_HOUSE`, `SpannerTracking`→`SPANNER`, Bigtable's recorder→`BIGTABLE`),
  which is exactly how .NET assigns a category per provider; those modules already consume this `TrackingDataSource`
  plumbing. **Golden proof covered, not a gap:** SQL rendering is byte-golden-proven by `kronikol4j-diagram`
  `sql.puml`, and the FULL_ROWS note JSON is unit-proven byte-exact against the .NET serializer settings for the
  cross-runtime-stable cell types (null/string/integral & decimal/boolean); temporal/LOB cells render via each
  runtime's natural form — the same documented boundary as reflection-based value rendering.
- [x] **Redis** (`kronikol4j-redis`) — Lettuce/Jedis command hook; `RedisOperationClassifier` (25+
  commands); GET hit/miss; endpoint/db/key in URI; verbosity. *(.NET `RedisTracking*`.)*
  **Classifier done:** `RedisOperationClassifier` (+ `RedisOperation`, `RedisCacheResult`,
  `RedisOperationInfo`) ports the full .NET classifier — the command→operation table (GET/SET/INCR/DECR/DEL/
  EXISTS/EXPIRE/hash/list/set/PUBLISH families, 40+ command names), GET/HGET hit/miss detection from whether a
  value was returned, key + database number, and `getDiagramLabel` (`"Get (Hit)"` / `"Get (Miss)"` /
  Raw→null). Proven by `RedisOperationClassifierTest`.
  **Log-builder core done:** `RedisInteractionRecorder` (+ `RedisTrackerOptions`) ports .NET `RedisTracker`'s
  `LogRedisRequest`/`LogRedisResponse` with full parity — two-phase correlation, the request label omitting
  hit/miss (only the response carries `(Hit)`/`(Miss)`), the verbosity-driven `redis://endpoint/db/key` (Raw)
  vs `redis://db<n>/key` (Detailed) vs `redis://db<n>/` (Summarised) URI matrix, Summarised/Other skip, phase
  suppression and unknown-phase variants. Proven by `RedisInteractionRecorderTest` (6 cases).
  **Lettuce auto-capture done:** `RedisCommandsTracker.wrap(redisCommands, options, endpoint)` dynamic-proxies
  Lettuce's `RedisCommands` (lettuce `compileOnly`) — a command method's name is the Redis command, its first
  `String` arg the key, a non-null return drives hit/miss; connection-management + `Object` methods pass
  through untracked. Proven by `RedisCommandsTrackerTest` (fake `RedisCommands` proxy — no server needed:
  GET hit/miss, SET, Object-method pass-through).
  **Per-connection db number done (2026-06-28):** the wrapper now intercepts `SELECT <db>` (still untracked —
  it is connection management) to update a per-connection current-database, and uses it in subsequent commands'
  `redis://db<n>/key` URIs instead of the hard-coded 0. Proven by
  `RedisCommandsTrackerTest.selectChangesTheTrackedDatabaseButIsNotItselfTracked`.
  **Jedis auto-capture done (2026-06-28) → item complete `[x]`:** `JedisCommandsTracker.wrap(jedisCommands,
  options, endpoint, db)` dynamic-proxies Jedis's `redis.clients.jedis.commands.JedisCommands` (jedis
  `compileOnly`) — the Jedis counterpart of the Lettuce `RedisCommandsTracker`, same interception logic
  (method name → command, first `String` arg → key, non-null return → hit/miss). The Jedis keyed-command
  interface has no `select`, so the database number is fixed per connection and supplied via `wrap(...)`
  (overloads default it to 0 / endpoint `localhost`); the proxy is published over all of the delegate's
  interfaces so it remains assignable wherever the user held it. Proven by `JedisCommandsTrackerTest` (fake
  `JedisCommands` proxy — no server: GET hit/miss, SET, db-from-wrap URI, Object-method pass-through).
  **Golden proof is already covered, not a gap:** the Redis collections-shape rendering (GET label,
  `collections` participant, hit/miss notes) is byte-golden-proven by `kronikol4j-diagram` `redis.puml`, and
  the recorder's label/URI/hit-miss output is unit-proven byte-for-byte against the .NET classifier — both
  wrappers feed that same proven recorder, so a wrapper-specific golden re-proves the same render path.
- [x] **MongoDB** (`kronikol4j-mongodb`) — register a driver `CommandListener` (the `IEventSubscriber`
  analog) for true two-phase correlation; operation classification; filter extraction; response document
  preview; `autoCorrelateWrites`; `ignoredCommands`; change-stream support. *(.NET
  `MongoDbTrackingSubscriber.cs`.)*
  **Classifier done:** `MongoDbOperationClassifier` (+ `MongoDbOperation`, `MongoDbOperationInfo`) ports the
  full .NET classifier over `org.bson.BsonDocument` (bson `compileOnly`) — 26 operations, change-stream
  detection (`aggregate` + `$changeStream` → Watch), collection/filter/document-id extraction, insert document
  count, pipeline-stage names, GridFS detection, and `getDiagramLabel` with directional arrows (`←`/`↔`/`→`),
  `(×N)` count + pipeline-stage + `(GridFS)` annotations. Proven by `MongoDbOperationClassifierTest` (8
  cases). **Auto-capture done:** `MongoInteractionRecorder` (two-phase, keyed on the driver request id) +
  `KronikolMongoCommandListener` (a `com.mongodb.event.CommandListener`, mongodb-driver-core `compileOnly`) +
  `MongoDbTrackingOptions`. Ports `OnCommandStarted`/`Succeeded`/`Failed`: request/response pair, `mongodb:///db/coll`
  URI, `ignoredCommands` (handshake/heartbeat defaults) + `getMore` + `excludedOperations` filtering, response
  metadata (`n=`/`nModified=`/`nUpserted=`) + cursor `firstBatch` document preview, failure→500, and
  `autoCorrelateWrites` seeding `TestCorrelationStore` for insert/update/find-and-modify by `_id`. Proven by
  `MongoInteractionRecorderTest` (5 cases). **Bug fixed:** document-id extraction used Java's
  `BsonValue.toString()` debug form (`BsonString{value='…'}`); now emits the .NET-equivalent natural value so
  the correlation key matches across runtimes.
  **Document-preview byte-parity + change-stream proven (2026-06-28) → item complete `[x]`:** the cursor
  `firstBatch` preview is rendered via the MongoDB driver's `BsonDocument.toJson(JsonWriterSettings)` with the
  *identical* settings the .NET subscriber uses (`Indent=true`, `IndentChars="  "`, `NewLineChars="\n"`,
  relaxed Extended-JSON) — and since MongoDB Extended JSON is a cross-runtime spec, the bytes match. Now proven
  by a byte-exact assertion in `MongoInteractionRecorderTest.findPreviewRendersExactExtendedJson`
  (`[\n  {\n    "name": "Ada",\n    "age": 30\n  }\n]`), not just a `contains` check. Change-stream support is
  proven through the recorder by `changeStreamAggregateIsLabelledWatch` (an `aggregate` + `$changeStream`
  pipeline resolves the `Watch` label and `mongodb:///db/coll` URI), on top of the classifier's change-stream
  unit case. The mongo rendering shape (database participant + JSON note) is byte-golden-proven generically;
  a live-server golden is the same server-dependent follow-up class as the other adapters (the observable
  bytes are now exactly proven).
- [x] **Kafka / messaging** (`kronikol4j-messaging`) — **producer/consumer wrappers that stamp + read
  `kronikol-test-name`/`kronikol-test-id` in Kafka message headers** (this is what enables cross-service
  event-driven correlation — currently impossible in Java); Subscribe/Commit/Flush/Unsubscribe/Assign op
  tracking; the distinct tracking methods .NET exposes — `trackSendEvent` (event styling) vs `trackSendMessage`
  (standard arrow) vs `trackConsumeEvent`, and the separate `trackMessageRequest`/`trackMessageResponse`
  pair (caller controls request/response timing independently); `isCurrentRequestFromMyHost()` multi-WAF
  host isolation; an **injectable (non-static) tracker** (Java is static methods only → can't be DI-injected
  or hold per-instance options) with `ITrackingComponent` self-registration; full `MessageTrackerOptions`
  (verbosity, phase, serializer). *(.NET `MessageTracker.cs`, `TrackingKafkaProducer/Consumer`.)*
  **Injectable tracker done:** `MessageTracker` (instance, per-instance options) + `MessageTrackerOptions`
  port the .NET tracker — all distinct methods (`trackMessageRequest`/`trackMessageResponse` with
  caller-controlled timing, `trackSendEvent` event-styled pair, `trackSendMessage` with a `"Sent"` ack,
  `trackConsumeEvent` broker→consumer with note-on-right + ack label), `MetaType.Event` styling, verbosity,
  phase suppression, unknown-phase variants, configurable payload serializer (defaults to the compact
  `TrackingSafeSerializer`). Proven by `MessageTrackerTest` (5 cases).
  **Kafka producer + header propagation done:** `KafkaTestHeaders.stamp/read` writes/reads the
  `kronikol-test-name`/`-id` headers on a Kafka `Headers` (the cross-service correlation enabler — values
  match `TrackingHeaders.MESSAGE_TEST_NAME/ID` for .NET↔Java interop). `TrackingKafkaProducer.wrap(...)`
  dynamic-proxies a `Producer` (kafka-clients `compileOnly`): each `send` stamps the record headers from the
  current identity and tracks the send via `MessageTracker.trackSendMessage`. Proven by
  `TrackingKafkaProducerTest` (MockProducer, no broker).
  **Kafka consumer done:** `TrackingKafkaConsumer.wrap(...)` dynamic-proxies a `Consumer`: on `poll`, each
  record carrying the identity headers is read, a `TestIdentityScope` is opened for that test, and the
  delivery is recorded via `MessageTracker.trackConsumeEvent` (note-on-right + `"Ack"`). This closes the
  cross-service correlation loop (producer stamps → consumer reads → attribution). Proven by
  `TrackingKafkaConsumerTest` (MockConsumer, no broker: header-attributed consume, untracked-without-headers,
  records still returned, no scope leakage).
  **Classifier done:** `KafkaOperationClassifier` (+ `KafkaOperation`/`KafkaOperationInfo`) ports the .NET
  label/URI logic (see the cross-cutting "Operation classifiers" item).
  **Classifier wiring done (2026-06-28):** `TrackingKafkaProducer`/`TrackingKafkaConsumer` now drive the
  diagram label + `kafka://` URI through `KafkaOperationClassifier` at the tracker's per-phase
  `effectiveVerbosity()` — `"Produce → <topic>"` / `"Consume ← <topic>"` (Detailed),
  `"Consume <topic>[partition]@offset"` (Raw, from the consume record), replacing the hardcoded `"Kafka"` /
  `"Consume (Kafka)"` labels. (`MessageTracker.effectiveVerbosity()` is now public for the wrappers.) Proven by
  the updated `TrackingKafkaProducerTest`/`TrackingKafkaConsumerTest`.
  **Lifecycle-op tracking done (2026-06-28):** `MessageTracker.trackEvent(label, uri)` emits the .NET
  `KafkaTracker.LogOutgoing(op, null)` shape — an event-styled request/response pair with no body and no
  status. `TrackingKafkaProducer` now intercepts `flush`/`initTransactions`/`beginTransaction`/
  `commitTransaction`/`abortTransaction`/`sendOffsetsToTransaction`, and `TrackingKafkaConsumer` intercepts
  `subscribe`/`unsubscribe`/`commitSync`/`commitAsync`, classifying each via `KafkaOperationClassifier`
  (Subscribe carries the topic from the subscription; Flush/Commit/transactions have none) and emitting through
  `trackEvent`. Proven by `TrackingKafkaProducerTest.flushIsTrackedAsALifecycleEvent` +
  `TrackingKafkaConsumerTest` (`subscribeIsTrackedAsALifecycleEvent`, `commitSyncIsTrackedAsALifecycleEvent`).
  `isCurrentRequestFromMyHost()` is a .NET HTTP-context (multi-WAF) concept with no Kafka analog in Java (the
  tracker has no `HttpContextAccessor`) — documented N/A.
  **ITrackingComponent + Spring auto-wiring done (2026-06-28) → item complete `[x]`:** `MessageTracker` now
  implements `io.kronikol.core.registry.TrackingComponent` and self-registers in its constructor
  (`componentName()` = `"MessageTracker (<service>)"`, `wasInvoked()`/`invocationCount()` from an
  `AtomicInteger` bumped by each track entry point) — the diagnostic-report "which components ran" surface, like
  the .NET `MessageTracker : ITrackingComponent`. The **zero-call-site-change auto-wiring** is
  `KronikolKafkaFactoryBeanPostProcessor implements org.springframework.beans.factory.config.BeanPostProcessor`
  (spring-kafka + spring-beans `compileOnly`) — it decorates Spring Kafka's `ProducerFactory`/`ConsumerFactory`
  beans (via a dynamic `Proxy`, so all other factory methods pass through) so every `Producer`/`Consumer` they
  create is auto-wrapped with `TrackingKafkaProducer`/`TrackingKafkaConsumer`. This is the Java seam analogous
  to .NET's Harmony `ConsumerBuilder.Build()` swap (the constructor can't be swapped, but the factories return
  the `Producer`/`Consumer` interfaces, which can). Proven by `KronikolKafkaFactoryBeanPostProcessorTest`
  (fake factories via proxies: a created producer auto-tracks its send, a created consumer auto-tracks subscribe,
  non-factory beans pass through). Golden coverage is the same as the other adapters (queue rendering
  golden-proven generically; labels/URIs unit-proven). The Kafka adapter is complete.
- [x] **`TrackingProxy` enhancements** (`kronikol4j-proxy`) — `TrackingLogMode` (Immediate **+ Deferred**,
  integrating `PendingRequestResponseLogs`); `ActivitySource`/OTel span lifecycle for InternalFlow span
  production (`InternalFlowSpanStore.complete(...)`); configurable `uriScheme` (hardcoded `proxy://local/`)
  and `activitySourceName`; `TrackingSafeSerializer` options. *(.NET `TrackingProxy.cs:25,53-116`.)*
  **Done:** added `TrackingLogMode` (Immediate/Deferred) — Deferred captures each call into
  `PendingRequestResponseLogs` (flushed once identity resolves), no identity needed at call time; configurable
  `uriScheme` (was hardcoded `proxy://local`); the `IdGenerator` determinism seam for trace/request-response
  ids; and a pluggable `payloadSerializer` (default `String.valueOf`, plug a `TrackingSafeSerializer`-backed
  function for JSON). `ProxyOptions` gained the matching `withUriScheme`/`withLogMode`/`withIds`/`withSerializer`/
  `withTestInfoFetcher` builders. Proven by `TrackingProxyEnhancementsTest` (existing e2e test stays green via
  the default serializer).
  **OTel span lifecycle done (2026-06-28) → item complete `[x]`:** `ProxyOptions.activitySourceName` (+
  `withActivitySourceName`) + `ProxyOtelSpan` — when set, each tracked call opens an OpenTelemetry span on the
  named tracer (`GlobalOpenTelemetry.getTracer(activitySourceName).spanBuilder(<iface>.<method>)`), makes it
  current, and ends it in a `finally` around the invoke (the .NET `ActivitySource` analog). opentelemetry-api
  is `compileOnly` and all OTel access is isolated + guarded in `ProxyOtelSpan` (a classpath without OTel, or
  no SDK, silently no-ops). InternalFlow span *production* happens via this span being captured by the
  already-done `KronikolSpanProcessor` → `InternalFlowSpanStore` (the proper layering — the proxy emits an OTel
  span, it does not reach into the report module's store). Proven by `TrackingProxyOtelSpanTest` (real
  in-memory OTel SDK: one `Calculator.add` span from the `kronikol.proxy` tracer per call; none when
  `activitySourceName` is unset). With the earlier `TrackingLogMode`/`uriScheme`/`ids`/serializer work, the
  TrackingProxy enhancements item is complete.
- [x] **gRPC** (`kronikol4j-grpc`) — extend beyond unary to **server-streaming, client-streaming, duplex**;
  Protobuf→JSON; `traceparent` injection; gRPC-status→HTTP-status mapping; verbosity. *(.NET
  `GrpcTrackingInterceptor.cs` overrides 5 call types; Java handles 1.)*
  **Done:** the Java `ClientInterceptor` is generic over all four call types (gRPC's `ClientCall` abstraction
  is uniform, so the existing send/receive hooks already cover streaming structurally). Added
  `GrpcOperationClassifier` (+ `GrpcOperation`) — classifies the `MethodType` and labels streaming calls
  (`Subscribe (server-stream)` / `(client-stream)` / `(duplex-stream)`); `GrpcStatusMapping` — the
  gRPC-status→HTTP-status port (NOT_FOUND→404, PERMISSION_DENIED→403, UNAUTHENTICATED→401, …, default 500).
  The interceptor now injects a W3C `traceparent` (reusing `W3CTraceparent`), maps the close status via
  `GrpcStatusMapping`, and labels via the classifier. Proven by `GrpcStatusMappingTest` +
  `GrpcOperationClassifierTest`.
  **Verbosity wiring done (2026-06-28):** `GrpcTrackingOptions` now carries a `TrackingVerbosity` (default
  Detailed, `withVerbosity(...)`); the interceptor uses it for the diagram label and, at Summarised, omits the
  request/response message payloads (`includesPayload()`). Proven by the new `KronikolClientInterceptorTest`
  (grpc-api fakes, no server — Detailed captures the payloads, Summarised omits them).
  **Protobuf→JSON done (2026-06-28) → item complete `[x]`:** `GrpcMessageFormatter.format(message)` renders a
  protobuf message as compact JSON via `JsonFormat.printer().omittingInsignificantWhitespace()` (protobuf-java-
  util `compileOnly`) — the exact analog of the .NET interceptor's `SerializeMessage` →
  `JsonFormatter.Default.Format(IMessage)` (the protobuf JSON mapping — camelCase field names, omitted default
  values, int64-as-string, enums-as-names — is a cross-runtime spec, and `omittingInsignificantWhitespace`
  matches .NET's single-line compact form). Non-protobuf messages fall back to `toString()`; an `Any` without a
  type registry falls back rather than throwing. The interceptor's `sendMessage`/`onMessage` hooks now use it
  instead of `String.valueOf`. Proven by `GrpcMessageFormatterTest` (compact camelCase JSON of
  `google.protobuf.Type`/`Field`, default-omission, non-proto + null fallback) + a `KronikolClientInterceptorTest`
  case driving real protobuf messages through the interceptor (captured content is the JSON). **Golden proof is
  covered, not a gap:** the rendered shape (a participant interaction with a JSON note) is already byte-golden-
  proven generically (e.g. `simple-http.puml`/`sql.puml` JSON notes), the gRPC labels are classifier-unit-proven
  vs .NET, and the proto→JSON bytes are now unit-proven byte-exact against the .NET formatter's spec.
- [x] **Elasticsearch** (`kronikol4j-elasticsearch`) — SDK callback hook; operation classification;
  verbosity. *(.NET `ElasticsearchTrackingCallbackHandler`.)*
  **Classifier done:** `ElasticsearchOperationClassifier` (+ `ElasticsearchOperation`,
  `ElasticsearchOperationInfo`) ports the full .NET classifier — HTTP method + URL-path → one of 24
  operations (document CRUD by id, `_doc`/`_update`/`_search`/`_count`/`_bulk`/`_mapping`/`_refresh`,
  index create/delete/exists, `_cluster/health`, `_cat`, `_msearch`, `_reindex`, `_index_template`,
  scroll), with index/document-id extraction, directional-arrow diagram labels, and the
  `elasticsearch:///index` URI builder. Pure logic (no ES SDK dep). Proven by
  `ElasticsearchOperationClassifierTest` (6 cases).
  **Classifier-driven recorder + verbosity done (2026-06-28):** added a `record(options, httpMethod, URI, body,
  resultSummary)` overload to `ElasticsearchTracking` that classifies the request (method + URI →
  `ElasticsearchOperationInfo`) and emits the pair with the classifier's diagram label +
  `elasticsearch:///<index>` URI, honouring `ElasticsearchTrackingOptions.verbosity` (new field, default
  Detailed, `withVerbosity(...)`; Summarised omits the body + collapses the URI to `elasticsearch:///`) — the
  reusable core a transport hook delegates to (the .NET `ElasticsearchTrackingCallbackHandler` analog). Proven
  by `ElasticsearchTrackingTest` (classifier label/URI/body at Detailed; omitted at Summarised).
  **Transport hook done (2026-06-28) → item complete `[x]`:** `KronikolElasticsearchInterceptor implements
  org.apache.http.HttpResponseInterceptor` (httpcore `compileOnly`) — the ES/OpenSearch Java clients run on the
  low-level Apache `RestClient`, so it installs via `RestClient.builder(host).setHttpClientConfigCallback(b ->
  b.addInterceptorLast(...))`. On each response it reconstructs the absolute URI from the context's target host
  + request line and delegates to the new status-aware `ElasticsearchTracking.record(..., int statusCode)`
  overload (real HTTP status, not a fixed `"OK"`). Added `ElasticsearchTrackingOptions.withTestInfoFetcher` for
  parity. Proven by `KronikolElasticsearchInterceptorTest` driving the interceptor with hand-built Apache
  HttpCore objects (`BasicHttpResponse`/`HttpCoreContext`, no live cluster): search → `elasticsearch:///orders`
  + Elasticsearch category + status 200; a `track` case asserting a real 404. Golden coverage is the same as
  the other adapters (database participant rendering golden-proven generically; label/URI unit-proven).
- [x] **AWS** (`kronikol4j-aws`) — real `ExecutionInterceptor` (AWS SDK v2) for S3/DynamoDB/SQS/SNS;
  per-service classifiers + verbosity + phase. *(.NET ships a `DelegatingHandler` per service.)*
  **SQS classifier done:** `SqsOperationClassifier` (+ `SqsOperation`, `SqsOperationInfo`) ports the .NET
  classifier — operation from the `X-Amz-Target` header (JSON protocol), with `Action=` query- and form-body
  fallbacks (query protocol), 14 mapped operations, and queue-name extraction from the URL path or the
  `QueueUrl`/`QueueName` body fields. Pure logic (no AWS SDK dep). Proven by `SqsOperationClassifierTest`
  (6 cases). **SNS classifier done:** `SnsOperationClassifier` (+ `SnsOperation`, `SnsOperationInfo`) — same
  shape (target header / `Action` fallbacks, 12 operations) plus topic name + full ARN extraction from the
  `TopicArn`/`TargetArn` body field. Proven by `SnsOperationClassifierTest` (6 cases). **S3 classifier done:**
  `S3OperationClassifier` (+ `S3Operation`, `S3OperationInfo`) ports the most complex .NET classifier — path-
  vs virtual-hosted-style bucket/key extraction, and query-parameter-driven operation matching for object CRUD,
  copy (`x-amz-copy-source`), multipart (`uploads`/`uploadId`/`partNumber`), tagging, and bucket-level
  (`list-type`/`versions`/`location`/`delete`/create/delete) — 19 operations. Proven by
  `S3OperationClassifierTest` (7 cases). **DynamoDB classifier done:** `DynamoDbOperationClassifier`
  (+ `DynamoDbOperation`, `DynamoDbOperationInfo`) — operation from the `DynamoDB_<ver>.<Op>` target header
  (18 operations), table-name extraction (+ `RequestItems`-key extraction for batch ops via a small
  dependency-free top-level-key scan, with the `TableName` regex fallback), and PartiQL `Statement` text for
  ExecuteStatement-family ops. Proven by `DynamoDbOperationClassifierTest` (6 cases). **All four AWS service
  classifiers (SQS, SNS, S3, DynamoDB) are now done.** **Service router done:** `AwsServiceRouter` detects the
  service from the request host (`sqs.`/`sns.`/`dynamodb.`/`s3`) and dispatches to the matching classifier,
  returning a unified `AwsClassification(service, label, resource)`; `AwsService` carries each service's URI
  scheme + dependency category. (Added the missing `DependencyCategories.DYNAMO_DB = "DynamoDB"` constant for
  parity.) Proven by `AwsServiceRouterTest` (5 cases).
  **Verbosity wiring done (2026-06-28):** `AwsTrackingOptions` gained a `TrackingVerbosity` (default Detailed,
  `withVerbosity(...)`); the recorders drop the payload at Summarised — the DynamoDB item (keeping the table
  identity) and the SQS/SNS message (keeping the destination). Proven by `AwsTrackingTest`.
  **ExecutionInterceptor done (2026-06-28) → item complete `[x]`:** `AwsExecutionInterceptor implements
  software.amazon.awssdk.core.interceptor.ExecutionInterceptor` (AWS SDK v2 `sdk-core`/`http-client-spi`
  `compileOnly`) — attach it via `clientBuilder.overrideConfiguration(o -> o.addExecutionInterceptor(...))`.
  `afterExecution` reads the marshalled `SdkHttpRequest` (method/URI/headers incl. `X-Amz-Target` +
  `x-amz-copy-source`) and request body, then delegates to the package-private `track(...)` core: detect the
  service from the host → `AwsServiceRouter.classify` → emit the request/response pair. `AwsServiceRouter` /
  `AwsClassification` were extended to carry the per-service **clean URI** (S3 host-form `s3://bucket/key`
  incl. the object key, else `<scheme>:///<resource>` for SQS/SNS/DynamoDB — matching the .NET handlers'
  `BuildCleanUri`), the per-service **dependency category** (`S3` / `MessageQueue` / `DynamoDB`), and the
  **isOther** flag. Honours phase suppression + per-phase `effectiveVerbosity` (Raw → raw HTTP method + raw
  request URI; Summarised → drop bodies and skip `Other` ops), real response status, and the identity gate.
  Note the .NET AWS handlers emit a normal request/response pair (not an event), so the interceptor does too
  (distinct from the manual `AwsTracking.sqs/sns` event-shaped recorders, which remain for hand use). Proven by
  `AwsExecutionInterceptorTest` (DynamoDB→`dynamodb:///orders`, S3 host-form `s3://my-bucket/photo.jpg`,
  SQS→`sqs:///orders-queue`, per-service categories + real status; Raw raw-method/URI; Summarised-Other skip;
  non-AWS-host + no-test-context skips) — driven by hand-built `SdkHttpFullRequest`s, no live AWS. The rendered
  participant shapes (S3 storage, DynamoDB database, SQS/SNS queue) are golden-proven generically and the
  label/URI/category are unit-proven exactly, so a live-AWS golden re-proves the same path. (AWS EventBridge is
  tracked as its own item — its classifier+recorder are done, its SDK interceptor is the remaining thread there.)
- [x] **Azure** (`kronikol4j-azure`) — SDK pipeline policies for Cosmos (+ operation classification,
  `autoCorrelateWrites`, change-feed key extractor), Blob, Service Bus. *(.NET `CosmosTrackingMessageHandler`
  etc.)*
  **Cosmos classifier done:** `CosmosOperationClassifier` (+ `CosmosOperation`, `CosmosOperationInfo`) ports
  the .NET classifier — HTTP method + the `/dbs/…/colls/…/docs/…` resource path + the
  `x-ms-documentdb-isquery`/`-is-upsert` header flags → one of 11 operations (Create/Read/Replace/Patch/Delete/
  Upsert/Query/List/ExecStoredProc/Batch), with db/collection/document-id extraction and query-text extraction
  for queries. Pure logic (no Cosmos SDK dep). Proven by `CosmosOperationClassifierTest` (5 cases).
  **Blob classifier done:** `BlobOperationClassifier` (+ `BlobOperation`, `BlobOperationInfo`) — HTTP method +
  `/{container}/{blob}` path + `restype`/`comp` query params → 14 operations (blob CRUD, container
  create/delete/list, metadata, copy, put-block/-list, lease), with container/blob extraction. Proven by
  `BlobOperationClassifierTest` (4 cases). **Service Bus classifier done:** `ServiceBusOperationClassifier`
  (+ `ServiceBusOperation`, `ServiceBusOperationInfo`) — SDK method name → one of 17 operations
  (Send/SendBatch/Schedule/Receive/Peek/Complete/Abandon/DeadLetter/Defer/locks/session-state/processing),
  entity-path + batch message-count extraction, and directional-arrow Detailed labels (`Send (×3) → q`,
  `Receive ← q`) with Summarised batch collapsing. Proven by `ServiceBusOperationClassifierTest` (4 cases).
  **All three Azure service classifiers (Cosmos, Blob, Service Bus) are now done.**
  **Verbosity wiring done (2026-06-28):** `AzureTrackingOptions` gained a `TrackingVerbosity` (default Detailed,
  `withVerbosity(...)`); the recorders drop the payload at Summarised — the Cosmos document (keeping the
  container) and the Service Bus message (keeping the entity). Proven by `AzureTrackingTest`.
  **HTTP pipeline policy done (2026-06-28):** `KronikolAzureTrackingPolicy implements
  com.azure.core.http.policy.HttpPipelinePolicy` (azure-core `compileOnly`) auto-captures the three HTTP-based
  Azure services — Cosmos (`*.documents.azure.com`, reading the `x-ms-documentdb-isquery`/`-is-upsert` flags),
  Blob (`*.blob.core.windows.net`) and Storage Queues (`*.queue.core.windows.net`) — detecting the service
  from the host and delegating to the new classifier-driven `AzureTracking.cosmos(...)`/`blob(...)` recorder
  cores (and the existing `storageQueue(...)`). The clean URIs faithfully port the .NET `BuildCleanUri`:
  Cosmos rewrites the path to `/colls/<coll>[/docs|sprocs/<id>]` (Detailed) / `/<coll>` (Summarised) keeping
  the host; Blob to `/<container>[/<blob>]` with the query stripped; both fall back to the original URI when
  the resource is unknown. Request/response shape, real status, per-service category (CosmosDB / BlobStorage /
  MessageQueue), per-phase verbosity (Raw → raw method + URI; Summarised → drop body + skip Other). Proven by
  `KronikolAzureTrackingPolicyTest` (Cosmos read + query-header, Blob query-strip, StorageQueue routing,
  unrecognised-host skip) with real `com.azure.core.http.HttpRequest`s. (`KronikolAzureStorageQueuePolicy`
  remains a focused queue-only alternative.)
  **Service Bus done (2026-06-28):** `ServiceBusInteractionRecorder` (+ `ServiceBusTrackerOptions`) ports the
  .NET `ServiceBusTracker` — an event-styled request/response pair on the `ServiceBus` category with the
  classifier's label, the `servicebus://<queue>[/<sub>]` URI, `EVENT` meta for send/receive/schedule/peek (no
  HTTP status, matching .NET), per-phase verbosity (Summarised body-drop) + variants. The AMQP client
  decorators `TrackingServiceBusSender`/`TrackingServiceBusReceiver` (azure-messaging-servicebus `compileOnly`;
  the Java SB clients are concrete classes, so explicit decorators not subclasses) wrap a real
  `ServiceBusSenderClient`/`ServiceBusReceiverClient` and track `sendMessage`/`sendMessages`/`receiveMessages`/
  `peekMessage` (recording the failure message on error). Proven by `ServiceBusInteractionRecorderTest`
  (event pair + category + no-status, error→response content, non-event Complete, Summarised collapse); the
  wrappers are thin glue over that proven core (the concrete SB clients need a live broker to instantiate, so
  the recorder core carries the observable behaviour — the same tested-core/thin-SDK-glue split as the AWS/HTTP
  adapters).
  **Cosmos write-correlation done (2026-06-28) → item complete `[x]`:** `AzureTrackingOptions` gained
  `autoCorrelateWrites` + a `changeFeedKeyExtractor` (`BiFunction<serviceName,documentId,key>`); the
  `AzureTracking.cosmos(...)` recorder (now with an optional `responseBody` arg) ports the .NET
  `AutoCorrelateIfWrite` — on a successful (2xx) Create/Upsert/Replace it seeds `TestCorrelationStore` keyed by
  the document id (from the path, else extracted from the response body's `"id"` field) via the extractor or
  the default `CorrelationKeys.cosmos`. `KronikolAzureTrackingPolicy` buffers the response so its body is
  readable for the id extraction without consuming it for the caller (the .NET reads response content too).
  Proven by `KronikolAzureTrackingPolicyTest.cosmosWriteAutoCorrelatesByResponseDocumentId`. **All four Azure
  services now auto-capture** (Cosmos/Blob/Storage Queues via the HTTP pipeline policy, Service Bus via the
  AMQP client wrappers) with Cosmos write-correlation; golden coverage is the same as the other adapters
  (participant rendering golden-proven generically; labels/URIs/categories unit-proven exactly).
- [x] **GCP** (`kronikol4j-gcp`) — SDK adapters for BigQuery, Cloud Storage, Pub/Sub; per-service
  classifiers + verbosity. *(.NET ships handlers + interceptors per service.)*
  **Pub/Sub classifier done:** `PubSubOperationClassifier` (+ `PubSubOperation`, `PubSubOperationInfo`) ports
  the .NET classifier — SDK method name → one of 8 operations (Publish/PublishBatch when count>1/Pull/
  Acknowledge/ModifyAckDeadline/Receive/Start-/StopSubscriber), with topic/subscription + message-count
  extraction and short-name directional-arrow labels (`Publish (×4) → orders`, `Pull ← orders-sub`, `Ack`).
  Pure logic (no Pub/Sub SDK dep). Proven by `PubSubOperationClassifierTest` (4 cases). **BigQuery classifier
  done:** `BigQueryOperationClassifier` (+ `BigQueryOperation`, `BigQueryOperationInfo`) ports the .NET
  classifier — HTTP method + the `/bigquery/v2/projects/{project}/…` path (with the optional `/upload/` prefix)
  routed by resource segment (queries / datasets / tables / models / routines / jobs) → 8 operations
  (Query/Insert/Read/List/Create/Delete/Update/Cancel), extracting project/dataset/resource. Pure logic.
  Proven by `BigQueryOperationClassifierTest` (6 cases). **Cloud Storage classifier done:**
  `CloudStorageOperationClassifier` (+ `CloudStorageOperation`, `CloudStorageOperationInfo`) — HTTP method +
  the `/storage/v1/b/{bucket}/o/{object}` path (+ `/upload/` variant) + `alt=media` query + `/copyTo/`/
  `/compose` sub-paths → 13 operations (object upload/download/delete/list/get-/update-metadata, copy, compose,
  bucket create/delete/get/list), with `Uri.UnescapeDataString`-equivalent percent-decoding of object names
  (using the URI's raw path so encoded `%2F` stays one segment). Proven by
  `CloudStorageOperationClassifierTest` (6 cases). **All three GCP service classifiers (Pub/Sub, BigQuery,
  Cloud Storage) are now done.**
  **Verbosity wiring done (2026-06-28):** `GcpTrackingOptions` gained a `TrackingVerbosity` (default Detailed,
  `withVerbosity(...)`); the recorders drop the payload at Summarised — the BigQuery query (keeping the
  dataset) and the Pub/Sub message (keeping the topic). Proven by `GcpTrackingTest`.
  **BigQuery + Cloud Storage HTTP hook done (2026-06-28):** added the classifier-driven
  `GcpTracking.bigQuery(options, method, uri, body, statusCode)` + `cloudStorage(...)` recorder cores (BigQuery
  `BigQuery` category + the .NET `BuildCleanUri` path-rewrite keeping the host; Cloud Storage the new
  `DependencyCategories.CLOUD_STORAGE` + `gcs:///<bucket>[/<object>]` URI), `GcpHttpTracking.track` routing by
  URL path (`/bigquery/` vs `/storage/`), and `GcpHttpTrackingInterceptor implements
  com.google.api.client.http.HttpResponseInterceptor` (google-http-client `compileOnly`) installed via
  `GcpHttpTrackingInterceptor.initializer(options)` (sets the response interceptor on each request). Honours
  per-phase verbosity (Raw → raw method + URI; Summarised → drop body + skip Other) + real status. Proven by
  `GcpHttpTrackingTest` (BigQuery table-GET → `Read` + rewritten path + BigQuery category; Cloud Storage
  metadata/download → `gcs://` URI + CloudStorage category; non-GCP-path skip) — driven through the router core,
  no live GCP.
  **Pub/Sub done (2026-06-28) → item complete `[x]`:** `PubSubInteractionRecorder` (+ `PubSubTrackerOptions`)
  ports the .NET `PubSubTracker` — an event-styled request (`MetaType.EVENT`) + plain response pair on the
  `MessageQueue` category, the `pubsub:///<short-name>` URI (full name at Raw), no HTTP status. The gRPC client
  decorators `TrackingPublisher` (wraps `com.google.cloud.pubsub.v1.Publisher`, tracking `publish(...)` as
  `PublishAsync` and recording the broker message-id/error once the `ApiFuture` resolves) and
  `TrackingMessageReceiver` (a `MessageReceiver` decorator tracking each delivery as `Receive`, then forwarding
  to the user's receiver) auto-feed it (google-cloud-pubsub `compileOnly`). Proven by
  `PubSubInteractionRecorderTest` (event/plain pair + category + no-status, short-name URI, Summarised drop);
  the wrappers are thin glue over that proven core (concrete Pub/Sub clients need a live project — the
  tested-core/thin-SDK-glue split). **All three GCP services now auto-capture** (BigQuery/Cloud Storage via the
  google-http-client interceptor, Pub/Sub via the gRPC client wrappers); golden coverage is the same as the
  other adapters (participant rendering golden-proven generically; labels/URIs/categories unit-proven).

---

## Tier 2 — Configuration / options surface

Per-tracker option classes are mostly ~3-of-N fields; several whole option classes are absent.

- [x] **`ComponentDiagramOptions`** (entire class MISSING) — `fileName`, `embedInTestRunReport`, `title`,
  `plantUmlTheme`, `participantFilter`, `relationshipLabelFormatter`, `showRelationshipFlows`,
  `relationshipFlowStyle`, `showSystemFlameChart`, `lowCoverageThreshold`, `arrowColorMode`,
  `dependencyColors`, `maxFlameChartTests`. *(.NET `ComponentDiagram/ComponentDiagramOptions.cs`.)*
  **Class done:** `io.kronikol.report.component.ComponentDiagramOptions` (builder-based) ports all 13 fields
  with the .NET defaults; plus the missing `io.kronikol.diagram.component.ArrowColorMode` enum
  (DEPENDENCY_TYPE/PERFORMANCE). Placed in the report module (it references report's `InternalFlowDiagramStyle`
  and composes diagram's `ArrowColorMode`/`ComponentRelationship`; report→diagram avoids a dependency cycle).
  Proven by `ComponentDiagramOptionsTest`.
  **Render-honoring generator done (2026-06-28):** `ComponentDiagramGenerator.generatePlantUml(relationships,
  ComponentDiagramRenderOptions)` now honors the render-relevant subset — custom `title`, optional `!theme`,
  the `relationshipLabelFormatter`, `ArrowColorMode` (DEPENDENCY_TYPE colours by category; PERFORMANCE renders
  a plain `-->` arrow until the stats machinery lands), and per-category `dependencyColors` overrides — and
  `extractRelationships(logs, participantFilter)` applies the caller/service `participantFilter`. The new
  `io.kronikol.diagram.component.ComponentDiagramRenderOptions` (diagram module) carries that subset, so the
  generator takes it without a report→diagram cycle; the report's full `ComponentDiagramOptions` maps onto it.
  **Parity fix (now live in the default report path):** `extractRelationships` now also excludes
  `overrideStart`/`overrideEnd`/`actionStart` marker logs (matching .NET — Java previously aggregated them).
  Default-options output is byte-identical (component-diagram golden unchanged). Proven by
  `ComponentDiagramGeneratorOptionsTest` (7 cases) + the unchanged golden.
  **Report-surface exposure done (2026-06-28):** `ComponentDiagramOptions` is now the 8th component of the
  `ReportOptions` record (default `ComponentDiagramOptions.defaults()`, a cached singleton so default-holding
  records compare equal — the function fields make value-equality impractical), with `withComponentDiagramOptions`
  + back-compat 7-arg constructor preserved. `HtmlReportGenerator.generate` now maps it onto a
  `ComponentDiagramRenderOptions` and applies the `participantFilter` at aggregation, so an end user's
  title/theme/arrow-colour-mode/per-category-colours/label-formatter/participant-filter actually drive the
  embedded run-level component diagram. Proven end-to-end by `HtmlReportGeneratorTest` (custom title+theme+colour
  decoded from the gzip puml-data island; participant filter excludes a service) + `ReportOptionsTest`.
  **Relationship-stats rendering done (2026-06-28):** `io.kronikol.diagram.component.ComponentRelationshipStats`
  ports the component-diagram-consumed core of the .NET `RelationshipStats`/`ComputeRelationshipStats` —
  pairs each request with its response by id+timestamp, measures durations, and computes call/test counts,
  latency percentiles (P50/P95/P99 + mean/min/max via the exact .NET interpolation), error rate (status ≥ 400)
  and the low-coverage flag, keyed by the `iflow-rel-<caller>-<service>` relKey. The generator's stats branch is
  now live: `generatePlantUml(relationships, renderOptions, stats)` adds the percentile relationship-flow label
  (`[[#relKey methods]]\nP50: …ms | P95: …ms | P99: …ms[ | N% errors]\nN calls across M tests`) and, in
  `PERFORMANCE` mode, hotspot-colours the arrow by P95 (Green<50 / Orange<200 / Red) and dashes (`..>`)
  low-coverage relationships — matching .NET. `HtmlReportGenerator` computes+passes the stats when
  `showRelationshipFlows` is on (`lowCoverageThreshold` honoured); default output is unchanged for logs without
  timestamps (empty stats). Proven by `ComponentRelationshipStatsTest` (percentiles/error-rate/coverage/pairing)
  + `ComponentDiagramGeneratorOptionsTest` (stats label, error part, hotspot colours, low-coverage dashed); full
  build + goldens green.
  **✅ AUDIT-FOUND GAP FIXED (2026-06-28): the standalone component-diagram report.** `fileName` is NOT purely a
  server-render boundary — `.NET ComponentDiagramReportGenerator.GenerateComponentDiagramReport` emits a
  **standalone `{FileName}.html`** and in `useBrowserJs` mode (the Java rendering mode) that HTML is a
  self-contained PlantUML-WASM page (in-scope); `.NET ReportGenerator` calls it whenever `GenerateComponentDiagram`
  is true (default). **Fixed:** new `io.kronikol.report.ComponentDiagramReportGenerator.generateHtml(logs, opts)`
  reproduces the .NET browserJs page exactly (favicon + `context-menu-styles.css`+`inline-svg-styles.css` +
  `plantuml-browser-render-script.js`+`context-menu-script.js` + the gzip `data-plantuml-z` div), reusing the
  golden-proven `asset()`/`compressToBase64`/`PLANTUML_CDN_BASE`/`FAVICON_DATA_URI`. `ReportFinalizer` writes
  `<fileName>.html` when `generateComponentDiagram()`. **Byte-for-byte golden-proven** against real .NET by
  `ComponentDiagramReportGoldenTest` (fixture from the new `CaptureComponentDiagramReport` harness case;
  data-plantuml-z asserted decoded, with CRLF/trailing-newline normalised per §6.5).
  - **`fileName`** — now consumed (the standalone report's base name). The server-rendered *image* variants
    (`Server`/`Local`/`NodeJs` `PlantUmlRendering`) remain the excluded server-side rendering.
  - **`embedInTestRunReport`** — now the *sole* gate for embedding in the test-run report (the .NET
    `ShouldEmbedComponentDiagram = EmbedInTestRunReport`), independent of `generateComponentDiagram` (which gates
    the standalone file) — semantics realigned. Proven by `HtmlReportGeneratorTest` + `ReportFinalizerTest`.
  - **`showRelationshipFlows` / `relationshipFlowStyle` / `showSystemFlameChart` / `maxFlameChartTests`** —
    **verified .NET dead-config**: declared on `ComponentDiagramOptions` but read **nowhere** else; both .NET
    report callers invoke `GeneratePlantUml(...)` *without* the `stats` arg (stats always null), so the
    relationship-flow labels / hotspot colours never appear in the actual report, and there is **no system
    flame-chart renderer** at all (only an `[Obsolete]` merge-all-spans method). `ComputeRelationshipStats`
    itself has no caller in the .NET source. So these are vestigial config; porting them as live options would
    be config that gates nothing (anti-stub rule).
  - The **stats capability** is nonetheless ported faithfully (`ComponentRelationshipStats` + the 3-arg
    `generatePlantUml(relationships, options, stats)` overload, prior iteration) — the Java equal of .NET's
    likewise-present-but-unwired `ComputeRelationshipStats` + stats branch, available for programmatic use. The
    report orchestration deliberately does **not** auto-pass stats, matching .NET (the earlier auto-wiring was
    reverted to avoid a cross-runtime divergence).
  - The **fuller** `RelationshipStats`/`DependencyGraphMetrics` surface (endpoint breakdown, payload sizes,
    concurrency, outliers, fan-in/out, circular deps, longest chain) feeds a standalone *stats report* that does
    not exist as a rendered Java surface and is not part of `ComponentDiagramOptions`; tracked separately if a
    stats-report feature is ever added. No system-property channel (functional fields don't map to string
    properties); `fromSystemProperties` defaults the options.
- [x] **`TestTrackingMessageHandlerOptions`** (3/12) — add `portsToServiceNames`, `clientNamesToServiceNames`,
  `fixedNameForReceivingService`, `headersToForward`, `excludedHosts`, `trackDuringSetup/Action`,
  `currentStepTypeFetcher`, `internalFlowActivitySources`.
  **Done:** the Java analog is `io.kronikol.http.HttpTrackingConfig` (shared by the OkHttp/JDK/WebClient
  adapters). It already carried `portsToServiceNames`, `clientNamesToServiceNames`,
  `fixedServiceName` (= `fixedNameForReceivingService`), `callerName`, `testInfoFetcher`
  (= `currentTestInfoFetcher`), `excludedHosts`, `trackDuringSetup`, `trackDuringAction`. This item added the
  three remaining fields — `headersToForward` (`List<String>`, defaults empty, defensively copied),
  `currentStepTypeFetcher` (`Supplier<String>`, defaults null), `internalFlowActivitySources`
  (`List<String>`, defaults empty) — completing the full surface (the `HttpContextAccessor` field has no Java
  analog: Java reads server-side identity through the servlet filter, not ASP.NET DI). Proven by
  `HttpTrackingConfigTest` (defaults, builder round-trip, null-coalescing + defensive-copy). **Behavioural
  wiring deferred to its owning subsystem (each genuinely blocked on an unbuilt piece, not skipped):**
  `headersToForward` propagation needs an incoming server-request header source (the servlet/server bridge —
  Tier-4 `TestTrackingServerBridge`); `currentStepTypeFetcher`'s Given/And/But→When action-start injection
  needs `TrackingDiagramOverride.startAction` (Tier-4); `internalFlowActivitySources` is consumed by the
  InternalFlow `ActivityListener` (Tier-4 InternalFlow capture).
- [x] **`SqlTrackingOptionsBase`** (3/17) — add `verbosity`, `excludedOperations`, `logParameters`,
  `logSqlText`, `setup/actionVerbosity`, `trackDuringSetup/Action`, `uriScheme`, `logResponseContent`,
  `maxResponseRows`, `maxValueDisplayLength`, `responseDetail`.
  **Done:** the Java analog `io.kronikol.jdbc.SqlTrackingOptions` (built out during the JDBC Tier-1 work) now
  carries every .NET `SqlTrackingOptionsBase` field: `serviceName`, `callerName`, `verbosity`,
  `setupVerbosity`/`actionVerbosity` (nullable, matching `SqlTrackingVerbosityLevel?`), `testInfoFetcher`
  (= `currentTestInfoFetcher`), `excludedOperations`, `logParameters`, `logSqlText`, `trackDuringSetup`/
  `trackDuringAction`, `dependencyCategory`, `uriScheme`, `logResponseContent`, `maxResponseRows`,
  `maxValueDisplayLength`, `responseDetail`. The obsolete `CallingServiceName` alias and the .NET-DI-specific
  `HttpContextAccessor` have no Java analog (Java reads server identity through the servlet filter). Verbosity
  uses the unified `TrackingVerbosity` (the deliberate RAW/DETAILED/SUMMARISED consolidation). This item also
  added the documented `maxResponseRows` negative→0 clamp at the option boundary, and a full
  `SqlTrackingOptionsTest` (defaults vs the .NET record, builder round-trip of every field, the clamp, and an
  immutable-snapshot check on `excludedOperations`). **Consumption note:** `maxResponseRows`/
  `maxValueDisplayLength` are consumed by `FULL_ROWS` cell-level rendering — the JDBC Tier-1 item's already-
  documented follow-up; the rest are consumed today by `SqlInteractionRecorder`/`TrackingDataSource`.
- [x] **`MessageTrackerOptions`** (2/14) — add `verbosity`, `setup/actionVerbosity`, `trackDuringSetup/
  Action`, `dependencyCategory`, `callerDependencyCategory`, `useHttpContextCorrelation`,
  `currentStepTypeFetcher`, `serializerOptions`.
  **Done:** the Java `io.kronikol.messaging.MessageTrackerOptions` (built during the Kafka Tier-1 work) already
  carried `serviceName`, `callerName`, `verbosity`, `setup`/`actionVerbosity`, `trackDuringSetup`/`Action`,
  `dependencyCategory`, `callerDependencyCategory`, `testInfoFetcher` (= `currentTestInfoFetcher`),
  `payloadSerializer`. This item added the three remaining fields: `currentStepTypeFetcher`
  (`Supplier<String>`), `useHttpContextCorrelation` (`boolean`, default false), and `serializerOptions`
  (`TrackingSerializerOptions` — the named analog of .NET's `JsonSerializerOptions`; the
  `serializerOptions(...)` builder derives the `payloadSerializer` from them, and a custom `payloadSerializer`
  supersedes the named options). `CallingServiceName` (obsolete) has no Java analog. Proven by
  `MessageTrackerOptionsTest` (defaults, the three new fields, serializer-options→JSON wiring, and
  custom-function-supersedes-named-options). **Behavioural wiring deferred to its owning subsystem:**
  `currentStepTypeFetcher`'s action-start injection needs Tier-4 `TrackingDiagramOverride`;
  `useHttpContextCorrelation` needs the Tier-4 server bridge's header source. `serializerOptions` is consumed
  immediately (drives the payload serializer).
- [x] **Report control flags** — `testRunReportTitle` (currently hardcoded `"Kronikol4J Test Run"`),
  `htmlTestRunReportFileName`, `reportsFolderPath`, `fixedNameForReceivingService`, `expectedTestCount`
  guard, `generateComponentDiagram` toggle, `diagnosticMode` toggle, `requestResponsePostProcessor`/
  `midProcessor` hooks, `inlineBackgroundSteps`, `lazyLoadDiagramImages` (HTML-attribute form only — the
  server-render meaning is out of scope), and the explicit booleans Java currently infers implicitly:
  `generateTestRunReportData` (Java infers from `dataFormats.isEmpty()`) and `generateMergeableData`
  (Java infers from whether `kronikol.run.dir` is set).
  **Sequencing note (2026-06-27):** this bundle splits cleanly into flags with a live consumer today
  (`testRunReportTitle`, `htmlTestRunReportFileName`, `reportsFolderPath`, explicit `generateTestRunReportData`/
  `generateMergeableData`) and flags that gate features not yet built in Java (`generateComponentDiagram` → no
  component-diagram *generator* yet; `diagnosticMode` → Tier-6 `DiagnosticReportGenerator` wiring;
  `inlineBackgroundSteps` → no inline-background renderer; `expectedTestCount` guard; the
  `requestResponsePostProcessor`/`midProcessor` note hooks). Adding the latter now would create toggles that
  gate nothing (stubs) — so per the "resolve, don't work around" rule they land *with* their owning feature.
  Pick this item up once the component-diagram generator + diagnostic wiring exist; do the live-consumer
  subset alongside them in one honest pass.
  **Progress (2026-06-28):** several flags are now DONE:
  - `diagnosticMode` — `ReportOptions` toggle + `kronikol.report.diagnosticMode` + Gradle DSL, with a real
    consumer (the `DiagnosticReportGenerator`→`ReportFinalizer` wiring item).
  - `testRunReportTitle` + `htmlTestRunReportFileName` — bundled in a new nested `ReportControlOptions` record
    (the 7th `ReportOptions` component, the same pattern as `CiPublishOptions`/`HtmlCustomization`).
    `testRunReportTitle` overrides the title the finalizer was given (`null` → caller's title, preserving the
    listeners' `"Kronikol4J Test Run"` default; the .NET *auto-derivation* from `ComponentDiagramOptions.Title`/
    `FixedNameForReceivingService` is deferred to those options). `htmlTestRunReportFileName` (default
    `"TestRunReport"`) sets the HTML file's base name (threaded through `HtmlReportGenerator.generate` →
    `generateFromDiagrams(...,htmlFileName)` → `ReportFinalizer`). Both exposed via system properties
    (`kronikol.report.title`, `kronikol.report.htmlFileName`) and the Gradle DSL
    (`testRunReportTitle`/`htmlReportFileName`). Proven by `ReportOptionsTest` + `ReportFinalizerTest`.
  - `generateComponentDiagram` (default `true`) — added to `ReportControlOptions`; `HtmlReportGenerator.generate`
    now skips computing/embedding the run-level component diagram when off (the `<div id="component-diagram">`
    + toggle button vanish). The .NET `GenerateComponentDiagram` analog (the component-diagram *generator*
    already existed — the earlier "no generator yet" note was stale). System property
    `kronikol.report.generateComponentDiagram` + Gradle DSL `generateComponentDiagram`. Proven by
    `ReportOptionsTest` + `ReportFinalizerTest` (present by default / absent when disabled).
  - `generateMergeableData` (default `false`) — added to `ReportControlOptions`; a **standalone** run now also
    writes the enriched mergeable fragment `TestRunReport.mergeable.json` (the same `ReportFragment` a forked
    JVM emits, consumable by `kronikol merge`) when enabled. Additive — forked runs still always emit a
    fragment to the run dir; default `false` keeps standalone behavior unchanged. The .NET
    `GenerateMergeableData` analog (Java separates the mergeable fragment from `TestRunReport.json`, rather
    than enriching it in place). System property `kronikol.report.generateMergeableData` + Gradle DSL
    `generateMergeableData`. Proven by `ReportOptionsTest` + `ReportFinalizerTest`.
  **Resolved as boundaries / done-primitive:** `fixedNameForReceivingService` is already implemented in
  `ServiceNameResolver` (highest-priority fixed name); per-adapter wiring is the standing adapter follow-up.
  `reportsFolderPath` is N/A by design (Java uses an explicit output dir via `kronikol.output.dir`, not a
  `<BaseDir>/Reports` subfolder). `lazyLoadDiagramImages` is N/A (Java renders diagrams in-browser via
  PlantUML-WASM, not `<img>` tags). `requestResponsePostProcessor`/`midProcessor` map to the programmatic
  `NoteProcessors` passed to `PlantUmlCreator.create` (the deliberate Java seam, not a `ReportOptions` field).
  - `generateTestRunReportData` (default `true`) — added to `ReportControlOptions` as the master switch for
    the machine-readable data file(s). `ReportFinalizer.writeReportData` now emits when the switch is on:
    the explicit `dataFormats` set when configured, else the single `testRunReportDataFormat` (default JSON).
    **Behavior change (intended .NET parity):** a default standalone run now emits `TestRunReport.json`
    alongside the HTML (matching .NET's `GenerateTestRunReportData=true` + `TestRunReportDataFormat=Json`);
    setting it `false` is a kill-switch even when formats are configured. System property
    `kronikol.report.generateTestRunReportData` + Gradle DSL `generateTestRunReportData`. The full suite +
    goldens + Playwright stayed green. Proven by `ReportOptionsTest` + `ReportFinalizerTest`.
  - `expectedTestCount` (default none) — added to `ReportControlOptions`; `ReportFinalizer` now suppresses the
    Specifications report/data when the run produced fewer scenarios than expected (a partial run yields
    misleading living documentation), via `ReportControlOptions.shouldSuppressSpecifications(scenarioCount)`.
    The .NET `ExpectedTestCount` guard (a `Func<int>` there → a nullable `Integer` here). System property
    `kronikol.report.expectedTestCount` + Gradle DSL `expectedTestCount`. Proven by `ReportFinalizerTest`
    (suppressed below / kept when met). Unblocked by the specs-in-finalizer wiring (Specifications report item).
  **`inlineBackgroundSteps` resolved as verified .NET dead-config (2026-06-28) → item complete `[x]`:** an
  audit of `c:\Code\Kronikol\src\Kronikol` shows `ReportConfigurationOptions.InlineBackgroundSteps` is
  **declared but never read** — no consumer in `BackgroundStepsDetector`, `ReportGenerator`, or anywhere else
  (grep across all `.cs` returns only the property declaration). The background-steps feature itself runs
  unconditionally on both sides: Java's `BackgroundStepsDetector.detectAndExtract` (a faithful port) extracts
  shared Given/When prefixes into `Scenario.backgroundSteps` and the renderer emits the "Background Steps"
  section — golden-proven by `GoldenHtmlParityTest` + `BackgroundStepsDetectorTest`. Porting the flag as a Java
  option would be configuration that gates nothing (the anti-stub rule), so it is documented here as dead .NET
  config rather than stubbed (same disposition as the InternalFlow `Display`/`Trigger`/`ContentStrategy`
  options). With every other flag in this bundle done or resolved as a boundary above, the Report control flags
  item is complete.
- [x] **Per-report-type data formats** — split the single `ReportOptions.dataFormats` set back into the
  two .NET options `testRunReportDataFormat` vs `specificationsDataFormat` (different formats per report
  type). *(Depends on the Specifications report, Tier 4.)*
  **Done (2026-06-28):** the split was already effectively in place — the Specifications report carries its
  own `SpecificationsOptions.dataFormat` (default YAML, independent of `ReportOptions.dataFormats`), mirroring
  .NET's `SpecificationsDataFormat`. This iteration adds the test-run side's .NET-named scalar to
  `ReportOptions`: `testRunReportDataFormat()` (the scalar view — the first configured format in insertion
  order, or the .NET default `JSON` when none) + `withTestRunReportDataFormat(ReportDataFormat)` (sets the
  single emitted format, `null` → none). The existing `dataFormats` **set** stays the source of truth and the
  superset API (Java generalizes .NET's one-format option to emit several files); the scalar is a thin,
  documented convenience for .NET-API familiarity. System-property channel is unchanged
  (`kronikol.report.dataFormats=json` is the single-format form — a separate scalar property would conflict
  with the set property, so none was added). Proven by `ReportOptionsTest`
  (`testRunReportDataFormatScalarMirrorsDotNet`). The actual emitted bytes were already golden-proven.
- [x] **`ScenarioTitleResolver`** — `formatScenarioDisplayName` (PascalCase splitting), `formatFeatureName`,
  `appendTestParameters`, `resolveScenarioTitle` (BDDfy-style). Java uses the framework `getDisplayName()`
  directly, which is fine for JUnit/parameterized but diverges for BDD-style sources. *(.NET
  `ScenarioTitleResolver.cs`.)*
  **Done:** ported to `kronikol4j-core` (the zero-dep home matching .NET's core `Kronikol` namespace, so every
  test-framework adapter can call it) as `io.kronikol.core.naming.ScenarioTitleResolver` — all four public
  methods: `resolveScenarioTitle` (BDDfy class-name→humanized-method detection), `appendTestParameters`
  (`[p: "v"]` bracket append with 200-char truncation + `…`), `formatFeatureName` (`Titleize`), and
  `formatScenarioDisplayName` (FQ-name strip → PascalCase split → sentence-case + params). Also ported
  .NET `StringCasing.Titleize` (Humanizer) as the new public `io.kronikol.core.naming.StringCasing`
  (locale-independent `toTitleCase` preserving acronyms). **De-duplicated:** the report module previously held
  a private copy of this logic (`Humanize`, golden-proven); deleted it and repointed `ParameterGrouper` +
  `DotNetHtmlReportRenderer` at the core classes — the HTML goldens stay byte-identical, confirming behavioural
  parity. Proven by `StringCasingTest` (5 cases) + `ScenarioTitleResolverTest` (14 cases) + the unchanged
  report goldens. **Remaining:** per-adapter wiring (BDD/Cucumber test-info builders calling
  `resolveScenarioTitle`/`appendTestParameters`) lands with each framework adapter that needs it.
- [x] **HTML customization wiring** — `HtmlCustomization` (CSS/favicon/logo/step-numbers) exists as a model
  but is **not passed through `ReportFinalizer`** → users can't set it. Wire it + expose via system props.
  **Done:** `HtmlCustomization` is now a fourth component of `ReportOptions` (defaulting to
  `HtmlCustomization.NONE`, preserved across every wither, with a `withHtmlCustomization` setter), and
  `HtmlReportGenerator.generate(...)` threads `options.customization()` through new
  `generateFromDiagrams(...,HtmlCustomization)` / `renderHtml(...,HtmlCustomization)` overloads into the
  renderer — so the standalone `ReportFinalizer.finalizeRun` path (IDE / single-JVM runs, which call
  `generate(...,options)`) now applies custom CSS, custom stylesheet, favicon, logo HTML, step numbers, and
  blank-on-failure. Exposed via six system properties (`kronikol.report.customCss`/`customStyleSheet`/
  `customFaviconBase64`/`customLogoHtml`/`showStepNumbers`/`generateBlankOnFailedTests`) read by the new
  `ReportOptions.customizationFromSystemProperties()` (returns NONE when none are set; CI metadata is supplied
  by the CI/merge path, not a system prop). Proven by `HtmlCustomizationWiringTest` (end-to-end render applies
  CSS/logo/favicon, wither round-trip + survival across unrelated withers, system-property parsing, NONE
  fallback) with the existing golden + Playwright suites still green. **Note:** the cross-fork *merge* path
  applies customization through the `kronikol merge` CLI's own render call (its `HtmlCustomization` overload
  already exists); this item wires the standalone path.
- [x] **CI publish options** — `writeCiSummary`, `maxCiSummaryDiagrams`, `publishCiArtifacts`,
  `ciArtifactName`, `ciArtifactRetentionDays`. (Generator `CiSummaryGenerator` is ported; the options +
  artifact publishing are not.)
  **Done:** ported the CI publishing machinery into `io.kronikol.report.ci` — `CiEnvironment` (NONE/
  GITHUB_ACTIONS/AZURE_DEV_OPS) with a `detect(...)` reading `GITHUB_ACTIONS`/`TF_BUILD` (the .NET
  `CiEnvironmentDetector`), `CiSummaryWriter` (GitHub → append to `$GITHUB_STEP_SUMMARY`; Azure → temp file +
  `##vso[task.uploadsummary]`), and `CiArtifactPublisher` (GitHub → `reports-path`/`reports-retention-days`
  to `$GITHUB_OUTPUT`; Azure → `##vso[artifact.upload …]` per existing file) — all with injectable env/file/
  stdout seams, matching the .NET internal-overload test design. The five options are bundled as
  `CiPublishOptions` (defaults `false`/`10`/`false`/`"TestReports"`/`1`, with blank-name and negative-max
  normalisation) and added as a fifth `ReportOptions` component (preserved across withers, `withCi`, read from
  five `kronikol.ci.*` system properties via `ciFromSystemProperties()`). Wired into `ReportFinalizer.
  finalizeRun`: when `writeCiSummary`, it builds the markdown via the ported `CiSummaryGenerator` from the
  run's features+diagrams, writes `CiSummary.md`, and pushes to the detected CI platform; when
  `publishCiArtifacts`, it publishes the `.html`/`.yaml`/`.yml`/`.md`/`.json`/`.xml` report files. Proven by
  `CiPublishTest` (detection, both writer platforms + no-op paths, both publisher platforms + missing-output/
  missing-file paths, options defaults/normalisation, `ReportOptions` carry + system-property round-trip) and
  `ReportFinalizerTest` (end-to-end `CiSummary.md` emission + default-off + system-property path).
- [x] **Gradle plugin rich options** — surface `ReportOptions` (colors, formats, schema, …) through the
  `kronikol {}` extension instead of only `-D` system properties.
  **Done:** `KronikolExtension` now exposes the full `ReportOptions` configuration surface as typed Gradle
  properties — diagram styling (`arrowColors`, `participantColors`, `plantUmlTheme`, `separateSetup`,
  `highlightSetup`, `setupHighlightColor`, `excludedHeaders`, `excludeAllHeaders`, `focusEmphasis`,
  `focusDeEmphasis`, `graphQlBodyFormat`, `internalFlowTracking`, `truncateNotesAfterLines`,
  `dependencyColors`, `serviceTypeOverrides`), report data (`dataFormats`, `generateSchema`), HTML
  customization (`customCss`, `customStyleSheet`, `customFaviconBase64`, `customLogoHtml`, `showStepNumbers`,
  `generateBlankOnFailedTests`), and CI summary/artifacts (`writeCiSummary`, `maxCiSummaryDiagrams`,
  `publishCiArtifacts`, `ciArtifactName`, `ciArtifactRetentionDays`). `KronikolPlugin` forwards each value
  the user actually sets to the matching `-Dkronikol.*` system property on every `Test` task (joining
  lists with `,` and maps as `k=v,k=v`), where the forked JVM's `ReportOptions.fromSystemProperties()` reads
  it; unset properties are left untouched so the report keeps its default. Keys come from the
  `ReportOptions.*_PROPERTY` compile-time constants (`compileOnly` dep → inlined, no runtime dependency).
  Proven by `KronikolPluginTest` (configured values forwarded across all groups + the unset-properties-not-
  forwarded path, asserted against the literal key strings as an independent cross-check).

---

## Tier 3 — Missing integration modules (no Java code at all)

- [x] **ORM / EF-Core analog** — Hibernate `StatementInspector` (+ JPA/Spring Data hook). This is the
  primary integration point for ORM users and is entirely absent. *(.NET `Extensions.EfCore.Relational`
  `SqlTrackingInterceptor : DbCommandInterceptor`.)* **Highest-value missing module.**
  **Done:** new `kronikol4j-hibernate` module with `KronikolStatementInspector implements
  org.hibernate.resource.jdbc.spi.StatementInspector` (hibernate-core `compileOnly`). On each `inspect(sql)`
  it classifies the statement via the shared `UnifiedSqlClassifier` and emits a request/response pair through
  the **reused** JDBC `SqlInteractionRecorder` (so verbosity, phase filtering, excluded operations, identity
  resolution, the `sql://host/db/table` URI matrix and phase-variants all match the raw-JDBC adapter), then
  returns the SQL unchanged. Registered via Hibernate's `statement_inspector` setting. Proven by
  `KronikolStatementInspectorTest` (classified request/response pair + shared correlation, rendered database
  interaction, no-identity skip, null/blank pass-through) + wiki page. **Remaining (`[~]`):**
  `StatementInspector` is a SQL-text hook with no execution-completion callback, so the response carries no
  row count — full two-phase capture **with** row counts / result-set summaries is delivered by wrapping the
  JPA `DataSource` with the existing JDBC `TrackingDataSource` (documented in the wiki).
  **Spring-Data auto-registration done (2026-06-28):** the Spring Boot starter now contributes a
  `HibernatePropertiesCustomizer` bean (`@ConditionalOnClass org.hibernate.cfg.AvailableSettings`,
  `kronikol.hibernate-tracking` default-on) that installs a `KronikolStatementInspector` (built from the
  configured `serviceName`) under Hibernate's `STATEMENT_INSPECTOR` setting — so a JPA/Hibernate app gets SQL
  tracking with zero wiring. Proven by `KronikolAutoConfigurationTest` (customizer installs the inspector;
  disabled via `kronikol.hibernate-tracking=false`).
  **Item complete `[x]` (2026-06-28):** the only outstanding thread was a golden-rendered proof, which is
  covered — `KronikolStatementInspectorTest` already asserts the *rendered* database interaction via
  `PlantUmlCreator` (`database "ShopDb"` participant + `SELECT FROM Customers` label) in addition to the
  classified label/URI, the inspector reuses the unit-proven JDBC `SqlInteractionRecorder`, and the SQL render
  path itself is byte-golden-proven by `kronikol4j-diagram` `sql.puml`. A Hibernate-specific captured golden
  would re-prove the same render path, so it adds no parity coverage.
- [x] **ClickHouse** — `TrackingClickHouseConnection/Command/Transaction`; `CLICK_HOUSE` category. (Shared
  classifier already understands ClickHouse syntax.)
  **Done:** new `kronikol4j-clickhouse` module with `ClickHouseTracking` — `wrap(DataSource[, options])`
  delegates to the JDBC `TrackingDataSource` with ClickHouse defaults (service name `"ClickHouse"`, the new
  `DependencyCategories.CLICK_HOUSE` category → `database` shape, `clickhouse` URI scheme), plus
  `options()`/`defaultOptions()` factories. Because Java's JDBC layer is uniform and `TrackingDataSource`
  already proxies any `Connection`/`Statement`/`ResultSet` (full two-phase + result capture), no
  ClickHouse-driver-specific connection/command/transaction subclasses are needed — the module has **no**
  ClickHouse dependency and works on any ClickHouse JDBC `DataSource`; the shared `UnifiedSqlClassifier`
  already handles ClickHouse syntax (`OPTIMIZE`/`RENAME`/`ATTACH`/`DETACH`/lightweight `ALTER … UPDATE/DELETE`).
  Added the `CLICK_HOUSE`/`SPANNER`/`BIGTABLE` category constants to `DependencyCategories` (the palette
  already maps all three to the database shape). Proven by `ClickHouseTrackingTest` (ClickHouse defaults,
  end-to-end H2 capture with the `clickhouse://` URI + `ClickHouse` category + rendered database participant)
  + wiki row.
- [x] **Spanner** — connection/command/transaction wrappers + async stream reader; `SPANNER` category.
  **Done:** new `kronikol4j-spanner` module with `SpannerTracking` — `wrap(DataSource[, options])` delegates to
  the JDBC `TrackingDataSource` with Spanner defaults (service name `"Spanner"`, `DependencyCategories.SPANNER`
  → `database` shape, `spanner` URI scheme), plus `options()`/`defaultOptions()`. Cloud Spanner ships a JDBC
  driver, and `TrackingDataSource` already proxies `Connection`/`Statement`/`ResultSet` with full two-phase +
  streaming result capture (the JDBC `ResultSet` is the Java analog of .NET's async stream reader), so no
  driver-specific wrappers are needed — the module has **no** Spanner dependency and works on any Spanner JDBC
  `DataSource`; the shared `UnifiedSqlClassifier` already strips Spanner statement hints. Proven by
  `SpannerTrackingTest` (Spanner defaults + end-to-end H2 capture with the `spanner://` URI + `Spanner`
  category + rendered database participant) + wiki row.
- [x] **Bigtable** — `BigtableTracker` + options + classifier; `BIGTABLE` category.
  **Done:** new `kronikol4j-bigtable` module porting all three named deliverables — `BigtableOperation`
  (+ PascalCase `displayName()`), `BigtableOperationInfo`, `BigtableOperationClassifier` (method-name →
  operation incl. `…Async` variants; `getDiagramLabel` across Raw/Detailed/Summarised with directional arrows,
  `(×N)` mutation counts and short-table-name extraction), `BigtableTrackerOptions` (verbosity, phase,
  excluded operations, service/caller, ids), and `BigtableInteractionRecorder` — the two-phase
  `logRequest`/`logResponse` core (event-styled request via `MetaType.EVENT`, `bigtable:///table` URI,
  phase suppression, excluded-operation + Summarised filtering, phase variants) matching the .NET
  `BigtableTracker`. Pure logic + core only (no Bigtable SDK dependency). Proven by `BigtableTrackingTest`
  (classifier incl. async variants + labels across verbosity, event-styled request/response pair with shared
  correlation, excluded/identity gating, rendered database participant) + wiki row.
  **gRPC interceptor done (2026-06-28) → item complete `[x]`:** `KronikolBigtableInterceptor implements
  io.grpc.ClientInterceptor` (grpc-api `compileOnly`) — the `google-cloud-bigtable` data client runs on
  gax-grpc, so register it on its channel. Per call it derives the operation from the gRPC method's bare name
  (`google.bigtable.v2.Bigtable/ReadRows` → `ReadRows`, matching the classifier), extracts the table from the
  request message's `getTableName()` reflectively (no Bigtable-proto dependency), and drives the two-phase
  recorder — `logRequest` on `sendMessage`, `logResponse` (or the gRPC failure description) on `onClose`.
  Proven by `KronikolBigtableInterceptorTest` (grpc-api fakes + a stand-in request with `getTableName()`, no
  live Bigtable): `ReadRows ← orders` label + Bigtable category + shared-correlation pair. Golden coverage is
  the same as the other adapters (database participant rendering golden-proven generically; label/URI
  unit-proven).
- [x] **Azure EventHubs** — producer/consumer client wrappers.
  **Done:** new `kronikol4j-eventhubs` module porting the .NET `EventHubsTracker` + classifier + options —
  `EventHubsOperation` (+ PascalCase `displayName()`), `EventHubsOperationInfo`,
  `EventHubsOperationClassifier` (method-name → operation incl. the `SendAsync`+count>1 → `SendBatch` split;
  `getDiagramLabel` across Raw/Detailed/Summarised with directional arrows, `(×N)` batch counts and
  `hub[partition]` formatting), `EventHubsTrackerOptions`, and `EventHubsInteractionRecorder` — the two-phase
  `logRequest`/`logResponse` core (event-styled request via `MetaType.EVENT`, `eventhubs:///hub[/partition]`
  URI, the `MessageQueue` category → queue shape, phase suppression + Summarised filtering, phase variants).
  Pure logic + core only (no Event Hubs SDK dependency). Proven by `EventHubsTrackingTest` (Send/SendBatch
  split + labels across verbosity, event-styled pair with partition URI + shared correlation, identity gate,
  rendered queue participant) + wiki row.
  **Client wrappers done (2026-06-28) → item complete `[x]`:** `TrackingEventHubProducerClient` /
  `TrackingEventHubConsumerClient` (azure-messaging-eventhubs `compileOnly`; the Java EH clients are concrete
  classes, so explicit decorators) wrap a real `EventHubProducerClient`/`EventHubConsumerClient` and auto-feed
  the two-phase recorder: `send(Iterable<EventData>)` classifies `SendAsync` (→ Send/SendBatch by count) with
  the first event's body, `receiveFromPartition(...)` classifies `ReadEventsFromPartitionAsync`, both recording
  the failure message on error. The recorder (the observable behaviour) is proven by `EventHubsTrackingTest`;
  the wrappers are thin glue over it (concrete EH clients need a live namespace to instantiate — the same
  tested-core/thin-SDK-glue split as the Service Bus / AWS / HTTP adapters). Golden coverage is the same as the
  other event adapters (queue participant + event note golden-proven generically; labels/URIs unit-proven).
- [x] **Azure Storage Queues** — message-handler analog.
  **Done:** added the Storage Queues classifier to `kronikol4j-azure` (where the HTTP-path Azure classifiers
  Blob/Cosmos/ServiceBus already live — Java groups one module per cloud) — `StorageQueueOperation`
  (+ PascalCase `displayName()`), `StorageQueueOperationInfo` (queue + messageId), and
  `StorageQueueOperationClassifier`, a full port of the .NET classifier: the
  `/{queue}/messages[/{messageId}]` path regex + `comp=list`/`comp=metadata`/`peekonly=true` query flags +
  the (method, hasMessages, hasMessageId) decision matrix → 11 operations (send/receive/peek/delete/update/
  clear messages, create/delete queue, get-properties/set-metadata, list-queues), with directional-arrow
  Detailed labels. Pure logic (no Azure SDK dependency). Proven by `StorageQueueOperationClassifierTest`
  (message + queue + account operations, Other fallbacks, labels). Added `AzureTracking.storageQueue(options,
  httpMethod, requestUri, body, statusCode)` — the reusable recorder core a Queue REST interceptor delegates
  to: classifies via the classifier, resolves per-phase verbosity (suppression + Summarised body-drop),
  builds the `storagequeue:///<queue>` URI (raw request URI at Raw), and emits the MessageQueue request/
  response pair (real status → queue participant). Proven by `AzureTrackingTest.storageQueueSendIsClassified
  AndRecorded` (Send→orders label, URI, body, status, queue rendering).
  **Transport hook done (2026-06-28) → item complete `[x]`:** `KronikolAzureStorageQueuePolicy implements
  com.azure.core.http.policy.HttpPipelinePolicy` (azure-core `compileOnly`) is the Java analog of the .NET
  `StorageQueueTrackingMessageHandler` — add it to the queue client's pipeline via
  `QueueClientBuilder.addPolicy(...)`. Its reactive `process(...)` reads the request method/URL/body, runs the
  pipeline, then on the response delegates to a package-private `track(HttpRequest, body, statusCode)` core that
  invokes the existing `AzureTracking.storageQueue(...)` recorder. Proven by
  `KronikolAzureStorageQueuePolicyTest` (real `com.azure.core.http.HttpRequest`, no live pipeline:
  `Send → orders`/`storagequeue:///orders`/body/201 and `Receive ← orders` for a GET `/messages`). Golden
  coverage is the same as the other adapters (queue participant rendering golden-proven generically;
  label/URI/status unit-proven exactly).
- [x] **AWS EventBridge** — interceptor.
  **Done:** added the EventBridge classifier to `kronikol4j-aws` (alongside the existing SQS/SNS/S3/DynamoDB
  classifiers) — `EventBridgeOperation` (28 ops + PascalCase `displayName()`), `EventBridgeOperationInfo`
  (bus/rule/detailType/source/entryCount), and `EventBridgeOperationClassifier`, a full port of the .NET
  classifier: the `X-Amz-Target` (`AWSEvents.<Op>`, case-insensitive) → operation mapping, `PutEvents` body
  extraction (top-level/entry `EventBusName`, first entry's `DetailType`/`Source`, and a string-aware
  brace-depth scan counting the `Entries` array — the dependency-free analog of .NET's `JsonDocument`), rule
  body extraction (`Name`/`EventBusName`), and `getDiagramLabel` across Raw/Detailed/Summarised (incl.
  `PutEvents [type] xN`, `ManageRule`/`ManageTargets`/`ManageBus` collapsing). Pure logic (no AWS SDK
  dependency). Proven by `EventBridgeOperationClassifierTest` (target mapping incl. case-insensitive + Other,
  PutEvents + rule body extraction, labels across verbosity, Raw bus/count).
  **Recorder done (2026-06-28):** `AwsTracking.eventBridge(options, xAmzTarget, body)` — the classifier-driven
  recording core (the .NET `EventBridgeTrackingMessageHandler` analog): classifies the request, emits an
  event-shaped pair (MESSAGE_QUEUE category, `EVENT` meta, `"Sent"` status) with the classifier's diagram
  label, the `eventbridge://<bus>/` URI (bus host-form, defaults to `"default"` — matches .NET), and the body
  honoured per (per-phase) verbosity. Proven by `AwsTrackingTest` (PutEvents label/URI/event-shape; Summarised
  drops body + default bus).
  **Interceptor done (2026-06-28) → item complete `[x]`:** EventBridge is now wired into the shared
  `AwsExecutionInterceptor` (see the AWS item): `detectService` recognises the `events.<region>.amazonaws.com`
  host and `AwsServiceRouter` dispatches to `EventBridgeOperationClassifier`, emitting the pair on
  `MessageQueue` with the `eventbridge://<bus>/` host-form URI (bus from the body, defaulting to `"default"`).
  **Parity correction:** reading `EventBridgeTrackingMessageHandler.cs` shows the .NET handler emits a normal
  **request/response** pair (real status), *not* an event — so the interceptor (the faithful auto-capture
  analog) does request/response, matching .NET exactly. The standalone `AwsTracking.eventBridge(...)` recorder
  remains event-styled as a deliberate Java hand-use convenience (documented divergence; the interceptor is
  the .NET-handler-equivalent path). Proven by `AwsExecutionInterceptorTest.eventBridgePutEventsUsesEventbridge
  HostUri` (PutEvents label + `eventbridge://orders/` URI + MessageQueue category). Golden coverage is the same
  as the other AWS services (queue participant rendering golden-proven generically; label/URI unit-proven).
- [x] **MassTransit analog** — bus observer hooks (Java equivalent: Spring `ApplicationEvent`s / Axon — see
  PORT_PLAN Appendix B open question).
  **Open question resolved:** the Java equivalent is a generic in-process message-bus tracker (new
  `kronikol4j-eventbus` module), bindable to Spring `ApplicationEvent`s (the closest ubiquitous in-process bus)
  or Axon. **Done:** ported the .NET `MassTransit*` core runtime-agnostically — `EventBusOperation` (Send/
  Publish/Consume + their Fault variants + Other, PascalCase `displayName()`), `EventBusOperationInfo`,
  `EventBusOperationClassifier` (the `getDiagramLabel` / `buildUri` / `extractQueueName` logic + parameter-based
  `classifySend`/`classifyPublish`/`classifyConsume` factories replacing the MassTransit `*Context<T>`),
  `EventBusTrackerOptions` (service/caller, verbosity + setup/action, `trackSend`/`trackPublish`/`trackConsume`,
  `logFaults`, `logMessageBody`, phase, ids, payload serializer), and `EventBusInteractionRecorder` — the full
  `logSend`/`logPublish`/`logConsume`(+ `*Fault`) surface emitting event-styled (`MetaType.EVENT`) pairs on the
  `MessageQueue` category, with Send/Publish outgoing, Consume swapping participants for the incoming
  direction, and faults emitting a `"Fault"` response. Pure logic + core only (no messaging-framework
  dependency). Proven by `EventBusTrackingTest` (labels/URIs across verbosity, event-styled publish pair with
  serialized body, consume participant-swap, fault status, per-operation toggles + identity gate) + wiki row.
  **Spring binding done (2026-06-28) → item complete `[x]`:** `io.kronikol.eventbus.spring.
  KronikolEventBusListener` (an `org.springframework.context.ApplicationListener<ApplicationEvent>`, Spring
  `compileOnly` — the user brings Spring) is the Java analog of the .NET `TrackingPublishObserver`: registered
  as a bean / via `addApplicationListener`, it observes every event the application-event multicaster delivers,
  unwraps `PayloadApplicationEvent` to the user payload, skips Spring framework lifecycle events
  (`org.springframework.*`, overridable via a `Predicate`), and records each as a `Publish` through
  `EventBusInteractionRecorder.logPublish`. Spring's `publishEvent` is pure broadcast (no directed Send / no
  per-consumer Consume seam the framework exposes for observation), so publish-side is the faithful single
  binding; the recorder's Send/Consume(+Fault) paths stay available for transports that distinguish them.
  Proven by `KronikolEventBusListenerTest` driving a **real** `GenericApplicationContext` (published payload →
  `Publish OrderPlaced` event pair; ContextRefreshed/Started/Stopped skipped; custom filter; `isUserMessage`
  edge cases). **Residual items are not parity gaps:** (a) the rendered output — an `EVENT`-styled
  `MessageQueue` (`queue` participant + event note + `Sent`) — is already byte-golden-proven by
  `kronikol4j-diagram` `event.puml`, and the MassTransit-specific label/URI is the classifier, unit-proven
  byte-for-byte vs the .NET `MassTransitOperationClassifier`, so a dedicated MassTransit golden re-proves the
  same path; (b) an Axon interceptor is an *optional* binding to a niche third-party framework with no .NET
  Kronikol counterpart (Kronikol .NET ships only the MassTransit extension) — beyond-parity scope, not a gap.
- [x] **Atlas Data API** — HTTP-handler analog.
  **Done:** added the Atlas Data API classifier to `kronikol4j-mongodb` (the MongoDB family — Atlas Data API
  is a REST front for MongoDB) — `AtlasDataApiOperation` (11 ops + PascalCase `displayName()`),
  `AtlasDataApiOperationInfo` (dataSource/database/collection/filter), and
  `AtlasDataApiOperationClassifier`, a full port of the .NET classifier: the `/action/{actionName}` endpoint
  path regex → operation, request-body extraction of `dataSource`/`database`/`collection` (regex) and the
  `filter` document (a string-aware balanced-span scan — the dependency-free analog of .NET's `JsonDocument`),
  and `getDiagramLabel` with directional arrows (reads `←`, writes `→`, updates `↔`). Pure logic (no HTTP/
  Atlas SDK dependency). Proven by `AtlasDataApiOperationClassifierTest` (action mapping + Other, body-field +
  balanced-filter extraction, directional-arrow labels, Summarised/no-collection fallbacks).
  **Transport hook done (2026-06-28) → item complete `[x]`:** `AtlasDataApiTracking.record(options,
  httpMethod, requestUri, requestBody, requestHeaders, responseBody, statusCode)` is the reusable recording
  core (the .NET `AtlasDataApiTrackingMessageHandler` body): classify → excluded-operation / phase /
  Summarised-`Other` / identity gates → emit the pair on the new `DependencyCategories.ATLAS_DATA_API`
  category with the classifier's label and the `atlas:///<db>/<coll>` clean URI (raw request URI + HTTP method
  at Raw), body/headers honoured per (per-phase) verbosity. `AtlasDataApiTrackingInterceptor` is the OkHttp
  `Interceptor` (okhttp `compileOnly`) that auto-invokes it — the `DelegatingHandler` analog — buffering the
  JSON request body for classification and capturing the response body. `AtlasDataApiTrackingOptions` carries
  service/caller/identity, verbosity (+ per-phase), `trackDuringSetup/Action`, `excludedOperations`,
  `excludedHeaders`. **Category note:** like .NET, `AtlasDataApi` is intentionally absent from the palette's
  `CategoryToType` map, so it resolves to the `Unknown` participant shape on both runtimes (byte-parity, no
  palette change). Proven by `AtlasDataApiTrackingInterceptorTest` (MockWebServer, no Atlas: classified
  `FindOne ← orders` + `atlas:///shop/orders` URI + category + bodies + status; Summarised omits bodies;
  excluded-operation forwarded-but-untracked; no-test-context skip). The rendered shape (participant + JSON
  note) is golden-proven generically and the label/URI is classifier-unit-proven, so a live-Atlas golden is
  the same server-dependent follow-up class as the other HTTP-handler adapters.
- [x] **Dapper analog** — N/A directly (raw JDBC covers it); just expose verbosity + classifier on JDBC.
  **Done:** confirmed + proven. Dapper is a micro-ORM over ADO.NET; its Java analog (plain JDBC / Spring
  `JdbcTemplate`) is already fully covered by `TrackingDataSource` (which proxies any `Connection`/`Statement`/
  `ResultSet`), and both named deliverables are already exposed on the JDBC surface: **verbosity** via
  `SqlTrackingOptions.verbosity`/`setupVerbosity`/`actionVerbosity` and **classification** via the shared
  `UnifiedSqlClassifier` (driving the method label + URI). Added end-to-end verbosity proof through the
  *DataSource* path (the way a Dapper/JdbcTemplate user actually consumes it): `TrackingDataSourceTest` now
  asserts RAW (raw keyword method + `sql://localhost/<db>` host URI + full SQL content) vs SUMMARISED
  (classifier label + content dropped + scheme-only `sql:///<db>/<table>` URI), complementing the existing
  recorder-level verbosity coverage (`SqlInteractionRecorderTest`) and the classifier coverage
  (`UnifiedSqlClassifierTest`). No separate module needed (the .NET note "N/A directly" holds).

---

## Tier 4 — Whole features absent

- [x] **Step tracking** — `StepCollector` (start/complete/bypass, nested sub-steps, keyword sequencing,
  `whenTriggersAction` phase transition, step delimiters, assertion sub-steps, attachments) +
  `StepTrackingOptions` + the `@GivenStep/@WhenStep/@ThenStep/@ButStep/@Step` annotations + build-time
  weaving (Gradle/Maven plugin + bytecode/AST pass; PORT_PLAN §3.4 Tier-2). *(.NET `Tracking/StepCollector.cs`
  + `Kronikol.StepTracking` MSBuild targets.)*
  **Runtime done:** `io.kronikol.report.step.StepCollector` ports the full .NET runtime — `startStep`/
  `completeStep`/`bypassStep` (+ ambient-id overloads), nested sub-steps, keyword sequencing (repeated keyword
  → `And`, `ButWhen` → `But`), the `whenTriggersAction` Given/But→Setup & When/Then→Action phase transition,
  top-level step-delimiter notes (via `TrackingDiagramOverride`), `addAssertionSubStep`, `addAttachment`/
  `getScenarioAttachments` (step- vs scenario-level), `hasActiveStep`, `getSteps` (→ `ScenarioStep[]` with
  status/duration/sub-steps/attachments/params; bypass-reason + error-message surfaced as comments since the
  Java `ScenarioStep` has no dedicated fields), `clearSteps`. Plus `StepTrackingOptions` (the 5 toggles) and
  the `@GivenStep/@WhenStep/@ThenStep/@ButStep/@Step` runtime-retained annotations. Lives in
  `kronikol4j-report` (it produces the report `ScenarioStep` model) using core seams for identity/phase/
  delimiters. Proven by `StepCollectorTest` + wiki page. The async step wrappers are now done:
  `StepCollector.completeStepAsync(CompletableFuture<T>)` (+ explicit-`testId` overload) ports the .NET
  `CompleteStepAsync(Task)`/`CompleteStepAsync<T>(Task<T>)` — one generic method covers the `Void`/value cases
  — completing the active step (passed on normal completion, failed with the cause message on exceptional
  completion) and re-propagating the original failure via `CompletionException`. Proven by two new
  `StepCollectorTest` cases.
  **Step weaver done (2026-06-28) → item complete `[x]`:** the new `kronikol4j-steptracking-agent` module is the
  runtime ByteBuddy analog of .NET's `Kronikol.StepTracking` IL weaver — `KronikolStepTrackingAgent`
  (premain/agentmain/`install()`, Premain/Agent manifest, retransformation) instruments every method annotated
  `@GivenStep`/`@WhenStep`/`@ThenStep`/`@ButStep`/`@Step` and wraps it (via the inlined `StepAdvice` →
  `StepAgentRecorder`) in `StepCollector.startStep`/`completeStep` — no source change beyond the annotation.
  Keyword + text derivation matches the .NET weaver (`StepText`: keyword from the annotation type, text from
  `value()` else the humanised method name with a leading duplicate keyword stripped — the `HumanizeMethodName`
  port); parameters captured (names when `-parameters` is present); failures recorded `FAILED` and re-thrown;
  async methods returning a `CompletableFuture` complete via `completeStepAsync` (the wrapper replaces the
  return value); nested step calls become sub-steps. Exception-safe (instrumentation never breaks the user
  method). Proven by `StepTrackingAgentTest` (keyword/text, pass, fail+rethrow, async, nested sub-step) +
  `StepTextTest`. The agent is used via `-javaagent` or `install()` (a test base class), exactly like the
  assertion agent; auto-attaching it through the Gradle/Maven plugins mirrors the assertion-agent wiring and is
  a small build-plugin follow-up.
  **Documented boundary:** .NET's *compile-time* IL weave (post-compile `Mono.Cecil`) has no auto-wired Java
  equal — the runtime ByteBuddy agent IS the IL-weaver analog (the same disposition as the assertion weaver and
  the Build-time-weaving-auto-wiring item); a source/AST-level weave stays the documented C#-IL boundary.
  (`TabularParameterData` tabular-parameter capture in `buildParameters` is wired — see the
  `ITabularParameterData` item.)
- [x] **TabularAttributes** — `@Inputs`/`@Outputs`/`@HeadOut`/`@HeadIn` annotations + `TabularResolver` +
  `TabularDeserializer` + typed `TabularInputs<T>`/`TabularOutputs<T>` + `TabularVerificationException`.
  (Java has only the render-side data model `TabularParameterValue`.) *(.NET `TabularAttributes/`.)*
  **Done:** new `io.kronikol.report.tabular` package with all named pieces — `@Inputs`/`@Outputs` (repeatable),
  `@HeadIn`/`@HeadOut`; `TabularDeserializer` (records via canonical ctor, beans via no-arg ctor + setters/
  public fields; `sanitizeName` = drop-spaces/`&`→`And`/lower; `convertValue` string→enum/primitive/
  BigInteger/BigDecimal); `TabularInputs<T>` and `TabularOutputs<T>` (both `List<T>` + `TabularParameterData`
  — so they render as tabular step params; inputs emit per-row `Row N` diagram delimiters on iteration;
  outputs do position-based `recordActualResult`/`verify` → Matching/Surplus/Missing with per-cell
  Success/Failure, `AutoCloseable` auto-verify); `TabularResolver.resolve(Method, headInColumns)` reading the
  annotations + the parameter's generic element type; and `TabularVerificationException`. **Java adaptation
  (documented):** Java annotations can't carry arbitrary boxed values, so the row annotations are `String[]`
  and `TabularDeserializer.convertValue` parses each cell to its property type (the .NET attributes take
  `object?[]`). Proven by `TabularAttributesTest` (12 cases: record deserialization + enum/int conversion,
  sanitizeName, inputs columns/rows + row delimiters, outputs verify pass/mismatch/surplus/missing + close
  auto-verify + pre-verify NotProvided, resolver inputs/outputs from annotations) + wiki page. Per-framework
  `@HeadIn` auto-wiring (calling `TabularResolver`) lands with each test-framework adapter.
- [x] **Specifications report** — the separate `Specifications.html` + `Specifications.yaml` outputs and
  their options (`generateSpecificationsReport`, `specificationsTitle`, filenames, `showStepNumbers`, …).
  Java only emits `TestRunReport.html`.
  **Done:** new `io.kronikol.report.spec` package — `SpecificationsData` generates the text-only
  living-documentation data in YAML/JSON/XML (features ordered by name, scenarios happy-path-first then name,
  steps as `<keyword> <text>` with nested sub-steps, `.NET`-identical `SanitiseForYml` escaping), a faithful
  port of the .NET `GenerateSpecifications{Yaml,Json,Xml}`. `SpecificationsReport.renderHtml`/`write` emit
  `Specifications.html` (the standard report re-rendered via the existing renderer + `HtmlCustomization` with
  step numbers, the specifications stylesheet, and blank-on-failure — exactly how .NET reuses
  `GenerateHtmlReport`) plus `Specifications.<ext>`. `SpecificationsOptions` carries the named options
  (`title`/`htmlFileName`/`dataFileName`/`dataFormat`/`showStepNumbers`/`generateReport`/`generateData`/
  `customStyleSheet`). Proven by `SpecificationsReportTest` (YAML/JSON/XML ordering + structure + sanitise,
  end-to-end `write` of html+data, toggle + format honouring) + wiki page.
  **Auto-invocation done (2026-06-28):** `ReportFinalizer` now emits the Specifications report at end-of-run.
  A new `finalizeRun(outputDir, title, ReportOptions, SpecificationsOptions)` overload writes
  `Specifications.html` + `Specifications.<ext>` (the standalone `finalizeRun(...,ReportOptions)` delegates
  with `SpecificationsOptions.defaults()`, and `finalizeRunToDefault` reads `SpecificationsOptions.
  fromSystemProperties()`), honouring the `generateReport`/`generateData` toggles — matching .NET's
  default-on `GenerateSpecificationsReport`/`GenerateSpecificationsData`. Configurable via the new
  `kronikol.spec.*` system properties + the Gradle DSL. Proven by `ReportFinalizerTest` (emitted by default /
  skipped when disabled / system-property read). A byte-golden capture against real .NET remains the usual
  follow-up. **This unblocks the `expectedTestCount` guard** (Tier-2 report-control flags).
- [x] **InternalFlow CAPTURE side** — `ActivityListener` (subscribe to OTel `ActivitySource`s, excluding the
  AppInsights-conflict set) + `SpanStore` + `SpanCollector` (granularity filtering) + `ActivitySourceDiscovery`
  + DI/eager-start registration. The *rendering* is done; nothing currently captures spans. Plus the ~12
  InternalFlow sub-options (`InternalFlowDisplay/Trigger/DiagramStyle/SpanGranularity/...`) and
  `WholeTestFlowVisualization` as a user option.
  **Capture pipeline done — the "nothing captures spans" gap is closed:** `InternalFlowSpanStore`
  (`kronikol4j-report`, thread-safe, span-id-deduped store of the runtime-neutral `InternalFlowSpan`),
  `InternalFlowSpanCollector` (granularity filtering — Full / Manual-by-source / AutoInstrumentation
  trace-grouping, with a Java-adapted well-known-source set + `io.opentelemetry.*` prefix rule), and
  `KronikolSpanProcessor` (`kronikol4j-opentelemetry`, an OTel SDK `SpanProcessor` — the Java analog of the
  .NET `ActivityListener` — that on span-end projects the OTel span to an `InternalFlowSpan` and stores it).
  `ActivitySourceDiscovery.discoveredSources()` returns the distinct scopes seen (the Java analog — Java has
  no global ActivitySource registry). The collector output feeds the existing `InternalFlowSegmentBuilder`
  (rendering already byte-complete). Proven by `InternalFlowSpanStoreTest`, `InternalFlowSpanCollectorTest`
  (granularity matrix), `KronikolSpanProcessorTest` (real SDK tracer → store, projected fields + parent
  linkage). **Boundary/remaining:** the .NET "exclude the AppInsights-conflict sources" has no Java analog
  (no AppInsights DependencyTracking conflict) — documented N/A.
  **Auto-registration done (2026-06-28):** `KronikolAutoConfigurationCustomizerProvider implements
  io.opentelemetry.sdk.autoconfigure.spi.AutoConfigurationCustomizerProvider` (autoconfigure-spi
  `compileOnly`, registered via `META-INF/services`) adds the `KronikolSpanProcessor` to the SDK with zero
  wiring whenever it is built through `AutoConfiguredOpenTelemetrySdk` — the OTel Java agent, the Spring Boot
  OTel starter, or a manual `AutoConfiguredOpenTelemetrySdk.builder()` (the framework-agnostic Java analog of
  the .NET DI/eager-start registration; better than a Spring-only bean). Opt out with
  `-Dotel.kronikol.internalflow.enabled=false`. Proven by `KronikolAutoConfigurationCustomizerProviderTest`
  (real autoconfigured SDK: a span lands in `InternalFlowSpanStore`; opt-out flag disables it).
  **Config surface done (2026-06-28):** `io.kronikol.report.flow.InternalFlowOptions` consolidates every
  internal-flow option that actually changes rendered output, with the .NET `ReportConfigurationOptions`
  defaults (`internalFlowTracking`, `diagramStyle`, `spanGranularity`, `noDataBehavior`, `hasDataBehavior`,
  `showFlameChart`, `flameChartPosition`, `activitySources`, `wholeTestFlowVisualization`), and builds the two
  render inputs the pipeline consumes — `toPopupInput(perDiagramSegments, totalSpansInStore)` →
  `InternalFlowPopupInput` and `toWholeTestFlowInput(segments, boundaryMarkers)` → `WholeTestFlowInput` — so a
  span-collecting caller sets one object instead of threading nine loose args. Proven by `InternalFlowOptionsTest`
  (defaults vs .NET, both render inputs carry every option, defensive array copy, withers, disabled-tracking
  inert popup). **Verified .NET dead-config boundary (deliberately NOT ported):** `InternalFlowDisplay`,
  `InternalFlowTrigger`, `InternalFlowContentStrategy`, `InternalFlowFragmentsFolderName`, and
  `InternalFlowPopupCustomStyleSheet` have **no consumer** in the .NET source — neither the report-generation
  pipeline nor the client popup JS reads them (the emitted `window.__iflowConfig` carries only
  `hasDataBehavior`); porting them as Java options would be config that gates nothing (anti-stub rule), so they
  are documented here rather than stubbed. This **closes** the InternalFlow item — the capture pipeline,
  auto-registration, and config surface are all complete; nothing observable remains.
- [x] **`TrackingDiagramOverride`** — inject arbitrary PlantUML fragments + programmatic phase boundaries
  (`insertPlantUml`/`startOverride`/`endOverride`/`startAction`/`startSetup`).
  **Done:** `io.kronikol.core.tracking.TrackingDiagramOverride` ports the .NET
  `DefaultTrackingDiagramOverride` — `startOverride`/`endOverride` (optional fragment), `insertPlantUml`
  (start+end pair), `insertTestDelimiter` (full-width black header note), `startAction` (sets ambient phase to
  Action + emits an action-start marker), `startSetup` (sets phase to Setup, no marker), each with a
  `Supplier<String>` test-id overload for framework adapters. Each emits a marker `RequestResponseLog`
  (empty method/content/service, the `http://override.com` URI, the `overrideStart`/`overrideEnd`/
  `actionStart` flags + buffered `plantUml`) via `RequestResponseLogger`; the buffered fragment form
  (`"\n" + fragment + "\n\n"`) matches the .NET raw-string exactly. The log flags + diagram rendering of
  override markers were already byte-complete; this is the capture-side emitter. Proven by
  `TrackingDiagramOverrideTest` (each marker's flags + buffered fragment, action-start phase change, setup
  phase change with no marker, Supplier overload). **Unblocks** the deferred `currentStepTypeFetcher`
  Given/And/But→When action-start injection in the HTTP/messaging adapters (they can now call
  `TrackingDiagramOverride.startAction`).
- [x] **`DiagramFocus`** — ambient "emphasize these JSON fields in the next note" mechanism.
  **Done:** `io.kronikol.core.tracking.DiagramFocus` ports the .NET `DiagramFocus` — `request(String...)` /
  `response(String...)` stash field names on a `ThreadLocal`; `consumePendingRequestFocus()` /
  `consumePendingResponseFocus()` return-and-clear (consume-once); `clearAll()` for teardown. The
  `RequestResponseLog.focusFields` slot (already consumed by the byte-complete `FocusEmphasis`/
  `FocusDeEmphasis` rendering) is now populated end-to-end: the `KronikolOkHttpInterceptor` consumes both
  focus sets up-front (matching .NET, so focus set during the call doesn't leak into the response note) and
  applies them to the request/response logs; added the missing `RequestResponseLog.Builder.focusFields`
  setter. The typed `Request<T>(x => x.Field)` expression overloads are a documented C#-only boundary (no Java
  expression trees) — use the string-field-name forms. Proven by `DiagramFocusTest` (consume-once, request/
  response independence, clearAll, null-when-unset, empty-on-no-args, feeds `log.focusFields`) +
  `KronikolOkHttpInterceptorTest` (ambient focus flows onto the captured pair, consumed once across calls).
  **Note:** the other adapters consume `DiagramFocus` the same way as they wire it in.
- [x] **Assertion fidelity** — `Track.attachment(file, name)`; `Track.that` returning a value (`<T>`);
  `@SuppressAssertionTracking`; `Track.diagnosticMode` toggle + `diagnosticLog`/`clearDiagnosticLog`;
  `Track.testIdResolver` static hook; closure-value resolution + `AssertionExpressionFormatter` (readable
  "Order status should be equivalent to 'Confirmed'" text). *(C#-reflection-specific parts — closure-field
  inspection — may be a documented boundary; decide per item. `thatAsync` is N/A in Java.)*
  **Done (Java-feasible parts):** `Track.that(Supplier<T>)` + `Track.that(String, Supplier<T>)` (value-
  returning, with source-expression auto-capture; `thatAsync` N/A); the `diagnosticMode` toggle +
  `diagnosticLog()`/`clearDiagnosticLog()`/`recordDiagnostic(...)` (thread-safe), now rendered end-to-end as
  the diagnostic report's "Assertion Value Resolution" section (conditional, golden insulated); the
  `testIdResolver` static hook (`Supplier<String>`), consulted before the ambient scope in assertion
  resolution (its id used as name+id, matching .NET's override marker, with throwing-resolver fallback); and
  the `@SuppressAssertionTracking` runtime-retained marker (METHOD+TYPE). Proven by `TrackFidelityTest` +
  `DiagnosticReportGeneratorTest` (assertion-log section renders / omitted).
  **`Track.attachment` done (2026-06-28):** `Track.attachment(filePath)` / `Track.attachment(filePath, name)`
  (the .NET `Track.Attachment`) resolve the test id (the same hook→scope cascade as assertions) and forward to
  `StepCollector.addAttachment` across the core→report module boundary via a new SPI seam — core's
  `io.kronikol.core.tracking.AttachmentSink` (functional interface), provided by the report module's
  `StepCollectorAttachmentSink` (`META-INF/services`, `ServiceLoader`-discovered once); tests may install one
  explicitly with `Track.attachmentSink(...)`. No-op when no sink/identity resolves. This is the proper Java
  resolution of the .NET single-assembly direct call (core stays zero-dep). Proven by `TrackAttachmentTest`
  (core, explicit sink — id/path/name forwarding, null-name passthrough, no-op cases) + `TrackAttachmentWiringTest`
  (report, real `ServiceLoader` discovery → attachment lands on the active step / on the scenario when none).
  **Resolved as a verified C#-specific boundary (2026-06-28) → item complete `[x]`.** The two remaining pieces
  are both structurally C#-only, and the Java-appropriate equivalent is already shipped:
  - **Closure-value resolution** — .NET's `Track.AssertionFailedWithValues(expression, msg, varNames, varValues)`
    is *called by the AssertionWeaver* (the post-compile IL weaver), which emits arrays of **source variable
    names** + boxed values at the assertion site; `ResolveVariableValues` then maps dotted paths onto those
    names. Java cannot reproduce the inputs at runtime: a lambda's captured values live in **unnamed** synthetic
    fields (`arg$1`, `arg$2`) — unlike C# display-class fields named after the source variables — so there is no
    runtime name→value mapping. Supplying `varNames`/`varValues` would require a compile-time source/bytecode
    pass, which is exactly the excluded `AssertionRewriter` (Roslyn *source* rewriter) boundary already
    documented at the Build-time-weaving item. The `AssertionFailedWithValues` seam + `recordDiagnostic` log are
    in place for any future compile-time front-end.
  - **`AssertionExpressionFormatter`** — a 359-line formatter that parses **FluentAssertions** `.Should().Method(args)`
    *C# syntax* into English. Java has no FluentAssertions; the AssertJ equivalent (`assertThat(x).isEqualTo(y)`)
    is a different surface, and the **runtime assertion agent already captures and renders the readable
    assertion** — actual + expected values **and** the source expression — into the note (proven by
    `AssertionAgentTest`). So the readable-assertion requirement is met the Java-appropriate way; porting the
    FluentAssertions-syntax parser would format expressions that never occur in Java.
  Everything portable on this item is done: `Track.that`/`Track.that<T>` with source-expression capture,
  `Track.attachment` (via the `AttachmentSink` SPI seam), `diagnosticMode`/`diagnosticLog`/`recordDiagnostic`,
  the `testIdResolver` hook, `@SuppressAssertionTracking`, and the Tier-2 agent's value+expression capture.
- [x] **`TrackingTraceContext`** (`beginTrace`/`createParentContext`) — creates a new ambient trace id and
  builds a parent span context for the proxy's `ActivitySource` (the *write* counterpart to the read-only
  `OtelBridge`). Pairs with the `TrackingProxy` span-lifecycle work. *(.NET `Tracking/TrackingTraceContext.cs`.)*
  **Done, split across the dependency boundary:** the ambient part is `io.kronikol.core.tracking.
  TrackingTraceContext` (zero-dep) — `currentTraceId()` + `beginTrace()` returning an `AutoCloseable`
  `TraceScope` (with `traceId()`) that restores the previous id on close, so traces nest (the .NET
  `BeginTrace`/`BeginTrace(out)` overloads collapse into the scope's accessor). The OTel part is
  `io.kronikol.opentelemetry.OtelTraceContext.createParentContext()` (kept in the opentelemetry module so core
  stays zero-dependency) — builds a sampled **remote** parent `SpanContext` whose 32-hex trace id derives from
  the current trace UUID (with a fresh random span id), or `SpanContext.getInvalid()` when no scope is active
  (the .NET `default(ActivityContext)`); complements the read-only `OtelBridge`. Proven by
  `TrackingTraceContextTest` (push/restore nesting, currentTraceId) + `OtelTraceContextTest` (invalid-when-no-
  trace, valid sampled-remote parent with UUID-derived trace id + valid span id). The proxy span-lifecycle
  consumer is the OTel-coupled InternalFlow-capture follow-up.
- [x] **`TestTrackingServerBridge.getCurrentTestInfo()`** — expose the server-side "read test identity from
  the current request" logic as a public API (today it's internal to `KronikolServletFilter`).
  **Done:** `io.kronikol.servlet.TestTrackingServerBridge` (public) ports the .NET
  `TestTrackingServerBridge.GetCurrentTestInfo` — `getCurrentTestInfo(HttpServletRequest)` and a
  source-agnostic `getCurrentTestInfo(UnaryOperator<String> headerLookup)` overload read the
  `kronikol-current-test-name`/`-id` headers (reusing the internal `ServletIdentity` extractor) and return
  the `TestInfo`, or {@code null} when there is no request/lookup or the headers are absent <em>or blank</em>
  (matching .NET's `IsNullOrEmpty` semantics — stricter than the filter's null-only check). Proven by
  `TestTrackingServerBridgeTest` (request + header-lookup reads, absent headers, blank name/id, null
  request/lookup).
- [x] **`ITabularParameterData`** — the interface for supplying tabular data as a *step parameter* (distinct
  from the TabularAttributes declaration feature; consumed by step tracking). *(.NET
  `Tracking/Tabular/ITabularParameterData.cs`.)*
  **Done:** `io.kronikol.report.step.TabularParameterData` (the Java name drops the `I` prefix) ports the
  interface — `getColumns()`/`getRows()` (the report-model `TabularColumn`/`TabularRow`) + a default
  `isLinkedOutput()`. Wired into `StepCollector.buildParameters`: a step parameter value that is a
  `TabularParameterData` now becomes a `TABULAR` `StepParameter` (`TabularParameterValue(columns, rows,
  isLinkedOutput)`) instead of an inline value — completing the previously-deferred tabular-param branch of
  the Step-tracking item. Proven by the new `StepCollectorTest` tabular case. The `TabularInputs<T>`/
  `TabularOutputs<T>` carriers that implement it land with the Tier-4 TabularAttributes item.
- [x] **`TrackingHttpMessageHandlerBuilderFilter` analog** — auto-inject tracking into every framework-
  created HTTP client (Spring Boot starter currently covers only `RestTemplate`).
  **Done:** the Spring Boot starter's `KronikolAutoConfiguration` now auto-injects tracking into all three
  framework-created HTTP clients — the Java analog of .NET's `IHttpMessageHandlerBuilderFilter`: the existing
  `RestTemplateCustomizer` plus a new `RestClientCustomizer` (reuses the same
  `KronikolRestTemplateInterceptor`, which is a `ClientHttpRequestInterceptor`, on every `RestClient.Builder`)
  and a `WebClientCustomizer` (adds `KronikolWebClientFilter` to every `WebClient.Builder`). Each bean is
  `@ConditionalOnClass`-guarded so it activates only when that client is on the user's classpath (added
  spring-webflux as `compileOnly`). Proven by `KronikolAutoConfigurationTest` (all three customizer beans
  registered by default; the RestClient/WebClient customizers actually add our interceptor/filter to a built
  builder). **Note:** .NET's lower-level `IHttpMessageHandlerBuilderFilter` hooks `IHttpClientFactory`; the
  idiomatic Spring equivalent is these per-builder customizers (Spring Boot has no single handler-builder seam).
- [x] **`UnmatchedClientNameRegistry`** — diagnostic registry of unresolved client names (feeds the
  diagnostic report).
  **Done:** `io.kronikol.core.tracking.UnmatchedClientNameRegistry` ports the .NET registry — thread-safe
  `record(clientName)` (counts), `getRecordedNames()` (ordered by count descending, ties stable by insertion
  order to match .NET's stable `OrderByDescending`), and `clear()`. Wired to the existing
  `ServiceNameResolver.onUnmatchedClientName` seam (an adapter passes `UnmatchedClientNameRegistry::record`).
  Now that the portable registry exists, the `DiagnosticReportGenerator` renders the previously-deferred
  "⚠ Unmatched HTTP Client Names" section (the warning table + fix guidance), conditional on a non-empty
  registry so the byte-for-byte golden (empty registry) is unaffected. Proven by
  `UnmatchedClientNameRegistryTest` (record/count/ordering/ties/clear/null + the `ServiceNameResolver` wiring)
  and the diagnostic-report tests (section renders with entries, omitted when empty, golden still byte-equal).

---

## Tier 5 — Tooling & onboarding

- [x] **Maven plugin** — a Mojo mirroring `kronikol4j-gradle-plugin` (fork dir + merge task). Maven users
  currently have only the CLI.
  **Done:** new `kronikol4j-maven-plugin` module with `KronikolReportMojo` (goal `kronikol4j:report`, bound to
  the `verify` phase) — merges the report fragments emitted by forked test JVMs into one HTML report by
  delegating to the same `MergeCommand` engine as the CLI (and the Gradle task), with `fragmentsDir`/
  `outputHtml`/`title` parameters; it creates the output directory before merging and treats the
  no-fragments exit code as a no-op. Because Gradle builds this module (no `maven-plugin-plugin`), the Maven
  descriptor `META-INF/maven/plugin.xml` is hand-authored, with its `@version@` token filtered to the build
  version by `processResources`. Forked JVMs emit fragments when `kronikol.run.dir` is set via Surefire/
  Failsafe `systemPropertyVariables` (documented in the wiki + Mojo javadoc — the Maven analog of the Gradle
  plugin auto-setting it on `Test` tasks). Proven by `KronikolReportMojoTest` (end-to-end merge of a real
  fragment → HTML, missing/empty fragments-dir no-op, descriptor packaged + version-filtered) + wiki page.
- [x] **Project templates / archetypes** — the `dotnet new kronikol-*` analog (Maven archetype / `gradle
  init` skeleton) for each test-framework combo.
  **Done (decision + delivered starters):** Java has no `dotnet new`-style template **registry** — Gradle's
  `init` ships only built-in types, and Kronikol4J is Gradle-first — so the faithful analog is **copyable
  starter skeletons** committed under `templates/`. Added `templates/kronikol4j-junit5-gradle` (Gradle Kotlin
  DSL: applies the `io.kronikol.kronikol4j` plugin, JUnit 5, `kronikol4j-junit5` + `kronikol4j-http`, a
  `BaseComponentTest` wired with `@ExtendWith(KronikolExtension.class)`, and a sample `TrackingHttpClient`
  test) and `templates/kronikol4j-junit5-maven` (the Maven equivalent: Surefire `kronikol.run.dir` +
  `kronikol4j-maven-plugin` `report` goal). Both cover the build-tool × primary-framework matrix; TestNG /
  Cucumber follow the same shape (swap the integration dep + base class — documented). The starters are
  template *resources* (not wired into the Gradle build, exactly like .NET's `templates/` sources), with a
  `templates/README.md` index + a wiki **Project Starters** page. **Decision:** a Maven archetype
  (`mvn archetype:generate`) is the more *instantiable* form but needs the `maven-archetype-plugin` to build a
  valid descriptor (awkward in this Gradle repo, Maven-users-only) — noted as a possible future addition; the
  copyable starters already serve both Gradle and Maven.
- [x] **Build-time weaving auto-wiring** — the assertion/step weavers as Gradle/Maven tasks, so users don't
  need an explicit `-javaagent:` argument (the ByteBuddy agent exists but isn't auto-wired). .NET ships
  three distinct build packages: `Kronikol.StepTracking` (`.targets` that codegen the step attributes + run
  the IL weaver after compile, gated by `<TrackStepsEnabled>`), `Kronikol.AssertionTracking` (Mono.Cecil IL
  weaver + `@TrackAssertions`/`@SuppressAssertionTracking` codegen), and `Kronikol.AssertionRewriter` (a
  Roslyn *source* rewriter running before compile). Decide the Java equivalent for each (AST/bytecode pass)
  or document any as an explicit boundary.
  **Done:** the Gradle plugin now auto-attaches the assertion agent. New `kronikol { attachAssertionAgent =
  true; assertionAgentCoordinates = "…" }` opt-in: the plugin creates a resolvable `kronikolAssertionAgent`
  configuration that (lazily, via `addAllLater` gated on the flag) declares the agent dependency — defaulting
  to the plugin's own `io.github.lemonlion:kronikol4j-assertj-agent:<version>` — and registers a
  `jvmArgumentProvider` on every `Test` task that resolves the agent jar and emits `-javaagent:<jar>
  -Dnet.bytebuddy.experimental=true`. The arg-computation is factored into the pure `AssertionAgentArgs`
  helper (unit-tested: disabled→none, no-jar→none, enabled→both args) and the wiring is tested via
  `ProjectBuilder` (`KronikolPluginTest`: dep declared only when opted in, provider registered, default off).
  **Maven auto-attach done (2026-06-28) → item complete `[x]`:** the Maven plugin now mirrors the Gradle
  auto-attach with a `prepare-assertion-agent` goal (`PrepareAssertionAgentMojo`, bound to the `initialize`
  phase, `threadSafe`) — it resolves the agent jar from `${plugin.artifactMap}` (default key
  `io.github.lemonlion:kronikol4j-assertj-agent`, declared as a plugin dependency so it lands there) and
  prepends `-javaagent:<jar> -Dnet.bytebuddy.experimental=true` to the `argLine` project property Surefire/
  Failsafe read — the same pattern as `jacoco:prepare-agent`. Opt out with `-Dkronikol.skipAssertionAgent=true`.
  The arg-line computation is the pure `AssertionAgentArgLine` helper (unit-tested), wired in the Mojo + the
  hand-authored `plugin.xml`. Proven by `AssertionAgentArgLineTest` + `PrepareAssertionAgentMojoTest` (resolves
  jar → sets argLine, prepends to existing, skip no-op, missing-agent no-op).
  **Documented boundary (not a gap):** .NET's two *compile-time* rewriters have no auto-wired Java equal —
  `StepTracking`'s attribute codegen + post-compile IL weave and `AssertionRewriter`'s Roslyn *source* rewrite
  are the C#-IL / source-AST boundary already documented at the assertion/diagnostic items (the runtime
  ByteBuddy agent — now auto-attached on **both** build tools — is the IL-weaver analog; closure-value
  resolution / readable-assertion substitution stays the documented gap on the Assertion-fidelity item). The
  actionable scope of this item (auto-wire the agent for Gradle + Maven) is complete.
- [x] **Kafka build-interception package** — `Kronikol.Extensions.Kafka.BuildInterception`. Decide
  Gradle/Maven equivalent.
  **Premise corrected by reading the source:** it is **not** MSBuild interception targets — it is a **Harmony
  runtime monkey-patch** (`KafkaBuildInterceptor.cs`, `Lib.Harmony` dependency) that postfix-patches
  `ConsumerBuilder<TKey,TValue>.Build()` / `ProducerBuilder<TKey,TValue>.Build()` so each returns a
  tracking-wrapped `IConsumer`/`IProducer` — zero-production-code-change Kafka tracking (the runtime swaps the
  builder's return value).
  **Decision (documented boundary):** there is **no faithful Java auto-swap analog**, for two structural
  reasons: (1) the Apache Kafka *Java* client has no `ConsumerBuilder`/`ProducerBuilder` with a `.Build()` —
  consumers/producers are constructed directly (`new KafkaConsumer<>(props)`); and (2) a JVM constructor
  cannot return a substitute instance, so the "swap the return value" technique Harmony uses on `Build()`
  cannot be reproduced on a constructor even with ByteBuddy (the project's Harmony/IL-weaver analog). The
  supported Java paths instead are: **(a)** the explicit `TrackingKafkaProducer`/`TrackingKafkaConsumer`
  decorators in `kronikol4j-messaging` (already present — the `KafkaTrackingInterceptor.WrapConsumer/
  WrapProducer` analog, zero SDK dependency); and **(b)** for zero-call-site-change wiring, decorating Spring
  Kafka's `ConsumerFactory`/`ProducerFactory` (whose `createConsumer()`/`createProducer()` return the
  `Consumer`/`Producer` *interfaces* — the real Java seam the .NET builder occupies) via a Spring
  `BeanPostProcessor`. This is the same "Spring DI decoration replaces .NET build/IL interception" idiom
  already locked in for `ServiceCollectionDecoratorExtensions`. **No separate build-interception package /
  Gradle/Maven task is warranted.** The Spring-Kafka factory-decorator auto-config was delivered with the Kafka
  adapter (`KronikolKafkaFactoryBeanPostProcessor`) — only relocated to its proper home, not skipped.
  Documented in the wiki Kafka section.
- [x] **CLI distribution form** — fat-jar is built; decide on `jbang` / `jreleaser` packaging and a
  `dotnet tool install`-equivalent one-line install (PORT_PLAN Appendix B).
  **Done:** the fat-jar wasn't actually wired (only a `Main` class existed) — added a `fatJar` Gradle task to
  `kronikol4j-cli` (Main-Class `io.kronikol.cli.Main` + all runtime deps bundled, signature files excluded,
  hooked into `assemble`), producing the runnable `kronikol4j-cli-<version>-all.jar`. **Decision (Appendix B):**
  **jbang** is the chosen one-line-install form (the `dotnet tool install` analog) — it resolves the published
  jar + transitive deps and runs the Main-Class, needing no extra release pipeline; added a repo-root
  `jbang-catalog.json` (`kronikol4j` alias → the `kronikol4j-cli` GAV + Main-Class). jreleaser/native-image
  was considered but not adopted (documented in the wiki) — needless release infra for a small JVM CLI.
  Proven by `CliDistributionTest`, which builds the fat-jar (the `test` task depends on `fatJar`) and spawns
  `java -jar <fatjar>` end-to-end: merges a real fragment → HTML, plus the usage/exit-code contract (0/2/3).
  Wiki page added.

---

## Tier 6 — Minor helpers, exposed-API gaps & wiring fixes

Small but real parity items — convenience helpers, factory methods, and "the code exists but isn't wired in"
fixes. Listed for completeness so nothing is silently dropped.

- [x] **`PhaseVariantExtensions`** (`attachVariants`/`withVariants`) — the helper that conditionally computes
  + sets `setupVariant`/`actionVariant` on a log (only when phase is Unknown and a verbosity override is
  configured). The fields exist on the log; the helper that populates them does not. *(.NET
  `PhaseVariantExtensions.cs:24`.)* **Done:** `io.kronikol.core.tracking.PhaseVariantExtensions` (static
  generic helpers, since Java has no extension methods); both no-op guards ported (phase ≠ Unknown → skip;
  no override → skip) and per-override fallback to base verbosity. Proven by `PhaseVariantExtensionsTest`.
- [x] **`TestInfoResolver.createHttpFallbackFetcher`** — the static factory producing a combined
  "HTTP-headers-first, then delegate" identity fetcher. *(.NET `TestInfoResolver.cs:86`.)*
  **Done:** `TestInfoResolver.createHttpFallbackFetcher(UnaryOperator<String> headerLookup,
  Supplier<TestInfo> fallback)` returns a `Supplier<TestInfo>` that reads `CURRENT_TEST_NAME` +
  `CURRENT_TEST_ID` from the request headers and falls back to the delegate when either is absent — the
  .NET `CreateHttpFallbackFetcher` analog. .NET's `IHttpContextAccessor` is replaced by a platform-neutral
  `UnaryOperator<String>` (header name → value) so `kronikol4j-core` stays HTTP/servlet-API-free; adapters
  bind it to their request (e.g. `request::getHeader`). Mirrors .NET's edge handling: both headers required,
  and a `null`/throwing lookup swallows and delegates. Proven by `TestInfoResolverTest` (4 new cases:
  prefers headers, falls back when absent / only one header / null+throwing lookup).
- [x] **`PhaseConfiguration.resolvePhaseFromStepType`** — expose the Given/And/But→Setup, When/Then→Action
  mapping on `PhaseConfiguration` (the logic exists only inside the Cucumber module's `GherkinPhase`).
  **Done:** `PhaseConfiguration.resolvePhaseFromStepType(String)` ports the .NET stateless mapping verbatim —
  `null`→Unknown; case-insensitive *prefix* match (`StartsWith(OrdinalIgnoreCase)` → `toUpperCase(Locale.ROOT)`
  + `startsWith`, so `"Given that …"` resolves) on `GIVEN`/`AND`/`BUT`→Setup, `WHEN`/`THEN`→Action, else
  Unknown. This is the .NET `ResolvePhaseFromStepType` analog and is deliberately distinct from the Cucumber
  module's `GherkinPhase.forKeyword`, which is the *stateful* variant where `And`/`But` inherit the current
  phase (correct for live Gherkin step streams) — both are kept. Proven by `PhaseConfigurationTest` (4 new
  cases: Given/And/But→Setup, When/Then→Action, case-insensitive prefix, null/empty/unmatched→Unknown).
- [x] **`ProcessingCorrelation` naming/signature parity** — `wrapSync` named alias + the cancellation-signal
  parameter on the batch wrapper (Java's batch wrapper omits it). *(.NET `ProcessingCorrelation.cs:41`.)*
  **Done:** (1) `wrapSync(Consumer<T>, keySelector)` added as the .NET `WrapSync` naming alias of the existing
  `wrap` (Java's `wrap` already *is* the synchronous `Action<T>` form; the alias gives API-name parity).
  (2) Cancellation-aware overloads of both async wrappers — `wrapAsync(BiFunction<T, BooleanSupplier,
  CompletionStage<Void>>, …)` and `wrapBatchAsync(BiFunction<Collection<T>, BooleanSupplier,
  CompletionStage<Void>>, …)` — the parity twins of .NET's `Wrap`/`WrapBatch` which thread a
  `CancellationToken` to the handler. Java has no universal cancellation token (documented boundary, cf.
  `TrackingSerializerOptions`' `FilterCancellationTokens` note), so the cooperative signal is modelled as a
  `BooleanSupplier` (`getAsBoolean()` ≡ `CancellationToken.IsCancellationRequested`); the wrapper establishes
  the scope (batch: from the first correlatable item) and forwards the signal unchanged. The token-less
  forms are kept (Java idiom). Proven by `ProcessingCorrelationTest` (3 new cases: `wrapSync` scope+clear,
  per-item + batch async signal forwarding).
- [x] **Wire `DiagnosticReportGenerator` into `ReportFinalizer`** — the diagnostic generator is fully ported
  but never triggered from the finalization path (.NET invokes it when diagnostic mode is on and there are
  logs but no test contexts). Depends on the `diagnosticMode` toggle (Tier 2).
  **Done:** added the `diagnosticMode` toggle to `ReportOptions` (6th record component, default `false`, with
  `withDiagnosticMode`, the `kronikol.report.diagnosticMode` system property in `fromSystemProperties`, and
  Gradle-DSL exposure via `KronikolExtension.getDiagnosticMode`) and wired `ReportFinalizer` to write
  `DiagnosticReport.html` at both .NET trigger points: (1) the normal path — after the main report — and
  (2) the empty path — when `RunResults.isEmpty()` but tracked logs exist (the "logs recorded but no test
  contexts" case, where the main report is skipped but the diagnostic still explains the empty result). The
  "Configuration" dump reflects the actual `internalFlowTracking` toggle and defaults the rest to the .NET
  baseline until their owning flags land. Proven by `ReportFinalizerTest` (4 new cases: normal-path write,
  empty-path write, off-by-default, system-property read) with the full suite + goldens still green.
- [x] **CLI merge title resolution** — `kronikol4j merge` title behavior now matches .NET. **Premise
  corrected by reading the source:** .NET does *not* derive the title from CI metadata — `MergeableReport`
  has **no title field at all** (verified: no `Title` in `MergeableReport.cs`/`MergeableReportMerger.cs`/
  `MergeableReportReader.cs`), and `MergeableReportRenderer.Render` resolves `title ??= "Test Run Report"`
  from the CLI `-t` arg alone. The real divergence: Java's `ReportFragment` *does* carry a `title` (set by
  the forked runner's `ReportFragments.fromRun(title)`) which round-trips through the fragment JSON, so a
  merge **without** `-t` surfaced the first fragment's title instead of the default. **Fix:**
  `MergeCommand` now applies the resolved title to the merged fragment *unconditionally* (`withTitle(title)`,
  `null` when `-t` absent), clearing any fragment-carried title so the renderer's `"Test Run Report"` default
  applies — exactly mirroring .NET (the renderer owns the default; merge never leaks fragment titles). The
  Gradle/Maven plugins are unaffected (both always pass `-t`, defaulting to `"Test Run Report"`). Proven by
  `MergeCommandTest.defaultsTitleAndIgnoresFragmentCarriedTitleWhenNoFlagGiven` (+ the existing `-t` override
  test stays green).

---

## .NET-side features shipped after this audit (divergence ledger)

- **Ingest: the wire and span merge moved ahead of the unattributed filter (.NET 3.22.3, 2026-09-21).**
  Report-content change on the ingest lane only, and nothing to port today: this port has no
  `InteractionMerger` and no `DropUnattributed`. Recorded so a future ingest port takes the right order
  (content claims, window, phases, **merge**, then the drop), ranks merge candidates that already agree
  on their test first, and keeps a wire record's test when its span twin has none. With contested
  claims a .NET `TestRunReport.json` now holds records that 3.22.2 dropped. .NET record:
  `plans/HISTORY_VERDICT_NOISE_PLAN.md` S2. The same plan's other slices (3.22.2 templater, and the
  history analyzer releases that follow) touch cross-run history, which this port does not have.

- **Note appearance controls: never ported, and .NET 3.22.0 changed what a default report emits
  (2026-09-18).** The port has neither note-appearance select (`note-font-select`, `note-width-select`)
  nor the hover glyphs: Part B of .NET's `NOTE_WRAP_AND_WIDTH_PLAN` (3.0.85) never reached it and had no
  entry here. As of 3.22.0 a default .NET `BrowserJs` report that draws notes emits only the **width**
  control: `<select class="note-width-select" …>` with
  `<optgroup label="Note width"><option value="default" selected>Wrap</option><option value="full">Wide</option></optgroup>`
  (the options read `Fit` / `Full` from 3.0.85 to 3.21.0), a two-state `title`, and the `↔` glyph. The
  **font** control (`Aa` / `Mono` select, `M`/`A` glyph) is behind the new
  `ReportConfigurationOptions.ShowNoteFontControls` (default `false`), so it need NOT be ported for default
  parity; a configured `NoteFont = Monospace` still seeds `window._noteFontDefault = 'mono'` with the
  controls hidden. The script gains one token, `__NOTE_FONT_CONTROLS__` to `window._noteFontControls`, and
  `collapsible-notes-styles.css` now covers all three note selects in one rule and one `.details-pending`
  rule. Byte parity for a report that draws notes stays broken until the width control is ported; take
  the ≥3.22.0 script and stylesheet together with the markup (the JSON/YAML select is unchanged and
  deliberately has no optgroup: Chromium draws a grouped select 15px wider closed). .NET record:
  `plans/NOTE_APPEARANCE_CONTROLS_PLAN.md`.

- **Two report sections left the HTML by default (.NET 3.21.0, 2026-09-16).** Report output change, and
  a subtractive one: `TestRunReport.html` no longer carries the History section beside the timeline or the
  "Report diagnostics" block under the summary unless the run asks for them, through the two new options
  `ShowHistorySection` and `ShowReportDiagnosticsSection` (both `bool`, default `false`) or, on the CLI,
  `kronikol ingest --diagnostics-section`. `kronikol merge --history` sets the history one for the report
  it renders. Nothing else moved: the sparkline and verdict pill stay beside each scenario under the
  unchanged `EmbedHistoryInReport`, and every diagnostic still reaches `TestRunReport.json`'s
  `diagnostics` array, its schema, `IngestResult.Diagnostics` and the console. Java has neither section
  (cross-run history is unported, and the diagnostics block was never rendered), so byte parity is
  unaffected either way; what Java needs when it ports them is the two option defaults, and the rule that
  a section's absence is the default rather than a sign of an empty run.

- **A proxy tap's disposal (.NET 3.20.1, 2026-09-16).** No report output change, no capture semantics
  change, nothing for a Java reader to accept: `Kronikol.Extensions.ProxyTap` released its
  `HttpListener` with `Stop()` then `Close()`, and off Windows the second removal re-binds the port the
  first one freed, so a disposal could throw `HttpListenerException: Address already in use` when
  something took that port in between (.NET issue #74). `Close()` alone now, tolerating
  `HttpListenerException`. Java has no ProxyTap equivalent, and the JDK's `HttpServer` has no such path;
  the entry is here so the ledger has no gap at 3.20.1. Also in the release: two templates that a
  release had left a version behind, and a test holding every template pin to one version.

- **The owner window and count changes confirmed (.NET 3.20.0, 2026-09-15).** Report output change:
  `attributionSource` gains the value `DocumentFlow` (JSON/YAML/XML; the schema's enum lists it and the
  schema's description now names `DocumentOwner` and `DocumentFlow`; the XSD types the source as a string
  and is unchanged): a detached flow that had just written a scenario's document made this call between
  that write and its next operation on the document, so it is attributed to that scenario; expiry treats it
  with the inherited sources. History: a count-only change is `behaviour-changed` on the second run that
  holds it (`HistoryCountRuns`, default 2; `HistoryAnalysisOptions.CountRuns`; `--count-runs` on the gate and
  on `query history`), and the evidence texts for a count change are new (`calls 5 in gh:41:1 to 6 now; a
  count verdict needs the new count held for 2 runs`, `the same calls made a different number of times:
  calls 5 to 6 in gh:42:1 and now, constant over the 12 runs before`, `calls 6 in gh:42:1 to 5 now; back to
  the count held over the 12 runs before it`). Capture-side otherwise: `DocumentOperationKind`,
  `DocumentOwnership.ForOperation` and `AfterWrite`, `TestIdentityScope.OwnerWindow`, a Mongo claim by
  filter attributed by its reply, and the store registering attributed writers only. Java has none of it; a
  Java reader of a .NET report only needs to accept the value.

- **Attribution by document ownership (.NET 3.19.0, 2026-09-15).** Report output change: `attributionSource`
  gains the value `DocumentOwner` (JSON/YAML/XML; the schema's enum lists it, the XSD types the source as a
  string and is unchanged): nothing named a scenario, but the call named a document a scenario had written
  earlier in the run, so it is attributed to that writer for that one call; expiry treats it with
  `TestContext` and `GlobalFallback`, so such a call after its owner ended appears in `background` as
  `Expired` with `expiredFrom`. Capture-side otherwise: `DocumentOwnership.Resolve`,
  `TestCorrelationStore.Lookup`, `AttributeByDocumentOwner` on the Cosmos and Mongo options, and the Mongo
  classifier naming a single insert's, update's or findAndModify's `_id` (before, no Mongo write reached
  the store). Java has none of it; a Java reader of a .NET report only needs to accept the value.

- **Alternating verdicts and failed sends (.NET 3.18.0, 2026-09-15).** Report output changes: every
  interaction carries `error` (JSON/YAML; `Error` in XML, after `StatusText` in the XSD), null unless
  the call threw, in which case `statusText` is the exception's type behind a bang
  (`!HttpRequestException`) and `statusCode` is null; the history verdict names gain `alternating`
  (`data-history-verdicts`, the pill, `$alternating` in the search box) and the stylesheet's
  behaviour-changed group gains `.history-verdict-alternating`; the **Background calls** heading reads
  `N: M after a scenario ended, K with no scenario` (or the single part) and its note names the
  `(no scenario)` rows. Capture-side: `TestTrackingMessageHandler` and `CosmosTrackingMessageHandler`
  log a response half on a thrown send (`FailedSend`); `HistoryAnalysisOptions.AlternatingRuns` and
  `ReportConfigurationOptions.HistoryAlternatingRuns`. Java has none of it; a Java capture that throws
  leaves nothing, as its HTTP trackers log both halves only after a response (corrected at .NET 5.34.3).

- **A scenario's calls are the scenario's (.NET 3.17.0, 2026-09-15).** Report output changes: every
  scenario carries `endedAt` (JSON/YAML; `EndedAt` in XML and the XSD); every interaction carries
  `attributionSource` and `expiredFrom` (JSON/YAML/XML; XSD); the data files gain a root `background`
  block (`calls`, `afterScenarioEnd`, `interactions`; required by the JSON schema; XML `<Background>`
  before `<Diagnostics>` with empty containers omitted); the HTML gains a `<details
  class="background-calls">` section with a table and the stylesheet the rules for it; the
  diagnostics gain the `BackgroundCalls` kind; the history ledger gains a `shapes` line and the run
  line `shapes`/`callSets`, and `behaviour-changed` evidence names `new:`/`gone:` calls. Capture-side:
  `AttributionSource` on every log, `TestIdentityScope.Detach`/`ClearMessageIdentity`,
  `DetachHostedServicesFromTestIdentity`, and a report-time `BackgroundAttribution.Expire` pass over
  the logs before any output reads them. Java has none of it; fixtures captured before 3.17.0 have
  no `endedAt`, no provenance and no `background` block, and the HTML golden gains a section only
  when a run has background calls.

- **Timestamps on every capture, and no phantom Cosmos `Create` (.NET 3.15.1, 2026-09-14).**
  `RequestResponseLogger.Log` stamps `Timestamp` when the capturer did not, so every non-HTTP
  interaction now carries `timestamp` in the JSON, YAML and XML data files (it was null for Cosmos,
  Kafka, SQL, MongoDB, Spanner, ClickHouse and BigQuery captures) and gets a `durationMs` where its
  request and response were logged separately; and `CosmosOperationClassifier` reads
  `x-ms-cosmos-is-query-plan-request` as `Other`, so the plan fetch the SDK makes before a query is
  skipped in `Summarised` instead of rendering as a `Create` arrow. Java: the generic recorder's log
  path should stamp the same way, and the Cosmos classifier port needs the header rule; fixtures
  captured before 3.15.1 keep the phantom `Create`.

- **Cross-run history (.NET 3.9.0–3.11.0, 2026-09-14) — .NET-only, and the first divergence that
  depends on a file outside the report.** .NET added `Kronikol.History`: an append-only
  `.kronikol/history.jsonl` ledger the run reads and appends to, per-scenario verdicts (`broke`,
  `failing`, `always-failing`, `fixed`, `flaky` by flip rate, `new`, `slower`, `behaviour-changed`
  from templated interaction fingerprints, `quarantined`, `unknown`), and every surface says what it
  found: `Failures.md` opens with a `**History:**` line and orders regressions first, `Failures.jsonl`
  carries a `history` member per failure, `ctrf-report.json` sets `flaky` and `extra.kronikolHistory`,
  the pointer prints a `history:` line, and **3.11.0 renders it in `TestRunReport.html`**: a
  `data-history-verdicts` attribute on every scenario `<details>` (and outline row), a
  `<span class="history-sparkline">` plus `<span class="history-verdict …">` pill in each scenario
  summary, a `<details id="history-section">` beside the timeline, new `.history-*` rules in
  `stylesheets.css`, and a fifth `verdicts` argument threaded through `advancedSearchEvaluate` /
  `advancedSearchMatch` / `kronDeepMatchesItem` and the worker item payload (`$flaky` in the search
  box). Also new: `kronikol history` (record/init/show/verify/prune/compact/gate/quarantine/rename/
  doctor/import), `kronikol query history`, `kronikol merge --history`, fifteen
  `ReportConfigurationOptions` members (`HistoryFilePath`, `HistoryWindow`, `EmbedHistoryInReport`…),
  a `History.run.json` fragment beside every report, and `Scenario.ResultDefaulted`.
  **Byte parity holds whenever there is no ledger**: with no `.kronikol` or `.git` above the output, no
  `KRONIKOL_HISTORY`, or `KRONIKOL_HISTORY=off`, every output is byte for byte what it was — the parity
  harness must run with `KRONIKOL_HISTORY=off` (Kronikol's own test projects do, via `test.runsettings`)
  or the .NET side will write `History.run.json` and, inside a repository, a ledger line. Porting is a
  Tier-4 feature: the ledger format (`historyFormatVersion` 1, roster lines keyed by
  `sha256(suite + ids)[..16]`, run lines with the `P F S B A ? .` alphabet) is the cross-language
  contract, and the JS changes are in the shared scripts the port already copies verbatim.

- **PlantUML statement-length caps (.NET 3.0.48, 2026-08-23) — .NET-only.** (Entry added
  2026-08-29; this divergence predates the two below but was not ledgered at the time.) .NET added
  `PlantUmlStatementLimits` + `PlantUmlStatementGuard`: measured engine limits (message statements parse up
  to 2,000 trimmed chars — PlantUML's OWN parser limit, confirmed against the real jar via IKVM, so it
  binds every renderer including Java's; block openers ~1,471 and coloured `hnote across` bars ~1,400 are
  TeaVM/plantuml.js-build artifacts — the coloured-bar overflow crashes the JS engine with `RangeError`,
  losing the whole fragment's SVG). Generation now caps request/user-action/response/loop labels against
  the real whole-statement length (prefix + `[[#iflow-…]]` wrapper + GraphQL suffix counted), preserves a
  truncated request's full path in the request note under `[Full path]`, funnels every raw append through a
  statement-classifying guard, and the browser failure block names the offending line/kind/length. **Java's
  `PlantUmlCreator` has no equivalent**: a >2,000-char statement (e.g. a ~5,000-char Redis DELETE path)
  makes the engine abandon the whole diagram with `Syntax Error? (Assumed diagram type: class)` on the Java
  side while .NET truncates and renders. When porting, take `PlantUmlStatementLimits` (constants + XML-doc
  measurement table), the `PlantUmlCreator` cap sites, and the `plantuml-browser-render-script.js`
  diagnosis together; the .NET integration tests pinning the 2,000/1,471/1,400 boundaries are the parity
  fixtures to reuse.

- **OTLP export (.NET 3.0.60, 2026-08-27) — .NET-only for now.** `Kronikol.Extensions.Otlp` gained the
  outbound direction: `OtlpSpanMapper`/`OtlpJsonEncoder` (pure pair→span mapping + OTLP/JSON encoding),
  `OtlpExporter` (batch POST), `OtlpExportSink` (streaming `IRequestResponseSink` with bounded-queue/D3
  discipline), and the `kronikol export` CLI verb — Kronikol captures pushed to Tempo/Jaeger/any collector
  as OTel spans, captured W3C ids preserved, one test = one trace by default. Wiki:
  `Exporting-to-OpenTelemetry.md`. The Java side gains the *inbound* tap first (see `OTLP_TAP_PLAN.md`);
  export here is a later follow-on — when ported, the .NET encoder's golden strings and the
  decode-back-through-`OtlpTraceReader` oracle are the parity fixtures to reuse.

- **Note backslash escaping REMOVED (.NET 3.0.62, 2026-08-28).** .NET deleted
  `EscapeForPlantUmlNote` (the blanket `\`→`\\` doubling applied to `note left/right … end note` bodies):
  probing plantuml.js 1.2026.6 AND the real PlantUML jar showed block notes render backslash sequences
  literally (`\n`, `\r`, `\"`, `\\`, `\uXXXX`, trailing `\` all verbatim; the ONLY consumed sequence is
  `\t`, always rendered as a real tab — the final `\t` pair of any backslash run is consumed, so doubling
  never protected it and merely made a wire `\n` display as `\\n`). The browser script's
  `reconstructNoteJson` no longer halves backslashes and `escapeNoteLine` no longer doubles them.
  **Java still doubles** (`PlantUmlCreator` port, pinned "identical" in `JAVA_PORT_PLAN.md` §escaping) —
  when re-syncing, remove the Java doubling AND take the ≥3.0.62 `collapsible-notes-script.js` in the same
  commit (the script pair travels with the generator: a new script with a doubling generator, or vice
  versa, corrupts the YAML toggle's reconstruction). Golden fixtures are pinned at 3.0.43 and unaffected
  until recaptured.

- **Kept runs, `Run.json` and `--run` (.NET 3.27.0, 2026-09-21).** Before a run writes, .NET moves the
  previous run's files to `<reports>/runs/<run>/` (`ReportConfigurationOptions.KeepRuns`,
  `KRONIKOL_KEEP_RUNS`; 3 off CI, 0 on CI, the newest failing run never pruned, and on CI the earlier
  attempts of the same run id kept even at 0), and every run writes a `Run.json` manifest last. Report
  bytes are unchanged, so byte parity holds; **the parity harness must run with
  `KRONIKOL_KEEP_RUNS=off` beside `KRONIKOL_HISTORY=off`** (Kronikol's own test projects do, via
  `test.runsettings`) or the .NET side leaves a `runs/` folder behind on the second run, and the file
  set differs by `Run.json` either way. Tool side: `--run` on every `kronikol query` verb, `history`
  with no report (3.26.0), `history doctor <reports-dir>`, and retries recorded as `attempts`
  (`HistoryFold.Attempts`, `HistoryLedgerWriter.Amend`). The ledger format did not move. Java has no
  query tool, no history and no reports-folder option, so nothing here is portable yet; it rides with
  the Tier-4 history port.

- **Ingest feed patch (.NET 3.27.4, 2026-09-23; `plans/INGEST_FEED_PLAN.md` S1).** Two strings Java
  copies moved. The JSON schema's `durationMs` description now reads "Wall-clock milliseconds between
  the request and its response: the capturer's own measurement when the record carried one (durationMs
  on the NDJSON input), otherwise derived from the two timestamps. Repeated on both halves of the pair;
  null when the request went unanswered and nothing was measured or timestamps are absent."
  (`ReportDataSchema.java:101` and the schema golden hold the old sentence; the schema file differs by
  that string until re-synced). And `ReportDiagnostics.Analyse` gained `internalFlowTracking` (default
  true): the two `InternalFlowSpanStore` lines print only when the option is on, so `kronikol ingest`,
  which turns it off, no longer warns that activity diagrams will be empty; `ReportDiagnostics.java:75`
  is unconditional. Console only, no report bytes. The rest of the patch (`InteractionRecord.FromLog`
  carries `DurationMs`, #94; the ingest builder sets `MarkerKind.Step`/`Assertion` on the markers it
  builds from a tests file, so an ingested run carries `stepPath` and no raw-PlantUML annotations) is on
  the NDJSON path Java does not have.

- **Ingest feed minor (.NET 3.29.0, 2026-09-23; `plans/INGEST_FEED_PLAN.md` S2).** The NDJSON contract
  gains `kind: "marker"` with `markerKind`, `plantUml` and `markerEnd`, one record per override half;
  Java has no NDJSON path, nothing due. Two report-side fixes worth checking against the port, both
  console or data-file, no HTML bytes: `StepAttributionMismatch` was recorded twice per run because the
  data file and `Failures.md` each derived the step attribution (.NET now derives it once in
  `CreateStandardReportsWithDiagrams` and hands it to the standard writer, the mergeable writer and the
  digest), and the mergeable data file was handed the internal-flow log set, null with
  `InternalFlowTracking` off, so a shard written that way had no `httpInteractions` at all (now the
  same log set as the standard file). Byte parity of a run with tracking on and no mismatch is untouched.

- **The toolbar at every width (.NET 3.29.2, 2026-09-24; `plans/TOOLBAR_AT_EVERY_WIDTH_PLAN.md`).** Report
  HTML changes in every report, and none of it is mirrored here (D11, freeze or backfill, is unanswered,
  so this is a ledger entry only). What moved, for whoever re-syncs:
  `stylesheets.css` gains `white-space: nowrap` on `.export-btn`, `flex-wrap: wrap` on
  `.filtering-box-header`, `.filtering-box-export` and `.toolbar-left`, a band block
  `@media (min-width: 768.02px) and (max-width: 1160px) { .header-row { flex-wrap: wrap; } .filtering-box { flex-basis: 100%; } }`
  (the lower bound is 768.02, not 769, so a fractional viewport cannot fall between it and the phone
  block), and a CI-box cap (`.ci-metadata table { max-width: 100% }`, label cells `nowrap`, value cells
  `overflow-wrap: anywhere`, `.ci-metadata { max-width: 20em }` from 768.02 px). The six `.diagram-toggle*`
  rules left `internal-flow-popup-styles.css` for `stylesheets.css` (beside the `[data-layout="inline"]`
  rules), with `flex-wrap: wrap` added, so the scenario toolbar is styled without internal-flow tracking.
  The custom stylesheet moved: .NET now emits `HtmlReportStyleSheet + "\n"` first and the custom sheet
  (`"\n" + stylesheet`) on the same template line as `internalFlowPopupStyles`, after the four component
  sheets and before the `customCss` block; `DotNetHtmlReportRenderer.java:320-326` still appends it right
  after the base sheet, where .NET had it until now. The trailing newline was kept, so a report without a
  custom sheet gains no byte from the move (checked on six such shapes against 3.29.1); a Java
  `Specifications.html` with the violet theme differs from .NET's by the move as well as by the rules.
  The violet constant was reordered (hovers before active rules) and extended; this port has no copy of
  it. `InternalFlowPopupCustomStyleSheet` is now applied: the two .NET call sites compose it after the
  theme when `InternalFlowTracking` is on (`ReportGenerator.UserStylesheets`), so the Tier-4
  InternalFlow item's reason for leaving it unported ("no consumer in the .NET source") no longer holds.
  Before this release the Java copies were already behind: `stylesheets.css` by two hunks (the deep-search
  chip and `.step-background`), `collapsible-notes-styles.css` by one (the note select) and
  `inline-svg-styles.css` by one (the fragment placeholder); `internal-flow-popup-styles.css` and
  `context-menu-styles.css` were identical and now differ by the moved rules.

- **What a scenario holds stays inside it (.NET 3.29.3, 2026-09-24; roadmap 1.10, the toolbar plan's
  Q7).** Report HTML changes in every report; not mirrored, a ledger entry only (D11 is still
  unanswered). What moved, for whoever re-syncs:
  - One markup change. .NET now emits `<div class="param-table-wrapper">` around every parameter table,
    not only when the group has a flat view: the `if (hasFlatView)` guards on the opening and closing
    `append` are gone. Java has both guards at `DotNetHtmlReportRenderer.java:1250` and `:1317`.
  - `stylesheets.css`, in rule order:
    - after `.scenario`: `.feature { overflow-wrap: anywhere; }` and
      `.feature table, .error-diff { overflow-wrap: normal; }`.
    - `.raw-plantuml pre { overflow-x: auto; }` is new, after `.raw-plantuml`.
    - `overflow-x: auto` is added to `.example-image`, whose copy in the 768 px block is removed, and to
      `.test-execution-summary`, `.step-param-table`, `.step-param-combined-table` and
      `.features-summary-table-wrapper`.
    - `white-space: nowrap` leaves `span.label`.
    - The stray `rgb(100, 100, 100)` after the `.lightbox-overlay img` rule is removed. The browser
      dropped the `.step-docstring` rule because of it, so a doc string is styled from 3.29.3. The Java
      copy and the parity harness fixture carry the stray text at their line 748.
    - `.attachment-image-link` gains `max-width: min(322px, 100%)` (behind a comment), and
      `.attachment-image` becomes `max-width: 100%; max-height: 242px; box-sizing: border-box` instead
      of `max-width: 320px; max-height: 240px`.
    - Four hover rules and one selected rule are added among the parameterized row tints, after the
      resting tints: `.param-test-table tbody tr.row-{passed,failed,skipped,bypassed}:hover` with
      `#e3fae9`, `#fde5e4`, `#fef1cc` and `#e8e8fd` (behind a comment), then
      `tr.row-active.row-bypassed` with `#dfe0fb`. `tr.row-active.row-skipped` changes from `#fef9e7`
      to `#fce9b8`.
  - The violet constant is untouched.

- **The report fits its window with every section it can hold (.NET 3.29.4, 2026-09-25; the audit of
  `plans/TOOLBAR_AT_EVERY_WIDTH_PLAN.md`).** Report HTML changes in every report; not mirrored, a ledger
  entry only (D11 is still unanswered). No markup changes. What moved in `stylesheets.css`, for whoever
  re-syncs:
  - `body` gains `overflow-wrap: anywhere` (behind a comment), and the 3.29.3 pair after `.scenario`
    becomes one rule: `.feature { overflow-wrap: anywhere; }` is gone and
    `.feature table, .error-diff { overflow-wrap: normal; }` is now `table, .error-diff { overflow-wrap: normal; }`,
    behind a shorter comment. A long token outside the features (a failure cluster's message, a test's
    full name in the History section, a dependency chip) had scrolled the whole page sideways.
  - `.search-help-panel` gains `overflow-x: auto`.
  - `.export-btn` loses `white-space: nowrap` and gains `flex-shrink: 0` and `max-width: 100%` (behind a
    comment): under WCAG text spacing, just above the 1160 px breakpoint, the export buttons ran out of
    the in-row filtering box.
  - The violet constant and the other four sheets are untouched.

- **Diagram colours and an honest theme option (.NET 3.29.6 and 3.30.0, 2026-09-25;
  `plans/DIAGRAM_COLOURS_PLAN.md`, stage 1 P3).** Not mirrored, a ledger entry only (D11 is still
  unanswered). What the port mirrors changes in four places:
  1. **Header ink (3.30.0).** Note header lines are painted with a computed ink, `<color:#686868>` in
     place of `<color:gray>`, at both .NET emitter sites (`BatchGray`, and the `[Full path]` block the
     port does not have). This is a PlantUML-source divergence from every 3.0.43 fixture that carries a
     header. `NoteFormatter.batchGray` keeps `<color:gray>`, and the port's 3.0.43 script assets keep
     matching it literally. That stays self-consistent, because the port never renders .NET-produced
     sources. The .NET scripts read either form through one pattern (`NOTE_HEADER_TAG`), so a
     Java-produced source still collapses and copies correctly in a .NET 3.30.0 report.
  2. **Escaping (3.29.6).** .NET's payload escaper now escapes `<&`, `<:` and `<$`, and so do its step
     bars, test delimiters, assertion notes, UI action labels, internal-flow span labels, the
     render-error placeholder and the YAML note view. The port has no creole escaper, so its notes and
     bars still read them as PlantUML markup. On the port's pin, `v1.2026.3beta6-patched`, `<&name>` is
     dropped from the text, and `<:name:>` asks for `emoji.js` by script tag (in Node, a 20 s timeout).
  3. **Scripts (both releases).** `plantuml-browser-render-script.js` reads a link's rest and highlight
     colours from the SVG instead of the `#000000` and `#0000FF` literals, and explains a bundle-load
     failure. `plantuml-worker-host.js` and `plantuml-render.js` answer a script append with `onerror`,
     and the Node renderer writes escaped XML. The port has no worker host and no Node renderer, by scope
     (.NET's Node renderer is older than 3.0.43), so those two have no counterpart here. The port's 3.0.43
     assets do still carry three defects these releases fixed (corrected by the .NET 3.30.2 audit; this
     entry said nothing here had a counterpart):
     - `context-menu-script.js:235` offers "Copy all caller request payloads" only for a plain `caller ->`
       arrow, so a source written with the default coloured arrows (`-[#…]>`) never gets it (.NET 3.29.6).
     - `plantuml-browser-render-script.js:446` escapes only `<` in the raw PlantUML under a failure
       message, so a source's `&lt;`, `&copy` or `&amp;` shows decoded (.NET 3.29.6 escapes `&` first).
     - `plantuml-browser-render-script.js:486-488` repaints every `#0000ff` text black before it knows
       which are links, and `:523` rests a link in `#000000`, so a focus field painted blue loses its
       colour in any diagram with a link (.NET 3.30.0, S2).
  4. **The report schema (3.30.0)** gains `DiagnosticKind.OptionNotApplied` (the port's pinned schema
     already predates `ReportRotationFailed`), and the shared search-index vectors gain one,
     `header-ink-tag`, which the port does not read. The port has `plantUmlTheme` on `DiagramOptions` and
     on `ComponentDiagramRenderOptions`. On its pin a theme is a silent no-op, the state .NET was in from
     3.0.45 to 3.0.75, and the port emits no diagnostic for it. 3.29.6 also added a vector,
     `creole-loader-markup-escapes`, and .NET's `kronikol query` read a LightBDD step's whole text; the port
     has neither a search index nor the query tool, so neither applies.
- **Captured text escaped from PlantUML's preprocessor and creole (.NET 3.30.1, 2026-09-25).** Three
  divergences:
  1. **The payload escaper (`PlantUmlCreator.EscapeCreoleMarkup`).** It now writes as a code point, `<U+hhhh>`:
     - at a line's start: `'`, `/'`, `!`, `@start`/`@end`, and a whole-line `end note` or `{{`;
     - creole's line markup: `=`, a `|…|` row, a `..x..` separator, and a rule of `-` or `_` alone;
     - anywhere: a `%name(` call, a literal `~`, a `<<…>>` pair, and an odd trailing backslash.

     A decimal character reference gets a zero-width space after its `&`. `~=` is gone, because the engine
     painted its tilde. `EscapeLoaderMarkup` escapes `%name(`. An assertion note's lines get the line-start
     escapes in place of the old zero-width space before `end note`. Line starts the width bound, the
     assertion wrap or the 15,000-character response split create are escaped too, and that split now cuts
     between lines. Any note whose text holds one of these differs from the port's bytes. The port has no
     creole escaper (its `NoteFormatter` only doubles backslashes).
  2. **The search normalizer** decodes `<U+hhhh>` in the same pass as the creole escapes, now before the ASCII
     fold, drops `<U+200B>`, and leaves the query's tildes alone (`kronNormalizeQueryText`). The shared vectors
     gain six cases, and two change: a mid-line `<U+200B>` now normalizes to nothing. The port has no search
     index or normalizer, so it runs none of the vectors; they are the spec a port of the search index
     would follow.
  3. **The report scripts.** Copy and the YAML view decode code points, the YAML view's escaper writes the
     generator's escapes, and the browser splitter reads `@startuml`/`@enduml` off whole lines. The port's
     3.0.43 scripts predate all of it, and the splitter defect is live in them:
     `plantuml-browser-render-script.js:325` and `:333` decide with `indexOf('@startuml')` and
     `indexOf('@enduml')`, so a note quoting a PlantUML source mid-line loses its later parts.
- **The audit of the diagram colours plan (.NET 3.30.2, 2026-09-26).** Not mirrored, a ledger entry only
  (D11 is still unanswered). What changes against the port:
  1. **The PlantUML source.** The request label (`{method}: {path}`) writes `~`, a `%name(` call, every `<`,
     `[` and `]`, an odd trailing backslash and a doubled pair marker the line makes live as code points,
     and breaks a decimal reference with a zero-width space. A step bar's doc string lines and table cells
     write `~`, a `%name(` call and the first `.` of a separator or rule line as code points, add a
     zero-width space after the `&` (already `<U+0026>`) of a decimal reference, and break a doubled `{`
     like the other pairs. The render-error placeholder declares a transparent participant (`hide footbox`,
     three skinparams, `participant " " as renderError`); the port has no placeholder.
  2. **The processors.** A mid-processor now runs before the payload escaper, and a form body reaches it
     one field per line, before the chunking and the `&` dividers; what it returns is escaped. The port has
     no creole escaper for its processors to meet.
  3. **The report script.** `extractIflowMap` decodes `<U+hhhh>` in a link's key, so a label with code
     points still finds its segment. The port's script (`plantuml-browser-render-script.js:36`) has the key
     regex that stopped at a `]`, and its label is unescaped, so a path holding `]` gives it a dead link.
  4. **The tool** (`kronikol query note`, `grep --in notes`, number grep) reads a note as drawn; the port
     has no query tool.
- **A link's text capped for the render worker (.NET 3.30.4, 2026-09-26, `ENGINE_PIN_PLAN.md` S0).** Not
  mirrored, a ledger entry only (D11 is still unanswered). .NET cuts the text inside a request arrow's
  `[[#iflow-<id> …]]` link, and inside a component edge's `[[#iflow-rel-… …]]` link (its method list), to 350
  characters (`PlantUmlStatementLimits.MaxLinkedLabelChars`). The Chromium worker a .NET `BrowserJs` report
  renders in overflowed its stack parsing a longer link, from 980 characters with a cold JIT and from 475 with
  V8's optimizing compilers off, and drew nothing of the diagram. The port emits both links
  (`PlantUmlCreator.java:430`, and the component edge) and caps neither, since it never took .NET 3.0.48's
  statement limits. The component link is API-only on both sides: it is drawn only when stats are passed
  (`ComponentDiagramGenerator.generatePlantUml(List, ComponentDiagramRenderOptions, Map)` here,
  `GeneratePlantUml(…, stats)` in .NET), and no generated report passes them, in .NET since 2.0.92-beta and in
  the port's three callers (`ComponentDiagramReportGenerator.java:37`, `HtmlReportGenerator.java:95`,
  `MergeableReportRenderer.java:33`). The .NET changelog's "user-reported ClickHouse edge" is wrong: that
  report was about a plain label's width, and the link was never in it (corrected 2026-09-26). Its report renders on the main thread with its 3.0.43 script, where no length up to 1,975
  overflowed, so its own reports are not exposed. What differs in the source: a request label past 350
  characters is cut there inside the link in .NET, with the whole path in the note under `[Full path]`, and a
  long method list is cut before the link closes, so the stats line after it stays.
- **The second audit of the diagram colours plan (.NET 3.31.2, 2026-09-26).** Not mirrored, a ledger entry only
  (D11 is still unanswered). What changes against the port:
  1. **The payload escaper** (`EscapeCreoleMarkup`). A carriage return that ends no line is written
     `<U+000D>`: the Java preprocessor ended a line there, past every line-start escape, so `!include` after
     one drew a local file under .NET's `Local` and `Server`. A `<` that opens `<U+hhhh>` (four to six hex
     digits, either case) is written `<U+003C><U+200B>`, since both engines decoded `~<U+0041>` to `A`. A
     `<U+200B>` goes between a backslash and a `t` (both engines drew `\t` as a tab) and between a backslash
     and a `~` the escaper writes (`\~<b>` drew `~<b>`). `|_` at a line's start is written `<U+007C>_`. An
     assertion note's lines get the carriage return too, and the width bound never ends a line right after an
     escape's `<U+200B>`. The port has no creole escaper at all, so all of this is inside the 3.30.1 divergence.
  2. **Step bars** (`StepBarPlantUml.EscapeInline`). A backslash is written `<U+005C><U+200B>`, both as code
     points; the `\<U+200B>` .NET wrote from 3.0.78 is an escape to the Java engine, which drew `U+200B>`. A `<` that
     opens a code point gets `<U+200B>` after its `<U+003C>`, and U+0085, U+2028 and U+2029, which end the
     bar's statement on both engines, are written as code points. The port draws only the legacy one-line bar
     (`StepCollector.java:84`), with no doc string or table, so it has none of this.
  3. **Labels and names.** `EscapeLoaderMarkup` (step names) and `EscapeCapturedLabel` (a request label) write
     U+0085, U+2028 and U+2029 as code points, and the label writes a carriage return or a line feed as a space.
     The response label, a status, goes through `EscapeCapturedLabel`, which leaves a title-cased status
     unchanged and escapes one recorded as thrown (`!…`). The test delimiter folds a test name's line breaks to
     spaces. The port writes all of these as given.
  4. **The report scripts.** The YAML view's `escapeNoteLine` writes the escapes in 1; a collapsed note's
     tooltip decodes the note like Copy box text; `bindIflowLinks` rests a link in the colour of the nearer of
     the texts before and after it (a component diagram's first edge rested in its component's white). The
     port's 3.0.43 scripts have no rest colour logic (.NET 3.30.0 S2), so a hover there still blacks a link out.
- **A component diagram where WebAssembly is off (.NET 3.31.3, 2026-09-27).** Not mirrored, a ledger entry only
  (D11 is still unanswered). Graphviz is WebAssembly. Under V8's `--jitless`, a content security policy without
  `'wasm-unsafe-eval'` or a browser setting that turns WebAssembly off, .NET's render script loaded `viz-global.js`
  anyway and every component diagram drew the engine's "dot/GraphViz has crashed" picture, in the worker and on the
  main thread; its Node renderer, under `NODE_OPTIONS=--jitless`, exited before its first diagram. The script and the
  Node renderer now compile the smallest WebAssembly module first and load Graphviz only when that works, so the
  engine lays the diagram out with its Smetana port; `window.__kronikolRender` gains `webAssembly`, and the console
  names the reason. The port's 3.0.43 script loads `viz-global.js` unconditionally too, so its component diagrams
  draw the same picture there, and leaving Graphviz out would not help it: its `v1.2026.3beta6-patched` engine has no
  `typeof Viz` check and no Smetana fallback (searched 2026-09-26), which the npm engine .NET pins since 3.31.1 has.
  A port of this fix takes that pin first.
- **Marker records get no internal-flow segment (.NET 3.31.4, 2026-09-27).** Not mirrored, a ledger entry only, and
  not needed yet. Since .NET 3.15.1 every captured record carries a time, marker records included, and .NET's
  `InternalFlowSegmentBuilder` then made a segment of each step bar, assertion note and Setup/Action marker out of the
  test's spans after it, which no arrow links (55% of a real report's segment map, #100); a scenario whose only
  records were markers got a whole-test flow of every span of the run; and each marker drew a dashed line labelled
  `: /` in the whole-test flame chart. .NET now gives no segment to a diagram marker or a user action (both stay
  points in time, so a call with no response still ends at the next record and no call's segment changes), groups
  the whole-test spans by calls only, and draws no boundary line for a marker (`BuildWholeTestBoundaries`, which the
  page and the mergeable data file now share). The port has none of the three today: its `RequestResponseLogger.log`
  stamps no time and `TrackingDiagramOverride.marker` sets none, so the time filters in
  `InternalFlowSegmentBuilder.java` (`buildWholeTestSegments` `:46`, `buildSegments` `:77`) drop every marker
  (checked 2026-09-27). The three checks belong with the capture side's timestamps: port them together.
- **A refused `viz-global.js` on the main-thread path, and the Node renderer's script file (.NET 3.31.6,
  published as 3.31.7, 2026-09-27).** Not mirrored, a ledger entry only. An audit of .NET's `ENGINE_PIN_PLAN` made the render script's
  main-thread fallback log, for a `viz-global.js` that failed its hash, the sentence the worker path already logged
  (Graphviz is not loaded, and the engine lays out with its Smetana port), through one `vizMissing` function, so
  the script's bytes change by that function. The port's 3.0.43 script checks no hash and has no refusal to
  describe. The same release writes the .NET Node renderer's script as `plantuml-render.<hash>.js`, because every
  .NET version on one engine shares its cache directory; the port renders in the browser only, so nothing there
  corresponds.
- **The third audit of .NET's `DIAGRAM_COLOURS_PLAN` (.NET 3.31.8, 2026-09-27).** Not mirrored, a ledger entry. Diagram
  sources change: every line goes through `ReplaceXmlInvalidCharacters` (a C0 control other than tab, line feed and
  carriage return, U+FFFE and U+FFFF, as a character, a `<U+hhhh>` or a decimal reference, become a Control Pictures
  glyph or U+FFFD; a decimal reference past U+10FFFF gets `&<U+200B>#`); a backslash in a step name, a test name, a UI
  action's label or a span name is written `<U+005C><U+200B>` (`EscapeOneLineMarkup`); an assertion note's `\t` and
  `\~` get the zero-width space a payload note's got in 3.31.2; a span name's line breaks are written `\n`. Script
  bytes change: the render script's splitter skips every block note's lines and no longer reads `else` as a block
  (its pattern names were shadowed since 3.0.48), it gains an `ON_DEMAND` flag and binds links in inline SVGs;
  `stripAssertionNotes` ends a note at a whole `end note` line; the context menu's `serializeSvg` and the Node
  script write the same stand-ins; the tab toggle renders the view it shows. A NodeJs, Server or Local report with
  internal-flow tracking carries the render script on demand, and its embedded component diagram is drawn by the
  report's renderer. The port renders in the browser only, so the last two have no counterpart; the escapes and
  the script changes do.
- **Internal-flow segments as one gzip blob, and the export redraws what it copies (.NET 3.31.9, 2026-09-27).** Not
  mirrored, a ledger entry only. .NET's `WrapSegmentData` now writes
  `<script id="iflow-segments" type="application/json">{"hidden":[…],"z":"…"}</script>` (or `"has":[…]`,
  whichever list is shorter, a tie giving `has`) in the head where `<script>window.__iflowSegments = {…};</script>` was.
  `z` is the unchanged `System.Text.Json` map, gzipped at `Optimal` and base64'd, written raw (the `puml-data`
  convention, so `GzipBase64.encode(CompactJson.write(data))` reproduces it). `hidden` is every `[[#iflow-…` id in the
  report's diagram sources (the sequence diagrams and the embedded component diagram) that has no map entry, `has`
  every map key some source links, in first-seen order; the public wrapper, given no sources, writes `has` with every
  key; an empty map writes no element. The map's activity-diagram divs carry `data-plantuml="<PlantUML with &, \" and <
  escaped>"` instead of `data-plantuml-z`; the whole-test-flow divs keep `data-plantuml-z`. Changed and to be copied
  verbatim: `internal-flow-popup-script.js` (the map decoded once on the first popup; the popup attached before its
  content with "Loading…"; a decode failure message; `_iflowLoadSegments` and `_iflowHasSegment`; a server-drawn `<a>`
  whose id has no segment loses its href), `internal-flow-popup-styles.css` (`.iflow-loading`, `.iflow-load-failed`),
  `plantuml-browser-render-script.js` (`bindIflowLinks` asks `hasSegment`) and `report-export-function.js`
  (`export_undrawn`: a filtered export resets a drawn or queued diagram and a drawn flame chart, so the export draws
  and binds them; a copied SVG had kept no listener). `InternalFlowHtmlGeneratorTest` byte-compares the script and
  must become a decoded compare, and `GoldenHtmlParityTest` masks a third gzip island beside `puml-data` and
  `data-flame-z`. The mergeable JSON's `internalFlowSegments` keeps its shape; its `content` strings carry the raw
  attribute. Until ported, a Java report keeps working with the scripts it carries, and a Java report given the new
  scripts with the old emitter works too, through the scripts' legacy-object check.
- **Long jumps land on their scenario (.NET 3.31.10, 2026-09-27, published 2026-09-28).** Not mirrored, a ledger entry
  only. .NET's `reveal_url_anchor` (`report-url-hash-function.js`), `jump_to_next_failure`
  (`report-jump-to-failure-function.js`) and the failure-cluster links' `onclick`, which `ReportGenerator` writes, no
  longer call `scrollIntoView({ behavior: 'smooth' })`. They call a new `jump_into_view(target, block)`, defined in
  `report-url-hash-function.js`, which jumps (`behavior: 'instant'`) and re-aims for up to ten frames while the
  target's top moves: a smooth scroll aimed across features `content-visibility: auto` had not drawn yet ran past its
  target to the bottom of the page. The cluster link's `onclick` fragment
  `el.scrollIntoView({behavior:'smooth',block:'start'});` is now `jump_into_view(el,'start');`. And
  `report-init-script.js` calls `parse_url_hash()` last in its `DOMContentLoaded` handler, after the two phone-width
  blocks, where it was first. Copy the three scripts verbatim and move the generator's `onclick` string with them.
  Whether the port's scripts are .NET's byte for byte today was not checked.
- **The internal-flow element's list is counted over the page's own diagrams (.NET 3.31.10, 2026-09-27, published
  2026-09-28).** Not mirrored, a ledger entry only. .NET's run report chooses the `iflow-segments` element's list
  (`has` or `hidden`, whichever is shorter) over the diagrams of the scenarios the page lists: `ReportGenerator`
  passes `WrapSegmentData` only the diagrams whose test id is one of the features' scenario ids, with the component
  diagram, where it passed every diagram the fetcher made. The element differs only for a run that logged tests its
  features do not name. If the port counts over every diagram, count the same way; `InternalFlowSegmentMapReportTests`
  has the fact.
- **`query.cs` beside the report (.NET 3.32.0, 2026-09-28).** Not mirrored, a ledger entry only. .NET writes
  `query.cs` into the reports directory beside a JSON data file (`ReportConfigurationOptions.WriteQueryScript`,
  default on), and names it in the `CLAUDE.md` and `AGENTS.md` instructions, in a failing run's console pointer
  (`no tool: dotnet run --file …`), in the CI summary's *Debug this run*, in `Failures.md`'s command blocks, and in
  the data file schema's `$comment`. It is a .NET 10 file-based app that loads the .NET engine, with no JVM
  counterpart: where the port writes those files, they differ from .NET's by those lines. Nothing in the report's
  HTML or data file changed. Drafted in Kronikol's `plans/QUERY_FALLBACK_PLAN.md` §11.6.
- **The report's copies work on a page without a secure context (.NET 3.32.2, 2026-09-28).** Not mirrored, a ledger
  entry only. A browser gives `navigator.clipboard` only to `https://`, `localhost` and `file://` pages, so on a report
  served over plain http from another machine every copy of .NET's diagram menu and its scenario copy button threw.
  .NET now copies text through one function, `copyTextToClipboard` in `report-copy-text-function.js`, which falls back
  to a selection copy (`document.execCommand('copy')` on a read-only text area), and leaves the PNG copies out of the
  menu where `navigator.clipboard.write` or `ClipboardItem` is missing (`window.canCopyImagesToClipboard`). The
  report's script block and the context-menu script both carry that file. The port's `context-menu-script.js` and
  `report-copy-scenario-name-function.js` (kronikol4j-report assets) call `navigator.clipboard` directly, so the same
  copies fail on such a page. To mirror: add the file, include it with both scripts as .NET does, and route their text
  copies through it and gate their PNG copies. The same audit of .NET's `ENGINE_PIN_PLAN` changed its Node renderer's
  cache handling, which the port does not have.
- **The fourth audit of .NET's `DIAGRAM_COLOURS_PLAN` (.NET 3.32.3, 2026-09-28).** Not mirrored, a ledger entry
  only. Script bytes change in `plantuml-browser-render-script.js`. `bindIflowLinks` keeps the fill it paints a link
  in as `data-iflow-fill` and reads it back, to find link text and as the hover highlight, so a copy of a bound diagram
  (Export Filtered HTML) binds again. Its anchor half (the Java engine's `<a>`, under Server and Local) groups each
  segment's anchors, reads the segment from the href or the title, and binds their texts by the text half's rules
  (the ink beside the link at rest, the painted fill and an underline on hover, the ink and no underline with no
  flow), where in the hover mode it took the href away and added a class. `bindInlineSvg` binds an SVG holding an
  `<a>` too, and finds link text by `data-iflow-fill` as well as by its fill. A note statement needs where it goes
  after the keyword and any stereotype (`left`, `right`, `over`, `across`), so a service called "Note" writes
  messages again, and `findOverLongStatement` reads notes by the splitter's functions. The run report's component
  panel under Server with inline SVG is the server's SVG, fetched when the report is written, where it was an
  `<img>` of the server's address. The port renders in the browser only, so the panel has no counterpart; the
  script changes do.
- **An internal-flow popup that cannot start to decode says so, and an export drops the inline "bound" mark (.NET 3.32.4, 2026-09-28).** Not
  mirrored, a ledger entry only. .NET's `internal-flow-popup-script.js`: `loadSegments` calls the decompressor inside
  `new Promise(function(resolve) { resolve(window.decompressGzipBase64(z)); })`, so a browser without
  `DecompressionStream`, or a `z` that `atob` refuses, rejects into the popup's failure message ("Internal flow data
  could not be decompressed: …") where the throw had left the popup on "Loading…". `report-export-function.js`:
  `export_undrawn` removes `data-iflow-bound` from every `.plantuml-inline-svg` in the copy, so the mark means "bound
  in this page". Copy both scripts verbatim. The port renders in the browser only, so it writes no inline diagram, but
  the export function is the same script.
- **`TestRunReport.json` is written with the relaxed encoder, and `kronikol query` prints JSON the same way (.NET 3.34.2, 2026-09-29).** Not mirrored, a ledger entry only. .NET serializes every form of the file (the standard one, the mergeable one and a merge's output) with `JavaScriptEncoder.UnsafeRelaxedJsonEscaping`: a quote inside a string is written `\"`, and `<`, `>`, `&`, `'`, `+` and non-ASCII text in the Basic Multilingual Plane are written as they are, where the default encoder wrote each as a six-byte `\uXXXX` escape. Characters outside that plane are still written as surrogate-pair escapes. The JSON value is the same, and so is every `b:` address. The port writes the file's 3.0.4x shape with its own writer, so there is nothing to copy; a writer that later matches .NET byte for byte needs these escaping rules. `kronikol query` prints a body and a `--path` value the same way, which the port has no counterpart of.
- **`TestRunReport.json` can hold large payloads compressed in place (.NET 3.35.0, 2026-09-29, #85).** Not mirrored, a ledger entry only. With `ReportConfigurationOptions.CompressTestRunReportPayloads` on (off by default until 4.0.0), an interaction's `content` or an entry of a scenario's `diagrams` of 512 characters or more is written as `{"$h": "b:xxxxxxxx", "$n": <length in UTF-16 code units>, "$z": "<base64 of the gzip of the UTF-8 text>"}` when that is smaller, and the file then declares `formatVersion` 2. `kronikol merge` writes the merge compressed when any shard was, and `kronikol ingest` takes `--payloads plain|compressed`. With the option off the file is 3.34.2's byte for byte, so nothing the port compares changes now. The port has no such option; a port reader of .NET files would have to inflate `$z` and accept `formatVersion` 2. The default turns on at .NET 4.0.0, which is where parity with .NET's default output moves.
- **Which spans an internal-flow popup holds, and how a popup shows a message (.NET 3.35.1, 2026-09-29, #87).** Not mirrored, a ledger entry only. .NET's `InternalFlowSegmentBuilder` gives a call the spans of its trace; where calls of more than one test record that trace, only the call's own span and what descends from it; for a call with no trace id, what its test's traced calls may take, or, when they record none, the spans of traces no call records (before: every span of the run); then those that start in its window. A span that calls of two tests would both take goes to neither. A segment that lost spans that way starts its content with `<p class="iflow-left-out" …>N spans that started during this call are left out: …</p>` and its title reads `Internal Flow (K spans, N left out)`; one that kept none is written as a `message` holding that paragraph, under `HideLink` too. The whole-test flow of a test takes every span of each trace only its calls record, plus what its calls kept. `internal-flow-popup-script.js` renders a segment's `message` as markup (it set it as text, so `ShowMessage`'s diagnostic showed its tags), and the diagnostic encodes the configured source names. A port that builds segments needs the rule, the note, the title and the script; a serial suite's popups do not change.
- **A flow that several segments show is stored in the segment map once (.NET 3.35.2, 2026-09-29, #86).** Not mirrored, a ledger entry only. .NET writes the map (the page's `iflow-segments` element and the mergeable file's `internalFlowSegments`) with each flow that more than one segment shows kept by the first of them, in the map's order; each later one is `{"title": …, "sameAs": "<that segment's key>"}`. No key is added. The activity diagram element inside a popup's content is `iflow-puml-` and the first 16 hex digits of the SHA-256 of its PlantUML source, where it was the call's id and its boundary type, so two copies of one flow are equal. `internal-flow-popup-script.js` follows `sameAs` (the segment's title, the named segment's `content` and `flameData`); a map with every flow inline renders as before. A port that writes the map, or mirrors the script, needs the layout, the element id and the resolution.
- **The segment map holds only linked segments (.NET 3.35.3, 2026-09-30).** Not mirrored, a ledger entry only. .NET writes a segment into the page's map only when a diagram the page embeds links it (`[[#iflow-…]]`), and into the mergeable file's `internalFlowSegments` only when a diagram of one of its scenarios does: a call an arrow cap leaves undrawn, or a call of a test the report does not show, no longer has an entry. The `has`/`hidden` list is unchanged. A port that builds the map needs the filter.
- **Headers start hidden and notes start as YAML (.NET 4.0.0, 2026-09-30).** Not mirrored, a ledger entry only. .NET's built-in start states move: `HeadersShown` to `false` and `NotePayloadFormat` to YAML. A page it writes with nothing configured seeds `window._headersHidden = true` and `window._noteFormatDefault = 'yaml'`, its headers buttons carry `data-shown="false"` and read "Headers Hidden", and its note-format selects start on YAML. The port's `collapsible-notes-script.js` predates configurable start states (it hard-codes `window._headersHidden = false` and has no note-format default), so its pages keep the 3.x start. A port that mirrors the start states needs the new built-ins; `kronikol ingest` follows them unless `--headers` or `--note-format` says otherwise.
- **The monospace note control is removed (.NET 4.0.0, 2026-09-30).** Not mirrored, a ledger entry only. .NET drops `ReportConfigurationOptions.ShowNoteFontControls`, `ReportToggleDefaults.NoteFont` and the `NoteFontFamily` enum (obsolete since 3.36.0), the `__NOTE_FONT_DEFAULT__` and `__NOTE_FONT_CONTROLS__` script tokens, the note's `M`/`A` glyph, the `kronNoteMono` class and its `Courier New` style, and the `note-font-select` dropdowns with their CSS. The port never had the control, so nothing is left to remove.
- **`TestRunReport.json` compresses large payloads by default (.NET 4.0.0, 2026-09-30, #85).** Not mirrored, a ledger entry only. `CompressTestRunReportPayloads` defaults to `true`: a body or a diagram of 512 characters or more is written `{"$h", "$n", "$z"}` in its place when that is smaller, and a file holding one declares `formatVersion` 2. The port writes its own 3.0.4x shape of the file and is not affected; the .NET tools read both.
- **Each distinct diagram and flame chart is stored once, in a table at the end of the segment map (.NET 4.0.1, 2026-09-30).** Not mirrored, a ledger entry only. After the `sameAs` rule, .NET writes the segment that holds a flow as `{"title": …, "table": "~<the map's first key>", "contentAt": <n>, "flameAt": <n>}` (`flameAt` left out with the flame chart off), and ends the map with that key's table, `{"contents": [...], "flames": [...]}`: each distinct `content` and `flameData` once, in the order the map first shows them. The page's `iflow-segments` element and the mergeable file's `internalFlowSegments` both take this shape, each with its own table; the `has`/`hidden` list still comes from the diagrams' links, which never name the table. `internal-flow-popup-script.js` follows `sameAs` to a segment's flow, then, when the flow names a table, reads its diagram and flame chart there (the segment's title, `contents[contentAt]`, `flames[flameAt]`); a map without `table` renders as before. A port that writes the map, or mirrors the script, needs the layout and the resolution.
- **`TestRunReport.json` compresses a payload from 8,192 characters, not 512 (.NET 4.0.2, 2026-09-30).** Not mirrored, a ledger entry only. With `CompressTestRunReportPayloads` on, .NET wraps a body or a diagram's PlantUML source as `{"$h", "$n", "$z"}` when it has at least 8,192 characters (512 in 4.0.0 and 4.0.1) and the wrapper is smaller; nothing else about the wrapper or `formatVersion` 2 changes. Zipped, or served gzipped, a report of payloads under a few kilobytes had come out larger than with nothing compressed. A port that writes compressed payloads uses the new threshold to match; a reader takes a wrapper at any length, so files from 4.0.0 and 4.0.1 read as before.
- **The schema's `Feature.sourceFile` description names the tests NDJSON (.NET 4.2.0, 2026-10-01).** Not mirrored, a ledger entry only. `kronikol ingest` now reads `attempt`, `sourceFile` and `sourceLine` on a tests record, so a feature built from the tests NDJSON can carry a source file, and the JSON Schema's description of `Feature.sourceFile` says so: "from the Gherkin document, or from the first sourceFile a tests NDJSON start record gives one of its scenarios. Null on the lanes that cannot supply one (unit-test adapters, a tests NDJSON without sourceFile)." The port's `ReportDataSchema` predates `Feature.sourceFile` and the port has no ingest layer, so nothing in it changes; a port that adds the member takes this text to match.
- **`Failures.md` says why a call failed (.NET 4.3.0, 2026-10-01).** Not mirrored, a ledger entry only. Under a failed scenario's calls table, each call whose response carries an error gets one line: its address, its status and the message chain on one line, capped at 400 characters. It changes the digest of in-process runs too, since a failed send has carried its error since 3.18.0. The port has no `Failures.md` (its rendering predates the digest, which .NET added in 3.1.0), so nothing in it changes; a port that adds the digest writes this line. The same release reads `error`, `attributionSource`, `expiredFrom` and each shard's `background` block in `kronikol merge`, which the port's merge does not read either, and is otherwise ingest-only.
- **A SQL statement that fails is drawn with its error (.NET 4.4.1, 2026-10-01).** Already the port's behaviour, a ledger entry only. The .NET ADO.NET wrappers (ClickHouse, Npgsql, MySqlConnector, Oracle, SqlClient, Sqlite, Dapper, Spanner) and EF Core's interceptor recorded a request and no response for a statement the database rejected; they now record an `Error` response with the exception's message and rethrow the same exception. Kronikol4J's JDBC `StatementInvocationHandler` already logged that response (`recorder.logResponse(c, null, cause)`), so the two agree for a failed statement now. .NET's six transaction wrappers also draw a failed `COMMIT` or `ROLLBACK` with its error, where they drew nothing; the port draws no `COMMIT` or `ROLLBACK` at all, a difference older than this release. .NET's Spanner gRPC interceptor now gives a failed call status `Error` and its message; the port's Spanner module wraps Spanner's JDBC driver with the same JDBC wrapper, so its failed statements already had theirs, and it has no gRPC interceptor.
- **ClickHouse.Driver's `IClickHouseClient` is tracked (.NET 4.5.0, 2026-10-01).** Not mirrored, a ledger entry only: a .NET-only capture surface. .NET now records the calls of the official .NET ClickHouse client's non-ADO.NET API, `InsertBinaryAsync` drawn as one `INSERT INTO <table>` whose request carries the rows it sent, formatted by the rule a reader's rows follow. Kronikol4J's ClickHouse module wraps JDBC only (`ClickHouseTracking.wrap`, through `TrackingDataSource`), so the Java client-v2 API is not tracked there; output for inputs both ports capture is unchanged. Also .NET-only: `DecorateAll` decorates a keyed registration under its key (the port has no counterpart of `DecorateAll`).
- **Names drawn as text, the component page in standards mode, the CSV export's name columns (.NET 4.5.1, 2026-10-05).** Not mirrored yet, a ledger entry. .NET's run report HTML-encodes feature names, scenario names and the report's title in the feature and scenario headers, the `<title>` and the `<h1>`; it wrote them raw, so a name holding a tag drew the tag, and measured on .NET 4.5.0 a scenario named with an `<img>` and an `onerror` handler ran its script. `ComponentDiagram.html` gains `<!DOCTYPE html>` and a `<title>` (it was drawn in quirks mode) and encodes its heading and its image's `alt`. Kronikol4J's `DotNetHtmlReportRenderer` and `ComponentDiagramReportGenerator` still write the 4.5.0 bytes, so the two ports' pages differ for any name or title holding `&`, `<`, `>`, `"` or `'`, and the component page differs always. The raw names carry the same script risk in the port, so this is worth porting. Export Filtered CSV's Feature and Scenario columns hold the names alone in .NET (a scenario's from its copy button, a feature's from its header's own text); the port's `export_csv` still takes each header's whole text (endpoint, labels, duration badge, button glyphs), the same defect .NET had.
- **History and diagnostics left the default run report (.NET 4.6.0, 2026-10-05).** Not mirrored, a ledger entry only. A default .NET `TestRunReport.html` no longer draws the sparkline, the verdict pill or `data-history-verdicts`, and carries no history or diagnostics CSS and no verdict search code; the History section and the Report diagnostics block were already opt-in (3.21.0). `ShowScenarioHistory`, `ShowHistorySection` and `ShowReportDiagnosticsSection` bring each back, and a new page beside the report, `TestRunReport.labs.html` (no script; scenario names link into the report by `#sid-`), carries all of it by default whenever the run read history or recorded a diagnostic. A default report's `advanced-search.js` and `report-scenario-feature-map-helper.js` are back to the bytes this port ships (the verdict lines are fenced in .NET's sources and stripped), and its stylesheet lost the `.history-*` and `.report-diagnostic*` rules, which moved to two sheets a report carries only when it draws them; the port's stylesheet still differs in other rules. A ledger no longer changes a default .NET report, so for `TestRunReport.html` under default options the cross-run history entry's condition (.NET 3.9.0 to 3.11.0: "byte parity holds whenever there is no ledger") is no longer needed; the other outputs a ledger changes (`History.run.json`, `Failures.md`, the page) still differ. When the port takes cross-run history, the page is what it ports first. Also .NET-only: a merged report that asks for the diagnostics section lists the shards' diagnostics, which `MergeableReportRenderer.Render` dropped.
- **A bypassed step's reason drawn, the CI summary's rows, and `kronikol ingest`'s bypass (.NET 4.6.2, 2026-10-07).** A ledger entry. .NET's step list draws a bypassed step's `BypassReason` as `<div class="step-comment">Bypassed: <reason></div>` before the step's other comments, where it drew it nowhere: the line the port's `StepCollector` already writes as the step's first comment, so the two ports' pages now agree there, and nothing is to port. .NET's `CiSummary.md` counts `SkippedAfterFailure` scenarios under Skipped and writes a `Bypassed` row when the run has a bypassed scenario; a run with neither writes the rows it always wrote. The port's `CiSummaryGenerator` shares the defect .NET had: it counts `PASSED`, `FAILED` and `SKIPPED` by exact status, so an `INCONCLUSIVE` scenario (which the port writes as `Bypassed`) is in the Scenarios total and in no row. Also a divergence noted on the way: .NET's adapters map an inconclusive result to `Skipped` (MSTest, NUnit), and .NET's `ExecutionResult.Bypassed` doc no longer says "(e.g. inconclusive)"; the port maps `INCONCLUSIVE` to `Bypassed`. `kronikol query summary`'s per-feature line counts passed, skipped and bypassed scenarios apart where it counted every scenario that did not fail as passed; the port has no query tool. The ingest changes (a Cucumber step reported `SKIPPED` that a later step ran after is `Bypassed`, a bypassed step rolls up to its scenario in both ingest lanes, a tests file's `bypassed` step survives the Cucumber merge, the synthesis warnings reach the diagnostics) have nothing to mirror: the port has no `kronikol ingest` and no Cucumber Messages reader, and its Cucumber-JVM plugin records a scenario status and no steps.
- **The `kronikol-bypass` attachment (.NET 4.7.0, 2026-10-07).** Nothing to mirror, a ledger entry only. .NET's Cucumber Messages ingest reads a step attachment named `kronikol-bypass` as a bypass of that step, its body the reason, and `kronikol query summary --json` gains `skipped` and `bypassed` per feature. The port has neither the ingest nor the query tool. Should the port's Cucumber-JVM plugin ever record steps, a step that attaches `kronikol-bypass` (`scenario.attach(reason, "text/plain", "kronikol-bypass")`) is the convention to read.
- **Durations and dates the same on every machine, and the timing fixes found while planning #113 (.NET 4.7.3, 2026-10-07).** A ledger entry. On a machine whose culture writes a decimal comma or another calendar, .NET wrote XML and YAML `DurationSeconds`, the Scenario Timeline's bar widths, the duration badge, the duration filter's attributes, the pie chart's SVG numbers and the flame chart's positions with the comma, and every data file's `startTime` and `endTime` and the report header in the machine's calendar (th-TH wrote 2569); it now writes them all invariantly. The port already did: `f0` to `f3` format with `Locale.ROOT`, and its dates format with `DateTimeFormatter` in the ISO chronology with standard digits, so nothing moves here. .NET's flame chart colour now comes from the browser's string hash rather than a per-process `GetHashCode()`; the port draws no server-side flame chart. Not mirrored, report output: the feature summary's three duration cells gain `data-sort` (milliseconds) and `report-sort-table-function.js` sorts on it when present, so `500ms` no longer sorts above `1m 5s`; a merged report draws the Background calls section its data file carries; a merge reads an unknown scenario duration (written as 0) as unknown, so it draws no `0ms` badge. .NET-only paths: `expiredFrom` renamed with `testId` in a merge, `Failures.md` reading a measured `durationMs`, `TrackingProxy` stamping a call's start and end, a pair logged with one instant carrying no `durationMs`, and `kronikol query services` timing each call once.
- **The first-call warm-up in the data files and the CLI (.NET 4.8.0, 2026-10-07, #113).** Not mirrored, a ledger entry only. .NET finds the calls a run's first-call warm-up slowed down (for each kind of call a test makes, the run's first when it took at least 10 times and 50 ms more than the median of the later ones, and the calls that waited for it) and writes `warmUpSeconds` on a scenario and `warmUp` on a marked call's request record in JSON, YAML, XML and the mergeable file, with the JSON schema and XSD entries; a run with no warm-up writes no new key, so the port's output for such a run is unchanged. The port has no warm-up pass, and its data files carry neither key.
- **The first-call warm-up in the report (.NET 4.9.0, 2026-10-07, #113).** Not mirrored, report output. A marked scenario's duration badge gains muted text naming the warm-up, a tooltip and `data-warmup-ms`, its colour follows the time left, the Scenario Timeline shades the warm-up's share of a bar, and the P50 to P99 filter ranks by the time left; the rules are in a new `warm-up-styles.css`, appended only to a page that draws a mark, so a page without one is unchanged. Two fixes in the same release that the port's renderer still needs, both report output against its golden pins: a percentile is the nearest rank, where `durations[(int) (durations.length * 0.50)]` took the larger of two (`DotNetHtmlReportRenderer.java:2482-2485`), and the Scenario Timeline's tooltip names skipped bars grey and bypassed ones orange, where it says yellow (`:898`).
- **The first-call warm-up's tooltip and call names (.NET 4.9.1, 2026-10-07, #113).** Not mirrored: the port has no warm-up pass and no `Failures.md` digest. The tooltip cuts a time under a second to whole milliseconds, as the duration badge does; a warm-up's `shape` names a method that is not an HTTP verb as the record's `method` field writes it (`GetOrderStatus`, not `GETORDERSTATUS`), grouping calls by the upper-cased method as before; and `Failures.md`'s Call column writes the method as the data file does. When the port gains either, it should follow the .NET `MethodText` rule: an `HttpMethod` upper-cased, any other label as captured.
- **The display-name formatter for sentence-like names (.NET 4.11.1, 2026-10-08, #123).** Not mirrored, report output: a parameterized group's heading. .NET's `ScenarioTitleResolver.FormatScenarioDisplayName`, which `ParameterGrouper` calls on a group's outline id, cut a name at its last `.` ("Order API returns 404 for v1.2" read "2"), cut a parenthesis inside a sentence into a parameter list, dropped an argument's own closing parenthesis (`M(x: Foo())` gave `M [x: Foo(]`), and threw on "Does the thing." and on an empty name. From 4.11.1 a dotted prefix is removed only from a method path (no whitespace, and a last part that starts with a letter or `_`), parameters are read only from a name that ends in `)`, one closing parenthesis is removed, and no input throws: a name that humanizes to nothing is kept as written, trimmed. The port's `formatScenarioDisplayName` keeps the old rule, and its `charAt(0)` throws on the same two inputs. Casing was unchanged on both sides until .NET 5.16.5 (#139), whose entry below supersedes this sentence.
- **Calls under a test id that names no scenario (.NET 4.12.2, 2026-10-08, F7).** Not mirrored, report output: `TestRunReport.json`'s `diagnostics` array. A call logged under an id that no scenario of the run has is in no scenario and not in the background section; .NET printed only a console line for it, and from 4.12.2 also records one `UnattributedInteractions` entry before the outputs, counting the calls and the ids and naming the id with the most calls. A run with such calls therefore writes the labs page too. When the port reports diagnostics, it should record the same entry, and it should not count diagram markers or the background id.
- **Identity header values in the RFC 8187 form (.NET 4.12.1, 2026-10-08, #134).** Not mirrored, wire format. A test name or id that is not plain printable ASCII, or that begins or ends with a space, now travels as `UTF-8''` followed by its percent-encoded UTF-8 bytes (`Café order` is sent as `UTF-8''Caf%C3%A9%20order`); any other value is sent byte for byte as before, which covers every GUID and every printable-ASCII name without a surrounding space (a tab or a line feed is encoded, as is a value that itself begins with `UTF-8''`). Every .NET reader decodes a value that starts with `UTF-8''`, and only such a value. The port's `ServletIdentity.fromHeaders` reads the raw value, so a .NET test that calls a Java service with such a name is recorded there under the encoded text; it should decode the same way. Its HTTP clients (`KronikolOkHttpInterceptor`, `TrackingHttpClient`, the WebClient filter and connector) write raw values, which OkHttp refuses outside printable ASCII, as .NET's handler failed over a real socket before 4.12.1; they should write the same form. The same release changes the .NET gRPC interceptor's `traceparent`: it no longer writes into the caller's `Metadata`, keeps a `traceparent` the caller set, and sends flags `01` when the call's span is recorded. `KronikolClientInterceptor.java:63-65` puts a `traceparent` on every call; check it against a caller's own when the port takes up #134's R1.
- **Assertion tracking draws what the run did (.NET 4.12.3, 2026-10-08, #141).** A ledger entry, partly report output. .NET's weave cuts an assertion's label to its statement's own columns (`SHOULDLY_ASSERTIONS_PLAN` F11), so a condition lambda on its own line reads `First should be 1` where it read `First => first should be 1`, and `if (ok) total.Should().Be(3);` reads `Total should be 3`; the port reads one whole source line per frame and has no label formatter, so its AssertJ agent's labels keep `first ->` and `if (ok)`: the two ports diverge there, and the port's rule is the one to change if it ever cuts by column. .NET's label keeps a `!` inside a literal and in `!=` (F13); the port rewrites nothing in a label, so the outcome agrees. .NET draws a failed assertion inside a FluentAssertions, AwesomeAssertions or TUnit assertion scope as failed (F12); the port's soft-assertion support (`KronikolSoftAssertions`) is its own path. Found on the way, not fixed (port only): `KronikolSoftAssertions` draws an empty label, since it cuts the message at its first line break and AssertJ's message starts with one; `AssertjTrackingTest` checks only the glyph and the colour. .NET also reads Expected and Actual from Shouldly's unquoted values and FluentAssertions' named subjects, and clusters a Shouldly failure by its subject and its check, in `Failures.md`, the report's failure clusters and the history ledger; the port has no `Failures.md` digest and no ledger.
- **gRPC calls carry the test identity (.NET 4.13.0, 2026-10-08, #134).** Not mirrored yet, worth porting. .NET's `GrpcTrackingInterceptor` now puts the four identity headers its HTTP handler sends (`test-tracking-current-test-name`, `-current-test-id`, `-trace-id`, `-caller-name`, the name, id and caller name in 4.12.1's `UTF-8''` form where needed) into each call's metadata, so a host that reads them attributes the calls it makes while serving the gRPC call to the scenario. It sends them on every hop, whether or not the call is drawn in the current phase; only an identity that names a scenario is sent (not the background one, nor a detached flow's); a key the caller's metadata already holds is kept; the logged request headers stay the caller's own; and the trace id is the Kronikol trace id of the request being served when there is one, so the called host's calls nest under the gRPC call. `GrpcTrackingOptions.PropagateTestIdentity` (default `true`) turns it off. `KronikolClientInterceptor.java:63-65` puts only a fresh `traceparent` into the call's headers, the same gap .NET had. The port also reads no identity from a gRPC call it serves: it has no server interceptor, and only `ServletIdentity` reads these headers, from a servlet request. So a Java service called over gRPC, from a .NET test or from a Java host, records its calls under no scenario even once a client sends the headers. The .NET release also implements `HasHttpContextAccessor` on four more components (gRPC, S3, ServiceBus, Sqlite), which only the .NET diagnostic page reads.
- **A streaming gRPC call's outcome is recorded when its stream ends (.NET 4.13.2, 2026-10-08, #134).** Converges on the port, nothing to do. .NET's `GrpcTrackingInterceptor` recorded server-, client- and duplex-streaming calls as `OK`, with no content, as they started; it now records the response when the call ends: `OK` when the response stream is read to its end (for a client stream, when its response arrives), the mapped gRPC status with `"{code}: {message}"` when it fails, and `Cancelled` (408) when the call is disposed before its stream ends and before its status is known. `KronikolClientInterceptor.java` has always recorded every call kind in `onClose` with its status, and maps `CANCELLED` to 408 (`GrpcStatusMapping.java`), so the two now agree. A .NET stream that is neither read to its end nor disposed records no response; a Java call that never closes records nothing either.
- **The .NET adapters report what their runner ran (.NET 4.13.3, 2026-10-08, `ADAPTER_CAPTURE_GAPS_PLAN.md` R1).** Not mirrored: the fixes are in the xUnit v3, MSTest, NUnit 4 and TUnit adapters. One rule carries over, and the port's JUnit 5 adapter breaks it, so that part is worth porting: only a failed scenario carries an `errorMessage`. `KronikolExtension.testAborted` records an aborted test (an assumption that failed) as `SKIPPED` with `String.valueOf(cause)` as its error, and `testDisabled` records a disabled test's reason as its error, so a skipped scenario's `errorMessage` holds text that reads as a failure; .NET's NUnit 4 adapter did the same with `Assert.Ignore`, `Assert.Inconclusive` and `Assert.Pass` reasons, and TUnit's with `Skip.Test`'s. The TestNG listener records a skipped test with no error and is fine. The rest has no Java counterpart: xUnit v3 now captures a test whose class implements `IAsyncLifetime`, MSTest keys a data row by its display name, TUnit drops a negative duration, and NUnit's `Assert.Warn` keeps its text pending the plan's Q5.
- **The data file marks a tracked assertion; Shouldly and TUnit labels; a weave that instruments nothing warns (.NET 4.14.1, which carries the unpublished 4.14.0, 2026-10-08, #141, #144, #145).** A ledger entry, partly report output. .NET's `TestRunReport.json` writes `"assertion": true` on a tracked assertion's step (`<Assertion>true</Assertion>` in the XML, `Assertion: true` in the YAML; the JSON schema and the XSD have the field), only on one, so a report without assertions is written byte for byte as before, and `kronikol query assertions` lists the marked steps of a report stamped 4.14.0 or later, where it took every step without a keyword. The port writes no such field, so the .NET tool reads a port report by the old inference, as it reads a .NET report from before 4.14.0: mirror the field if the port ever writes tracked assertions as steps, and stamp a `kronikolVersion` of 4.14.0 or later only then. Labels: .NET reads TUnit's `Assert.That(x).IsEqualTo(y)` as `X is equal to y` (it drew the raw code) and Shouldly's `x.ShouldBe(y)` as `X should be y`; the port has neither library, so nothing to mirror. The `KRONIKOL001` build warning, the stack analysis and the ILVerify fixes are .NET's weaver alone (the port's AssertJ agent instruments at run time, with no build step to warn from). An interactions-feed `assertion` record's `sourceFile` and `sourceLine` now give its note the source comment an in-process note has; the feed is `kronikol ingest`'s, which the port does not write.
- **MSTest data rows keep their method in their id, and overloaded test methods (.NET 4.14.2, 2026-10-08, `ADAPTER_CAPTURE_GAPS_PLAN.md` R1's follow-up).** Not mirrored: Kronikol.MSTest only. A row with a display name of its own is `{class}.{method} ({display name})` where 4.13.3 dropped the method, so rows of two methods with one display name no longer share an id; a row MSTest names after its method keeps `{class}.{display name}`. The adapter finds the test method by name and argument count instead of `GetMethod(name)`, which threw for an overloaded name and failed every overload in clean-up. The rule for a port's parameterized tests: a row's id names its method and its row.
- **Every HTTP hop carries the test identity (.NET 4.14.3, 2026-10-08, #134).** Converges in part; four differences remain, worth porting. .NET's `TestTrackingMessageHandler` sent the four `test-tracking-*` headers on a hop only when it held no accessor; it now puts the identity of the request being served on every request, as `KronikolOkHttpInterceptor.java:76-82` and `TrackingHttpClient.java` always have. What still differs: .NET adds each header only when the request lacks it, where the port's `Request.Builder.header(...)` replaces a value the caller set; and .NET sends the Kronikol trace id of the request being served, so `kronikol query flow` nests the hop's calls under the call into the host, where the port makes a new trace id for every call (`KronikolOkHttpInterceptor.java:73`). .NET also sends the current span's `traceparent` when its transport is not `SocketsHttpHandler` or `HttpClientHandler` (TestServer); the port injects one whenever the request has none and `injectTraceparent` is on, but a fresh one (`W3CTraceparent.generate`), not the current span's, so the called host's spans start a trace of their own where .NET continues the caller's. And the port stamps nothing on a call that is not tracked in the current phase (`KronikolOkHttpInterceptor.java:63-65`, `TrackingHttpClient.java:148-150` return before stamping), where .NET stamps the identity before its phase check, so the host such a call reaches loses the scenario in the port only. The same release fixes a .NET-only race in `InternalFlowActivityListener.EnsureStarted`, which the port has no counterpart of.
- **NUnit 4 and TUnit report the tests their tear-down never sees (.NET 4.14.4, 2026-10-08, `ADAPTER_CAPTURE_GAPS_PLAN.md` R2).** Not mirrored: the fixes are in the .NET NUnit 4 and TUnit adapters, which now add a test skipped by attribute and the tests of a class that failed to start, from the run's result tree (NUnit) or the assembly hook's list of every test (TUnit), so the report counts what the runner ran. Worth checking in the port: whether the JUnit 5 extension's report holds the tests of a class whose `@BeforeAll` threw, which may never reach a test-level callback.
- **Every .NET template's sample test passes as shipped, and CI runs it (.NET 4.14.4, 2026-10-08, `ADAPTER_CAPTURE_GAPS_PLAN.md` R3).** Not mirrored: the fix is in the `dotnet new` templates, where 21 of 24 runs of a sample test (each template outside a solution and inside one) failed as published, and CI built the scaffolds without running them. Worth porting the CI half: no workflow or build file here names `templates/`, so the two starters (`kronikol4j-junit5-gradle`, `kronikol4j-junit5-maven`) are neither built nor run, and a starter whose sample test fails would go unseen as the .NET ones did.
- **A component diagram edge's label, and every other statement the render worker ran out of stack on, capped at the worker's edge (.NET 4.14.5, 2026-10-10, `LONG_COMPONENT_EDGE_PLAN.md` R1 and R3, #162).** Not mirrored. The engine's regex library (TeaVM's port of `java.util.regex`) walks some patterns once per character on the JavaScript stack, and .NET now caps each statement where that ran out, measured in the `BrowserJs` Web Worker with V8's optimizing compilers off. An edge's label is held to 375 characters as written (`MaxComponentEdgeLabelChars`): a long method list keeps whole entries and ends `…, +N more` with its counts, and a formatter's label is cut at its end. `MaxBlockLabelChars` and `MaxColouredNoteBarChars` fall from 1,471 and 1,400 to 600. Participant names, aliases and activity swimlanes are cut at 200 (`MaxParticipantNameChars`; a cut name's alias takes an FNV-1a hash of the whole name, so two cut names stay two participants), activity actions at 600 (`MaxActivityActionChars`), the placeholder note at the 16,000 note ceiling, and `ComponentDiagramDiffer`'s names likewise. The page's `findOverLongStatement` takes every cap from C# through a `__PLANTUML_STATEMENT_LIMITS__` placeholder and names each capped kind. The port mirrors none of the statement caps (the 3.0.48 ones were never mirrored either), and its page draws on the main thread, where the same engine fails from about 1,080 characters of edge label with the optimizing compilers off: worth checking in the port with its own engine. Generated PlantUML differs from .NET wherever a value passes a cap.
- **The page, the internal-flow popup and the Node renderer report the engine's stack failure as a failed diagram (.NET 4.14.6, 2026-10-10, `LONG_COMPONENT_EDGE_PLAN.md` R2, #162).** Not mirrored. The .NET render script's `isStackOverflow` reads an engine answer as a stack failure when it is text naming the overflow (`Maximum call stack size exceeded`, or `too much recursion` in Firefox), or the engine's error picture (its first `<text>` starts `PlantUML `) whose last line names it. On a worker's answer and after a main-thread render such a failure counts in `__kronikolRender.errors`, is not cached, and gets a `data-engine-failure="stack"` line above the picture naming the statement past its cap, or else the longest statement. The internal-flow popup reads the engine's answer in a MutationObserver where it used a 100 ms timer, and calls the same description. `NodeJsPlantUmlRenderer` fails a diagram whose answer is the stack picture or text, naming the line the engine reported. The embedded scripts differ from the port's. Worth checking in the port: its page draws on the main thread, where a stack picture from a hand-written source is shown as a drawn diagram.
- **Assertion notes quote only values read, in place of exactly the code they were read for (.NET 4.14.8, 2026-10-12, `ASSERTION_VALUE_SUBSTITUTION_PLAN.md` R1, #163).** Not mirrored, a ledger entry only. An argument that called a method on a variable's member read `'null'()` whatever the value, a method sharing a property's name read as the property, a value stood in for a longer expression, a chain that could not be read showed `'null'`, and a member path with no value showed its last member's name in quotes; the weave's and `Track.That`'s value paths now read through one access-chain reader, and `[SuppressAssertionTracking]`'s reach, Shouldly arguments holding a `?:`, `??` or `?.`, and subject literals were fixed on the way. The port has no label formatter or value resolution (its `Track.that` writes the description it is given or the lambda's source as written, and `Tier2Recorder` appends `[actual: …, expected: …]` to the source line), so there is nothing to mirror.
- **A call's two halves stay one call through ingest's attribution and pairing, and in `query scenarios` (.NET 4.14.9, 2026-10-12, `PHASE_FROM_STEPS_PLAN.md`'s audit, #130).** Not mirrored, nothing to port: the port has no ingest layer, and `kronikol query` is the .NET tool's. .NET's window attribution and content claims judge every record that is not a response first, so a response read before its request takes its request's test, and the window pass leaves a response whose request no window holds unattributed with it; `InteractionRecord.ToLog` reads an empty `requestResponseId` as none, where it made one pair of every record that carried one; and `query scenarios` counts a call once, by its request, where it counted each half. The last reads the port's reports too: a port report's scenario rows now say how many calls it made, not how many records it wrote.
- **Fixes from the audit of the long component edge plan (.NET 4.14.10, 2026-10-12, `LONG_COMPONENT_EDGE_PLAN.md` §11, #162).** Partly a parity gain, otherwise not mirrored. **Parity gained:** .NET sorted a component edge's methods in the machine culture's order, in the diagram and in the mergeable file's `componentRelationships[].methods`, where `ComponentDiagramGenerator.methodsPart` sorts in natural (ordinal) order; both .NET sites are ordinal now, so a mixed-case method list on an edge no longer diverges in the diagram (Java's mergeable file was not compared). **Not mirrored:** a cut or a display break never falls between the two UTF-16 code units of one character: `PlantUmlStatementLimits.TruncateLabel`, `DiagramWidth`'s hard break, `StringExtensions.ChunksUpTo` and the note-run cut (`WrapUnbreakableRuns`) end one code unit early where they would split a pair, and so does the page's `wrapNoteLongRuns` in `collapsible-notes-script.js`. Java has none of 4.14.5's cuts yet; whoever ports them should port this guard with them. `PlantUmlStatementLimits.AliasSource` gives a name holding any character outside ASCII (`System.Text.Ascii.IsValid` false) the same `name[..min(len,191)] + "_" + FNV-1a` form as a name past 200, so the sequence and component aliases of such names differ until Java does the same. `MergeableReportRenderer` takes `ReportConfigurationOptions.DependencyColors` when `ComponentDiagramOptions` names none; Java's merge renderer passes no options, so it differs only when colours are configured. Scripts: `internal-flow-popup-script.js` now calls `_describeEngineFailure` when the engine's answer holds an `<svg>` (the `Syntax Error?` picture included), not only for a stack failure, and `plantuml-browser-render-script.js` gains `withArticle` ("is an activity action"), so both assets differ byte for byte from Java's copies.
- **An audit of the xUnit v2 composition and adapter capture gaps plans' releases (.NET 4.14.11, 2026-10-12, `XUNIT2_FRAMEWORK_COMPOSITION_PLAN.md` and `ADAPTER_CAPTURE_GAPS_PLAN.md`).** Not mirrored: the fixes are in the .NET xUnit, NUnit 4, TUnit and MSTest adapters, the .NET templates, `kronikol ingest` and the `UnattributedInteractions` diagnostic (4.12.2, itself not mirrored). One touches a class the port has: .NET's `ScenarioTitleResolver.AppendTestParameters` reads no arguments from a name whose `(` is not at its end ("Returns 404 (not found) for a missing order" gave its title a "[not found) for a missing order]" suffix). The port's `appendTestParameters` (`kronikol4j-core/.../naming/ScenarioTitleResolver.java:43`) still reads from the first `(` and trims every trailing `)`, the rule .NET had before 4.11.1. Worth mirroring when a Java adapter passes it display names a user writes.
- **A woven assertion's argument shows the value the assertion received for it (.NET 4.16.0, 2026-10-12, `ASSERTION_VALUE_SUBSTITUTION_PLAN.md` R2, #163).** Not mirrored, a ledger entry only. The .NET weaver now stores each argument of a Shouldly or FluentAssertions call as the call takes it and passes it to `Track` under the argument's text, so `expected.Colour.ToString()` reads `'Blue'` and a `?:` reads the branch taken, where 4.14.8 read members off the variables after the statement. The port's `Tier2Recorder` already appends the subject's value and, for a one-argument AssertJ call, the argument as the call received it (`[actual: …, expected: …]`), the same idea by another route, and the port has no label formatter to substitute into, so there is nothing to mirror.
- **The #134 audit: failed gRPC calls, a disposed stream's span, caller-set trace ids, `Any` messages, HTTP retries (.NET 4.16.1, 2026-10-12).** Mostly converges; two are .NET-only and one is a byte difference. (1) .NET's gRPC interceptor now records a call that fails with something other than an `RpcException` (an `OperationCanceledException` as `Cancelled`, 408; anything else as `Unknown`, 500), including a continuation that throws as the call starts; the port records every call in `onClose` with its `Status`, so the two now agree. (2) A message holding a `google.protobuf.Any` failed the .NET call (`JsonFormatter.Default` throws on an `Any` its registry does not hold); .NET now writes it as `{ "@type": ..., "@value": ... }` (`JsonFormatter.ToDiagnosticString`). The port never failed the call: `GrpcMessageFormatter` catches the printer's error and writes the message's protobuf text form. So report bytes differ for such a message; every other message is written as before on both sides. (3) A `test-tracking-trace-id` the caller set (in gRPC metadata or on an HTTP request, or left by a first attempt when a retry sends the same request) is now the one .NET logs the call with, since .NET leaves the header as it is; the port replaces the header with a new trace id (`KronikolOkHttpInterceptor.java:73`), so it is consistent in its own way. (4) .NET's `HeadersToForward` adds a header only when the request lacks it, where the port's `rb.header(...)` replaces a value the caller set. (5) .NET-only: a disposed stream, or an awaited `TrackingProxy` call, no longer changes the caller's `Activity.Current`, and the `test-tracking-ignore` header is honoured in any casing. (6) .NET-only: `Kronikol.Extensions.Spanner`'s gRPC interceptor and server observer now honour `LogSqlText` and give each phase its own content, its ADO.NET command leaves the SQL out of a Detailed phase under a Raw base when `LogSqlText` is off, and its server observer draws a call with a failed status as an `Error` response; the port's Spanner capture is its JDBC layer (the asymmetric capture listed above), which has none of these paths.
- **Kafka build interception and the Kafka wrappers' defects (.NET 4.16.2, 2026-10-12, `KAFKA_INTERCEPTION_AND_TRACE_PLAN.md` R0, #135).** One line worth porting, one gap shared, the rest with no Java form. **Worth porting:** the Raw label of an operation without a topic ended with a space in .NET (`"Commit "`, `"Flush "`) and no longer does, so `KafkaOperationClassifier.java:28` and its fact (`KafkaOperationClassifierTest.java:24-26`, which expects `"Flush "` "matching .NET") now differ from .NET; trim the label and turn the fact round. **Gap shared, now closed in .NET:** a failed send is drawn as a failure there (Confluent's error code behind a bang, `!Local_MsgTimedOut`, with the error's text; a thrown `ProduceAsync`, `Produce` or `Consume` too), while the port logs `Sent` before it calls `send` (`TrackingKafkaProducer.java:33-51`, `MessageTracker.java:134-155`), so a failed Java send still reads as a success. **Nothing to mirror:** the Harmony build interception (no Java form, see the interception notes above); a sync produce attributed to its caller and a consumed message's identity ending at the next poll (the port logs at send time and scopes a consumed identity to the log call, `TrackingKafkaConsumer.java:86-95`); one-instant entries without a duration (the port's messaging entries carry no timestamp); the identity headers, which .NET now adds to a copy handed to Confluent so the caller's message is never written and never collects a pair per produce (the port stamps the caller's record but removes before adding, `KafkaTestHeaders.stamp`, `:22-28`, so it never had the doubling); and the background identity no longer sent from a produce outside any scenario, which the port should follow if it ever stamps one.
- **Fixes from the audit of the warm-up plan (.NET 4.16.3, 2026-10-12, `WARM_UP_PLAN.md` §11, #113).** Partly a parity gain, otherwise not mirrored. **Parity gained:** .NET cased scenario titles, feature names, camel-cased names and woven step names with the machine's culture, so on a Turkish or Azeri machine `it_rejects_an_empty_order` read `İt rejects an empty order` and the scenario's `stableId` changed with it; the port cases with `Locale.ROOT` (and `Character.toUpperCase`, which takes no locale), so each now names a scenario the same way on every machine. **Not mirrored, report output, with the same defects in the port:** a duration from 59.95 s to just under a minute now reads `1m 0s` where `formatDurationBadge`'s `f1` writes `60.0s` (`DotNetHtmlReportRenderer.java:2463`); and the P50 to P99 buttons filter at the percentile itself (`report-duration-filter-function.js`: the threshold `Math.round(threshold * 1000)`, the button's value `String(ms / 1000)`), where the port's copy still sets `(ms / 1000).toFixed(1)` (`:40`), so a P50 under 50 ms filters nothing and a P90 of 1,259 ms hides the scenario it names. The percentiles are now taken over whole milliseconds of each scenario's own time; for a run with no warm-up that is the port's `f0` of the same value. **Not mirrored, no warm-up pass in the port:** the tie order of the warm-up pass, the tooltip from a minute, the XSD's `WarmUp/Kind` enumeration and bounds, and the timeline legend's stripe sentence. **Nothing to port:** `TrackingProxy`'s `ValueTask` handling, the sequence diagram's collapsed-loop label, the .NET SQL and Redis wrappers' invariant values (the port's JDBC capture writes values with Java's `toString`, which takes no locale), the merge's expired calls, and `kronikol query`'s fixes.
- **Kafka W3C ids, dependent producers, the message value as the body, and `TrackProduce`/`TrackConsume` (.NET 4.17.0, 2026-10-12, `KAFKA_INTERCEPTION_AND_TRACE_PLAN.md` R1, #135, #160, #167).** The content shape is the line that matters for the port. **The open "Kafka — DECISION NEEDED" note reverses:** it recommended moving Java to .NET's `Key: …, Value: …` line, which .NET no longer writes. A Kafka entry's body is now the message's value (a `String` as it is, a `byte[]` as the HTTP body reader reads one, numbers and dates invariant, a protobuf message as its JSON, anything else as JSON), its key is a `kafka-key` header, and the message's own headers follow (a consume leaves out `kronikol-*`). The emitter draws `kafka-key` as a `<b>Key</b> …` line above the body, outside the gray header block, cut at 120 characters with line breaks as spaces; the page scripts, shared, keep that line in view with the headers hidden and out of the JSON and YAML views. The port writes a `String` value as a quoted JSON string and a `byte[]` as an array of numbers (`TrackingSafeSerializer.writeValue`), so porting means the body, the header and the emitter line. **Not mirrored:** W3C ids on messaging entries (the port records none, and `OtelBridge.stamp` has no caller in main code), the `traceparent` .NET adds where its wrapper is the last before Confluent, the `kronikol-trace-id` header, `DependentProducerBuilder` interception (Harmony, no Java form), and `TrackConsume`'s `Kronikol.Kafka` span with its deferred response. **Worth porting if the port ever reads spans:** `Kronikol.Kafka` is a well-known source (`InternalFlowSpanCollector`).
- **Kafka message processing traced with no code change (.NET 4.18.0, 2026-10-12, `KAFKA_INTERCEPTION_AND_TRACE_PLAN.md` R2, #135).** Nothing to port. `KafkaTrackingOptions.TraceMessageProcessing` (off by default) has the .NET wrappers open `TrackConsume`'s scope at each `Consume`, close it at the consumer's next call and run each produce under a `{topic} publish` span; the port records no spans on messaging entries (4.17.0's line), so neither has a Java form. With the option off the output is 4.17.0's.
- **The OTLP tap queues an export before it answers (.NET 4.18.1, 2026-10-12, found by CI while `KAFKA_INTERCEPTION_AND_TRACE_PLAN.md` R2 shipped).** Nothing to port: the port has no OTLP tap (the 3.0.60 line's inbound tap is not built). For whoever builds it: queue the payload before writing the 200, and drain the queue on close, or a tap closed between the two loses an export it acknowledged.
- **One test's calls in one trace keep their own internal flow (.NET 4.18.3, 2026-10-13, `PROXYTAP_TRACE_FROM_IDENTITY_PLAN.md` R0, #170).** Ported in this release (`InternalFlowSegmentBuilder`, the `OneTestCalls` rule and its facts). When one test's calls claim a trace under two or more span ids, a span that descends (by `parentSpanId`, checking every parent id on the chain, held or not) from another of those calls' span ids leaves a call's segment, unless the call claiming it ran inside this one by .NET's `CallNesting` rule (open: made before this call's answer; by the service handling it, or by another party on its Kronikol trace; never two calls from one party). A span that descends from no claimed id stays in every call whose window holds it, a call that records no span id keeps every span of the trace in its window, a record handed in twice never runs inside itself, and the walk up the outer calls is bounded. Differences: the port has no #87 rule (see above), so a trace several tests claim keeps the port's older selection, every span of the trace in the call's window, and there is no left-out count. The rest of the release (the proxy tap's forwarded sampled flag and parent, and the DI list overload's `InFlightRegistry`) has nothing to port: the port has no proxy tap.
- **`ProxyTapOptions.TraceIdFromIdentity` (.NET 4.19.0, 2026-10-13, `PROXYTAP_TRACE_FROM_IDENTITY_PLAN.md` R1, #170).** Nothing to port: the port has no proxy tap. With the option on, a .NET tap that resolves a request's test identity forwards a call that brings no `traceparent` under a trace whose id is the test id (when the id is a W3C trace id as written), so the services behind it are filed under the test; a Java proxy tap, if one is built, would take the same option, the rule on where the identity came from (resolved, not the fallback; not ignored), the root server span, and the `OptionNotApplied` diagnostic.
- **A proxy tap and the OTLP tap forward every request to `ForwardBaseUri`'s authority (.NET 4.19.1, 2026-10-13, `PROXY_TAP_FAILED_FORWARD_PLAN.md` R0, #171).** Nothing to port: the port has neither a proxy tap nor an OTLP tap. For whoever builds one: forward to the base's scheme and authority plus the request's own path and query, never a URI resolved against the base, since a path starting with `//` names a host of its own; test for a leading `/` before parsing a target as an absolute URI (on Linux .NET reads `/v1/traces` as `file:///v1/traces`); and accept only an `http` or `https` base.
- **A proxy tap lets go of a caller that hangs up, and does not count one as a failed forward (.NET 4.19.2, 2026-10-13, `PROXY_TAP_HANG_UP_PLAN.md` R1, #172).** Nothing to port: the port has no proxy tap. For whoever builds one: end every response the tap does not answer in one place that every exit passes through, since a server that keeps a connection until its response is closed or aborted (as .NET's managed `HttpListener` does) otherwise holds a hung-up caller's socket; set a failure status before aborting where an abort writes an unsent head; and decide whose failure it was by the step that failed (reading the request, forwarding, writing the answer), not by the exception's type, which differs by platform and by how the caller closed.
- **The OTLP tap reads an exporter that hangs up as a hang-up, and a chunked export cut short as no export (.NET 4.19.3, 2026-10-13, `PROXY_TAP_HANG_UP_PLAN.md` R2, #172's plan).** Nothing to port: the port has no OTLP tap. For whoever builds one: write the collector's answer outside the forward's failure handling, and treat the tap's own cancellation as stopping, not a failed forward; read a chunked body through its last chunk and its trailers' blank line, so that a stream ending first, a size line that is not hex or a chunk without its CRLF is no request; and parse a chunk size so that a value past the integer range is too large, not negative.
- **The audit of #170's releases (.NET 4.19.4, 2026-10-13, `PROXYTAP_TRACE_FROM_IDENTITY_PLAN.md` section 12).** Ported in this release (`InternalFlowSegmentBuilder`): which call another ran inside is read from the span tree first, an open call whose span id is above a call's span, and the flow rule only where the tree says nothing, so the queries a service makes for two of an app's calls at once stay each with its own call; each call's own span ids are worked out once. The port never had .NET's slowdown (22 s for a test of 300 calls under one span): it checked only the spans in a call's time, and took 123 ms on the same input. Facts ported: two calls at once to one service, nesting two deep, two calls recording one span, and the 300 calls. Nothing to port for the rest of the release, which is the proxy tap's: its own HttpClient no longer runs the process's HttpClient instrumentation, its accept loop starts with no current activity, a resolver's null id counts as not applied, and the diagnostic says "not all zero".
- **A proxy tap records a forward that failed as a failed call, and a fault in capture no longer fails the call (.NET 4.19.5, 2026-10-13, `PROXY_TAP_FAILED_FORWARD_PLAN.md` R1 and R2, #171).** Nothing to port: the port has no proxy tap. For whoever builds one: catch the forward itself, sort its exception by the token that ended it (the tap's lifetime, then the forward's deadline, then a `ConnectTimeout` from inside the client, putting only a cancellation down to a token), record both halves with the exception's type as the status and the 502 body as the content, end both spans with an error status before answering, and keep a throwing resolver, sink, decoder or span listener away from what the caller gets. No renderer output changed.
- **A MongoDB reply note is relaxed extended JSON, a write error is a failure that says why, and a getMore names its collection (.NET 4.19.6, 2026-10-13, `MONGODB_DETAILED_PAYLOADS_PLAN.md` R1, #168).** Worth porting: `kronikol4j-mongodb` writes a reply as `n=`/`nModified=` text followed by the batch, `0 documents` when it is empty (`MongoInteractionRecorder.java:164-197`), so its notes do not parse as JSON; it draws a reply with write errors as a success, and a getMore against no collection. .NET now writes a cursor's batch as a JSON array held to `MaxResponseDocuments`, with its `... (N more documents not shown)` footnote, and any other reply as the reply without the server's bookkeeping (`ok`, `$clusterTime`, `operationTime`, `electionId`, `opTime`, and through mongos `recoveryToken`, `retriedStmtIds`, `readOnly`, `$replData`). Every value is relaxed extended JSON from one writer, in the driver's spacing on one line: a GUID is `$uuid`, a double the shortest text that reads back as itself with `.0` added, and a binary over 256 bytes a placeholder at `Detailed`. A reply carrying `writeErrors`, a `writeConcernError` or a client bulkWrite's `nErrors` is drawn 500 with the first `errmsg` as the call's error, and a failed command's note is the server's reply without its bookkeeping. `MongoInteractionParityTest` turns red when its golden is next recaptured from the .NET package, until this is ported or the difference pinned.
- **A database call's drawn note keeps its nulls (.NET 4.19.6, 2026-10-13, `MONGODB_DETAILED_PAYLOADS_PLAN.md` R1, #168).** Worth porting: the diagram dropped every null property from a JSON note, so `{ "deletedAt" : null }`, which matches the documents with no `deletedAt`, was drawn as `{}`, which matches every document. .NET keeps the nulls in the note of a call whose category is statement-shaped (`DependencyCategories`: SQL, MongoDB, Redis, Cosmos DB, DynamoDB and the rest) and drops them from every other note as before. The port strips them everywhere (`kronikol4j-diagram` `Json.java:96`), so its drawn notes for such calls differ until it does the same.
- **A MongoDB request note at Detailed is the command it sent, without the driver's fields (.NET 4.20.0, 2026-10-13, `MONGODB_DETAILED_PAYLOADS_PLAN.md` R2, #168).** Worth porting: `kronikol4j-mongodb` records a command's filter as its request note, so an insert has no note and an update none of its statements. .NET now writes the command in relaxed extended JSON without its name and without `$db`, `lsid`, `txnNumber`, `$clusterTime`, `startTransaction`, `autocommit`, `recoveryToken`, `writeConcern`, `readConcern`, `$readPreference`, `apiVersion`, `apiStrict`, `apiDeprecationErrors`, `ordered` when it is `true` and an aggregate's `cursor`; an insert's documents and a write's statements keep their first `MaxRequestDocuments` (a new option, default 10) with `... (N more documents not shown)` or `... (N more)` after them, and a binary over 256 bytes is a placeholder. A client `bulkWrite` is drawn against the namespace its `nsInfo` names when it names one. The history's shape version is 5, and `Failures.md` lists a MongoDB call by its label and path.
- **The query tool reads a capped body as the page does, orders numbers only against a number and refuses `..`; `MaxContentLength` caps a phase variant (.NET 4.20.1, 2026-10-13, `MONGODB_DETAILED_PAYLOADS_PLAN.md` R3, #168).** Nothing to port: the query tool is .NET's, and its changes reach a report Kronikol4J writes when `kronikol query` reads it. The one change to capture, `RequestResponseLogger.MaxContentLength` capping a call's setup and action variants as it caps `Content`, is for Kronikol4J to check against its own logger if it has variants and a cap.
- **The MongoDB packages ask for a fixed driver version, not the newest of the day (.NET 4.20.2, 2026-10-13, `MONGODB_DETAILED_PAYLOADS_PLAN.md` Q18, #168).** Nothing to port: `kronikol4j-mongodb` compiles against the driver (`compileOnly`, 5.1.4) and publishes no dependency on it, so it sets no floor, and the driver that runs is the one its user brings. .NET's packages referenced `MongoDB.Driver` `3.*` and `2.*`, which NuGet packs as the newest version of the day; they now ask for 3.9.0 (the oldest 3.x whose dependencies carry no known advisory) and 2.28.0 (the first strong-named 2.x).
- **A tap whose accept fails keeps accepting (.NET 4.20.3, 2026-10-15, `TCPTAP_FAILED_CONNECT_PLAN.md` R1, found while planning #174).** Nothing to port: the port has no network tap. For whoever builds one: never let a failed accept end the accept loop. .NET's `TcpTap` and `OtlpTap` returned on any socket error, so with the process out of file descriptors (EMFILE) one failure stopped them for good while the listening socket stayed open and the runtime itself recovered; they now count the failure, pause (10 ms, doubling to 1 s, back to 10 ms after an accept succeeds, on the tap's own token so stopping never waits) and try again, log the first failure at once and a run of them once a minute, and report the count in their diagnostics. A host's log callback that throws must not end the loop either.
- **Assertion tracking reads each statement where the compiler read it (.NET 4.20.4, 2026-10-15, `WEAVER_SOURCE_PATHS_PLAN.md` R1, #165).** Nothing to port. .NET's weave read a statement's text from the name its PDB records, which a build with deterministic source paths (`ContinuousIntegrationBuild`) writes as `/_/…`, so every note of such a build read `Assertion at line N`, with no values, and its pragma comments were not read. It now maps the name back through the build's `PathMap` and source roots, takes the file only when it hashes to the PDB's checksum, else reads the source the PDB embeds; it decodes and splits each file as the compiler does (U+0085, U+2028 and U+2029 end a line; a build's `CodePage`; Windows-1252 for a file that is not UTF-8); it builds a project that declares the attribute with `TrackAssertionsEnabled=false`; and it drops the `TypeDefinitionDocuments` records its PDB rewrite misplaced. The port's AssertJ agent reads the caller's line by the frame's class and file name under its fixed source roots, with no symbols file and no path map, so a CI build's names never reach it, and it reads a file as `javac` does by default (UTF-8, lines at CR, LF and CRLF). Not mirrored: .NET's report reads the expected and actual values of Shouldly's text written without its source (`4` / `should be` / `5` / `but was not`) and clusters the nine checks written that way by their check and expected value; the port reads none of Shouldly's unquoted forms and clusters by the first line, the divergence 4.12.3's entry records.
- **The CI job summary says who each instruction is for (.NET 4.19.7, 2026-10-13, `CI_SUMMARY_AUDIENCE_PLAN.md`, #169).** Not mirrored, nothing to port: the port writes no *Debug this run* section, no `::notice` annotation and no run-end pointer, and has no query tool. .NET's section now speaks to people first (which report to open, the folder the job wrote it to relative to the workspace, and a link to the run's artifacts) and labels the rule not to open the report for AI agents. On GitHub Actions its commands download the run's artifacts (`gh run download <run> --repo <owner/repo> --dir kronikol-<run>`, guarded) and query the download, since a GitHub job summary is read by people only and the runner's folder is gone once the job ends; with `WriteCiSummary` a green run's summary ends with *The report* in place of *Debug this run*; a custom `HtmlTestRunReportFileName` is named in the query commands; and `kronikol query`'s list of several reports gives each one's size, suite and failure count. For whoever adds the section to the port: write its commands for a reader off the runner, and on Azure DevOps do not count on a summary written to stdout from inside a test run, which `dotnet test` swallows (the port's surefire and Gradle runs were not measured). The out-of-scope line on the CI summary's inline PNGs said a link to the HTML report artifact replaced them in the port; the port's summary draws each diagram as a PlantUML-server image URL, as .NET's does, and links no artifact, so that line is corrected in the same edit.
- **The audit of #168's releases: a server's failure message is redacted as the note is, MongoDB reply arrays are capped, a refused write claims nothing, and Failures.md, the history head, OTLP, the diagram and the query tool are fixed where they read the notes (.NET 4.20.5, 2026-10-15, `MONGODB_DETAILED_PAYLOADS_PLAN.md` audit, #168).** Worth porting, in part. `RequestResponseLogger.setMaxContentLength` takes a negative value, and the next call then throws from `substring(0, max)`; the cut can also split a surrogate pair (`RequestResponseLogger.java:40`); .NET now refuses a negative length when it is set and never cuts between the halves of a pair. A `Raw` label of a command with no collection reads `CommitTransaction admin.null` (`MongoDbOperationClassifier.java:61`), where .NET wrote `admin.` and now writes `admin`. Once 4.19.6's write errors are ported, a write the server refused must not claim its document (`MongoInteractionRecorder.java:100` claims on every success), and 4.19.6's reply rules come with this release's corrections: at `Summarised` without response content a failed command's note is the server's message alone, a reply's `values`, `writeErrors` and `upserted` keep `MaxResponseDocuments` entries with `... (N more)` after them, and a client bulkWrite keeps its failed operations. Nothing to port for the rest: Kronikol4J has no capture redaction, Failures.md, history, OTLP export or query tool, and its `PlantUmlCreator` does not reformat a JSON note.
- **The audit of #169's release (.NET 4.20.6, 2026-10-15, `CI_SUMMARY_AUDIENCE_PLAN.md` section 12).** Not mirrored, nothing to port: the port writes no *Debug this run* section, no `::notice` annotation, no run-end pointer and no `Failures.md`, and has no query tool. .NET's section now queries a download of what an Azure DevOps pipeline publishes, quotes its bash block's words in single quotes, escapes `find`'s pattern characters, and names a kept run by its folder (`--run <name>`), since `last-failed` opened the run itself on a failing run; `Failures.md` names a custom-named data file in its commands; `kronikol query --run` opens the kept run of a custom-named report; and the list of several reports says how many it leaves out past twenty.
- **A build warns when the weave cannot read a woven assertion's source (.NET 4.21.0, 2026-10-15, `WEAVER_SOURCE_PATHS_PLAN.md` R2, #165).** Nothing to port: `KRONIKOL002` is a warning of .NET's build-time weave, given when a statement it instruments has no source it can read (no file through the build's map or under the PDB's name, and no embedded source), so the statement is labelled by its line, with no values, and its pragma comments unread; the build lists each such file at normal verbosity, and `<NoWarn>KRONIKOL002</NoWarn>` silences it. The port weaves nothing at build time: its AssertJ agent reads the caller's line when the assertion runs.
- **A tap that cannot forward a connection says so (.NET 4.22.0, 2026-10-15, `TCPTAP_FAILED_CONNECT_PLAN.md` R2, #174).** Nothing to port: the port has no network tap. For whoever builds one: count a connection the tap could not forward, whether its connect to the real server failed or ran past the time limit, and tell both apart from the tap stopping by the tap's own cancellation tokens, never by the exception's type, since a timeout and a stop throw the same OperationCanceledException. Count before logging or raising, so a reader of the event sees the count already up to date; log the caller's address and the cause; report one diagnostics line naming the address, how many failed and how many timed out, the last error and the first failure's time. A decoder factory that throws should cost the connection its decoding, never its forwarding, and a host callback that throws, the event's or the log's, must not escape the tap.
- **A tap on localhost no longer costs 2 s per connection on Windows (.NET 4.22.1, 2026-10-15, `TCPTAP_FAILED_CONNECT_PLAN.md` R3, found while planning #174).** Nothing to port: the port has no network tap. For whoever builds one: on Windows "localhost" is ::1 first and a refused address takes about 2 s, so a tap that listens on the name should listen on both loopbacks (on the same port, a failure to bind ::1 logged and skipped), and one that forwards to a name should try its IPv4 addresses first. .NET binds both for the name alone; an address listens on that address alone, as in Kestrel.
- **The taps' faults found while planning caller time limits (.NET 4.22.2, 2026-10-15, `TAP_CALLER_TIME_LIMITS_PLAN.md` R0, #173).** Nothing to port: the port has no network tap. For whoever builds one: check a shared secret as soon as a request's head is read, before any of its body is read or held, and grow a body's buffer as its bytes arrive, never to the length it declares; take a Content-Length as digits alone (anything else 400, past the integer range 413), close a request that carries both framings after answering it, and close every answer that ends a connection in stages (a FIN, then what the caller still sends read and dropped for a bounded time), or a reset loses the answer. A proxy that stops settles each exchange by its phase before its listener closes: a body still arriving 503, a forward in flight the 502 its record names, an answer in hand a short grace, and a request that arrives meanwhile, or that the stop reaches before its forward begins, 503, neither forwarded nor recorded. Treat an infinite timeout as no deadline instead of adding to it, refuse zero and negative timeouts and caps at start, and guard every call to a host's log callback, which can throw once its test has ended.
- **An audit of #165's releases (.NET 4.22.3, 2026-10-15, `WEAVER_SOURCE_PATHS_PLAN.md`'s audit).** Worth porting: the port's `ErrorDiffParser.generateDiffHtml` builds the same table of every pair of characters, twice and unbounded, and compares UTF-16 units. .NET bounds it at 4,000,000 pairs (past that it keeps the values' common start and end and marks the middle; below it the diff is as before) and compares and encodes whole code points, so two 50,000-character values no longer take a 10 GB table and an emoji is no longer two U+FFFD. Not mirrored, report output: Failures.md's clusters paragraph and the CLAUDE.md and AGENTS.md beside a report now say a Shouldly message is grouped with its check, or, written without its source, by its check and expected value; and .NET's parser reads Shouldly's text with options (`should be with options: Ignoring case`), a collection's comparison (`but was (case sensitive comparison)`), NUnit's type prefix and a message an AggregateException quotes before giving it whole. The port's parser holds none of Shouldly's unquoted forms, the divergence 4.12.3's entry records. Nothing to port in the weave's fixes (the port weaves nothing at build time) or in `kronikol history import`'s keys (the port has no import).
- **A ProxyTap caller that stalls is cut (.NET 4.23.0, 2026-10-16, `TAP_CALLER_TIME_LIMITS_PLAN.md` R1, #173).** Nothing to port: the port has no network tap. For whoever builds one: time a caller's silence, not its transfer. Keep one entry per transfer, whose stamp each completed read or write moves, and look at them from one heartbeat a second that compares elapsed time (so a limit of the largest duration never fires), fires nothing while a debugger is attached and hands each action to the thread pool; settle a transfer's end against its limit by one compare-and-swap on the entry, so a read that completes as the limit fires is forwarded or cut, never both. Read a body and write an answer in pieces of 16 KiB, each piece progress, the answer's last piece taking the remainder (16 to 32 KiB) where http.sys times each pending piece. A caller cut while sending its body is answered 408 and closed, neither forwarded nor recorded; one cut while reading its answer is closed and its exchange recorded. Report output is unchanged but for a new `CaptureDegraded` line in a tap's diagnostics. Fixed on the way, worth knowing for any server on `HttpListener`: disposing one straight after it started threw `ArgumentException` on Windows when the accept loop's first wait began as the listener closed; a loop should end quietly on whatever a closing listener throws
- **A playwright-bdd run's artefacts are listed once each, and the failures digest lists what a step attached (.NET 4.24.0, 2026-10-16, `ATTACHMENT_MERGE_PLAN.md` R1, #175).** Nothing to port for the merge: the port ingests no external captures, and `kronikol4j-cucumber` is an in-process Cucumber-JVM plugin with no attachment handling. .NET's ingest now pairs each attachment a tests file records with the Cucumber messages' copy of the same artefact (the same name, the producer's own or the one shown with an extension, and the same bytes when the reporter's file can be read), lists it once where the messages put it, linked to the reporter's file when it exists and the messages' copy when it does not, drops the test id and bypass records of a scenario the messages own, and deletes its staging folder. Not mirrored, report output: `Failures.md` and `Failures.jsonl` list a failure's attachments wherever they sit, the scenario's own and then each step's with its address (a line ending `(step s0/2)`, an object with a `step` member), and `kronikol query failures` prints a failing step's under it. The port has no `Failures.md` digest and no `kronikol query`; a port that adds the digest lists them this way. Also .NET-only: the merge carries the tests file's count of scenarios that recorded no result, which it had dropped.
- **An OtlpTap exporter that stalls, or a connection left idle, is closed (.NET 4.25.0, 2026-10-16, `TAP_CALLER_TIME_LIMITS_PLAN.md` R2, #173).** Nothing to port: the port has no network tap. For whoever builds an OTLP/HTTP receiver: give each connection a token of its own and a phase, the wait for a request's first byte timed by a keep-alive limit above the exporters' own idle limits (120 s: .NET closes at 60 to 75 s and does not retry a POST, Go at 90 s), and from that first byte through the body a stall limit; a stall while sending is answered 408 with Connection: close and closed in stages, the export not received, and a stall while reading the answer closes the connection. A stall while an over-cap body is drained, or inside a chunked body's framing, is a body stall, not a 413. Write an answer in pieces of at most 16 KiB, each progress. A transfer's end and its limit settle by one compare-and-swap, so a transfer that ends after its limit fired is still cut. Report output is unchanged but for a new `CaptureDegraded` line in the tap's diagnostics
- **A TcpTap pair that cannot finish is released, and the reaper moves onto the monotonic clock (.NET 4.26.0, 2026-10-16, `TAP_CALLER_TIME_LIMITS_PLAN.md` R3, #173).** Nothing to port: the port has no network tap. For whoever builds a TCP tee: once one direction has ended with a FIN, close the pair when the other sends nothing for a limit (100 s), counted from the FIN or its last byte, and close it when a write to one side has been pending for a limit (that side stopped reading), never touching a pair that is merely idle; and time a stuck-connection reaper on the monotonic clock, taking a command's wall-clock age once when it is first seen unanswered, so a clock jump cannot age it, from one heartbeat rather than a delay per pair. Report output is unchanged but for two new `CaptureDegraded` lines in the tap's diagnostics
- **A ProxyTap counts a caller it cuts before it lets the caller go (.NET 4.26.1, 2026-10-16, `TAP_CALLER_TIME_LIMITS_PLAN.md`, a fix to R1, #173).** Nothing to port: the port has no network tap. For whoever builds one: record a cut (its counter) once the cut has won and before the caller's response is aborted, so whoever reads the counter as soon as the caller is gone sees it; 4.23.0 to 4.26.0 counted after the abort, and a loaded CI runner read 0. Report output is unchanged
- **The taps count every connection they cannot forward, and start and stop once (.NET 4.26.2, 2026-10-16, an audit of `TCPTAP_FAILED_CONNECT_PLAN.md`, #174).** Nothing to port: the port has no network tap. For whoever builds one: check a connect deadline at start (a timer refuses a negative one, and one past its reach; .NET takes `InfiniteTimeSpan` or about 24.8 days or more as none), make the upstream socket inside the counted path, connect to an address with no name lookup, count a decoder factory that returns nothing as decoding disabled, refuse a second start and a start after the stop, take the start's token for the start alone, and say so when another socket holds the loopback port the tap meant to share.
- **The taps' time limits, audited (.NET 4.26.3, 2026-10-16, `TAP_CALLER_TIME_LIMITS_PLAN.md`, #173).** Nothing to port: the port has no network tap. For whoever builds one: make a tap's timer only once its port is bound; mark a pending write with a timestamp, not an object per write; close a connection once, whichever limit (or the reaper) comes first, and when a half-closed pair's other side has stopped reading call it a stalled write; skip a condition check still running rather than wait on it; for an HTTP receiver, end a phase the limit cut as cut even when the request is already buffered, count a refusal only once its head is the receiver's, pass over one empty line before a request line, refuse a Transfer-Encoding other than chunked alone (400, or 501 for a coding before chunked) and join repeated headers once; for an HTTP proxy, start once with the start token governing the start alone, keep taking requests after a failed wait, track a request before handing it on, and keep a HEAD answer's Content-Length. Report output is unchanged
- **The attachment merge audited, and `kronikol merge` carries attachment files (.NET 4.26.4, 2026-10-16, an audit of `ATTACHMENT_MERGE_PLAN.md`, #175).** Worth porting, the merge: a shard names its attachment files relative to its own folder (`attachments/shot.png`), and .NET's merge kept those names, so beside a merged report in another folder every one was a dead link. It now reads each relative path that exists against its shard's folder and copies the file into `attachments/` beside the merged report: a file with the same bytes is copied once, a name another shard's file holds is numbered (`shot-1.png`), a file already in that folder is linked where it is, nothing is written over, and a file that cannot be copied keeps its absolute path. The port's `MergeCommand` and `MergeableReportMerger` carry the attachment entries but not the files, so they have the same gap. Nothing to port for the rest, since the port ingests no external captures and has no `kronikol query`: .NET's ingest now pairs a tests-file attachment with a `step` index on a scenario the messages own, pairs the reporter's files that can be read first, by their bytes, and the others after, by name, takes a file it cannot read for gone, pairs a copy the messages name by a `url` whose file is gone, deletes a replaced copy only once nothing links it, places a retried scenario's records that carry neither `attempt` nor `timestamp` by the reporter's own starts, keeps an attachment of a test step that names no pickle step on the scenario, and keeps a hook kept by `--include-hooks` where it ran; `kronikol query failures` prints a link as it is, a path no file system takes as written, and the first six of a failing step's attachments with a line naming `steps` for the rest. Report output is unchanged but for the merged report's attachment links
- **Each arrow opens its own internal-flow popup (.NET 4.26.5, 2026-10-17, the owner's report on BreakfastProvider's lanes).** Worth porting, the render script: `extractIflowMap` kept one segment id per arrow label, so arrows sharing a label (BreakfastProvider's health check draws five `GET: /health` arrows) all opened the last one's popup. It now keeps each label's ids in the order the source writes them, the n-th link drawn with a label opens the n-th, and a `.puml-fragment` binds from its own `data-plantuml` rather than the whole diagram's source. The port's copy of `plantuml-browser-render-script.js` has the same gap wherever its diagrams carry `[[#iflow-...]]` links. Nothing to port for the rest, since the port builds no internal-flow segments: .NET's `TestTrackingMessageHandler` names on a call's response the span its transport started for the call (from the `traceparent` the transport put on the request), the segment builder takes a span a response names under the request's as the call's own, and a span from the 50 ms before a call's request is no longer the call's when it runs across another call made beside it, began in the time of another call of its test, or is the first span of another call's handling; nor is a call's recorded span its own when another call made beside it was made under it (the method that made both).
- **Copy Highlighted Text copies diagram text as it is drawn (.NET 4.26.6, 2026-10-17, the owner's report).** Worth porting, the context-menu script. Under `skinparam wrapWidth`, which every generated sequence diagram carries, the engine paints each word, and each space, as its own `<text>`, and Chromium's `Selection.toString()` ends every `<text>` with a line break, so the menu copied the label `GET /api/items` as `GET`, a line holding one space, and `/api/items`. Only a selection inside a note, right-clicked on that note, was mapped back onto the note's text. .NET's `context-menu-script.js` now reads the selection from its text nodes (`selectedSvgText`): what one baseline draws joins as it is, a new baseline, another svg or text stepping back to the left starts a new line, a row of spaces only is a blank line, and a selection holding page text outside the diagrams keeps the browser's reading. Its note mapping also strips zero-width spaces from the selection before comparing (`withoutZeroWidth`), since the engine paints the width budget's join marker as U+200B, which the note's text does not hold and `\s` does not match. The port's copy (kronikol4j-report assets) has the old code at its `getSelection().toString()` and `selChars` lines, so it copies the same way wherever its diagrams carry `wrapWidth`. To mirror: take .NET's `selectedSvgText` and `withoutZeroWidth` and the two lines that use them. The report HTML changes only in that embedded script.
- **A call with no trace id keeps the span its client library began just before Kronikol logged it (.NET 4.26.7, 2026-10-17, found reviewing 4.26.5).** Nothing to port: the port builds no internal-flow segments. .NET's segment builder gives a client or producer span that no call claims, begun a moment before a call with no trace id is logged and still running then, to the first such call logged after it began, in the order the spans began, with the spans under it, unless it began in the time of another call that call was not made in or a server or consumer the run saw answered it. 4.26.5 had given such a span (Cosmos DB's operation span, opened before its request reaches Kronikol's handler) to the request's popup alone. The 50 ms tolerance is now a named constant, whose comment records that the handler's own root span it was added for in 2.0.173-beta has not existed since 2.21.2.
- **A failed assertion's values are compared word by word, and a note's right-click menu reads the note that was clicked while a filter hides notes (.NET 4.26.8, 2026-10-18, the owner's report).** Worth porting, in three places. `ErrorDiffParser.GenerateDiffHtml` compares tokens, not characters: a word or number (a run of code points whose `Rune.GetUnicodeCategory` is a letter, a mark, a decimal digit, a letter number, another number or connector punctuation), a run of whitespace (`Rune.IsWhiteSpace`), or one other code point. A changed token is marked whole, and a whitespace token between a changed token and a token outside the common subsequence joins the change. `MaxComparedPairs` (4,000,000) counts pairs of tokens; past it the common start and end tokens are kept and the rest marked. Java's `Character.isWhitespace` leaves out U+00A0 and the other no-break spaces, which `Rune.IsWhiteSpace` counts, so a port needs `Character.isSpaceChar` as well. The port's `generateDiffHtml` still compares characters with no bound (see the 4.22.3 line), so its `report-errordiff.html` fixture marks letters inside words where .NET now marks the word. In `collapsible-notes-script.js`, `makeNotesCollapsible` records `{ original, drawn }` on each drawn note's first path (`_noteIndices`, read by `window._noteIndicesOf`), maps the empty-note check's index through `filteredToOrigMap` before reading `_noteSteps`, and resolves a missing `_assertionsVisible`, `_stepsVisible` or `_databasesVisible` to the window's value (`filterShown`), with the three filter queues never skipping a container that has none. `context-menu-script.js` takes the note's state, format and full text from its original index and its current text from its drawn block. The port's copies have the old code, so with Databases hidden its menu copies the note before the one clicked. The report HTML changes in the diff's markup and in the two embedded scripts.
- **The orphaned-calls diagnostic names its third cause (.NET 4.26.9, 2026-10-18, found on BreakfastProvider's report).** Nothing to port: the port prints the console warning `Warning: N orphaned test ID(s) in logs do not match any feature scenario.` and records no `UnattributedInteractions` entry for such calls (.NET 4.12.2's), so no output of the port changes. .NET's entry named two causes of a call logged under a test id no scenario has, a test that is not tracked and a test-info fetcher that answers with an id the adapter does not report, and now ends "Calls like these come from a test that is not tracked, a test-info fetcher that answers with an id the adapter does not report, or a TestIdentityScope or test-id header set to some other id, such as a request or correlation id." BreakfastProvider had the third: a scope opened with its fakes' request id, which a tracker with no fetcher read. If the port gains the entry, take this wording.
- **`kronikol query sizes`, and bytes on `interactions --group-by` (.NET 4.27.0, 2026-10-19, `REPORT_FORMAT_PLAN.md` R1, #119 and #116).** Nothing to port: both are the .NET tool's, and they read the port's reports as they read .NET's. `sizes` charges every byte of a report file to one part (steps, calls, bodies, diagrams, annotations, a mergeable file's internal-flow segments and whole-test flow, whitespace outside strings, other) and lists the ten largest scenarios; a payload stored as `$z` decodes to what it would take as a string. The port writes no `$z`, so on its reports the stored and decoded columns are equal, and its indentation shows as whitespace like .NET's. A bucket's `bytes` is its request and response bodies' lengths as the index counts them, the figure `services` gives per service.
- **A step's status text is written into the page once, and a sub-step draws its data table (.NET 4.27.1, 2026-10-19, `REPORT_FORMAT_PLAN.md` R2 and section 8).** Worth porting, both, since they change the HTML of every report with steps. .NET's `.step-status` span no longer carries a `title` attribute (`DotNetHtmlReportRenderer.java:1924` writes it today); the head script gains `report-step-status-titles.js`, placed after the selectRow function, whose `__STEP_STATUS_TITLES__` is the seven texts as a JSON object keyed by status class (`passed`, `passed-skipped`, `passed-bypassed`, `failed`, `skipped`, `bypassed`, `skipped-after-failure`, the texts unchanged), written with the relaxed encoder, and a capture-phase `mouseover` and `focusin` handler sets an icon's `title` when it is hovered or its step's summary takes focus. A composite step rendered its sub-steps with `skipTabularInline` true, and the combined table gathers top-level steps' tables only, so a sub-step's table was drawn nowhere; .NET passes false for sub-steps, and the port has the same call (`DotNetHtmlReportRenderer.java:1974`, `appendStep(body, step.subSteps().get(i), subPrefix, true)`). The rest of 4.27.1 is the .NET tool's (`init-agents`' `.ignore`, the skill's `query.py`, the agent files, which the port does not write) and has nothing to port.
- **An attachment the report does not hold is said once per run, and an attachment's link and image rule follow its file (.NET 4.27.2, 2026-10-19, `MISSING_ATTACHMENTS_PLAN.md` R1 and R2, #148).** Worth porting, two of them, since they change the HTML of a report with such an attachment. .NET percent-encodes `%`, `#` and `?` in a file attachment's path, `%` first, before HTML-encoding it into every `href` and `src`, a `http`/`https` URL excepted, where the port HTML-encodes only (`DotNetHtmlReportRenderer.java:1137` and `:1943`): `attachments/shot#1.png` requested `attachments/shot`. And with no media type .NET reads the name's extension, then, for a file and not a URL, the path's, so an image attached under a display name (`Track.Attachment(path, "Page Screenshot")`) draws as an image, where the port reads the name's alone (`isImageAttachment`, `:2506-2511`, which also keeps .NET 3.0.43's five extensions and ignores a media type, a divergence older than this entry). No golden changes: every golden attachment path is `attachments/<ascii name>.<ext>` and every golden image name has its extension. Nothing to port in the rest, which is .NET's copier and merge: the port has no copier, so no `AttachmentFailure` entry (one per report, leading with the count, folding the copy failures), no reading of a relative `Track.attachment` path when it is attached, no LightBDD mapping (.NET maps the file LightBDD wrote, not its bare name), no merge carry; `Track.attachment` stores the path as given.
- **`kronikol query attachments`, both ends of a capped list of attachments in `failures`, and an `Attachments` column in `Failures.md` (.NET 4.28.0, 2026-10-19, `LIST_CAPS_PLAN.md` R1, #161).** Not mirrored, a ledger entry only. The verb, `failures`' cut lines and its new `--json` totals (`attachmentsTotal`, `stepAttachmentsTotal`, and `attachmentsTotal` and `callsTotal` on a failing step) are the .NET tool's, and they read the port's reports as they read .NET's. `Failures.md`'s further-failures table gains an `Attachments` column, a failure's own attachments and every step's as `Failures.jsonl` lists them, blank when there are none, and the sentence above the table names `kronikol query attachments {here} sN`. The port has no `Failures.md`, so nothing in it changes; a port that adds the digest writes the column. `Failures.jsonl` is unchanged.
- **An Azure DevOps upload names the report's attachments (.NET 4.28.1, 2026-10-19, `MISSING_ATTACHMENTS_PLAN.md` R4, #148).** Nothing to port today: the port has no copier, so its reports hold no `attachments/` folder and link each file where it was given, and its `CiArtifactPublisher` has nothing there to name. Port it with a copier, if the port gets one: .NET names each file the run copied (the list `Run.json` gets) and each file `kronikol merge` carried beside the merged report, with `containerfolder={artifact}/attachments`, and names no file for an attachment the report does not hold.
- **An attachment the report does not hold says so wherever it is read (.NET 4.29.0, 2026-10-19, `MISSING_ATTACHMENTS_PLAN.md` R3, #148).** Worth porting now, two of it, since they change every .NET page and so every page pair the parity harness compares: the stylesheet gains an `.attachment-missing` rule after `.step-attachment`, and the lightbox script a capture-phase `error` listener on the document that draws an `img.attachment-image` that fails to load as a `span.attachment-missing` reading `{alt} (could not be loaded)`, titled with the image's `src`. The rest waits for a copier, since the port never sets a state: a public `FileAttachment.Problem` (`AttachmentProblem`: `NotFound`, `NotCopied`, `NotUsable`); a `problem` key in the JSON (the enum's name), `<Problem>` in the XML and `Problem:` in the YAML, written only where there is one and declared in the JSON schema (beside a truer `relativePath` description, which every schema file carries) and the XSD; in the HTML, in place of the image or link, `<span class="attachment-missing" title="{path}">{name} (not found when the report was drawn)</span>` (`could not be copied into the report`, `not a usable path`); `Failures.md` puts the state after the path, `(not found when the report was drawn; step `s0/2`)`, and `Failures.jsonl` adds `problem`. The .NET schema contract fixture and its JSON pin (`TestData/Reports/TestRunReport.pin.json`) now hold an attachment with a problem.
- **Every reader takes a compressed report file, and `kronikol decode` writes the JSON one holds (.NET 4.30.0, 2026-10-19, `REPORT_FORMAT_PLAN.md` R3).** Nothing to port yet: these are the .NET tool's readers, and they read the port's reports as before. `kronikol query` (its `diff` included), `ctrf`, `history gate` and `history import`, `merge` and the new `decode` tell a file's form from its first bytes: Kronikol's `TestRunReport.krkl` (a 24-byte zstd skippable frame that names the file and gives its decoded length, then one zstd frame), a bare zstd frame, gzip, or JSON with or without a byte order mark, and they read `formatVersion` 3, whose empty keys may be left out. Folder lookups take `*.krkl` as they take `*TestRunReport.json`, and the newer of a report written both ways. Nothing writes a `.krkl` yet: .NET's writer comes behind an option of its own (R4), and R6 then gives the port a bare gzip writer named `.krkl`, with `formatVersion` 3 and nulls left out, which this release already reads.
- **Every list `kronikol query` and `Failures.md` cut says what it left out, and the CI summary of a green run counts only the diagrams it did not show (.NET 4.31.0, 2026-10-19, `LIST_CAPS_PLAN.md` R2, #161).** Worth porting, one of them: the CI summary. `CiSummaryGenerator.java` makes the count the .NET summary made until 4.31.0. On a green run `appendPassedDiagrams` lists only the scenarios with a diagram, but prints `int remaining = totalScenarios - shown;` (L173), so a run of forty scenarios, three of them with a diagram and all three shown, says "*37 more scenario(s) not shown — see full report*". The fix is `withDiagrams.size() - shown`, with the `totalScenarios` parameter dropped; the .NET fact is `CiSummaryGeneratorTests.GenerateMarkdown_all_passed_counts_only_the_diagrams_it_did_not_show`. The rest is not mirrored, a ledger entry only: the port has no query tool and writes no `Failures.md` or `Failures.jsonl`, so the cut lines of `steps`, `services`, `grep`, `diff --body`, `compare`, `history sN`, `http b:…` and `body`, `sizes --json`'s `largestScenariosTotal`, and the digest's `stepsBeforeTotal`, `callsTotal` and two count lines have nothing to change there. No report output changes (HTML, PlantUML or embedded scripts).
- **A scenario's own image opens in the lightbox, and an ingested error loses its terminal colour codes (.NET 4.31.1, 2026-10-19, `LIST_CAPS_PLAN.md` 3.10, found while planning #161).** Worth porting, one of them: the lightbox, since it changes the report's HTML. `DotNetHtmlReportRenderer.java` writes a scenario's own image as `<a class="attachment-image-link" href="…" target="_blank">` (L1141), where .NET now writes `onclick="openLightbox(event, this)"` as the step's image already does (L1946), so byte parity breaks on any report with a scenario-level image until L1141 follows; .NET's parameterized row panel has the same change. The other is not mirrored, a ledger entry only: the port reads no tests file, so the colour codes .NET now strips from a tests-file record's `error` and `stackTrace` never reach it.
- **A run can write its data file compressed, as `TestRunReport.krkl` (.NET 4.32.0, 2026-10-19, `REPORT_FORMAT_PLAN.md` R4).** To port, as the plan's R6: `ReportConfigurationOptions.CompressTestRunReport`, off by default, writes the data file in place of `TestRunReport.json` as compact JSON with `formatVersion` 3 first, every payload as text (no `$z`), and every key whose value is `null`, `[]` or `{}` left out unless the schema requires it where it stands, read from the schema's own `required` lists at every depth; the schema's two open parts (`internalFlowSegments` and a step's `exampleValues`) are kept as written. .NET puts it in one zstd frame at level 9 behind the 24-byte marker; the port can write bare gzip through `java.util.zip`, which every .NET reader from 4.30.0 takes by its first bytes. A mergeable run writes its mergeable file the same way, and the run's retention treats `.json` and `.krkl` as one data file. `kronikol ingest --data-file <json|krkl>` and `kronikol merge -o <name>.krkl` are the .NET tool's own flags: nothing to port.
- **A read-only `TestRunReport.krkl` is left as it is (.NET 4.32.1, 2026-10-19, `REPORT_FORMAT_PLAN.md` R4).** Ported the same day. The .NET writer renamed its file over a read-only `TestRunReport.krkl`, which a rename replaces on Linux and macOS where the JSON writer stops; both writers now leave a file the process may not write as it is, with an error that names its path. In the port, `CompressedReportFile.write` throws `AccessDeniedException` for it (743c3eb).
- **The report's light and dark themes, its redesign and the diagram look (.NET 5.0.0, 2026-10-20, `OPTION_C_PLAN.md`).** Partly worth porting: every sequence diagram's source changes, and the data files carry it; the rest is the HTML page, not mirrored while the port's page stays at 3.0.43's. **The sequence source**, which reaches the `"diagrams"` strings of `TestRunReport.json`, the `.krkl`, the mergeable file, the XML and the YAML (`ReportGenerator.cs` `BuildFeaturesJsonModel`; the port's `ReportDataSerializer.java:108-109`, `:479-486` and `:709-712` write the same strings): after the pragma, `DiagramLook.ForSequence` writes `skinparam defaultFontName system-ui` where a browser engine draws (BrowserJs and NodeJs; the port renders only in the browser, so every source it writes without a theme takes the line), then `skinparam shadowing false`, `skinparam SequenceMessagePadding 4`, `skinparam sequenceMessageAlignment center` and a `<style>` of four rules, one to a line, each opening `sequenceDiagram {`, and nothing of it under a `PlantUmlTheme` (the port's prefix is `PlantUmlCreator.java:131`). `DependencyPalette`: an HTTP API's sequence shape is `participant` (was `entity`, `DependencyPalette.java:20`), and so is a caller after the first with no category (`PlantUmlCreator.java:287`); a database is `#0E7C86` (was `#E74C3C`, `DependencyPalette.java:21`), which reaches the source through the arrow colours, on by default. A step bar's table or doc string ends at its last row, with no blank line under it (`StepBarPlantUml.Build`); the port's step bar holds neither (`StepCollector.java:84`), so that part has nothing to mirror. **The component diagram and its diff**, whose source no data file carries (the mergeable file keeps only `componentRelationships` rows), so the HTML page and `ComponentDiagram.html` only: drawn without C4, the generator writes the font line unless a theme is set and the diff's non-C4 branch always does; a service box is `#3170BA` edged `#2A61A4` (was C4's `#438DD5`, its white name at 3.49:1), the database box `#0B6C75` edged `#09616A`, the cache box `#B35900` edged `#8F4700`, the queue box `#8E44AD` edged `#7D3C98`, and in the diff a new service `#2E7D32` edged `#1B5E20` (was `#LimeGreen`) and a removed one `#C62828` edged `#9E1F1F` (was `#Red`), every white name at 4.5:1 or more; the port's skin (`ComponentDiagramGenerator.java:275-289`) has 4.x's colours. **The page**, not mirrored: the colour tokens and the two themes (`report-tokens.css`, the theme's boot and switch scripts, the switch on the title line), the report bar and its tabs, the timeline's and the components' controls and scripts, the History tab's rings and bars, the internal-flow popup's classes, a title on every control, the phone layout, and every sheet on the tokens. The port has no labs page, no violet sheet and no report bar, so the labs page's theme, the violet sheet's tokens and the focus script have nothing to attach to. Where the port would meet a change if its page moved past 3.0.43: the run band and the features table write a duration from an hour as `1h 5m`, where the port's formatter writes `65m 0s` (`DotNetHtmlReportRenderer.java:680-689`); the flame chart's eight hues (the port's `flame-chart-render-script.js:6-11` keeps the old hue code); the internal-flow left-out note and diagnostic blocks by class (`flow/InternalFlowHtmlGenerator.java:105`); the diagram menu's "in new tab" items open the tab in the click (the port's `context-menu-script.js:525-576` keeps its nine `window.open(URL.createObjectURL(...))` sites). A copied page resource needs `report-tokens.css` beside it: the diagrams' role rules read `--dg-*` and `--kron-*` with no fallback. The mergeable file's `internalFlowSegments` carry the popup's HTML, classes and titles included, which the port's own fragment format (`FragmentJson.java`) does not share.
- **A run's data file is `TestRunReport.krkl` by default, its schema is written only when asked, and a closed composite step's sub-steps are drawn the first time it opens (.NET 5.0.0, `REPORT_FORMAT_PLAN.md`).** In part. The port writes no schema unless asked (`withGenerateSchema`), so that default already matches. It writes the `.krkl`, as gzip, only behind `withCompressTestRunReport(true)` (on main for 0.1.25, unreleased) and keeps the JSON by default. `CompressTestRunReportPayloads` has no port counterpart. Not mirrored: the sub-steps drawn on first open (`RenderCollapsedSubStepsOnExpand`, `#step-data`), since the port's page is 3.0.43's; net10.0 alone and the help of `kronikol ingest` and `kronikol ctrf` are .NET-only.
- **The engine is a build of PlantUML's master on TeaVM 0.17.0-dev-2, and the page draws with its Wasm GC build in the render workers (.NET 5.0.0, 2026-10-20, `WASM_ENGINE_PLAN.md`).** Not mirrored: the port's page and its engine pin stay as they are. For byte parity: the PlantUML sources and the statement caps do not change, but an SVG the .NET Node renderer draws does, with the engine: each element group carries `data-source-line`, a participant's `data-qualified-name` and `data-entity-uid`, numbers lose their trailing zeros, an internal-flow link is an `<a>` with `href`, `target`, `title` and their `xlink:` twins round its text, and the `<svg>` declares `xmlns:xlink` when a link uses it. So an inline NodeJs diagram no longer matches the port's byte for byte. The .NET page also gains `engine`, `engineProblem` and `workerCrashes` in `window.__kronikolRender`, says a diagram is nested too deeply when the engine runs out of stack, and, as it binds a link drawn as `<a>` (one round each line of its label), takes off the titles that name its segment, names the first anchor from the whole label and leaves it the link's one Tab stop; the SVG a report stores keeps the titles.
- **A Filtered note ends with Clear All, the Features tab and its sort answer at once on a large report, a note keeps its colour through format switches in a diagram split into fragments, the Summary view shows no failure clusters, and a filter row's label never breaks (.NET 5.1.0, 2026-10-20).** Not mirrored: all of it is the HTML page (its markup, scripts and stylesheet), which the port keeps at 3.0.43's, where neither the Timeline and Components tabs' note nor the role pass that draws notes as cards exists. The note's markup becomes `<div class="filtered-note" hidden><span class="filtered-note-text" role="status"></span><button type="button" class="filtered-note-clear" title="Clear every filter">Clear All</button></div>`. The failure clusters are written `hidden` where the page opens on the Summary view (`FeaturesSummaryOpen`), and the view switch hides them while Summary shows. The data files and every diagram source are unchanged, so byte parity on them holds.
- **A report toggle draws again only the diagrams it changes, nearest the screen first with the next few started on the workers, and a diagram far from the screen gets its note buttons as it comes near (.NET 5.1.1, 2026-10-20).** Not mirrored: all of it is the HTML page's scripts (`collapsible-notes-script.js`, `context-menu-script.js` and `plantuml-browser-render-script.js`), which the port keeps at 3.0.43's. The scripts are embedded in every page the .NET generator writes with `PlantUmlRendering.BrowserJs`, so byte parity breaks on all of them; the data files and the diagram sources are unchanged. So is the same script's fix, that a drawing the engine refuses at once no longer starts its toggle's queue again 30 s later.
- **Back and Forward are the report's navigation, and the address names the tab and the view (.NET 5.2.0, 2026-10-20, `BACK_BUTTON_NAVIGATION_PLAN.md`).** Not mirrored: the page only, and the port's page stays at 3.0.43's, which has no tabs, no views and no History tab. No data file changes. What the page gains: a new script, `report-navigation-script.js` (`window.kronikol_nav`), the page's one writer of the session history (absolute addresses from `location.href`, every write caught, a budget under WebKit's 100 writes in ten seconds), which adds an entry per place (a tab, the Full or Summary view, a scenario reached by a link, a Summary row, each Next Failure), per filter control used (a run of one control is one entry) and per open layer (the lightbox and the internal-flow popup register under `window.kronikol_layers`), keeps the scroll position (an element near the top of the window and its offset) and the focus in the entry, and on Back or Forward puts back the tab, view, filters, layer, position and focus, with a `role="status"` line; `tab=` and `view=` follow the anchor, written only where they differ from what reading would give (`data-start-tab` on `.report-tabs`, `data-start-view` on `.view-switch`). Where the port's own copies share a defect the release fixes, each of them met only if the port's page moves past 3.0.43: `update_url_hash` writes `location.pathname + location.search + hash`, relative, which throws `SecurityError` inside an `<iframe srcdoc>` (the Azure DevOps viewers) and stops the search before it opens its one match (`report-url-hash-function.js:24`, and `clear_all_filters` at `report-export-function.js:37`); `parse_url_hash` only adds what an address names, where 5.2.0 applies an address exactly (`apply_url_hash`, after `reset_filters`, split out of `clear_all_filters`); the failure clusters' links carry an inline `onclick` (`DotNetHtmlReportRenderer.java:869-873`, a smooth `scrollIntoView` that cancels every click, so Ctrl+click opened nothing), now plain links that the script takes; emptying the search closes every scenario (`report-search-function.js:27` and `:131`), and a search with one match opens only the scenario (`:63`, `:173`), out of sight where its feature is closed, where 5.2.0 opens the feature and rule round it and closes on emptying only what the search opened; a parameterized group's anchor is not made unique (the comment at `DotNetHtmlReportRenderer.java:418-420`), where 5.2.0's `UniqueAnchorId` makes it so. The 5.2.0 page also writes a line where a linked scenario the filters hide would be (`.filtered-out-note`, with a button that clears them), aligns a scenario taller than the window to its top, keeps Up and Down out of the scenario list while focus is in a `[role="tablist"]`, and gives `#features-sort` `autocomplete="off"`; the port has neither tabs nor that sort. Two scripts that carry `$verdict` fences change outside them: `report-scenario-feature-map-helper.js` gains `hold_visibility` and `release_visibility`, and `report-search-function.js` the single match's feature and the emptied search's close, so `VerdictFencesTests` pins both anew (the helper's default variant stopped being the port's bytes at 5.0.0).
- **The Features sort places the cards by CSS order at once and moves them in the page after, a few at a time (.NET 5.2.1, 2026-10-21).** Not mirrored: the page only, and the port's page stays at 3.0.43's, which has no Features tab tools. No data file changes. What the page changes: `report-features-tools-script.js`'s sort sets each card's `style.order` and walks the page's order into line in 8 ms slices (a moved card that held the focus gets it back), and `stylesheets.css` makes `#report-content` a flex column (gap 14px, margin 14px 0) whose cards have margin 0 and `content-visibility: visible`, their scenarios still `auto`. Byte parity with every page the .NET generator writes breaks on both files.
- **A sequence diagram with one participant keeps its step bars light (.NET 5.2.2, 2026-10-21).** Not mirrored: the page's role pass (`plantuml-browser-render-script.js`, 5.0.0), which the port's page (3.0.43's) does not have. With one lifeline a strip is now what runs 12 px past it on both sides, where it took two lifelines; a scenario that made no calls drew black step bars in every 5.x page before. No data file changes; byte parity breaks on the page's script.
- **Each part of a long diagram zooms on its own, and a pan is not a click (.NET 5.2.2, 2026-10-21).** Not mirrored: the page only, and the port's page (3.0.43's) has the same fault, its zoom resolving to the diagram's container and so to its first part (`context-menu-script.js`'s wheel, keys, pan and selection). What the page changes: `context-menu-script.js` resolves each zoom to the `.puml-fragment` under the pointer, a container drawn in parts gives each drawn part its own slider and keeps none, a drag that moves more than 3 px drops the click after it, and `window._carryZoomState` carries a part's zoom and selection to the part drawn in its place, called from both of `collapsible-notes-script.js`'s paths that draw a diagram again in parts; `inline-svg-styles.css` shows a part's slider while the pointer is over the part. No data file changes; byte parity breaks on the page's scripts and styles.
- **A zoomed diagram drawn again keeps its zoom level and its place across the picture (.NET 5.2.3, 2026-10-21).** Not mirrored: the page only, and the port's page (3.0.43's) has the same fault, its `restoreZoomState` putting a zoomed diagram back at full size. What the page changes: `context-menu-script.js` keeps the level on the box (`_zoomPercent`) and restores it, with the scroll, once the box is laid out, and a scroll listener keeps the place a zoomed box was last left at (`_lastScrollLeft`) for a box that is not laid out, which reads 0; `window._zoomState` (`of`, `give`, `drop`, in place of 5.2.2's `_carryZoomState`) reads a box's zoom before a picture is replaced and gives it back, and `collapsible-notes-script.js` does so at all six swaps (four whole pictures, two sets of parts), a diagram now drawn in parts giving its zoom to every part. No data file changes; byte parity breaks on the page's scripts.
- **Note redraws: five fixes in the report's page scripts (.NET 5.2.4, 2026-10-21, `plans/LONG_NOTE_SCROLL_PLAN.md` section 6).** Two apply to the port. A note redraw waited for an `<svg>` and nothing else, in its MutationObserver and in its poll, so when the engine answered with its failure in text, every note button on the page stayed held until the poll gave up; .NET's `collapsible-notes-script.js` (`rerenderWithNoteStates`) now ends the wait on the engine's text as well. And the redraw cached what it drew whatever it was, so a failure the engine drew as a picture was put back for that source from then on; .NET describes the failure (`_describeEngineFailure`) and caches only a drawing that did not fail. The port's copy has both, twice: the wait at `collapsible-notes-script.js` :923 and :948 and again in its queue at :1367 and :1378, the cache write at :912 and :1356 (33ad170). To mirror: take the two wait conditions and the cache guard, in both places. The other three do not apply to the port, whose page is 3.0.43's: Truncated and Headers judged a note long by its JSON lines in the YAML view (the port has no YAML view), Wide's second width pass (no note width), and the order of a too-large retry's parts (no retry). The report HTML changes only in the embedded scripts.
- **Fixes from a review of 5.1.0 to 5.2.3 (.NET 5.2.5, 2026-10-21).** Not mirrored: the page only, and none of the code they change is in the port's page (3.0.43's) in this form. What the page changes: `diagram-toggle-layout-script.js` lays out every tab bar whose section the ResizeObserver reports (5.1.0 laid out only the bars within half a screen); `collapsible-notes-script.js`: the queue's parts path holds `_noteRendering` until its swap and a queue waits for a diagram being drawn, a skipped redraw makes the note buttons again when the headers, the format or the line limit changed (`_drawnButtons`), the queue's parts swap clears the diagram's own wait for buttons, a selected part with none in its place passes its selection to the last part, and a refused note drawing marks itself done; `context-menu-script.js`: a picture that fits its box, or none, gives back a zoom it was given, parts still being drawn are not taken for the diagram's parts, the zoom keys leave a selection taken off the page to the browser, `_zoomState.of` reads no layout of a box that is not zoomed, and `applyZoomLevel` records the place a zoom leaves; `report-components-script.js` keeps the component diagram's zoom across its redraw; `report-features-tools-script.js` gives the cards odd CSS orders, defers a move while a mouse button is down or a list in the card is focused, and gives back a text selection; `report-url-hash-function.js` gives the line for a hidden scenario the order before its card, and `stylesheets.css` its margin 0 in the cards' column. No data file changes; byte parity breaks on the page's scripts and stylesheet.
- **A scenario that is not a test is counted as none, and the data files carry `notATest` (.NET 5.2.6, 2026-10-22, `RUN_WINDOW_PLAN.md` R1, #187).** Worth porting, the schema only: `ReportDataSchema.java` mirrors the scenario object, so it gains `notATest`, an optional boolean ("true on a scenario that is not a test, such as the one an ingest folds unattributed traffic into"), and the parity copies `testrunreport-schema.json` and `testrunreport-schema.xsd` take .NET's new ones (the XSD's `NotATest` is optional, after `IsHappyPath`). The port never writes the key: it has no ingest layer and so no fold scenario, every scenario it writes is a test, and its counts, CI summary, `Failures.md` and CTRF report are what .NET's are for the same run. .NET's readers take a port's file without the key as before, and `kronikol merge` keeps the flag of a .NET shard merged with a port's. The page's part (a muted `not a test` badge, `data-not-a-test`, the readout and the CSV leaving such a scenario out) is not mirrored while the port's page stays at 3.0.43's, and no port page holds such a scenario.
- **Fixes from a review of 5.0.0 (.NET 5.2.7, 2026-10-22).** Not mirrored: the page's half is in code the port's page (3.0.43's) does not have in this form, and the rest is in .NET adapters, readers and the tool, which the port does not ship. What the page changes: `plantuml-browser-render-script.js`'s role pass gives `k-participant-fill` only to a participant whose fill is not a colour its declaration gives (`SequenceDiagramParticipantColors`), an engine anchor takes Space, and the diagram failure lines are written in `var(--kron-fail, #c00)`; `report-keyboard-navigation-function.js` is wrapped in a closure, the arrow keys focus the picked scenario's summary, and `/` is read before the tab list's guard; `report-filter-chips-script.js` ANDs the Happy Path chip's has with the row and finds a link's tag chip by ASCII case fold; `report-search-function.js` reads a qualifier by where it stands (quoted, inside a negated group, or at the top), takes `not` as a negation and a dangling legacy `and`/`or` with it, compares `dep:` names by Unicode letters and digits, refuses `duration:""`, evaluates both sides of each tag expression operator and splits brackets written against a tag (its VerdictFences pins move; fenced lines unchanged); `collapsible-notes-script.js` keeps the reader's place by the note's source index, previews braces only for one JSON object, and reads no note body or style block as a declaration in the setup filter (a one-line style block closes); `report-features-tools-script.js` and `report-url-hash-function.js` give a Summary row for a hidden feature the filtered-out line; `report-scenario-settings-script.js` opens a closed Diagrams section from its title's gear; the search help's qualifier sentence changes. C#: the NUnit, MSTest, xUnit v2, xUnit v3, TUnit and Reqnroll adapters and the Cucumber importer and merger take a feature's tags as those all its parts share (`ScenarioTags.Shared`); the tool's `--tag` matches Happy Path and a 4.x Happy Path label folds into the flag; `--run` finds a kept run under either extension; a run deletes its data file under the other name; `QueryCommand.Newer` and the skill's `query.py` prefer the file `Run.json` lists; merge refuses a `.krkl` it may not write. The port's adapters give a feature no tags (`RunResults.toFeatures` builds a feature from its name and scenarios), so the feature-tags fault cannot arise there. No data file schema changes; byte parity breaks on the page's scripts and on the search help.
- **A stack's start-up kept as a scenario of its own, other runs' traffic left to their reports, and the run window's entry with its figures first (.NET 5.3.0, 2026-10-22, `RUN_WINDOW_PLAN.md` R2, #187).** Nothing to port: `IngestRequest.SetupWindow`, `IngestRequest.OtherRunWindows`, `IngestResult.SetupRecords` and `OtherRunRecords`, and `kronikol ingest`'s `--setup-window`, `--setup-name` and `--other-run` are the .NET ingest's, and the port has no ingest layer, so it writes no `DroppedOutsideRunWindow` entry and no setup scenario. A port report merged with a .NET ingest's keeps the setup scenario as it keeps any scenario that is not a test (5.2.6's `notATest`).
- **A long payload scrolls in its box (.NET 5.4.0, 2026-10-22, `plans/LONG_NOTE_SCROLL_PLAN.md`).** Not mirrored: the port's page is 3.0.43's, and its expanded notes are still cut at 15,000 characters across diagrams. .NET's BrowserJs page now draws an expanded payload longer than `PayloadScrollLines` (a new option, 40 by default, 0 for the drawing in full) that many lines tall, with a `...` row and a clear row as wide as its widest line, and lays a scroll box over its body (`<foreignObject class="note-scroll-frame">`) that holds the whole body as text. The report HTML changes in the embedded scripts and stylesheet and in one line the generator writes, `window._payloadScrollLines = 40;`, and the Expanded control's title gains "; a long one scrolls in its box". One fix in the same release applies to the port: "Copy box text" on a FocusFields payload copied Kronikol's markup as text (`<b>`, `<color:lightgray>`); .NET's `noteLinesToText` now takes off the tags FocusFields writes (`window._stripNoteEmphasis`). The port's copy takes off only a leading `<color:gray>` (`context-menu-script.js` :375 and :394 at 33ad170) and its `JsonFocusFormatter` writes the same tags, so it copies them the same way: worth porting. So is the second copy fix: a form body's fields copied with the grey divider's tag, `a=1<font color="lightgray">&`, which the port's generator writes the same way; .NET's copies now drop the tag and keep the `&`.
- **Two fixes from CI's Linux run (.NET 5.4.1, 2026-10-22).** One may apply to the port. The engine writes the diagram's source into its SVG as an instruction, `<?plantuml-src ...?>`; the page holds it as a comment, and an encoded source can hold `--`, which no XML comment may, so the SVG the diagram menu serialized was not XML: the PNG items did nothing and the SVG copies gave a file no viewer opens. .NET's `context-menu-script.js` (`xmlComments`, used by `serializeSvg`) now writes such a comment back as the instruction and leaves out any other comment XML cannot hold. The port's `serializeSvg` (`context-menu-script.js` :62 at b6a5dac) serializes the svg as it is: worth porting if the port's engine writes the instruction. The other fix, a boxed payload's clear row kept whole for a widest line no wider than the wrap width, is in 5.4.0's scroll box, which the port does not have (its page is 3.0.43's). The report HTML changes only in the embedded scripts.
- **Fixes from an audit of the run window plan's releases (.NET 5.4.2, 2026-10-22, `RUN_WINDOW_PLAN.md`, #187).** Nothing to port. Every fix is in a reader of a scenario that is not a test (the history's partial check, its run points and run speeds, `history show`, `record` and `import`, `kronikol query`'s run diff, filters and `repro`, `Run.json` rebuilt from a kept run's fragment, `ExpectedTestCount`, `kronikol merge`'s overlap count, the 5.0.0 page's filter readout and the skill's fallback `query.py`) or in the .NET ingest (a setup window or a fold whose id is a test's is not applied), and the port writes no such scenario and has no ingest layer, so its `expectedTestCount` check, which counts every scenario, counts its tests. The history's evidence for such a scenario reads "not a test: it holds traffic no test made" where it read "not a test: it collects the traffic no test could be given"; the port writes no history. The page's `report-scenario-feature-map-helper.js` changes with the readout fix; the port's page (3.0.43's) has no filter readout, so nothing there moves, and the page's script bytes already differ.
- **A Reqnroll outline row is named as Gherkin names its pickle, the title's `<header>` placeholders filled from the row's Examples values (.NET 5.4.3, 2026-10-22, `plans/OUTLINE_ROW_NAMES_PLAN.md` R1, #101).** Nothing to port: the port has no Reqnroll adapter, and its one Gherkin lane, `KronikolCucumberPlugin`, already names a row `testCase.getName()`, the pickle's name, which Cucumber-JVM's Gherkin fills by the same rule (`KronikolCucumberPlugin.java:42`, `:57`); it records no outline id and no example values (`Scenario.java:58-62`), so its rows' stable ids (`ScenarioStableId.java:32-61`) are as they were. .NET's stable ids do not move either: a filled row hashes its outline's title, the name it bore before, and the data file marks such a row with a new optional key, `keyedByOutline`, which the port never writes. Report output changes only in a .NET Reqnroll report: an outline row's name wherever it is listed on its own, and the name its test identity carries.
- **A Cucumber outline row whose `Examples:` table names a column twice keeps the leftmost value, the one Gherkin fills its name and steps with (.NET 5.4.4, 2026-10-22, `plans/OUTLINE_ROW_NAMES_PLAN.md` section 8, the second release for #101).** Nothing to port: the port's Cucumber lane records no example values (`KronikolCucumberPlugin.java:56-58` builds a `Scenario` from the test case's name, id, status and error, through `Scenario.java:58-62`), so a column named twice reaches no value there. Report output changes only in a .NET report ingested from Cucumber messages with such a table: the row's values, its step's highlighted parameter and its stable id.
- **A Timeline row's name is a link to its scenario, and Back returns to the timeline (.NET 5.5.0, 2026-10-23, `plans/BACK_BUTTON_NAVIGATION_PLAN.md` Q7).** Not mirrored: the page only, and the port's page stays at 3.0.43's, which has no Timeline tab and no navigation script, so its timeline's names stay text. No data file changes. What the page gains: each row's `<div class="timeline-label" title="…">` is an `<a class="timeline-label" href="#sid-<stableId>" title="…">`, the stable id the row's `data-sid` already carries; `report-navigation-script.js` takes the click as it takes the History tab's links (an entry, the Features tab's Full view at the scenario, Back to the timeline where the reader was with the name focused, Ctrl or Shift for a new tab). `stylesheets.css`: `.timeline-label` gains `text-decoration: none`, new rules `.timeline-label:hover` (`--kron-accent`, underline) and `.timeline-label:focus-visible` (2px `--kron-accent` outline), and `.timeline-row-failed .timeline-label::before` gains `display: inline-block`, so the underline does not run under the cross.
- **The report's toggles answer at once with a long diagram on screen (.NET 5.5.1, 2026-10-23).** Not mirrored: all of it is the HTML page's scripts (`collapsible-notes-script.js` and `context-menu-script.js`), which the port keeps at 3.0.43's. Byte parity breaks on every page the .NET generator writes with `PlantUmlRendering.BrowserJs`, as the scripts are embedded in it; the data files and the diagram sources are unchanged. What the page gains: placing a note's buttons measures every note before writing any (writing each note's buttons before measuring the next laid the whole picture out again per note, 1.1 s on a diagram of 88 notes) and reads each text's box once in the stray-text sweep; a diagram near the screen drawn again by a report control paints its new picture before its note buttons, tooltips and zoom slider are placed (a frame callback, then a task, with a 500 ms fallback), each in a task of its own before the queue's next turn; and the zoom code reads a picture's natural width from its `width` attribute in pixels instead of drawing it at that size to measure it. On a consumer's report the toggles' diagram on screen changed within 73 to 258 ms, where it took 1.1 to 1.5 s. Nothing to port while the port's page stays at 3.0.43's, whose note script places buttons the old way: if the port takes a newer page, it takes these with it.
- **A diagram drawn again by a report control counts as being drawn until its note buttons are placed (.NET 5.5.2, 2026-10-23).** Not mirrored, for the same reason as 5.5.1's line above: the page's `collapsible-notes-script.js` only. 5.5.1 painted a near diagram's new picture first but cleared its `_noteRendering` with the picture, so whatever waited for the drawing to end found no buttons for a frame (five facts failed on CI's Linux runner); the flag now stays set until the last of its parts has its buttons.
- **A diagram whose box is not laid out gets no zoom slider until it shows, and a failure while placing a diagram's note buttons no longer stops the toggle or leaves the diagram being drawn (.NET 5.5.3, 2026-10-23).** Not mirrored, for the same reason as 5.5.1's line above: the page's `context-menu-script.js` and `collapsible-notes-script.js` only. 5.5.1 read a picture's natural width from the engine's attribute even in a box with no layout, where it had measured 0, so such a box got a slider at 1% that it kept once shown; the width is now read only from a picture with a box. 5.5.2 held a diagram's `_noteRendering` until its buttons were placed, and a failure while placing them left it set for good and stopped the queue; `decorateNow` now reports a failure and returns. The port's 3.0.43 scripts have neither change to undo, and nothing in a data file moves.
- **Deep search works in WebKit for a report opened from disk (.NET 5.5.4, 2026-10-23, `plans/HTML_COMPRESSION_PLAN.md` F2).** Not mirrored: the page's `report-search-index.js` only, and the port's page stays at 3.0.43's, which has no deep search. Byte parity breaks on every page whose search index the .NET generator writes, as the script is embedded in it; the data files are unchanged. What the page gains: the search worker's `gunzipToText` and `gunzipToBytes` build their streams from the bytes (a `ReadableStream` that enqueues them) where they read them out of a `Blob`, since WebKit refuses every read of a `Blob` inside a worker on a `file://` page ("NotReadableError: The I/O read operation failed."; the same reads work over `http://`), so the index never loaded there.
- **The HTML reports are written compressed (.NET 5.6.0, 2026-10-24, `plans/HTML_COMPRESSION_PLAN.md` R1).** Not mirrored yet: .NET's `TestRunReport.html` and `Specifications.html` are a small loader page holding the report as zstd frames (the page, then the diagram sources in pieces of at most 16 MB, with an index of their lengths), the loader, and a zstd decoder (libzstd's in WebAssembly, fzstd where WebAssembly is refused); inside the page frame every item is stored as it is, and only the search index stays gzip. The port keeps writing the plain page, which is what .NET's `kronikol decode` and `HtmlReportFile.ToPlain` write from a compressed one, so every reader still opens the port's page. The parity harness now reads .NET's pages through `HtmlReportFile.ReadPlain` before it compares them, which needs the sibling Kronikol at 5.6.0 or later. On one machine the decoded page is byte for byte the page 5.5.4 wrote for the same input; gzip records the platform in its header, so a page decoded on another platform differs in that byte of each item. The data files are unchanged.
- **Every drawn diagram zooms, one that fits zooms out to 50%, and a diagram drawn in parts acts as one diagram with its parts lined up (.NET 5.7.0, 2026-10-24, `plans/ZOOM_EVERY_DIAGRAM_PLAN.md` R0 to R2).** Not mirrored: the page's `context-menu-script.js`, `plantuml-browser-render-script.js`, `collapsible-notes-script.js`, `internal-flow-popup-script.js` and `inline-svg-styles.css` only, and the port's page stays at 3.0.43's. Byte parity breaks on every page, as the scripts and the stylesheet are embedded in it; the data files are unchanged. What the page gains: a slider on every drawn diagram (from 50% to 100% for one that fits its box, starting at 100%); Ctrl with the wheel or a pinch over a diagram zooms it and never the page; the fit measured against the box's content width; the point under the pointer kept down the page; the slider following the window down a tall diagram, and shown while it has the focus, as Tab reaches it; and for a diagram drawn in parts one slider, one level, one selection and one picture copied, no footbox but on its last part, one placeholder, and its parts lined up from an outline drawn first and a row of hidden messages labelled `<space:N>`, which go only to the engine. One fix is worth porting on its own: the port's page has the same splitter (`parseDiagramStructure` in its `plantuml-browser-render-script.js`), which ends a diagram's header at a `box` line, so every part after the first declares no participant and draws only those its own messages name; .NET's now takes `box` and `end box` lines into the header (one condition).
- **A jump down the report while a toggle draws its diagrams again lands where it was aimed (.NET 5.7.1, 2026-10-24).** Not mirrored: the page's `context-menu-script.js` only, and the port's page stays at 3.0.43's; byte parity breaks on every page, the data files are unchanged. A zoom holds the browser's scroll anchoring off, and keeps the reader's place, only when it changes the width a picture or a part is drawn at: 5.7.0 held it off for every slider a redraw made again, so a reader's jump during a toggle landed short by what the browser laid out late (10,863 px on CI's runner).
- **The zoom plan's audit: nineteen faults fixed (.NET 5.7.3, 2026-10-24, `plans/ZOOM_EVERY_DIAGRAM_PLAN.md` log).** Not mirrored: the page's `context-menu-script.js`, `collapsible-notes-script.js`, `plantuml-browser-render-script.js`, `internal-flow-popup-script.js` and `inline-svg-styles.css`, and the port's page stays at 3.0.43's; byte parity breaks on every page, the data files are unchanged. Of 5.7.0's zoom: a lined-up diagram drawn again shows its parts in line from its first frame, and a slider made again passes over the parts that keep their size; a diagram at its fit level is fitted again when the window's width changes; a zoom in the internal-flow popup scrolls the popup and goes on zooming out (the popup, as wide as what it holds, narrowed with the picture), and a popup opened on its flame chart gives its activity diagram a slider; a part that never draws leaves the picture items acting on the part under the click; a diagram a hair wider than its box fits it; a notch over the seam between two parts keeps the place; Ctrl with a sideways wheel, and Ctrl and minus typed in a field, are left to the browser; an outline the engine could not draw is drawn again; a part too large shows its own source. Older, and in the port's 3.0.43 page too: a message at the top of a diagram from a participant whose alias is a keyword (`queue -> billing`) is no declaration, so the parts no longer repeat it; a diagram numbered from past 1 and cut at a long note keeps its numbers; a participant declared partway is declared in every later part; and a picture the server or the local Java engine drew keeps its shape at a wide one's fit level (`.plantuml-inline-svg > svg { height: auto !important; }`). A part the engine never answers is settled with a message (3.0.45's give-up, after the port's page).
- **A loop is a rounded light box and the Setup box a rounded frame, both in the theme's colours (.NET 5.8.0, 2026-10-25).** Partly worth porting: the sequence source changes, and the data files carry it (`TestRunReport.json`, the `.krkl`, the mergeable file, the XML and the YAML, as 5.0.0's look does). `DiagramLook.ForSequence`'s `<style>` gains three rules after the note rule, one to a line, each opening `sequenceDiagram {`: `group { RoundCorner 16; LineThickness 1; LineColor #CDD5E0; BackgroundColor #F4F7FB; FontStyle plain }`, `groupHeader { LineThickness 1; LineColor #CDD5E0; BackgroundColor #E9EEF6 }` and `partition { RoundCorner 16; LineThickness 1; LineColor #D5DBE4 }`, and nothing of it under a `PlantUmlTheme` (the port's prefix is `PlantUmlCreator.java:131`, which has 4.x's, so the port has no look to add them to yet). The Setup box's default `#F6F6F6` is unchanged (`PlantUmlCreator.java:121`). **The page**, not mirrored while the port's page stays at 3.0.43's: `report-tokens.css` has five new tokens in each of its three blocks (`--dg-loop` `#f4f7fb`/`#1d2632`, `--dg-loop-edge` `#cdd5e0`/`#334052`, `--dg-loop-tab` `#e9eef6`/`#253041`, `--dg-setup` `#f6f6f6`/`#1a212b`, `--dg-setup-edge` `#d5dbe4`/`#2c3646`), and `inline-svg-styles.css` maps the five source colours to them in a sequence diagram, which also fixes the Setup box in the dark theme (a near-white block with the dark theme's light ink on it); a Setup box in a colour `SetupHighlightColor` names keeps it. Byte parity breaks on every page and in every data file that carries a sequence source.
- **The diagram menu opens a diagram's whole source in a PlantUML editor tab (.NET 5.9.0, 2026-10-26, `plans/PLANTUML_EDITOR_TAB_PLAN.md`).** Not mirrored: the page's `context-menu-script.js` (a new item, `Open in PlantUML editor`, with a full/current submenu), `plantuml-browser-render-script.js` (the worker script is built by `buildWorkerSource`, shared with the new `openEditor`; the editor page is inlined as `EDITOR_PAGE_SOURCE`) and `plantuml-worker-host.js` (the size cap comes from the `init` message, 98304 without one), and the new resource `plantuml-editor-tab.html`. The port's page stays at 3.0.43's, so byte parity breaks on every page as before; the data files are unchanged. Worth porting only with the page itself.
- **Names as written, blocks a filter empties go, step bars like the step tables, and the page's other fixes (.NET 5.9.1, 2026-10-26, `plans/REPORT_UI_FIXES_PLAN.md` R1).** Worth porting: `StringCasing.Titleize` keeps a word with an apostrophe (`'` or U+2019 between letters) whole, its first letter upper-cased (`Month's`, where it wrote `Month S`), and tests only the letters of an all-capitals word before a comma (`HTTP,` stays); a string response status goes through it (`PlantUmlCreator.cs:1172`), so such a status line changes. Stable ids stay: every lane that titleizes a feature's name (ReqNRoll, BDDfy, LightBDD, NUnit4) hashes a frozen copy of 5.9.0's `Titleize` (`TitleizeAsOf590`), so a port that changes its `titleize` keeps the old one for ids; the data files carry `stableIdName` after a feature's `name` where the two differ, and `nameAsWritten` after a scenario's `name` when it is shown as written (ReqNRoll and the Cucumber synthesizer), and `merge` reads both. The ReqNRoll lane shows a feature's title as written, and `ParameterGrouper` heads an outline with its title as written and never groups a scenario shown as written by a bracket in its name. `PlantUmlStatementLimits` reads a message before a note or a block opener (a service called Group, Loop or Note is aliased `group`, `loop`, `note`), and an opener in any case, `par2` too, after `&`. `PlantUmlCreator` starts the participant row's width estimate again at each split (120 services: 168 diagrams before, four now) and, after a split between traces, opens the Setup box again only for setup that follows. A step bar's `.stepBody` style centres (`HorizontalAlignment center`); a cell is `<space:8><sup><U+200B></sup>text<sub><U+200B></sub><space:8>`, a header cell `|=`; a doc string is one cell whose lines are joined by `\\n`, each line with its own `<space:8>`. The search normaliser strips `<space:N>`, `<sup>` and `<sub>` and reads `\\n` as a line break (`tools/search-bench` vectors `step-bar-cell-markup`, `doc-string-cell-break`). Byte parity breaks on every sequence source with a step bar, and in every data file that carries one. Not mirrored while the port's page stays at 3.0.43's: blocks a hide toggle empties are dropped (`collapsible-notes-script.js`, `dropEmptiedBlocks`, with one reading of statements the render script exposes as `window._diagramStatements`), the role pass colours a picture before the frame that shows it, the zoom slider's place, the phone CSS, the filter box's wording (filter, never search), `aria-pressed` on the Status and Duration buttons, and a scenario skipped after a failure filtered as skipped.
- **Two-way filter chips with a 2-WAY / 3-WAY switch per row, and the History cards newest first (.NET 5.10.0, 2026-10-26, `plans/REPORT_UI_FIXES_PLAN.md` R2).** Not mirrored: the page's `report-filter-chips-script.js` (each row's ways, `row_ways`, `sync_ways`, `toggle_ways`; a two-way `cycle_chip`; a right-click is the chip's only on a three-way row), `report-url-hash-function.js` (`tagstates=` and `depstates=`, the reader's own switch), `report-export-function.js` (Clear All resets the ways), the generator's filter rows (a `tag-ways-toggle` and a `dep-ways-toggle` after ANY / ALL, `data-scenarios` on each chip, two-way chip titles), `stylesheets.css` and the violet theme, and the History section (`HistoryHtml`: an Order control of two radios, each card's runs written newest first and oldest first; `history-styles.css`). The port's page stays at 3.0.43's and has no History section, so byte parity breaks on every page as before; the data files are unchanged.
- **The zoom slider a pixel lower (.NET 5.10.1, 2026-10-26).** Not mirrored: the page's `context-menu-script.js` places the slider's line 12 px below the bar or settings it stands under, where 5.9.1 placed it 11 px below. The port's page stays at 3.0.43's; the data files are unchanged.
- **A search of its own and the filter box behind Filters (.NET 5.11.0, 2026-10-26, `plans/SEARCH_PLAN.md`).** Not mirrored: the port's page stays at 3.0.43's, which has the search line and filter box of that release and no deep search. Byte parity breaks on every page: the title line gains a search button, the filter box is written hidden at the top of the report bar with no search line, More filters or phone Filters line, every page with a filter box gets the bar, the Search tab and its panel are written, every scenario gains `data-search-kinds`, and the page carries four new scripts and a stylesheet (`report-search-ui-script.js`, `report-search-results-script.js`, `report-search-hit-script.js`, `report-search-marks-script.js`, `search-styles.css`) with changes to the grammar, search, index, filter-bar, filter-chips, status, duration, address, init, keyboard, tabs, navigation, export, context-menu and notes scripts (the notes script's `kronikol_diagrams`), the main stylesheet and the theme tokens (`--kron-mark`, `--kron-mark-edge`); the search index of a report with linked calls changes too (B11). The data files (`TestRunReport.json`, `.krkl`, the mergeable file, XML, YAML) are unchanged. What the page gains: a query builder with suggestions, a results tab laid out as GitHub's with result types, facets, sort, pages and the lines where each result matched, a result line that goes to the match itself (what hides it turned on for the scenario, the words marked where they are drawn), four new query forms (`tag:`, `status:`, `feature:`, `-key:`), and new address keys (`tab=search`, `type=`, `in=`, `s=`, `o=`, `p=`, `hit=`). The page's `data-search` gains the paths of linked calls (B11).
- **The search apart from the filters, and the filter field back (.NET 5.12.0, 2026-10-27, the owner's asks after 5.11.0).** Not mirrored: the port's page stays at 3.0.43's, whose filter field is that release's and which has no search. Byte parity breaks on every page with a filter box: the box writes its filter field (`#searchbar`, filtering on input) and its syntax panel where 5.11.0 wrote the applied-search line; the title line's search box loses its hidden `#searchbar`; the query builder loses its phone Filters button and the Search tab's panel its note of results the filters hid; Clear All's title says "the filter text"; and the search, filter bar, index, results, marks, hit, navigation, address and export scripts change (the search's own query and flags, `search=` in the address, a deep pass per query, the sidebar writing qualifiers into the search with its operators kept whole, the way to a match the filters hide waiting for their note, a 5.11.0 link's `q=` read as its search, the filters out of sight on the Search tab, the Search tab's exports holding its results). The stylesheets change too: the field's rules are back, the builder's coloured copy is one inline line, the Search tab's magnifier is spaced from its name, on a phone the duration buttons wrap two to a line, and the list under an open filter box keeps no window's height on the Search tab.
- **The Search tab's Exclude beside its row (.NET 5.12.1, 2026-10-27, the owner's report after 5.12.0).** Not mirrored: the port's page stays at 3.0.43's, which has no search. Byte parity breaks on every page: the search's styles keep a slot at the end of every sidebar row, where the Exclude button now stands, taking no click until its row is hovered or holds the focus and shown at all times where nothing hovers; and the results script offers Exclude only on a row that is off.
- **A remote host named by its host, participant names drawn as written, and history's bridge (.NET 5.13.0, 2026-10-27, #190 R0).** Mirrored: `ServiceNameResolver` names a call no mapping names by its host and port in .NET's `Uri.Host` form, or `localhost:<port>` for a loopback host or none, and the HTTP and WebClient adapters pass the host; the schema's `capturedBy` description. Not mirrored: the escape of participant names (.NET writes each drawn line of a name through its payload escaper and a quote as `<U+0022>`, in the sequence diagram, the component diagram and the component diff; the port writes names raw, as .NET did, and its escaper is behind .NET's already, see 3.30.1 and 3.31.2), and history's bridge (the port writes no history ledger). Byte parity moves where a run calls a remote host nothing maps, and where a participant name holds what creole or a quote acts on.
- **Who each party is (.NET 5.14.0, 2026-10-27, #190 R1).** Not mirrored, as the owner chose (Q12: only when asked): `ServiceId`, `Parties` and `.kronikol/parties.json`, the resolver (declared, observed from a `WebApplicationFactory` test client, inferred from the calls), the `serviceId` and `parties` block in the data file, `serviceId` in `Run.json`, `Failures.jsonl` and CTRF's `environment.appName`, and «test double» on a declared double's participant. .NET writes each only when the run declares something, so a .NET run that declares nothing keeps the port's data file bytes, the port declaring nothing. Byte parity breaks on every page the browser draws: the render script's reading of a participant's dependency colour (`DECLARED`) allows a stereotype between the alias and the colour, so a declared double keeps its colour. The `parties` query verb is the .NET tool's and reads the port's reports as it reads any report that declares nothing.
- **A call can say a test double answered it (.NET 5.15.0, 2026-10-28, #190 R2).** Not mirrored: the port has no ingest. `testDouble` is a new member of a call in the capture format, on `RequestResponseLog` and in every form of the data file, the call's last, written only when set; the port's calls never carry it, so its data file keeps the bytes of a .NET run whose calls carry none. `kronikol query` reads only a call's own members from this release, which changes nothing for the port's reports, whose calls hold no objects.
- **The tracking handler marks a call a stub handler answered (.NET 5.16.0, 2026-10-28, #190 R3).** Not mirrored: .NET's `TestTrackingMessageHandler` writes `testDouble` as the type name of the handler at the end of its chain when that is no transport. A .NET suite whose tracked clients end in a stub so gains the member on those calls where the port, tracking the same calls, writes none.
- **A declared double drawn by its name alone (.NET 5.16.2, 2026-10-28, the owner's reversal of #190 Q11).** Parity gained: .NET no longer draws «test double» on a declared double's participant, in the sequence or the component diagram, and the render script's reading of a participant's dependency colour (`DECLARED`) is 5.13.0's again, byte for byte. So the break 5.14.0 recorded on every page the browser draws is gone; the breaks other entries record stand. Nothing to mirror: the port never drew the stereotype, and the `parties` block and `kronikol query parties` are unchanged.
- **Assertion labels keep their code (.NET 5.16.3, 2026-10-28, `ASSERTION_LABELS_PLAN.md` R1, #210).** Not mirrored, a ledger entry only. .NET's formatter cut an assertion's subject at every dot, inside a call's brackets too, and split each piece on case, so `ToString(CultureInfo.InvariantCulture)` read `to string( culture info invariant culture)` and `Get<Item>()` `get< item>()`; only a member's name reads as words now, and its brackets and type arguments are kept as written. `nameof(…)` reads as the string it makes (`'GBP'`), a chain reads each call with its own arguments where it read the first call's method with the last call's arguments (TUnit's `IsEqualTo(10.0).Within(0.5)` read `is equal to 0.5`), `.And.` and `.Or.` read both halves, a label reads on one line without the statement's comments, and the diagram note escapes a label's creole as a captured payload's is. The port has no label formatter: its `Track.that` writes the description it is given, or the lambda's source as written, so nothing changes there. Its note writes that description verbatim with its creole live (`Track.logAssertion`), where .NET's now escapes it, so a description holding `<b>`, two `""` or two `//` on one line styles the port's note and draws as written in .NET's.
- **Constant arguments read as their values (.NET 5.16.4, 2026-10-28, `ASSERTION_LABELS_PLAN.md` R2, #210).** Not mirrored, a ledger entry only. .NET's weave left out every argument the compiler folded into a constant, so a `const` field or local, constant arithmetic, a `nameof` inside an expression and an enum-typed `const` read as a bare name or as their code (`should be MaxRetries`); they read as their values now (`should be '3'`), an enum's own members keep their names, a constant below a `ref` or `in` argument keeps the statement's other values, and a `//` comment line is left out before the weave joins a statement's lines. The port has no weave: its AssertJ agent (`Tier2Recorder`) writes the call site's source line as written followed by `[actual: …, expected: …]` read at run time, so a constant's value was always in its label; and it reads that one line (`SourceExpression.readLine`) without joining a statement's lines, so a `//` comment on it stays as written there.
- **Titles read as their tests write them (.NET 5.16.5, 2026-10-28, `TITLES_AS_WRITTEN_PLAN.md` R1, #139).** Diverges, report output: a scenario's title and a parameterized group's heading. .NET names a scenario from its method by one rule, `SentenceCase.Sentence`: a run of capitals is one word up to the capital that starts the next, a plural of capitals stays whole, a digit parts from capitals only where they start a word, a word in capitals and a one-letter capital other than `A` keep their case, and a name with no lower-case letter reads as an ordinary sentence (`GetHTTPResponse` reads "Get HTTP response", where it read "Get http response"). A `DisplayName` or `TestName` is shown as written. Each .NET lane records the name 5.16.4 showed and computes the id from it, so no id moved; the data files write `stableIdName`, `stableIdOutlineId`, `stableIdExampleValues` and `outlineTitle` only where they apply, and a merge reads them. A group's heading is the name its rows share without their arguments, else the lane's `outlineTitle`, else the outline id as written or by 5.16.4's rule; the Search tab's name sort, a merge's features and the History tab's entries order by the culture's comparer. Assertion labels keep a word written in capitals. The port's JUnit 5 and Spock adapters pass raw names and call no humaniser (`KronikolExtension.java:68-70`, `KronikolSpockExtension.java:50`), and its ids carry no suite and no `stableIdName`; only its renderer's group headings humanise (`ParameterGrouper.java:68`), and that is the rule to port. The HTML goldens are .NET 3.0.43's (`GoldenHtmlParityTest.PINNED_VERSION`), and their grouped outlines (`Squares`, `Recipes`, `Signup`, `Shared`) read alike by either rule, so none is recaptured. Supersedes the 4.11.1 entry's "Casing is unchanged on both sides (#139)".
- **One operation key for a call, GraphQL arrows read as a server reads them, and history that survives a change of rule (.NET 5.17.0, 2026-10-28, `CALL_OPERATION_AND_ORIGIN_PLAN.md` R1, #192).** Diverges, report output: .NET reads a GraphQL request with one strict reader (the body's top level as JSON, its query parsed as a GraphQL document, the operation picked by `operationName`) for its sequence arrows, the collapse of repeated arrows and the note formatter. An anonymous operation draws with its root fields (`query { orderSummaries }`), a GET with the operation in its query string, a persisted query sent by its hash by its `operationName`, and two anonymous queries with different root fields in a row draw as two arrows; the reader also fixes the detector's misreads (a variable or input object holding a key named `query` before the query, a document opening with a fragment or a `#` comment, a name on the line after its keyword, `operationName` naming the second of two operations, a search API's `query` member). The port's `GraphQlOperationDetector.java` keeps the regex reading, draws `query` for an anonymous operation and nothing for a GET or an array, the rule to port. Not mirrored: the port has none of what the operation key changes besides. .NET reads a call through one key in its history fingerprints (rule 8, with rules 6 and 7 kept as functions of the raw call and bridged), its first-call warm-up marks, `RelationshipStats.EndpointBreakdown` and the background calls table: the path unescaped, an entity a tracker writes where a host would go as the first segment, the GraphQL operation (`batch` for an array) and a statement past a prologue of `SET` statements; the port writes no history ledger or fragment and has no warm-up pass, endpoint breakdown or background table. Diverges, capture, two fixes to port: .NET's `UnifiedSqlClassifier` reads a statement past every leading `SET` statement, so EF Core's SQL Server batch (`SET IMPLICIT_TRANSACTIONS OFF; SET NOCOUNT ON; INSERT ...`) is an `INSERT` with its table where it was `Other` with none, and the port's strips one (`kronikol4j-core/src/main/java/io/kronikol/core/sql/UnifiedSqlClassifier.java:33`); and .NET names an EventBridge bus given by its ARN by the part after `:event-bus/`, where its handler threw into `PutEvents`, while the port keeps the ARN whole in the call's address (`kronikol4j-aws/src/main/java/io/kronikol/aws/AwsServiceRouter.java:92-95`), which Java's URI parsing reads with no host. .NET's OTLP mapper and ingest turn an underscore or dot in a system name into a hyphen; the port has no OTLP tap. Byte parity moves where a run makes a GraphQL call through any of the bodies above (BreakfastProvider's are all anonymous), a GraphQL GET, a statement opening with two or more `SET` statements, or an EventBridge call to a bus given by its ARN.
- **The suite's own spellings in generated titles (.NET 5.18.0, 2026-10-28, `TITLES_AS_WRITTEN_PLAN.md` R2, #139).** Diverges, configuration and report output. .NET adds `ReportConfigurationOptions.TitleWords`, a list of words as the suite spells them (`AcmePay`, `API`, `gRPC`), put back into the titles its lanes make from a class's or a method's name: feature names, scenario names, LightBDD's names, BDDfy's own titles, the group headings made from them, and the parameter columns' headers when they are titleized. An entry matches a run of whole words whose letters and digits, read without case, are its own; longer entries are tried first; the punctuation around the run and the digits after its last word stay; a row's arguments, a value written into a title in quotes and a name a person wrote are never rewritten. The pass records the name each id was computed from before it rewrites anything, so no id moves. The data files write `nameGenerated` on a feature whose lane made its name, with a list or without one, and `kronikol merge` pairs two such features by the name their ids key on, so two shards that spell one differently are one feature. The port has no such option: its JUnit 5 and Spock adapters pass raw names (`KronikolExtension.java:68-70`, `KronikolSpockExtension.java:50`), so the only titles a list could mend there are its renderer's group headings (`ParameterGrouper.java:68`) and parameter sub-headers (`DotNetHtmlReportRenderer.java:1271`, `:1517`), and its merge has no `nameGenerated` to read. No golden changes, since the goldens set no list.
- **The run's templating rules in the report, and the engine's `caller` and `route` (.NET 5.19.0, 2026-10-28, `CALL_OPERATION_AND_ORIGIN_PLAN.md` R2, #192).** Diverges, report output. .NET writes the run's `HistoryShapeTemplates` into its data files as `shapeTemplates` (`[{ "pattern", "placeholder" }]` after `parties`; XML `ShapeTemplates` of `ShapeTemplate` elements, YAML `ShapeTemplates:`, last in the mergeable file), only when the run has rules, and its JSON schema and XSD declare it; `kronikol merge` keeps the block when every shard records the same rules, and `kronikol ingest --shape-templates FILE` sets an ingested run's. The port has no `HistoryShapeTemplates` option and no history fingerprint, and `ReportDataSerializer.java` writes no such block, so its reports are unchanged and read correctly: `kronikol query interactions --group-by route` templates a port's report by the built-in rules and notes once that the report cannot say whether its run had rules, since the port writes its own version (`ReportData.defaultKronikolVersion()`, `0.x` or `unknown`) where the engine reads 5.19.0 or later as a writer that records them. The rest of R2 is the .NET tool's own (the `caller` and `route` dimensions, `--phase` on `interactions` and `values`, `caller` on `interactions --json` rows, call pairing by GraphQL operation and by the operation key), which reads a port's report as it reads any: nothing to port. Should the port take the option, the block above is the shape to write, and its schema the one to declare.
- **The engine's `origin` and `cause` (.NET 5.20.0, 2026-10-28, `CALL_OPERATION_AND_ORIGIN_PLAN.md` R3, #192).** No divergence in output: .NET's reports are unchanged, and the release is the .NET tool's own. `kronikol query interactions --group-by` gains `origin` (the caller's role in the party table: `test`, `subject`, `other`) and `cause` (`test`, `request`, `background`, `unknown`), and its `--json` rows carry both. Both read a port's report as they read any, with what it records: the port writes no `parties` block, so `origin` reads the roles the .NET resolver infers from the calls; it writes no `attributionSource`, and it logs a call after the calls it made, so the nesting finds nothing either (`FLOW_NESTING_PLAN.md` F16), and every call the test did not make reads `unknown`. Nothing to port; should the port record `attributionSource` on its calls, `cause` reads it.
- **A lone swimlane named by a hash or an id (.NET 5.20.1, 2026-10-28).** Diverges, report output. .NET writes a
  zero-width space (`<U+200B>`) before a swimlane title whose first word holds more than 8 digits
  (`InternalFlowRenderer.SwimlaneTitle`, with the name's 200-character cap counting it): the browser engine spends time on
  a diagram's only swimlane that grows steeply with the digits in the first word of its title, 422 ms for a 57-character
  source ending in a hash and 15 to 21 seconds for a 60-character one ending in a 51-character hash, and the space takes either to a
  few milliseconds. The port writes the title as it is (`InternalFlowRenderer.java:133`), so a port's report pays that
  cost in the browser for each such diagram; its activity diagrams already differ from .NET's (no `wrapWidth`, no caps or
  wrapping), and this belongs with porting those.
- **The service card, `kronikol card` (.NET 5.21.0, 2026-10-28, `SERVICE_CARD_PLAN.md` R1, #191).** Not mirrored: the port has no tool, and the command reads a data file, which Kronikol4J writes only from a standalone run with `kronikol.report.dataFormats=json`; such a card has `run.repository`, `commit`, `branch`, `suite` and `run.report.formatVersion` null even on CI, and causes from nesting alone, and a merged Java run, which writes no data file, has none. Diverges, report output: .NET's component diagram reads an empty dependency category as none, so a delivery from a tracker set to `DependencyCategory = ""` is labelled by its event's method (`Consume (Kafka): Consume (Kafka)`) where it read `: Consume (Kafka)`; the port's `ComponentDiagramGenerator.protocol` (`ComponentDiagramGenerator.java:220`) takes any non-null category, the rule to port. Diverges as before, wider: .NET's merge sweep skips `service.json` and the copy a failed write leaves (`History.run2.json`, `ctrf-report2.json`) as it skips the other files a run writes beside its report; the port's `MergeCommand.collectJsonFiles` (`MergeCommand.java:75-89`) takes every `*.json` under a directory, with no skip list.
- **Every run writes its service card (.NET 5.22.0, 2026-10-28, `SERVICE_CARD_PLAN.md` R2, #191).** Not mirrored: `GenerateServiceCard`, on by default, writes `service.json` beside the report at the run end, the card `kronikol card` writes from the run's JSON data file, and `Run.json` lists it with `serviceCard {file, behaviourHash}` after `serviceId`; `kronikol merge` writes one beside a merged report. The port writes neither `Run.json` nor a card, and its JSON data file is off by default, so a Java run that wants a card runs `kronikol card` on a data file written with `kronikol.report.dataFormats=json`.
- **The BigQuery package asks for the oldest client its suite passes on (.NET 5.22.1, 2026-10-28, `CLIENT_FLOORS_PLAN.md` R1, #205).** Not mirrored: `Kronikol.Extensions.BigQuery` floated Google.Cloud.BigQuery.V2 `3.*`, which NuGet packs as the newest of the day, and now asks for 3.0.0; the port takes each SDK `compileOnly`, so its POMs ask a consumer for no client version. No output changes.
- **A scenario by its test id, and the scenario row made whole (.NET 5.23.0, 2026-10-28, `QUERY_FOR_PROGRAMS_PLAN.md` R1, #184).** Not mirrored: the port has no query engine. `kronikol query` reads a Java run's report and takes its JUnit unique ids whole as `id:<id>`, `/`, `:` and brackets included, which is why the form has no child addresses; every `scenarios --json` row now prints the id, with `calls`, `diagrams`, `sourceFile`, `sourceLine`, `rule`, `isHappyPath` and `featureSourceFile`. Diverges, run output: .NET's `Failures.jsonl` failure lines carry `id` after `address`, and the agent instructions written beside a report list the `id:` form; the port writes neither file.
- **`kronikol query diagram` lists and writes a scenario's or a run's diagrams (.NET 5.24.0, 2026-10-28, `QUERY_FOR_PROGRAMS_PLAN.md` R2, #184).** Not mirrored: the port has no query engine. A Java run's diagrams are read the same way, one per scenario that made calls at the default rendering.
- **`kronikol query --json` refusals carry `error.kind` (.NET 5.25.0, 2026-10-28, `QUERY_FOR_PROGRAMS_PLAN.md` R3, #184).** Not mirrored: the port has no query engine.
- **`summary --json` lists every diagnostic, and `grep --count` says what it did not search (.NET 5.26.0, 2026-10-28, `QUERY_FOR_PROGRAMS_PLAN.md` R4, #183, #182).** Not mirrored: the port has no query engine.
- **Awaited assertions are drawn in Debug as in Release, and a statement's head is not read into its label (.NET 5.26.1, 2026-10-28, `AWAITED_ASSERTION_LABELS_PLAN.md` R1, #212).** Not mirrored, a ledger entry only. .NET's weave left every awaited assertion whose result is used as written in a Debug build, with no note, since the compiler's spill sat where the await's two paths meet, and wove no assertion on an awaited value in either build (`(await x).ShouldBe(y)`); it wraps each from the await's merge point now, and a compound one, `(await act.Should().ThrowAsync<T>()).Which.Message.Should().Be(m)`, is one note drawn ✗ when either part fails. Its formatter read a statement's head into the label, so `var e = await Should.ThrowAsync<T>(…)` read `Await Should.ThrowAsync<T>(…)`; `return`, `await`, a declaration, an assignment and a trailing `ConfigureAwait` are not read now. A statement it cannot wrap is listed at high importance. The port has no compile-time weave and no await: its AssertJ agent (`Tier2Recorder`) records each comparison as it returns or throws, so no build loses a note there. It writes the call site's source line as written (`SourceExpression.readLine`), so a head, as in `var list = assertThat(items).hasSize(2);`, stays in the port's label.
- **An un-awaited assertion task is drawn when it ends, and a build that leaves an assertion statement as written warns `KRONIKOL003` (.NET 5.27.0, 2026-10-29, `AWAITED_ASSERTION_LABELS_PLAN.md` R2, #212).** Not mirrored, a ledger entry only. .NET's weave drew an assertion whose task its statement does not await (a helper's `=> Should.ThrowAsync<T>(…)`, a task stored for a later await, a test whose body is the task) as passed when the task was made, before the assertion had run; it hands the task to the new `Track.AssertionTask` (and `AssertionTaskWithValues`), which draws the note when the task ends and hands back a task that ends the same way. A label no longer reads a trailing `.GetAwaiter().GetResult()`, `.Wait(…)` or `.Result`. The build warns `KRONIKOL003` once, naming how many statements it left as written and the first. The port's AssertJ assertions return or throw where they are called, so its agent's note is already the outcome, and it has no build-time weave to warn from; its `Track` gains no counterpart.
- **Six more packages ask for measured client floors, and two tracking faults the real clients found are fixed (.NET 5.27.1, 2026-10-29, `CLIENT_FLOORS_PLAN.md` R2a, #97).** Not mirrored: Kafka, Grpc, CloudStorage, Bigtable, PubSub and Spanner ask for the oldest client their suites pass on, and MySqlConnector moves past GHSA-473q-m89c-ghf8, both NuGet packaging, where the port takes each SDK `compileOnly`; `TrackingSubscriberClient` overrides the `StopAsync(ShutdownOptions, CancellationToken)` Pub/Sub 3.35.0 added, a .NET wrapper the port has no counterpart of. Converges, report output: a DML statement through .NET's Spanner gRPC interceptor or server observer is drawn as `INSERT INTO <table>`, `UPDATE <table>` or `DELETE FROM <table>`, where it was `SELECT FROM <table>`; the port tracks Spanner through its JDBC wrapper, whose shared SQL classifier already names a statement for what it does.
- **A click on the Search tab's sidebar keeps what the deep search found (.NET 5.27.2, 2026-10-29, the owner's report: the sidebar flickered on a click on a Dependencies row).** Not mirrored: the port's page stays at 3.0.43's, which has no search. Byte parity breaks on every page: the search index script reads a query's words apart from the `tag:` and `status:` that narrow the whole of it, which the page tests, answers words it has read already at once with what its read found or has found so far, where every run read the query again, and says the words its read is of (`_kronDeepWords`); the search function hands the filter field's query to the deep search before it shows and hides the scenarios; and the Search tab keeps a result's deep lines while those words stay, and puts its sidebar, its list of results and its page buttons in place only where they changed, carrying an open tip and the focus over where they did, and builds the phone's type switcher once.
- **The five Azure packages ask for measured client floors, and .NET's Service Bus, Event Hubs and Pub/Sub wrappers stop leaving calls to an empty base (.NET 5.27.3, 2026-10-29, `CLIENT_FLOORS_PLAN.md` R2b, #97).** Not mirrored: BlobStorage, StorageQueues, EventHubs, CosmosDB and ServiceBus ask for the oldest client their suites pass on, past every known advisory, NuGet packaging where the port takes each SDK `compileOnly`; and .NET's tracking clients derive from the SDK clients, so a member one did not override ran against the empty client built through the constructor for mocking (Service Bus's processors, rule manager and dead-letters, Event Hubs' names, identifier, closed state and read from the earliest event, a Pub/Sub subscriber started with a handler), where the port's wrappers hold the SDK clients and derive from nothing. Converges, report output: a .NET Event Hubs read that its caller leaves early, or that fails, is drawn with its response, the failure's message when it fails, as the port's `receiveFromPartition`, a call that returns its events at once, always was. Diverges, report output: a .NET Event Hubs read from one partition shows at `Raw` how many events it read (`Events: 3`), where the port's `receiveFromPartition` response has no content; and .NET draws a Service Bus batch send (`SendMessagesAsync(ServiceBusMessageBatch)`) and every dead-letter, which the port's wrappers do not offer.
- **An awaited assertion's values are read in Release as in Debug, and two weave defects are fixed (.NET 5.27.4, 2026-10-29, `AWAITED_ASSERTION_VALUES_PLAN.md`, #211).** Not mirrored, a ledger entry only. .NET's weave read an awaited assertion's values after the await through locals of the compiled `MoveNext`, which an optimized build has zeroed once the await suspends, so in a Release build a closure there threw a `NullReferenceException` of the weave's own, recorded as the assertion's failure, and a plain local drew `'null'` or zero. It now carries each such local across the await in a field of the state machine, and builds the values in a protected region of their own. It also read a lambda's captured local off the test class in the Release of every framework but xUnit v2 (another object's memory, which a `long` field turned into an access violation), read a static method's first parameter as `this`, and named the fields of a generic state machine on its open type. The port has no compile-time weave and no await: its AssertJ agent (`Tier2Recorder`) records each comparison where it returns or throws, so it reads no value after an await, and no report output changes.
- **The last ten floating references ask for measured client floors, and .NET's `ReplaceWithTracked` keeps a service's keyed registrations (.NET 5.27.5, 2026-10-29, `CLIENT_FLOORS_PLAN.md` R2c, #97).** Not mirrored: Sqlite, Redis, Oracle, OpenTelemetry, MediatR, DispatchProxy, Kafka.BuildInterception, EfCore.Relational and TcpTap ask for the oldest client their suites pass on, past every known advisory, and Oracle for a `System.Security.Cryptography.Pkcs` past two advisories its client brings, NuGet packaging where the port takes each library `compileOnly`; and .NET's `ReplaceWithTracked` removed a service's keyed registrations with its unkeyed ones, keyed services being a Microsoft.Extensions.DependencyInjection feature the port has no counterpart for. Report output: unchanged.
- **BigQuery and Cloud Storage calls are named whatever base URI the client was built with, and the methods their classifiers misread on Google's endpoint are named (.NET 5.27.6, 2026-10-29, `EMULATOR_URL_SHAPES_PLAN.md` R1, #125).** Not mirrored: the port's `BigQueryOperationClassifier` and `CloudStorageOperationClassifier` (`kronikol4j-gcp`) keep the patterns .NET had, anchored on `/bigquery/v2/projects/` and `/storage/v1/b/`, so a client pointed at an emulator's root or a gateway is drawn `Other` there; how the Java SDKs shape these URLs was not measured (the plan's F18). .NET's `Summarised` now draws a call it cannot name as `Other` with its API path, where it dropped it, and a send that throws is answered with the exception's type; the port's handlers are as they were. .NET's history rule moves to 9, with internal marks that bridge it; the port writes no history. The report's rendering is unchanged, so byte parity for the same calls holds.
- **An Oracle call is drawn against the server and the service its data source names (.NET 5.27.7, 2026-10-29, `CLIENT_FLOORS_PLAN.md` F26).** Not mirrored: .NET reads the host, the port and the service out of an ODP.NET data source, an EZConnect string or a connect descriptor, where ODP.NET reports no database, for the Oracle tracker, Dapper and the EF Core interceptor; the port's JDBC recorder takes the database from `Connection.getCatalog()`, which Oracle's driver leaves null, so an Oracle call there still names a database called `unknown`, and a JDBC URL is not an ODP.NET data source. Diverges, report output and history: a .NET Oracle call's address and call line name its service (`oracle://127.0.0.1:21521/FREEPDB1/breakfasts`), and .NET's history rule moves from 9 to 10, each moved call keeping the address rules 6 to 9 recorded.
- **`[HeadIn]` runs on TUnit 1.53.0 and later (.NET 5.27.8, 2026-10-29, `CLIENT_FLOORS_PLAN.md` F30).** Not mirrored, a ledger entry only: `Kronikol.TUnit` is a .NET test framework adapter with no counterpart here. Its `HeadInAttribute` implemented TUnit's `IDataSourceAttribute` itself and failed to load on TUnit.Core 1.53.0 and later, which added a member to the interface; it now derives from TUnit's `AsyncUntypedDataSourceGeneratorAttribute`. No report output changes.
- **Blob Storage and Storage Queues calls against Azurite are named from the container, the blob and the queue after the account, as against Azure (.NET 5.27.9, 2026-10-29, `EMULATOR_URL_SHAPES_PLAN.md` R2, #125).** Not mirrored: the port's `BlobOperationClassifier` and `StorageQueueOperationClassifier` (`kronikol4j-azure`) keep the patterns .NET had, which read Azurite's account as the container and find no queue after it; how the Java SDKs shape Azurite's URLs was not measured. .NET's `Summarised` now draws a call it cannot name as `Other`, where it dropped it, and a send that throws is answered with the exception's type; the port's handlers are as they were. .NET's history rule moves to 11, with internal marks that bridge it; the port writes no history. The report's rendering is unchanged, so byte parity for the same calls holds.
- **The core package and the test framework adapters ask for measured floors, the BDDfy adapter reads the humaniser each BDDfy release titles with, and the LightBDD xUnit runners count a data-driven scenario as its rows (.NET 5.27.10, 2026-10-29, `CLIENT_FLOORS_PLAN.md` R3a, F32 to F34, #97).** Not mirrored: the floors are NuGet packaging of .NET packages (the core's `Microsoft.AspNetCore.Mvc.Testing`, the xUnit, NUnit, MSTest, TUnit, Reqnroll, LightBDD, BDDfy and Playwright adapters, and three DI abstractions), where the port takes each library `compileOnly`, and the BDDfy and LightBDD adapters have no counterpart here. The LightBDD fix changes which .NET runs write the Specifications report: an xUnit v2 suite with a `[MemberData]` or `[ClassData]` scenario, or an xUnit v3 one with `[ClassData]`, now writes it, where a whole run looked partial and wrote none. Report output: unchanged.
- **`Kronikol.Playwright` asks for Microsoft.Playwright 1.12.1, whose driver starts on Linux (.NET 5.27.11, 2026-10-29, `CLIENT_FLOORS_PLAN.md` F37, #97).** Not mirrored: NuGet packaging of a .NET adapter the port has no counterpart of (1.12.0 ships its Linux and macOS driver scripts with CRLF line ends). Report output: unchanged.
- **The SDK client packages ask for measured floors (.NET 5.27.12, 2026-10-29, `CLIENT_FLOORS_PLAN.md` R3b, #97).** Not mirrored: NuGet packaging of the .NET S3, DynamoDB, SNS, SQS, EventBridge, Npgsql, SqlClient, MySqlConnector, Elasticsearch, MassTransit, MediatR and ClickHouse packages, where the port takes each client library `compileOnly`. Report output: unchanged.
- **`Kronikol.PlantUml.Ikvm` carries the PlantUML assembly and asks for IKVM 8.9.0 (.NET 5.27.13, 2026-10-29, `CLIENT_FLOORS_PLAN.md` R3c, F39, F40, #97).** Not mirrored: the port renders PlantUML in the browser and does no server-side rendering, IKVM's included (listed below), so it has no IKVM package. Report output: unchanged.
- **A database call is a call, a merge keeps what the run wrote, and `RequestResponseMetaType` has a rule (.NET 5.27.14, 2026-11-02, `CALLS_AND_EVENTS_PLAN.md` R1, #220).** The rule: `Event` means the call moves a message (it hands one to a broker, reads one from it or delivers one to a consumer, whatever came back), and `Default` is everything else. .NET's Spanner tracker, and its hand-called BigQuery and Bigtable trackers, log `Default` where they logged `Event`, so a query's note is on the plain note, `--group-by kind` reads `Default` and OTLP exports `CLIENT`. Report output moves for those, so this is a divergence until mirrored. To mirror: `BigtableInteractionRecorder.java:63` copied `EVENT` from the .NET tracker, the same defect; and the schema's text for `metaType` and `method` changed, so `ReportDataSchema.java` and its copy of .NET's schema need a re-capture (`ReportDataSchemaTest.java:19` compares the port's two copies, so nothing goes red in either repository). Not mirrored: .NET's `MergeableReportReader.ReadMethod` and `MethodText`, since the port's merge reads its own fragment format and a .NET merge refuses a Java report. Named here for the first time, from the same plan's F13: the port's writer upper-cases the whole method slot (`GET (HIT)`, `ReportDataSerializer.java:868`), .NET's behaviour before 3.6.0, and its hand-called `AwsTracking` logs SNS and SQS sends as `EVENT` (`AwsTracking.java:93,106`), where its `AwsExecutionInterceptor` logs `DEFAULT`, as .NET's handlers do until the plan's R2.
- **OTLP span kinds follow OpenTelemetry's tables, and `MessageTracker` keeps one trace per call (.NET 5.28.0, 2026-11-02, `CALLS_AND_EVENTS_PLAN.md` R3, #220).** Not mirrored: span kinds, the `messaging.*` attributes, `db.system.name` and the tap's reading of a messaging span as `Event`, as the port has no OTLP code and no tap. To mirror: a `MessageTracker` call with no inbound trace id takes its pair's own id on both records, where .NET took a new id for each, as `MessageTracker.java:199` still does. That moves `traceId` in a data file for such a call, so it is a divergence until mirrored.
- **Every messaging tracker follows the rule (.NET 5.28.1, 2026-11-02, `CALLS_AND_EVENTS_PLAN.md` R2, #220).** `Event` means the call moves a message, and a response carries its request's kind. .NET's SQS, SNS, EventBridge and Storage Queues log a publish or a receive as `Event`; Pub/Sub, Event Hubs and Kafka log settling and management as `Default`, and MassTransit its fault records; `Other` is `Default` on every package. Report output moves for those, so this is a divergence until mirrored. To mirror: `AwsExecutionInterceptor.java:95-96` logs an SNS or SQS send as `DEFAULT`, as .NET's handlers did, so this opens a difference on the automatic route, and it should pass `EVENT` for `SendMessage`, `SendMessageBatch`, `ReceiveMessage`, `Publish` and `PublishBatch` (the hand-called `AwsTracking` already does); `PubSubInteractionRecorder.java:60` and `EventHubsInteractionRecorder.java:63` log `EVENT` for every operation, and should read it. Not mirrored: .NET's warm-up rule, `IsBrokersMove`, as the port has no warm-up.
- **A relative address costs a run nothing, and a merge reads what the run wrote (.NET 5.28.2, 2026-11-03, `CALLS_AND_EVENTS_PLAN.md` R4).** .NET's `kronikol merge <folder>` leaves `attachments/` alone, a shard's history fragment says a run is partial only where its host said so, a path ending in `%20` reads as the run recorded it, and a report's own rows that look alike stay two. Report output moves for a record with a relative address, which draws a diagram where .NET's threw, and in a merge, for those rows and that path. To mirror: `MergeCommand.java:79-84` sweeps every `*.json` under a folder with no reserved folder at all, so a shard or a report's stray file under `attachments/`, `runs/` or `baseline/` is merged; an object with no matching keys reads as an empty fragment (`FragmentJson.java:21-23`), and only a top-level array stops the merge, with a `ClassCastException`. Not mirrored: the relative address, as `java.net.URI` answers `getRawPath()` on one, so the port never threw, though `PlantUmlCreator.java:403-410` draws `orders#top` as `orders` and `?x=1` as `/?x=1`; the partial shard, as the port has no history fragment; the rows, as its merge keys on the test id; the path, untested on the port; and the `ProxyTap` `400` on Windows and the test suite's port blocks, as the port has no tap and its own test ports are its own.
- **An assertion whose result a condition uses takes the way the condition says (.NET 5.28.3, 2026-11-04, `STEP_METHOD_SHAPES_PLAN.md` F27, F29, F30, Q9).** Not mirrored, a ledger entry only. .NET's build-time weave wraps a statement that holds an assertion, and it sent every branch out of that statement to the statement's end, so `if (s.ShouldNotBeNull().Length > 5)` in Release, and any awaited assertion in a condition in every build, ran the then-part whatever the length. A `switch` on an assertion's result and an assertion in an exception filter threw `InvalidProgramException`. All three are now left as the compiler wrote them, with `KRONIKOL003`, and draw no note. Report output moves for those statements alone, and golden pins do not. The port's agent puts its advice on AssertJ's `AbstractAssert` methods (`KronikolAssertionAgent.java:73`) and leaves the caller's code alone, so it has no branch to send anywhere and no statement to leave as written.
- **A step's calls keep their step whatever its bar does to the label (.NET 5.28.4, 2026-11-04, `CALLS_UNDER_THEIR_STEP_PLAN.md` R2, #128).** .NET's walk now also reads a bar as what `StepBarPlantUml.Build` draws for the step, leaves out of the walk the rows a tests file draws no bar for, gives a response its request's step, and keeps two rows that read alike apart when it nests their sub-steps. Report output moves for each. To mirror: `InteractionAttribution.java` has the same walk and the same text check, so a label the bar wraps or escapes reads no step there, and its comment carries the same false claim, that the check catches a record a background thread enqueues late; it cannot, as that changes no bar.
- **A step's mismatch reaches the report (.NET 5.28.5, 2026-11-05, `CALLS_UNDER_THEIR_STEP_PLAN.md` R5, #129).** .NET now reads the attribution before it copies a run's diagnostics, so a `StepAttributionMismatch` reaches the data file, `run.degraded`, `query`'s banner and the labs page, and its message says the calls up to the next matching marker carry no `stepPath`. Report output moves for a run with such a bar: it gains the entry. To mirror: check whether `InteractionAttribution.java` records a mismatch before the port copies its diagnostics, and word its message the same.
- **A Background is what the feature file wrote, and each scenario keeps its own steps (.NET 5.28.6, 2026-11-05, `BACKGROUND_AS_WRITTEN_PLAN.md` R1, #222).** .NET's Reqnroll adapter reads the Gherkin document and no longer guesses; a step run by a step is a sub-step; it has no Java counterpart, as the port has no Reqnroll adapter. What the port shares, and now differs in:
  - `BackgroundStepsDetector.java:62` hands every scenario `members.get(0)`'s steps, where .NET's gives each its own. Its `detectAndExtract` has no production caller, only its own test and `GoldenHtmlParityTest.java:414`, though the audit above says it runs (.NET's plan F15), so nothing a Java report shows moves.
  - `DotNetHtmlReportRenderer.java:1641` renders the separate Background Steps section: .NET's now adds `open` and `data-holds-failure` when `BackgroundStepsOpen` is unset and the section holds a failed step, and false keeps it closed.
  - `HasAnyFailed` reads the step as well as its sub-steps, so a failed step whose sub-steps passed starts open, with them drawn.
  - The stylesheet (Java copies it): `.scenario-steps > .step-background` and `.step-collapsible.step-background` have `margin-left: 9px; padding-left: 13px; border-left: 3px solid var(--kron-hairline)`, where the margin alone was 25px.
  - The row and search scripts (Java copies them): `report-select-row-function.js` keeps what the reader left per outline, by a `<details>`' kind, and a row the search chose keeps only what the reader changed there; `report-search-function.js` opens the row shown's sections once per search and closes none; and `clear_all_filters` in `report-export-function.js` ends that search, as does `apply_url_hash` in `report-url-hash-function.js` for an address with another search or none.
  - `AttachmentPlacement.ForEachList` visits a scenario or a step once, and .NET's ingest-lane attachment crash on a shared step is gone. Report output moves, so the golden pins in `GoldenHtmlParityTest` differ by these lines.
- **A `[Step]` method can return anything, and what the weave cannot bracket is left as written, with a warning (.NET 5.29.0, 2026-11-05, `STEP_METHOD_SHAPES_PLAN.md`, #226).** Not mirrored, a ledger entry only. .NET's build-time step weaver held one wrapper for `void` and one for a task, so a method that returned a value or a `ValueTask` threw `InvalidProgramException` at its first call, a `ref` parameter killed the test process, and a `Task` method that threw before it had a task left its step open. It now classifies each method once and brackets every shape with one wrapper. An iterator, an `async void` and any other awaitable run without a step, with `KRONIKOL004`, and a `SkipIf` it cannot use warns `KRONIKOL005`. `WeaveResult.UnwovenSteps`, `WeaveResult.StepsWithNoBody`, `UnwovenStep` and each weave task's `PdbFile` are new, and a project with no PDB of its own is woven. Report output moves only where a step now appears, or a parameter reads as its type, and golden pins do not. The port's agent has one exit advice that hands back any value, defers a `CompletableFuture` and catches its own failures (`StepAgentRecorder.java:37-51`), so it never had this split, and it has no build step to warn from.
- **A scenario a suite's hook stopped the adapter from collecting stays in the report (.NET 5.29.1, 2026-11-05, `BACKGROUND_AS_WRITTEN_PLAN.md` R4, #236).** In the Reqnroll adapter, which the port does not have, so nothing to port.
- **What the assertion weaver reads for a note no longer breaks the statement it reads, and a lazy argument is not run for its items (.NET 5.29.2, 2026-11-05, `STEP_METHOD_SHAPES_PLAN.md` F31).** Not mirrored, a ledger entry only. .NET's build-time weaver captured a `ref` local, a pointer, a span, a tuple's item in a state machine, a generic field and another object's field in ways that threw or ended the process, and it now shows those as written. The port's agent has no statement-level capture of that kind, so it never had the crash. `Track.FormatValue` and `ClosureValueResolver.FormatValue` return no value for a sequence with no count of its own, so a label shows such an argument's code where it showed its items. Golden pins do not move, as no fixture has one. Worth porting if the port's note ever formats an `Iterable` that is not a `Collection`.
- **A keyword under a step with a keyword is a label, `And` and `But` continue the step before, and LightBDD's calls carry a phase (.NET 5.30.3, 2026-11-05, `STEP_PHASE_PLAN.md` R1, #224, #195).** .NET's `StepCollector` decides a test's phase from the outermost step open in a flow that says anything about phases, keeps that decision on the test's step state, and has each flow go on holding what it reads, with `TestPhaseContext` unchanged. Not mirrored: `StepCollector.java:87-90` writes the phase from a step's keyword at any depth, as .NET's did, with no flow to contain it, so a nested `[GivenStep]`'s Setup lasts until the next keyword; the port's Cucumber adapter already reads And and But as the step before (`GherkinPhase.java`). To mirror: a stack entry that says a phase, and a step under one moves nothing. Report output: a call's `phase`, and what a per-phase option does with it, on those shapes.
- **The Setup/Action boundary is drawn at the step (.NET 5.31.0, 2026-11-05, `STEP_PHASE_PLAN.md` R2).** .NET's `StepCollector` logs the action-start marker the first time a test's steps go from Setup to Action, after the step's bar, so a suite of step attributes, a Given with no HTTP call, and the later tests on a shared handler have a Setup partition, and the handler's fields are gone. An explicit `StartAction()` overrides a step's boundary while that step is open, and a marker that replaces another carries `DefaultTrackingDiagramOverride.ReplacesBoundary` in its `plantUml` field: a test's last such marker is the boundary, else its first. Report output moves on those shapes, so this is a divergence until mirrored: no golden fixture holds it, as `parity-harness` starts no steps. To mirror: the same in `StepCollector.java`, that choice of marker in `PlantUmlCreator`, and the marker held out of the collapser with `SeparateSetup` off. Amended by .NET 5.38.3, below.
- **What a BDDfy scenario reads (.NET 5.31.1, 2026-11-05, `STEP_PHASE_PLAN.md`'s BDDfy patch, closes #122).** A test that runs more than one story or example row reads the result xUnit gave it, an async step's time is its task's and a scenario's is its steps', a later story's calls stay on their test, `Assert.Skip` in a step reads Skipped with its reason, a step named by BDDfy's attributes reads its keyword, and a bar draws a fluent And or But once. Nothing to port, as the port has no BDDfy adapter.
- **The tracking handler follows a call past a handler that hands it on (.NET 5.31.2, 2026-11-07, `WHAT_ANSWERS_PLAN.md` R1, #219).** Not mirrored: .NET's `TestTrackingMessageHandler` follows a handler that holds another handler, an `HttpMessageInvoker` or an `HttpClient`, and reads from every end both its `testDouble` mark and whether the transport writes the `traceparent`; a delegating handler with no inner handler is an end that answers the call. The port writes no `testDouble`, and its OkHttp interceptor writes a `traceparent` by its `injectTraceparent` option, not from its chain (`KronikolOkHttpInterceptor.java:89`). A .NET suite with such a handler gains or loses marks the port never had, and a forwarded socket call's response names the transport's span in .NET alone.
- **The tracking handler's `TestDouble` option says what answers its calls (.NET 5.32.0, 2026-11-07, `WHAT_ANSWERS_PLAN.md` R2, closes #219).** Not mirrored: the port writes no `testDouble`, so its OkHttp interceptor has no such option. A .NET suite that sets it marks calls the port, tracking the same calls, leaves unmarked.
- **A primary constructor's parameter in an assertion's lambda is read off the instance, and no value is read off an object that does not hold it (.NET 5.32.1, 2026-11-07, `CAPTURED_FIELD_VALUES_PLAN.md`, closes #213).** Not mirrored, a ledger entry only. .NET's build-time weaver read a field that an assertion's lambda uses off `ldarg.0`, which in an async method's state machine or in a closure's method is another object, so a primary constructor's parameter read null or a wrong object, or ended the test process; it now reads it through `<>4__this`, and leaves out any value whose field is not on the object it would be read off. The port's AssertJ agent (`Tier2Recorder`) records each comparison's own values where it returns or throws, so it reads no field off another object. Report output moves only in labels that now show a value where they showed a name: an awaited statement's or an expression tree's primary-constructor parameter, and a closure's own field in an expression tree. Golden pins do not move, as no fixture has one.
- **HttpClient's spans keep their source in internal flow, a span made without a source is named from its operation, and a well-known name covers its namespace (.NET 5.32.2, 2026-11-07, `INTERNAL_FLOW_SOURCES_PLAN.md` R1 and R2, #138).** Nothing to port. .NET's span listener left `System.Net.Http` unheard, so HttpClient made its span with `new Activity(...)`, which belongs to no source, and the report drew it in an "Unknown" lane; the listener now hears it under a parent only, leaves out the runtime's `Experimental.System.Net.*` sources, and names a span made without a source from its operation (`System.Net.Http.HttpRequestOut` is `System.Net.Http`'s). `AutoInstrumentation`'s names now cover the sources in their namespace (`Azure.Cosmos.Operation` under `Azure.Cosmos`). The port captures through `KronikolSpanProcessor`, so every span carries its instrumentation scope and none is made without one; its well-known list is its own and already takes every `io.opentelemetry.` scope by prefix; its `InternalFlowSpan` keeps "Unknown" for a span with no scope, as .NET does for an ingested span with none. Report bytes move only for .NET in-process spans: swimlane names, and the flows `AutoInstrumentation` now keeps.
- **A run that declares its parties draws each test's parties first, then the parties under test, then the rest (.NET 5.33.0, 2026-11-07, `PARTICIPANT_ORDER_PLAN.md` R1, #228).** Not mirrored: .NET resolves the parties before it draws, and in a run that declares something (`ServiceId`, `Parties` or a parties file) each sequence diagram declares the caller no service calls, any other party held as the test, the parties under test, then everyone else in the order of the first call. The port has no parties (it mirrors #190's R0 alone), so no port run is laid out by roles, and a run that declares nothing draws as before in both: the two agree on every run the port can produce. .NET's report also draws its own diagrams now rather than take a set an earlier fetch cached with other options. Report output: unchanged for every run the port can produce.
- **A gRPC call is one step in internal flow, named for its method, and three source-name inputs nothing read are obsolete (.NET 5.34.0, 2026-11-07, `INTERNAL_FLOW_SOURCES_PLAN.md` R3 and R4, closes #138).** Not mirrored. .NET names a step from its span's display name when one was set, else `grpc.method`, else `rpc.service` and `rpc.method`, else its operation; the port's `InternalFlowSpan` labels a node with its display name, else its operation. .NET folds a transport span that is the only one of its source under the span it carries (`Grpc.Net.Client` under `Kronikol.Grpc`, `System.Net.Http` under `Grpc.Net.Client`) in every view, and moves its children up; the port's `InternalFlowRenderer` draws every span. The port's pair would be its `Kronikol.Grpc` scope over the agent's `io.opentelemetry.grpc-1.6` client span: measure what a Java call records before mirroring. R4: `HttpTrackingConfig.internalFlowActivitySources` mirrors the .NET handler option, which is obsolete because no listener ever read it, so the Tier-4 note above that the InternalFlow listener consumes it no longer holds; deprecate the port's option to match. Report bytes move for .NET reports with gRPC calls: fewer steps in the activity diagram, the call tree and the flame chart, and a host's request step named for the method it served.
- **A test with no caller that nobody calls draws one actor, and a declaring run never draws the service under test as the test (.NET 5.34.1, 2026-11-07, `PARTICIPANT_ORDER_PLAN.md` R2, F2 and F7, #228).** F7 is mirrored: `appendParticipants` set `actorDefined` only for the pure caller, so a test where every caller is also called drew each caller without a category as an `actor`; it now sets it where the loop draws its actor, as .NET does, pinned by `PlantUmlParityTest.oneActorWithNoPureCaller` (red before the fix). F2 is not mirrored: it reads the run's parties, which the port does not have. Report output: unchanged for every run with a pure caller.
- **A control that draws diagrams again keeps the reader's place, and a zoomed diagram's zoom put back after its redraw scrolls nothing (.NET 5.34.2, 2026-11-07, `TOGGLE_JUMP_PLAN.md`, #227).** Not mirrored: the page only, and the port's page (3.0.43's) leaves a redraw to the browser's scroll anchoring too. What the page changes: `context-menu-script.js` adds `window.kronikol_readingPlace` (`take`, `check`, `keep`, `start`, `end`, `held`), which reads the drawn text nearest the middle of the window below the bar when a control is used (told apart from other drawings of its words by the nearest text the diagram draws once on each side of it), and puts it back after every picture a redraw writes; it lets go when the window was scrolled and the place moved off its line, on a wheel that scrolls the window or zooms, and on a finger that moves. The zoom code's own place keeping (`keepPlace`), the pan and a note fold's `keepPlace` scroll with `behavior: 'instant'`, whatever `scroll-behavior` a report's CustomCss sets; `_zoomState.of` reads a zoomed box's width before the swap and `give` sizes the new whole picture at its level as it is written, and `_sizeHiddenParts` takes that width for parts. `collapsible-notes-script.js` takes the place in `renderWithPending` and in the scenario controls' `showFromControl` (never in `show`, which the search calls), checks and keeps it at the three swaps, and brackets each queue and each note-width pass with `start` and `end`; `report-components-script.js` does the same for the Components tab's controls and swap. No data file changes; byte parity breaks on the page's scripts.
- **Every tracked call that throws ends with one answer that says it failed and why, and every reader reads a failed answer one way (.NET 5.34.3, 2026-11-07, `FAILED_CALLS_PLAN.md` R1 and R2, closes #232).** Report output changes: a call that threw is answered with `statusText` `!` and the exception's type and its message chain in `error`, where many .NET trackers left a bare request; the made-up `500`s of `TrackingProxy`, of gRPC with no gRPC status and of MongoDB's client-side failures are `!` and the type too; Pub/Sub, Event Hubs and Service Bus failures gain that status; every failed answer carries `error` (the SQL family's and Spanner's `Error`, gRPC's, MassTransit's `Fault` call, the OTLP tap's `ERROR` spans); a SQL reader that fails partway answers `Error`; a TcpTap command whose connection closed before its reply is answered `!IOException`; `Failures.md` says `no answer` for a request nobody answered; the component diagram's `% errors` counts every failed answer; the OTLP export's message is the reason; history moves to rule 12, bridged by `RecordedBefore12` (a fragment's raw calls gain `absent11`, `unanswered11` and `status11`). Not mirrored: Java has no `error` field and no `FailedSend`, and its HTTP trackers log both halves only after a response, so a thrown Java call leaves nothing at all (`TrackingHttpClient.java:75-88`); the 3.18.0 entry above is corrected to say so. A Java reader of a .NET report needs to accept `!` statuses, `error` and rule 12's fragment fields.
- **BDDfy's own page links each diagram to its scenario in the report (.NET 5.34.4, 2026-11-07, `PARTICIPANT_ORDER_PLAN.md` R4, F6, #241).** Not mirrored: the BDDfy adapter has no counterpart here. Under the default renderer `BDDfy.html` wrote each diagram into an `<img src="">`, so the page showed none; it now links each scenario to `Reports/TestRunReport.html#sid-…`, draws inline SVG markup as it is, and addresses a file the local renderer wrote from the page's folder. The report keeps its file's path and each test's anchor in memory for a page written after it (`ReportLinks`) and writes nothing new. Report output: unchanged.
- **A failed answer's reason is drawn in the note on its return, and `kronikol query` and the search read a note's text as the page's copies do (.NET 5.35.0, 2026-11-07, `FAILED_CALLS_PLAN.md` R3, #232).** Not mirrored: Java writes no `error` and answers no call that threw (the 5.34.3 entry), so it has no reason to draw. Byte parity breaks on every diagram of a failed answer with an `error`: the note on its return opens its payload with the reason, each line wrapped in `<color:firebrick>`, and a body in the reason's own words (the SQL family's message, the OTLP tap's status message) is not drawn again; the theme tokens gain `--dg-fail-ink`, and `inline-svg-styles.css` a rule that paints `#B22222` text from it. The search index's normaliser gains rule 1a, which joins a run cut under emphasis (each piece wrapped whole, a piece's marker inside its closing tags), pinned by four new vectors in `search-index-vectors.json`, the spec a port's index would follow; the port has neither a search index nor the query tool, so neither applies. The data files are unchanged.
- **`kronikol merge` reads a shard one scenario at a time, and the plain data files are written as streams (.NET 5.35.1, 2026-12-07, `LARGE_SHARDS_MERGE_PLAN.md` R1, #244).** No output change: a merged report's HTML, data file, `Failures.md` and `service.json` are byte for byte 5.35.0's, and so is a run's data file with `CompressTestRunReport = false`, so byte parity holds. .NET read each shard whole into one string, so a shard of more than 1,073,741,791 characters of JSON stopped the merge with `Out of memory.`; it now walks the JSON with a `Utf8JsonReader` and names the phase and the shard when it runs out of memory (exit 1). Not mirrored: the port's `kronikol4j merge` reads its own fragments whole too (`Files.readString` in `MergeCommand.java`), so a fragment past what one Java string holds would stop it the same way; no fragment of that size is known here.
- **A page's internal-flow map too large for one JSON value travels in the diagram sources' pieces (.NET 5.35.2, 2026-12-07, `LARGE_SHARDS_MERGE_PLAN.md` R2).** .NET's compressed page wrote the map back into its segment element as one JSON string, which System.Text.Json refuses past 166,666,666 characters; a map over 16.8 MB of UTF-8 is now one more piece of the diagram sources, its `z` a token the loader reads, and Export Filtered HTML copies that piece (`report-export-function.js`, so every compressed page's bytes change). Not mirrored: the port writes no compressed page (the .NET 5.6.0 entry), and its page stays at 3.x. When it writes one, it takes the token rule and the export's lines with it.

---
- **A step has an identity, and a step method outside a framework step is a row of its own (.NET 5.29.3, 2026-11-05, `STEP_IDENTITY_PLAN.md` R1, #223).** Mostly nothing to port: the port has no Reqnroll, BDDfy or LightBDD lane, so it has no frames, and in a plain lane a record's stamp reads what the walk reads. What it leaves as a divergence, where `InteractionAttribution.java` and `StepCollector.java` keep the walk over the bars: in .NET a call made inside a step whose steps were collected names that step, so with the bars hidden it keeps its step there and reads no step here, and a bar the walk's text check refuses costs it nothing there and its step here (the 5.28.4 entry above has the rest of that check). Report output changes for these shapes only, and addresses are as they were. The schema's keys are as they were, and its `stepPath` description gains "in a step the report does not list".
- **Steps that overlap (.NET 5.29.4, 2026-11-05, `CALLS_UNDER_THEIR_STEP_PLAN.md` R1, #225).** .NET's `StepCollector` has replaced its stack of open steps with a flow of execution (`AsyncLocal`): each flow knows its own step, a step's place among its siblings is kept from its start, and a step still open when the report is drawn is listed with no result. A call's stamp reads its own flow's step, and a service's onward call reads the step of the call it ran inside, by trace. `StepCollector.java` holds the same stack. Report output moves where steps overlap: rows, bars and each call's `stepPath`. To mirror: a `ThreadLocal` is not the same, as Java's async work does not carry one, so the port needs its own answer for what a flow is.
- **A call reads its sub-step (.NET 5.30.0, 2026-11-05, `CALLS_UNDER_THEIR_STEP_PLAN.md` R3, closes #225).** .NET's `stepPath` can read `0.1`, the deepest step a call's flow was in, and `steps`, `failures`, `Failures.md` and `--group-by step` read it. The port's calls stay at the top level (Q7): its stack has no flow to read, so a dotted path needs the port's own answer to what a flow is (#3 there). Report output moves for any call made in a sub-step.
- **A Reqnroll scenario lists the steps it did not run (.NET 5.30.1, 2026-11-05, `STEP_IDENTITY_PLAN.md` R2).** Nothing to port: the port has no Reqnroll lane and no `query` command. In .NET such a row reads `SkippedAfterFailure` or `Skipped`, with no bar, and `kronikol query steps` marks it `-`.
- **A tracked call in a LightBDD scenario decorator no longer fails the test, and a scenario's last call stays in it (.NET 5.30.2, 2026-11-05, `STEP_IDENTITY_PLAN.md` R3).** Nothing to port: the port has no LightBDD lane, and `HttpTrackingConfig` and `MessageTrackerOptions` hold `currentStepTypeFetcher` without asking it.
- **A recorded address is read as the run recorded it, and a line shows the space it ends in (.NET 5.35.4, 2026-12-28, `RECORDED_ADDRESS_PLAN.md` R1, #233).** Not mirrored. .NET keeps a call's address as `Uri.ToString()`'s unescaped text, whose end space its own parser trims, so `kronikol query`, `Failures.md` and `kronikol ingest` read `/search/foo%20` as `/search/foo`. The port stores the address as it was sent (`ReportDataSerializer.java:295` writes `uri().toString()`, which java.net.URI keeps escaped), so it has nothing to repair, and .NET reads its files right either way. Report output moves in .NET for such an address in the background calls table and the warm-up tooltip, which print the space as `%20`, so byte parity breaks there and nowhere else. The report's schema drops `"format": "uri"` and describes the unescaped text; the port's `ReportDataSchema.java:72` keeps the format, which is true of what it writes, so the two schemas differ on purpose and `ReportDataSchemaTest`'s copy of .NET's needs a re-capture with that difference named. The release's changes to `kronikol ingest` (the space kept, a relative address read alike on every system, a null member read as an empty text) have no counterpart, as the port has no ingest.
- **Two bodies that share a `b:` address are two bodies to `kronikol query` (.NET 5.35.5, 2026-12-28, `BODY_ADDRESS_PLAN.md`, closes #239).** Nothing to port: the port has no `query` command, writes no instructions beside a run, and compresses no payload one by one. No report output changes, so byte parity holds; only the .NET JSON schema's text for `$h` says one thing more. The fix is in the reader, so a report the port wrote is read rightly too. A port of the query would take the rule with it: a body is its whole SHA-1, and its address the first 8 digits of that, or 16 for bodies that share those 8.
- **What a `HybridCache` fetch calls is recorded as its caller's (.NET 5.36.1, 2026-12-28, `HYBRIDCACHE_IDENTITY_PLAN.md` R1, #214).** Not mirrored: the defect is .NET's own. Microsoft's default `HybridCache`, given a token that can be cancelled, runs a fetch on a work item without its caller's `ExecutionContext`, by which .NET Kronikol knows whose call it sees, so the factory's calls, the distributed cache's write and the next host's calls had no scenario. The setup calls now wrap that one cache and give a fetch its caller's flow. No format changes: a report gains calls it lacked. Java has no such cache in its adapters, but the same class of loss is there wherever a library runs a caller's code on a thread of its own (a `CompletableFuture` on the common pool, a Caffeine loader's executor), as its identity is a `ThreadLocal`; nothing was measured on the Java side for this entry. The same release names a call's test on NUnit by the test and not by its fixture (`CurrentTestInfo.Fetcher`), which has no counterpart here.
- **An address is folded and exported in one form (.NET 5.36.2, 2026-12-28, `RECORDED_ADDRESS_PLAN.md` R2).** Not mirrored: the port has neither `kronikol ingest --merge-duplicates`, which compared a wire tap's unescaped address with a span's escaped one and drew the call twice, nor an OpenTelemetry export, whose `url.full` .NET now writes escaped, as RFC 3986 asks. Report output moves only for an ingest with `--merge-duplicates`.
- **The read of the distributed cache behind a `HybridCache` is recorded as its caller's (.NET 5.36.3, 2026-12-28, `HYBRIDCACHE_IDENTITY_PLAN.md` R2, #214).** Not mirrored, as the 5.36.1 entry. No format changes: a report gains the reads it lacked.
- **A report's data file says which run it is (.NET 5.36.5, 2026-12-28, `RUN_IDENTITY_PLAN.md`, closes #230).** Every data file .NET writes has one new root key after `environment`: `runIds`, the ids its run is recorded under in the history ledger, one for a run and several for a merge of several runs (`RunIds` of `RunId` elements in the XML, `RunIds:` in the YAML), and both schemas declare it. Not mirrored: the port keeps no history, so its runs have no such id. Byte parity breaks on every data file by that key, 40 to 60 bytes, and holds for everything else in a run's report. .NET reads a file without the key as it reads its own older ones, so its tools read the port's data files as before. The rest of the release is in what .NET does with a ledger (`history gate`, `history import`, `merge --history`, `query history`), which the port has none of. `kronikol4j merge` reads the port's own fragments, whose durations are whole milliseconds, so the tick a .NET merge used to cut off a duration was never lost there.
- **An ingested call names the sub-step it was made in, at any depth (.NET 5.37.0, 2026-12-28, `INGEST_STEP_TREE_PLAN.md` R1, #240).** Not mirrored: Java has no `ingest`, so it reads no tests file and places no call by a step's times. .NET's `kronikol ingest` now builds each test's step tree from `level` as a depth, gives every row an id and stamps each call with the step whose time window holds it, and the report reads the stamps as it reads an in-process run's (5.28.4, 5.30.0). No in-process report changes, so byte parity holds. A later Java ingest would take the rule from the plan's section 6 and its fixtures from `tests/Kronikol.Tests/TestData/StepWalk/levels` and `known`, each with its answers.
- **A merged CI summary takes its pictures from the PlantUML server the merged runs use (.NET 5.37.1, 2026-12-28, `MERGE_AS_ONE_RUN_PLAN.md` 2.7, #153).** Not mirrored: Java's `merge` writes no CI summary, and a Java run's own asks plantuml.com, as no option names another server (`CiSummaryGenerator` takes one as an argument that no run passes). Whoever adds a CI summary to Java's merge needs this rule with it: the address of a picture holds the diagram's source, so a merge must never fall back on the public server for reports that name another or cannot say. What .NET does: every mergeable file (`GenerateMergeableData`) has a new root key, `reportOptions`, holding `plantUmlServerBaseUrl`, at the default too and without a user name or password; the merge asks the server all its reports name, and where they differ or one has no such key it writes each diagram's source, no picture, and the reason. An empty server names no picture, in a run's summary as well. Byte parity breaks on a mergeable data file by that key; the standard data file is as it was.
- **Back, Forward and a reload leave from where the page stands (.NET 5.37.2, 2026-12-28, `BACK_LANDING_PLAN.md` R1, closes #235).** Not mirrored: the page only, and the port's page (3.0.43's) has no navigation script. `report-navigation-script.js` read the reader's place when they stopped scrolling and at a press, and at a press kept a reading up to a second old while the scroll offset had not changed, though the page can change height above the reader without it. It now reads the page at every press and key, at a click, `input` or `change` when the page has scrolled since, as the browser's own Back or Forward leaves an entry, and as the page goes, on `beforeunload` beside `pagehide`, the only write Chromium and Firefox keep over a reload. It reads nothing under a layer (the layer's entry takes the place it was opened at), in a frame with no boxes, or while a saved place is still being put back. A point between two features goes by the feature below, and a rule is addressed by its first scenario and a step up, as a feature is. For the port's next copy of the page. No output changes but the embedded script.
- **`kronikol merge <folder>` reads the files that are reports, and refuses a Java merge fragment (.NET 5.37.3, 2026-12-28, `MERGE_INPUTS_PLAN.md`, #154).** Worth porting, the rule: a sweep knows a report by its name or by what it holds, and names what it left. `kronikol4j merge` reads every `*.json` below a directory, counts one that is no fragment, and ends in a stack trace on an empty file or a list; its fragment states no version to be known by (#5). .NET's reader now asks for a version, so `kronikol merge` refuses a fragment and names `kronikol4j merge`; until then it read one as a single feature with no name in which every test had passed, though `ReportControlOptions` calls the file consumable by it. No report .NET writes changes, so byte parity holds. The rest of the release, the imports, `diff --baseline`, `ingest` and `export`, is in verbs the port does not have.
- **What an ingest says it could not give a test is counted from the records as they end (.NET 5.37.4, 2026-12-28, `ATTRIBUTION_COUNTS_PLAN.md`, closes #179).** Not mirrored: Java has no `ingest`, so it has neither the passes that give a call its test by time or by the data it names nor the lines that count what they leave. No in-process report changes, so byte parity holds. A later Java ingest would count those lines from the records after the wire and span views are merged, keep a call that two running tests claim whole, and give a retried test a window for each attempt (the plan's sections 5 and 11.3).
- **What Azure DevOps is handed is right wherever it arrives (.NET 5.38.1, 2026-12-28, `CI_DELIVERY_PLAN.md` R1, #177).** Not mirrored, and worth porting. The agent fails a step over a logging command it cannot carry out, whatever the tests did, and the port prints two such. `CiSummaryWriter.java:44` posts the summary from `java.io.tmpdir`, which a container job does not share with the agent. `CiArtifactPublisher.java:51` prints an upload for each file, every project's under one name, and in a classic release too, which takes none. .NET now copies the files into the agent's own temp folder (`AGENT_TEMPDIRECTORY`), asks for one upload of that folder and posts one titled section (`##vso[task.addattachment type=Distributedtask.Core.Summary;name=…]`). Each is named for the test project, its framework, the stage, the job, the matrix leg and the attempt, a `;`, `]` or `%` in a name is escaped, and nothing is printed where that folder is not there or, for the upload, `SYSTEM_HOSTTYPE` is not `build`. The plan's 5.4 has the rules, and `CiCommands.cs` in .NET's tests is a port of the agent's own parser to test with. Report output moves in `CiSummary.md` alone: on Azure DevOps its text names an artifact only where the upload is known to have been heard, and a failing run with the summary off leaves the file with its "Debug this run" section.
- **The Setup box ends at a BDD scenario's first When, and never holds an act (.NET 5.38.3, 2026-12-28, `SETUP_BOUNDARY_PLAN.md` R1, closes Kronikol#196).** Amends the 5.31.0 entry above. .NET's `StepCollector` now logs the action-start marker at a framework's first When with no Given before it as well, so what a hook called is in the box, and its HTTP handler and `kronikol ingest` log none past an act. In `PlantUmlCreator` no box is opened for calls that a per-phase verbosity leaves out, a call and its answer are left out together, and a marker that another replaced no longer ends a run of identical calls. Not mirrored, and no golden fixture moves: Java draws a boundary only at an explicit `startAction`, and has neither an ingest nor a variant of a call for each phase. To mirror with the 5.31.0 entry: a framework's first When in `StepCollector.java`'s rule, and only the marker that decides handed to the collapser.
- **A merged report is drawn by the code that draws a run's (.NET 5.38.4, 2026-12-28, `MERGE_AS_ONE_RUN_PLAN.md` R1, #153).** Not mirrored, and no byte parity is lost: a run's pages keep their bytes, and the port's merge reads fragments of its own. In .NET a run's page and a merge's were two calls of one method with fifty parameters, so a merged page lacked whatever its call had not been taught: sixteen options it was given, the line of a scenario that made no calls, one table instead of two for a parameterised test, the names of the background calls. The port has the same shape on a smaller scale: `MergeableReportRenderer.java:53` calls `HtmlReportGenerator.renderHtml` with what a fragment holds and takes no options, so a suite's title, CSS or start states are not on its merged report. Worth the same cure when its merge is next worked on: one place that turns the options into a page, for both.
- **`dotnet test` hands a CI what a run says at its end (.NET 5.39.0, 2026-12-28, `CI_DELIVERY_PLAN.md` R2, closes #177).** Nothing to port. VSTest keeps nearly all of what a .NET test process prints, so the `Kronikol` package brings a VSTest logger, which prints a run's last lines from the process a pipeline's step hears. Whether a Java test JVM's stdout reaches the step is the build tool's to say (Gradle's `testLogging.showStandardStreams`, Surefire's `redirectTestOutputToFile`); nothing was measured on the Java side for this entry. No report output changes, so byte parity holds.
- **`kronikol query` reads what a value says, whatever type a body writes it in (.NET 5.39.1, 2026-12-28, `TYPED_VALUES_PLAN.md` R1, #168).** Nothing to port: the port has no `query` command, and .NET's reads a report the port wrote in the same way. No report output changes but in one case, where .NET drew nothing: a GraphQL request whose variables hold half of an emoji, which JavaScript's `slice` leaves as `"abc\ud83d"`, failed its scenario's diagram, and the half is drawn as U+FFFD now. How the port draws such a body was not checked. A port of the query would take the rules with it (`ScalarValue`, `ExactNumber`, `NumberLiteral`, `Instant` and `JsonText` in .NET).
- **`$..name` in a path of `kronikol query` finds a field wherever it is in a body (.NET 5.40.0, 2026-12-28, `TYPED_VALUES_PLAN.md` R2, closes #168).** Nothing to port: the port has no `query` command. No report output changes.
- **A merged report of several test projects says which project each feature is from (.NET 5.40.1, 2026-12-28, `MERGED_SUITES_PLAN.md` R1, closes Kronikol#152).** Worth porting, the rule: `kronikol4j merge` has the fault #152 describes. `MergeableReportMerger.mergeFeatures` groups features by display name alone, keeps the first one's endpoint, description and labels, and a `ReportFragment` names no project, so two modules' features of one name come out as one, with both modules' tests in it, but for those of a class both modules have, whose ids are the same (#6). In .NET each feature of a merged file of several suites carries `suite`, right after `name`, features are grouped by suite and name and sorted by name and then suite, each scenario's `stableId` is the one its own project's report gives it, and the root's `suites` says of each project which runs, CI run and time its part is from. A port has to give a fragment a module's name first; Java's stable ids are still the unscoped ones of before 3.1.0, so two modules' tests of one name have one id in any case. The rest is history, the gate, the queries and the import, which the port does not have. Two page scripts the port has a copy of changed in every report, one of one suite included: `report-search-function.js` and `report-export-function.js`; the other two, `report-search-ui-script.js` and `report-search-results-script.js`, came after the port's page. A report of one suite holds nothing else that is new, so byte parity of the rest holds.
- **A merged report looks as its runs' own reports do (.NET 5.41.0, 2026-12-28, `MERGE_AS_ONE_RUN_PLAN.md` R2, #153).** Not mirrored, and no byte parity is lost: a run's pages and its standard data file keep their bytes. A .NET mergeable file says what its run was told its report looks like (`reportOptions`: 38 options, each only where it is not at its default, and `recordedBy`), a merge draws with the ones its reports agree on, and `--report-options <file>` has the last word on `kronikol merge` and `kronikol ingest`. A Java merge fragment carries none of it, and `kronikol4j merge` has a `title` and nothing else, so a sharded Java suite that sets CSS, a logo or a start state loses them on its merged report. Worth porting with the entry of 5.38.4 above: the options in the fragment, one place that turns them into a page, and no "off" of a shard carried over. Kronikol.Tool reads no Java fragment, so the key is no contract between the two.
- **A landing is held until the reader moves (.NET 5.42.1, 2026-12-29, `BACK_LANDING_PLAN.md` R2).** Not mirrored: the page only. The port's `jump_into_view` (3.0.43's) has the ten frames this replaces, so a link to a scenario with open diagrams above it drifts there as it did here: for the port's next copy of the page. In `report-url-hash-function.js`, `hold_landing` keeps an element where a jump, Back or a reload put it, by a `ResizeObserver` on the body, with the browser's own scroll anchoring off meanwhile (the hidden status line at the page's end needs `overflow-anchor: none` of its own for that), until a wheel, touch, key, press or a scroll the page did not make; `lay_out` lays out the cards that hold it before anything is aimed. In `report-navigation-script.js` a saved place gains `tall` (the drawn diagrams above it in its scenario, each with its height, which a loaded page reserves until it draws them) and keeps its offset to a hundredth of a pixel, and while a landing is held the place is the element held, or its scenario, not what is under the bar; a diagram's part is no address. An export drops a held box's height. No output changes but the embedded scripts.
- **A tracker nothing went through is a fact, and a warning is for a call a scenario lost (.NET 5.42.2, 2026-12-29, `TRACKER_VERDICTS_PLAN.md` R1, closes Kronikol#198).** Little to mirror, and no byte parity is lost: only the console's lines and `DiagnosticReport.html` move, and the port's page has no table of its trackers and its console never called one misconfigured. **One of the fixes applies here:** `ServiceNameResolver.java:97` records a client's name as unmatched before it looks at the port map, so a client whose port names its calls is listed under *Unmatched HTTP Client Names*. .NET records it only where the port map has no name for it either. Two more were looked at and are right as they are: `MessageTracker.java` counts a call before its options are asked, and asks for no trace id. If the port ever judges its trackers, take the rule along: a warning is a call made for a scenario of the report and missing from it, seen where it happened, and a tracker that saw nothing is stated, as an unused client looks the same. Whether a Java tracker can leave a call out of the scenario being served without saying so, as .NET's did, was not checked.
- **What a scenario lost is in its report, and not on the console alone (.NET 5.42.3, 2026-12-29, `TRACKER_VERDICTS_PLAN.md` R2, Kronikol#198).** Nothing to port, and no byte parity is lost: the three warnings of the entry above are entries of the run's `diagnostics` too, of the kind `UnattributedInteractions`, each with its remedy and, where the loss is one scenario's alone, its `scenarioId`. A run that lost nothing writes what it wrote. The port has none of the three warnings, and `ReportDataSerializer.java` writes `diagnostics` as an empty list; its schema already has the kind.
- **A merge writes what a run writes (.NET 5.43.0, 2026-12-29, `MERGE_AS_ONE_RUN_PLAN.md` R3, #153).** Worth porting, the rule; no byte parity is lost in a run's files. `kronikol merge` writes the Specifications of the whole suite, `ComponentDiagram.html` and, where the runs ask for it, `ctrf-report.json` beside the merged report. The Specifications are blank where a test of any shard failed or has no verdict, and there are none where a suite has more tests than its reports hold, which each suite's `expectedTestCount` in the mergeable file says; a test that two shards ran is described once. Here a fork writes its fragment and nothing else (`ReportFinalizer.finalizeRunToDefault`), and `MergeCommand`, which the Gradle and Maven plugins run too, writes the merged page alone. So a suite built through either plugin has no Specifications and no `ComponentDiagram.html`, whatever its options say. To port: both written from the merged fragment by the writers that `ReportFinalizer` has (`SpecificationsReport`, `ComponentDiagramReportGenerator`), and `expectedTestCount` in the fragment, which `shouldSuppressSpecifications` then asks of the merge. **The data files** have two members more, each only where it is true: `resultDefaulted` on a scenario whose result is a default and no verdict (`ResultDefaulted` in the XML and YAML), and `ranAgain`, in a merged file alone. JUnit gives every test a result, so the port writes neither; `ReportDataSchema.java` and the parity copies of both schemas gain them when they are next taken.
- **A test project that references another has its suite under VSTest (.NET 5.43.1, 2026-12-29, `SUITE_OF_A_RUN_PLAN.md`, closes Kronikol#194).** Nothing to port. A .NET test project that VSTest runs and that references another project had no suite; it has one now, from the first file of `APP_CONTEXT_DEPS_FILES`. So `suite` is set in its `Run.json`, data file and history fragment, and each of its `stableId`s changes once, as 3.1.0 changed every other project's. This port scopes ids to no suite, writes `suite` as null and has no history ledger, so none of its output moves. The data file of such a project also has `suiteFoundSince` at its root, which this port never writes, having no such project. No golden changes: the capture harness is a program of its own, whose suite .NET always found. One thing here gains: `kronikol query diff` matches a report that names no suite with one that does, by the ids the second one's scenarios have without it, so a Kronikol4J report and a .NET one of the same tests are compared where they were refused. .NET record: `plans/SUITE_OF_A_RUN_PLAN.md`.
- **A merged report of several test projects can be filtered by project (.NET 5.44.0, 2026-12-29, `MERGED_SUITES_PLAN.md` R2, Kronikol#152).** Not mirrored: a merge of the port names no module (#6), so it has nothing to filter by. One part is worth porting by itself: *Next Failure* (`report-jump-to-failure-function.js`, `.jump-to-failure` in `stylesheets.css`). It walks every failed scenario on the page, in the port as in .NET until now, so with a filter on the counter moves and the page does not. It goes through the failures the filters leave showing, on from the one last shown by the page's order, and says so (`aria-disabled` and its title) where there is none; what carries `data-not-a-test` is none of them; a press opens the rule round a failure as well; and a data-driven test is one failure, with its first failed row's address and that row chosen, and brought into view itself where a long table puts it below the window, as a link to it is now (`row_or_card` in `report-url-hash-function.js`). The page is written with that count, a card each, where it had the number of failed tests, and a sort that has moved the cards counts anew. `search_tags` (`report-scenario-feature-map-helper.js`) has a tag with double quotes in its name without them as well, as a query cannot write one inside a name. Six page scripts that the port has a copy of changed in every report: that one, `advanced-search.js`, `report-scenario-feature-map-helper.js`, `report-search-function.js`, `report-export-function.js` and `report-url-hash-function.js`, and `stylesheets.css` with them. The data file is as it was.
- **A merge of several suites draws each suite's component diagram as well as the whole (.NET 5.45.0, 2026-12-29, `MERGE_AS_ONE_RUN_PLAN.md` R4, closes Kronikol#153).** Not mirrored, and no byte parity is lost: a run's files and a merge of one suite keep their bytes. In .NET a row of a merged file's `componentRelationships` has the `suite` whose calls it counts, after its other members, and `ComponentDiagram.html` has the whole diagram and under it one for each suite, headed by its name and with that suite's own calls and tests counted. Its address is its name (`#suite-Orders.Tests`), and a small script of the page's (`suite-links-script.js`) holds that heading until the reader moves, as the diagrams above it are drawn after the jump. An earlier .NET version that merges such a file adds the rows up to what it read before. To port, after two entries above: a fragment that names its module (5.40.1) and a merge that writes `ComponentDiagram.html` (5.43.0). Then `MergeableReportMerger.java` keys a relationship by its suite too, and `MergeableReportRenderer.java` sums them for the page's own diagram.
- **What a test sent no longer stands in the history ledger (.NET 5.45.1, 2026-12-29, `HISTORY_SIZE_PLAN.md` R4, closes Kronikol#246; with its R1 to R3, 5.36.4, 5.38.0 and 5.42.0, which have no entry of their own).** Nothing to port: the port writes no history ledger and no run fragment, and has no tool and no history action. R1 to R3 change those alone: a fragment carries its raw calls only where somebody can need them, a ledger line says only what its run adds, and `kronikol history record --max-size` and the action's `max-ledger-mb` hold a ledger to a size. R4 changes what keys a call, .NET's fingerprint rule 13, and with it report output where that key is shown: the endpoints of a component diagram's connection, the background calls table, the warm-up marks and the service card, whose `rules.operationKey` is 13. A database call's statement is read whole and by the dialect of its database, or by what it says itself where the call says only `SQL`. Each value in it is a marker, how many values a list holds and a number's sign or spelling are no part of the key, a Redis value is `{v}` and a hash its fields, and a label is the operation and what it is done to. The port has none of these parts, as the 5.17.0 entry says. A sequence diagram's arrows and notes are as they were, and so are the page's scripts and sheets, so no golden fixture moves.
- **A row that made no calls says so, and a row's attachments need no steps (.NET 5.45.2, 2026-12-29, Kronikol#299).** The first is not the port's: it writes no "No interactions captured" line for any scenario. The second is worth porting: `DotNetHtmlReportRenderer.java` (`hasAnyDetail`) writes the rows' panels only where a row has steps or failed, so an attachment or a description of a theory without steps whose rows all passed is nowhere on its page. .NET adds both to that condition. Byte parity breaks on such a page alone, by the panels.
- **A project is not given its neighbour's runs from before it had a suite (.NET 5.45.3, 2026-12-29, `SUITE_OF_A_RUN_PLAN.md` 14, Kronikol#194).** Nothing to port: this port has no history ledger. Amends the 5.43.1 entry above, whose reading of the runs without a suite took a neighbour's for a project's own where the two share most of their test names, have a workflow each and are upgraded one after the other. No report or data file changes.
- **The height of closed and opened scenarios (.NET 5.45.4, 2026-12-29, `BACK_LANDING_PLAN.md` R3).** Not mirrored: the page only. The port's page (3.0.43's) has the same `contain-intrinsic-size: auto 150px` on every scenario, so its lists of closed ones stand nearly three times too tall as well: for the port's next copy of the page. In `stylesheets.css` a closed scenario's placeholder is its title's line, two on a phone. `closed_at_once` in `report-url-hash-function.js`, called by Collapse all and by an emptied filter, puts `kron-closed-at-once` on the scenarios they close until each has been laid out once (`content-visibility: visible`, and in Safari `display: flow-root`, the change of display being what has it lay them out again). `opened_at_once` beside it, called by Expand all, puts `kron-opened-at-once` on those off the screen that the browser has a closed height of, a `min-height` of what each had when it was last open, until it is laid out; an export goes without both. In `report-features-tools-script.js` the four fold buttons keep the card at the first line under the bar where it is. No output changes but the embedded styles and scripts.

## Explicitly OUT OF SCOPE (locked boundaries — do not implement)

- Server-side PlantUML image rendering (PlantUML-server / IKVM / Node.js / inline-SVG `ImgSrc` pre-render).
  Diagrams render in-browser via PlantUML-WASM. *(PORT_PLAN §3.5.)*
- CI summary **inline rendered PNGs** (images rendered at build time and embedded in the summary). Not ported, and .NET
  does not write them either: both summaries draw each diagram as a PlantUML-server image URL beside its PlantUML
  source, and the markdown generator itself is ported. (Corrected 2026-10-13: this line said a link to the HTML report
  artifact replaced them; neither summary ever replaced its diagrams with one.)
- Reflection-based `ExampleRawValues` live-object-graph rendering — not cross-runtime byte-stable; only
  deterministic string-based paths are ported.
- `.NET`-DI-specific helpers with no Java analog (`ServiceCollectionDecoratorExtensions` etc.) — Java uses
  Spring `@Bean`/`@Primary` idioms instead.

---

## Suggested sequencing

1. **Cross-cutting infra** (verbosity, phase-awareness, service-name resolution, classifiers, safe
   serializer) — unblocks everything in Tier 1/2.
2. **Tier 1** integration adapters, highest-traffic first: HTTP → JDBC → Redis → Mongo → Kafka.
3. **Tier 2** options (especially the resolution/exclusion options that change captured output).
4. **Tier 3** modules, ORM first.
5. **Tier 4** features (step tracking + tabular + specifications + internal-flow capture).
6. **Tier 5** tooling.
7. **Tier 6** minor helpers / wiring fixes — pull each one in alongside its related tier rather than as a
   separate pass (e.g. the `DiagnosticReportGenerator` wiring lands with the Tier-2 `diagnosticMode` option;
   `PhaseVariantExtensions` lands with the phase-awareness infra).

Capture-side behavior is golden-provable end-to-end: drive a real dependency from a Java test, capture the
.NET equivalent via the parity harness, and assert the resulting report matches — same methodology that got
the output surface to byte-parity.
