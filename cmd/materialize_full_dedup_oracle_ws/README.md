# Coalesced Full-Dedup evaluation oracle

Imported from `origin/splitsnap-asplos` (`d6c67f68`), whose materializer was
updated by `f905c5a1`. Adapted to this branch's compressed canonical chunks.

First convert raw snapshots into a fresh destination bucket using
`snapshot_converter -mode full-dedup -chunkSize 4096 -chunkCompression`.
Keep `-wsCoalescing=false` during conversion. Then run this command per revision:

```bash
go run ./cmd/materialize_full_dedup_oracle_ws \
  -minioURL 10.0.1.1:9000 -bucket YOUR_BUCKET -snapshot YOUR_REVISION \
  -verifyCanonical working-set -zstdLevel 3 -zstdWSLayout streams8-v1 \
  -report /tmp/oracle-report.json
```

It resolves recorded PFNs through `recipe_file`, verifies each fetched page's
raw MD5 and size, and uploads `working_set_pages_content.zstd.streams` plus
its manifest. Page order matches `working_set_pages`. Raw `_chunks` and Zstd
`_chunks_zstd_v1` canonical stores are supported; compressed objects take precedence.
Corrupt compressed pages fail verification without falling back to raw pages.

`-verifyCanonical all` inventories and verifies the whole canonical store.
`working-set` verifies only pages needed by the selected working set, avoiding
a whole-corpus scan for each of the 700 trace revisions. Global canonical counts
are reported as `-1` in that mode. The imported batch estimation and SplitSnap
reference-validation modes remain available.

Restore with the relay's existing chunk/lazy/UPF/WS flags plus:

```text
-security full-dedup -chunkSize 4096 -chunkCompression
-wsCoalescing -wsCompression -zstdWSLayout streams8-v1 -zstdFetchers 8
-fullDedupOracle
```

`-fullDedupOracle` explicitly permits this evaluation path and forbids WS
recording. Ordinary `full-dedup` with coalescing remains rejected. Required
compressed working sets fail closed when their payload or manifest is missing.

This is an idealized oracle: durable pages deduplicate globally by raw content;
revision-local working-set transfer views are assembled before timing. Assembly
time and transient object bytes are excluded from reported durable storage.
The runtime caches these transfer views per revision; it does not implement a
globally deduplicated working-set cache.

The Loader paper hooks materialize only Full-Dedup, record its canonical
footprint before assembly, and require a separate `relay.oracle` binary for this
mode. Other systems continue using `relay.paper`. Old experiment results are
not upgraded by changing the hooks: rerun Full-Dedup in a new run directory.
