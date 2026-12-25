## Hi, I'm Ömer Said Yağmur, you can call me Said 👋

Software and database engineer based in Türkiye. I work mostly with **C#, Python, SQL, C++, Rust, Go and Oracle**, and I like digging into database engines, storage internals, and data infrastructure.

---

### Open-Source Tooling — PostgreSQL & Distributed Systems Suite

- **[pglockvet](https://github.com/zaidrain06/pglockvet)** *(Go · v0.4.0 · **[Interactive WASM Lock Simulator](https://zaidrain06.github.io/pglockvet/)***) — **Migration-Time:** Catalog-aware PostgreSQL migration lock analyzer (`PG001–PG011`), client-side Go→WASM Lock Queue Impact Simulator, and read-only `pg_catalog` schema health auditor (`CAT001–CAT006`: unindexed & `int4`/`int8` width-mismatched foreign keys, invalid/redundant B-Tree indexes, and 32-bit sequence exhaustion; emits `text`, `json`, and `SARIF 2.1.0`). Calibrated across **[1,479 real-world migrations](https://dev.to/zaidrain06/i-ran-a-postgres-lock-linter-over-1479-migrations-from-four-open-source-projects-2amm)** from Mattermost, Cal.com, `supabase/postgres`, and Formbricks.
- **[pgwalvet](https://github.com/zaidrain06/pgwalvet)** *(Rust · v0.1.0 · **[Interactive WASM 8KB Memory Grid & WAL Simulator](https://zaidrain06.github.io/pgwalvet/)***) — **Storage-Time:** Zero-Postgres binary inspector for 8 KB (`8192`-byte) PostgreSQL heap/index pages (`PageHeaderData`, 32-lane SIMD FNV-1a data checksum + `blkno` fold, `ItemIdData` line pointers, `HeapTupleHeaderData` MVCC `xmin/xmax/ctid/infomask` & HOT-chain/dead-tuple bloat `WV001–WV005`) and `pg_wal` segments (`XLogPageHeaderData` PG 13–18 magic, `XLogRecord` Castagnoli CRC-32C & `xl_prev` LSN chain `WV101–WV104`, `SARIF 2.1.0`). Verified byte-for-byte against real PostgreSQL 16 disk artifacts and `proptest` fuzz harnesses.
- **[pgwire-fault](https://github.com/zaidrain06/pgwire-fault)** *(Rust + Tokio · v0.1.0 · **[Interactive WASM Wire-Frame & Pool Retry Simulator](https://zaidrain06.github.io/pgwire-fault/)***) — **Runtime / Wire-Time:** Async L7 PostgreSQL Frontend/Backend v3 protocol (`pgwire`) chaos & fault-injection proxy (`SSLRequest` negotiation, Simple `Query 'Q'`, Extended Query `Parse 'P'` / `Bind 'B'` / `Execute 'E'` / `Sync 'S'`). Deterministically injects SQLSTATE `ErrorResponse` frames (`40001` `serialization_failure`, `40P01` `deadlock_detected`, `57P01` `admin_shutdown`, `53300` `too_many_connections`) with clean `ReadyForQuery ('Z')` socket recovery, mid-`COMMIT` `08006` in-doubt drops, latency jitter, and TCP frame fragmentation.

### Open Source — Merged & Credited

| Project | PR | Contribution |
| :--- | :--- | :--- |
| **[zed-industries/zed](https://github.com/zed-industries/zed)** | [#67919](https://github.com/zed-industries/zed/pull/67919) | Send MCP `notifications/cancelled` and clean up pending response handlers on context server request timeout (skipping `initialize` per spec) |
| **[ClickHouse/ClickHouse](https://github.com/ClickHouse/ClickHouse)** | [#129979](https://github.com/ClickHouse/ClickHouse/pull/129979) | Fix signed `Int64` overflow in `roundTimeConstant` fraction arithmetic when rounding high-precision `DateTime64` values |
| **[duckdb/duckdb](https://github.com/duckdb/duckdb)** | [#30386](https://github.com/duckdb/duckdb/pull/30386) | Avoid unnecessary collation copy on uncollated nested `STRUCT`/`LIST`/`ARRAY` types containing subqueries in `min`/`max` (`MinMaxUsesCollation`) |
| **[duckdb/duckdb](https://github.com/duckdb/duckdb)** | [#30385](https://github.com/duckdb/duckdb/pull/30385) | Allow concurrent reads of active log files on Windows in `FileLogSink` (`FILE_OPEN_KEEP_EXISTING` + `READ_LOCK`) |
| **[duckdb/duckdb](https://github.com/duckdb/duckdb)** | [#28563](https://github.com/duckdb/duckdb/pull/28563) | Fix `contains(list_column, '')` returning `true` for lists that do not contain the empty string |
| **[dsx-ai-factory/run-ai](https://github.com/dsx-ai-factory/run-ai)** | [#6897](https://github.com/dsx-ai-factory/run-ai/pull/6897) | Preserve template `exposedUrl` `toolName` and original `itemName` across NVIDIA Run:ai Workspace form round-trips |
| **[GreptimeTeam/greptimedb](https://github.com/GreptimeTeam/greptimedb)** | [#10710](https://github.com/GreptimeTeam/greptimedb/pull/10710) | Retain non-key partition columns across DataFusion DML delete projection and `Deleter::trim_columns` on value-partitioned tables |
| **[lancedb/lancedb](https://github.com/lancedb/lancedb)** | [#5239](https://github.com/lancedb/lancedb/pull/5239) | Pass `gemini-text` `retrieval_document` title via `EmbedContentConfig` instead of embedding placeholder text into document vectors |
| **[open-telemetry/collector-contrib](https://github.com/open-telemetry/opentelemetry-collector-contrib)** | [#53463](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/53463) | Fix concurrent map read/write data race in `StandardFunctionGetter.Get` (`pkg/ottl`) |
| **[authzed/spicedb](https://github.com/authzed/spicedb)** | [#3529](https://github.com/authzed/spicedb/pull/3529) | Normalize composable schema import paths to slash-separated `fs.FS` paths across platforms in `pkg/schemadsl/compiler` |
| **[projectcapsule/capsule](https://github.com/projectcapsule/capsule)** | [#2325](https://github.com/projectcapsule/capsule/pull/2325) | Key `GlobalTenantResource` generator origins per physical target and migrate legacy SSA `managedFields` owners atomically in place without recreating objects |
| **[NomicFoundation/slang](https://github.com/NomicFoundation/slang)** | [#2441](https://github.com/NomicFoundation/slang/pull/2441) | Introduce C99 local variable and Yul declarations after their statement in Solidity `>= 0.5.0` binding graph rules so initializers resolve outer shadowed symbols |
| **[Expensify/App](https://github.com/Expensify/App)** | [#108698](https://github.com/Expensify/App/pull/108698) | Preserve `transactionCount` in `useOriginalReportID` so single-expense bill actions resolve the parent report context |
| **[superfly/flyctl](https://github.com/superfly/flyctl)** | [#6162](https://github.com/superfly/flyctl/pull/6162) | Credited & authored commit (`34da65cd` from [#5799](https://github.com/superfly/flyctl/pull/5799)) bounding background wireguard/SSH agent logs with 100 MiB single-generation rotation |
| **[galaxy-io/filament](https://github.com/galaxy-io/filament)** | [#832](https://github.com/galaxy-io/filament/pull/832) | Reap orphaned worker-dispatch runs without false-positive probes, guard shared cgroup CPU delta cursors across overlapping runs, and add CLI stream cancel |
| **[galaxy-io/filament](https://github.com/galaxy-io/filament)** | [#785](https://github.com/galaxy-io/filament/pull/785) | Add Twilio SendGrid v3 source connector with configurable US/EU hosts, incremental suppression upsert keys (`[email]`) over 300s overlap windows, and `X-RateLimit-Reset` backoff |
| **[ConduitIO/conduit](https://github.com/ConduitIO/conduit)** | [#3373](https://github.com/ConduitIO/conduit/pull/3373) | Restore deleted `processor.Service` instance on failed DB transaction rollback without re-dispensing plugins |
| **[pydantic/pydantic-ai](https://github.com/pydantic/pydantic-ai)** | [#13272](https://github.com/pydantic/pydantic-ai/pull/13272) | Credited for store-side fix ([#12826](https://github.com/pydantic/pydantic-ai/pull/12826)) preventing `ConversationStore.save` from re-storing output-tool history as a new branch every turn |
| **[OpenCTI-Platform/connectors](https://github.com/OpenCTI-Platform/connectors)** | [#8633](https://github.com/OpenCTI-Platform/connectors/pull/8633) | Bound Shodan indicator search host enrichment and STIX bundle size for playbooks |
| **[basicmachines-co/basic-memory](https://github.com/basicmachines-co/basic-memory)** | [#2135](https://github.com/basicmachines-co/basic-memory/pull/2135) | Slice PostgreSQL full-text search chunk inserts into bounded `JSONB` batches |
| **[causaly/zod-validation-error](https://github.com/causaly/zod-validation-error)** | [#708](https://github.com/causaly/zod-validation-error/pull/708) | Anchor `identifierRegex` across start and end boundaries (`^...$`) in `joinPath` so multi-line or partially valid keys stay bracket-quoted |
| **[repowise-dev/repowise](https://github.com/repowise-dev/repowise)** | [#5995](https://github.com/repowise-dev/repowise/pull/5995) | Validate Git repository root before diffing in `repowise impacted-tests` |
| **[SparcleHQ/bolt-apps](https://github.com/SparcleHQ/bolt-apps)** | [#43](https://github.com/SparcleHQ/bolt-apps/pull/43) | Credited for identifying and resolving `icon_unknown` launcher schema mismatches across gallery Boltpacks |
| **[vmangos/core](https://github.com/vmangos/core)** | [#3606](https://github.com/vmangos/core/pull/3606) | Fix C++ compilation with OpenSSL 4.0+ where `OPENSSL_atexit` was removed |

### Selected Work in Review

- **Databases & Storage Engines:** [duckdb/duckdb](https://github.com/duckdb/duckdb/pull/28837) · [OpenMetadata](https://github.com/open-metadata/OpenMetadata/pull/41692) · [lakeFS](https://github.com/treeverse/lakeFS/pull/10657) · [chroma](https://github.com/chroma-core/chroma/pull/8050) · [nats-server](https://github.com/nats-io/nats-server/pull/8948)
- **Distributed Systems, Kubernetes & Infrastructure:** [Talos Linux](https://github.com/siderolabs/talos/pull/15411) · [Traefik](https://github.com/traefik/traefik/pull/14676) · [Buildkite Agent](https://github.com/buildkite/agent/pull/4908) · [CrowdSec](https://github.com/crowdsecurity/crowdsec/pull/4961) · [Replicated Troubleshoot](https://github.com/replicatedhq/troubleshoot/pull/2210) · [Prefect](https://github.com/PrefectHQ/prefect/pull/24125) · [Temporal Go SDK](https://github.com/temporalio/sdk-go/pull/2910) & [API](https://github.com/temporalio/api-go/pull/326) · [Restate](https://github.com/restatedev/restate/pull/6304) · [Inngest](https://github.com/inngest/inngest/pull/5333) · [Dagger](https://github.com/dagger/dagger/pull/15299)
- **Data Connectors & AI Infrastructure:** [Apify Crawlee](https://github.com/apify/crawlee/pull/4571) · [galaxy-io/filament](https://github.com/galaxy-io/filament/pull/714) · [Bifrost](https://github.com/maximhq/bifrost/pull/10597) · [Stagehand](https://github.com/browserbase/stagehand/pull/3605) · [Flagsmith](https://github.com/Flagsmith/flagsmith/pull/9215) · [Grist](https://github.com/gristlabs/grist-core/pull/2828) · [Onyx](https://github.com/onyx-dot-app/onyx/pull/17040)

---

### Interests
Query engines, analytical databases, storage/WAL internals, and developer tooling.

### Contact
- **Portfolio & Case Studies:** [zaidrain06.github.io](https://zaidrain06.github.io)
- **LinkedIn:** [linkedin.com/in/ömer-said-yağmur](https://www.linkedin.com/in/%C3%B6mer-said-ya%C4%9Fmur-302869435/)
- **Email:** omersaidyagmur@gmail.com
- Open to **B2B backend & database engineering contracts** (async-first workflow via GitHub/Slack, flexible on retainers or per-PR/milestone scopes). Feel free to reach out via email.
