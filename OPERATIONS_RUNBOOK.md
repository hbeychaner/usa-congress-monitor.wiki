> Generated from [canonical repository documentation](https://github.com/hbeychaner/usa-congress-monitor/blob/3b96442115c49c2adf9ea4a4f3f882ce7ff39c99/documentation/OPERATIONS_RUNBOOK.md). Edit the repository source, not this wiki copy.

# Operations Runbook

This runbook covers local restart, health checks, recovery, backup, and rollback
for the Congress Tracker workers and durable job ledger.

## Health Check

The finite [local release closeout](https://github.com/hbeychaner/usa-congress-monitor/blob/3b96442115c49c2adf9ea4a4f3f882ce7ff39c99/documentation/IMPLEMENTATION_PLAN.md#fixed-local-release-closeout)
tracks content/freshness, analytics, the real 24-hour observation, recovery and
final disposition. A ready API or passing isolated fixture does not close those
gates.

### Current operating posture

The managed API and operations worker use one Docker-volume ledger; see the
[live SQLite boundary](#live-sqlite-operating-boundary). Restricted Beat runs
only daily current-Congress bill refresh at 02:00 UTC. Retain it with
`make up STACK_PROFILES=operations,scheduler`; plain startup selects only
operations and can remove inactive-profile containers. Acquisition uses the
existing serial worker and shared request budget, not an extra service.
The operations worker retains its 1 GiB limit and uses 32-document bounded
bulks/prefetch. NLP uses 8,192-character inference chunks within the unchanged
200,000-character derived-lemma allowance; full source text remains intact.

The 2026-11-18 captured Congress 119 list reconciles **20,010 identities** with
serving and **zero remaining stale/skeleton candidates**. **1,909 unique
complete hydrated records** pass body/relationship readback: **1,867** fetched
full texts and **42** authoritative empty text inventories. All **22** owned
index jobs succeeded; all six streams have zero pending/lag. Of **19,832**
original records, **18,101** exact document versions are unchanged and all
**1,731** changed identities are accounted for; **178** identities were added.
All **136** original law discriminators and nonempty text preservation checks
pass. This is the captured-list selection contract, not all-field/all-history
freshness or a guarantee of latest-text ordering. The **487** historical
ordering ambiguities, partial historical resolution API evidence and failed
original 15-minute RTO remain explicit limitations. The accepted 24-hour
observation is unchanged and was not repeated.

The verified private SSD package includes consistent ledger snapshots, broker
definitions, Redis RDB, canonical source/model artifacts and application
recovery instructions. Relocated local backup paths are symlinks to
`/Volumes/PortableSSD`; keep it mounted. These captures are not an atomic
common recovery point, off-host failover or an unperformed whole-stack restore.


Index presence and Bill API visibility are separate checks. Shared bill reads
include bill/law projections with canonical bill identities; law detail reads
validate agreement between the identity fields. Do not change `source_type` or
download an existing law projection to repair read visibility. Exact canonical
IDs bypass NLP, but this does not certify the memory use of general text queries.
Keep conditional-write acknowledgements and preservation evidence; do not reapply
acknowledged content repairs. Retire only the recorded owned, unaliased scratch
shadow after current-code strict source/version/sentinel/API verification.

Upstream catalog counts are not identity-set reconciliation or full-detail/text
freshness evidence. Compare official IDs against the physical index, including
law projections, before proposing create-only ingest. A missing
`source_checked_at` is unknown freshness, not proof that a document is absent or
stale. Preserve captured catalog pages and their provenance; do not stamp
individual records as source-checked merely because a collection count matches.

### Resuming bounded missing-only content recovery

Keep identity creation, content acquisition and serving publication separate.
Create-only replay must finish with exact readback and proof that original
document versions are unchanged; metadata presence is not detail/text recovery.
Never restart acknowledged replay to enrich those records.

For a sealed acquisition queue:

1. Retain the immutable candidate roster, code/config seals, request journal,
   successful-response cache, archived records and failure dispositions. Resume
   the same execution only with matching seals; preserve failed executions.
2. Verify there is no second producer. Reuse the shared upstream rate limiter;
   extra HTTP threads cannot increase the allowed request budget. Resume cached
   responses and staged IDs without redownloading successful work.
3. Check persisted request/deadline limits, disk reserve and RSS before dispatch.
   Keep the host awake, monitor checkpoint progress and stop on safety guards.
   Do not reset counters or extend deadlines silently to force completion.
4. Defer hydration's automatic text fetch when using a separate public downloader.
   Never forward API credentials to public text hosts. Retain each available
   version and explicit unsupported, extraction or download failures; an empty
   version listing alone does not prove historical text is unavailable.
5. Treat archive checkpoints as staged acquisition, not indexed coverage.
   Publish only the owned identity scope using fresh source/version checks,
   conditional writes, exact readback and actual API acceptance. Keep original
   records unchanged and reconcile changed analytics inputs before certification.
6. Preserve known source blockers in a sealed explicit inventory rather than
   retrying them indefinitely ahead of healthy pending work. Report them
   separately in checkpoints and retain their partial content and failure
   evidence. They remain unresolved coverage obligations: draining the other
   records must not produce a complete-content certificate or a successful final
   exit. New unexpected consecutive failures still trigger investigation.

The reopened law phase recorded a **96 MiB allowance for only two exact,
independently identified official PDF URLs**, including the matching parser
bound. The normal **32 MiB** download limit and original closed execution were
not changed. Reuse verified PDFs rather than redownloading them after another
version fails. An alternate rendition must be explicitly linked by its official
package metadata and verified against the exact bill/version identity.

Alternate-source evidence is not a successful Congress API response. Preserve
source URLs, package identities and hashes; publish useful verified fields
without changing incomplete API-only hydration into complete status. An
introduced-version roster establishes original membership, not unobserved later
episodes or withdrawals.

### Backup and actual recovery boundaries

Back up indices, alias inventory, ledger, record archives and published model
artifacts separately. A consistent backup is not proof of restoration, and an
API restart is not broker-volume or independent-host disaster recovery.
Measure the full recovery interval, including diagnosis; a shorter, separate
restart exercise cannot certify a later incident's recovery time.

Elasticsearch 9 can omit dense vectors from ordinary `_source` retrieval.
Export with `source_exclude_vectors=False`; verify the resulting source rather
than assuming a default scan contains embeddings. For exact vector readback,
owned restore targets use `index.mapping.exclude_source_vectors=False`.
Preserve index mappings/settings and alias inventory separately. Never restore
over serving indices or attach serving aliases to a test target.

Restore model artifacts into an owned scratch directory, preserving relative
paths, then verify every file's size/hash against the published manifest.
Retain the archive after retiring only that verified scratch directory.
Keep source/version and protected-ledger-row preservation checks separate from
restore success. Resource-guarded partial restoration is a failure, even when
every acknowledged record in the partial target verifies exactly.

Bound restore batches by **actual serialized bytes as well as record count**.
Large district geometries can exceed the server's HTTP limit even in a small
row-count batch. The verified continuation uses at most **32 MiB/1,000 records**
per request, with a hard check of the actual NDJSON body before sending; do not
raise the server limit to conceal oversized requests. Retain per-batch write
acknowledgements, exact source/vector readback and target retirement evidence.
Successful individual-index retries do not erase a failed whole-recovery
interval or turn separate phases into a passing recovery-time observation.

#### Independent dated data-only backups

A synchronized desktop folder is not proof of an uploaded or recoverable
backup. Use a private, dedicated Google Drive folder and a new dated snapshot
directory; never mirror deletions, overwrite an older snapshot, or make a
public sharing link. Check authenticated free quota against the measured
payload plus a reserve before transferring. Keep at least 8 GiB free locally.
Google Drive file revisions are not a substitute for separate dated copies.

The portable payload contains:

| Path | Recovery content |
|---|---|
| `manifest.json` | Snapshot time/source commit, cluster/index identities, artifact sizes/SHA-256 hashes, counts and explicit exclusions. |
| `indices/*.jsonl.gz` | Current physical-index records with `_id`, complete `_source` including available dense vectors, and original sequence/term evidence. |
| `indices/*.metadata.json` | Corresponding mappings, settings and alias inventory; not permission to attach aliases during a test. |
| `models/` | The five hash-verified files of the published model, not an arbitrary model/cache directory. |
| `public-source-records.jsonl.gz` | Audited, deduplicated logical JSON exports of retained source archives; frames preserve relative origin, resource, record identity and payload. |
| `public-source-files.tar.gz` | Retained public XML/CSV files with relative paths and without host owner metadata. |
| `official-pdfs/` | Available independently sealed official law PDFs, named by content hash with source URLs in the manifest. |

Export current indices between unchanged metadata/shard-sequence captures;
stop rather than label an inconsistent export current. Read only closed
source archives and export their logical records, not raw SQLite/free pages.
Exclude WAL-active archives, job ledgers, operational journals, credentials,
private code and private host paths. Report sensitive/unclassified exclusions
and duplicate counts separately; an excluded record is not silently recovered.
Canonical raw source roots are `data/full_history`, `data/daily`,
`data/record_library` and `data/voteview`. Ad-hoc execution evidence and GovInfo
acquisition-state SQLite trackers are not raw-source recovery content; the
trackers' downloaded XML is retained separately. This does not preserve every
local acquisition attempt's in-place resumability.
Audit decompressed JSONL/tar contents and model bytes before any upload, not
only compressed containers or filenames.

Upload only this allowlisted payload with non-overwriting semantics, for
example `rclone copy PAYLOAD REMOTE:DEDICATED_FOLDER/NEW_DATE --immutable --checksum`.
Do not upload the parent directory containing private execution state.
Afterward compare the exact remote file set and sizes, then use
`rclone hashsum sha256 REMOTE:DEDICATED_FOLDER/NEW_DATE --download` and compare
every downloaded hash against the sealed manifest, including the separately
sealed manifest itself. This reads through the cloud API, not a local
Drive Desktop cache. Preserve transfer/download receipts without tokens.
Publish a small `VERIFIED.json` summary only after successful download and
actual restore checks, then download-check that summary too. A dated folder
or an uploaded manifest alone is not a completed verification receipt.
If the shared client hits a Drive project quota, retain validated per-file
download hashes bound to the exact manifest and retry only unfinished files
with a finite retry budget. Preserve errors and partial receipts; a quota
failure is not a passing verification or permission to replace cloud files.

For an actual recovery check, download artifacts into owned scratch storage,
verify their hashes again, restore a finite documented index scope into
UUID/owner-marked unaliased targets, and read back exact sources/vectors.
Include large geometries to exercise byte bounds and documents with actual
nonempty embeddings; a vector mapping alone is not a vector restore test.
Read all model files and logical source frames, and validate tar member paths,
owner metadata and counts without extracting arbitrary paths. Retire only
verified owned targets and redundant downloaded scratch files, preserving
the original local snapshot, cloud copy and receipts.

After host loss, recover the private folder through Drive or an authorized
client, retrieve the application revision recorded in the manifest, verify
downloaded hashes, and rebuild owned indices from `_id`/`_source` plus their
mappings. Original sequence numbers are evidence, not values to assign to new
indices. Reconcile aliases explicitly only after full destination validation.
Recovering job/broker state requires a separately approved consistent backup;
this payload does not contain it.

The first copy is a manual data-safety measure, not scheduled backup automation,
independent-host failover, full-system restoration or a passing recovery-time
certificate. The currently authenticated rclone shared Google client reports
a retirement warning; arrange an own-client migration before relying on
unattended future runs. Do not broaden Drive access scopes silently. Existing
uploaded files remain accessible through their owning Drive account.

**Verified first copy, 2026-11-18:** the private `20261117T220143Z` snapshot
contains 170 payload files / **5,026,339,543 bytes**, covering **25 current
indices / 3,622,617 documents** with available source vectors, the five
published model files and retained public source archives. Every remote
payload file passed SHA-256 comparison after actual independent cloud
download. The downloaded restore scope exactly verified all **436 district
geometries**, **250 legislation records** and **250 nonempty vectors** from
the current published model's cache. All three owned targets were retired.
All five model files/six tensors, **1,531,866 logical source frames**,
**49,249 raw XML/CSV members** and **112 official PDFs** were downloaded and
read; archive paths, owner metadata, counts and PDF signatures passed.
The source export accounts separately for **3,478,053 logical duplicates**
and **20 private-path-bearing records excluded before upload**.
The final cloud inventory contains 171 files including the independently
download-checked `VERIFIED.json` completion summary. Serving mappings,
aliases and shard checkpoints remained unchanged; the original worker
identity, image, start time, resource limits and restart count are preserved.
Redundant downloaded scratch files were removed, not the original snapshot.
These current snapshot counts are distinct from the older frozen closeout
backup below. This verifies independent data storage and bounded restoration
on the existing host, not complete-index, ledger/broker, separate-host or
15-minute recovery.

### Portable local operational backup

Keep the operational companion backup separate from the data-only cloud
payload. Capture a consistent job-ledger backup inside Docker, then copy only
the closed backup; export broker definitions and record whether work queues
are empty, because definitions do not contain messages. Complete Redis
`BGSAVE` before copying its RDB and preserve every logical database. Archive
closed canonical source libraries and models, retaining checksums and safe
relative paths. On ExFAT media, keep these as portable backup artifacts rather
than live database or search-engine storage.

Operational artifacts can contain sensitive state, including broker password
hashes. Keep them private and do not add them to the allowlisted data-only
Drive upload. Record component capture times, application revision and
configuration requirements; copying files alone does not establish a common
recovery point or prove an actual restore.

Simultaneous full-stack verification is explicitly outside the agreed task
scope. Backup verification and recovery instructions do not require a second
running stack or an interruption of the live application. Report component
restore evidence precisely; do not claim independent-host failover, an
unperformed whole-system restore or a passing 15-minute recovery objective.

On the approved PortableSSD, the private dated package lives under
`CongressTrackerRecovery/20261118-refresh-and-recovery`; its `RECOVERY.md`
records checksums, application revision, component times, required configuration
and restoration order. The verified 170-file data snapshot and 62-file frozen
closeout copy supersede only their independently hash-matched local originals.
Their original local directories are now symlinks: losing or unmounting the
SSD makes those paths unavailable. ExFAT AppleDouble companions are metadata,
not extra payload files; never discard an unverified payload as metadata.
Keep credentials and host configuration separately: they are not in the package.


### Live SQLite operating boundary

Keep all live ledger operations inside Docker while the managed stack is
running. All managed Python services share `ledger-data:/var/lib/congress`
and `JOB_DB_PATH=/var/lib/congress/jobs.sqlite3`; project `congresstracker`
uses volume `congresstracker_ledger-data`. Do not mix host-native SQLite
connections with container writers, including read-only diagnostics and backups.
The older checkout database is an offline retained copy, not the live ledger.
Do not delete the named volume during ordinary shutdown.

Before upgrading an old bind-mounted deployment, quiesce API/admin writers,
workers and Beat. Take a consistent backup inside Docker, then restore the
closed snapshot into the new volume before starting writers. Verify integrity
and every table's row counts/content against the closed source; merely mounting
an empty volume does not migrate history. Keep the old copy for rollback.
The approved migration preserved all 630,879 job rows and every other table.

The old macOS/Docker shared-WAL workload reproduced a native **SIGBUS**, not
an API OOM: the Uvicorn supervisor survived while its server child died.
Faulthandler traced SQLite execution during progress/status reads. Moving the
live WAL into Docker storage passed the same 720-request/1,200-write stress.
`PYTHONFAULTHANDLER=1` remains enabled for backend native-crash diagnostics;
a live supervisor alone is not API health.
Readiness/stack checks do not require a second ledger runtime:

```sh
make stack-status
curl --fail http://127.0.0.1:8000/ready
```

The legacy `make status`, `make health-check`, and direct
`scripts/job_status.py`/`scripts/health_check.py` commands open the native
ledger. **Do not run them against a Docker-managed live ledger.** They also
materialize job rows and are not qualified within the small API container's
memory budget; do not merely wrap the full scripts in `docker exec`.
Use bounded Docker-side ledger queries and independently check the existing
worker/broker and serving API. Readiness alone is not a queue, source freshness,
restore or sustained-operation certificate. Keep historical failed job rows and
their explicit dispositions rather than clearing them for a green report.

For an independent live integrity check, use a lightweight Docker-side reader:

```sh
docker compose -f docker-compose.fullstack.yml exec -T backend \
  python - <<'PY'
import sqlite3
from contextlib import closing
from pathlib import Path

from cdm.config import get_config

path = Path(get_config().ledger.job_db_path).resolve()
with closing(sqlite3.connect(path.as_uri() + "?mode=ro", uri=True)) as connection:
    result = connection.execute("PRAGMA integrity_check").fetchall()
if result != [("ok",)]:
    raise RuntimeError(f"Ledger integrity check failed: {result}")
print("ok")
PY
```

Schedule full integrity scans around maintenance, not alongside a sustained-load
acceptance run; even read-only diagnostics consume memory and I/O.

Keep API reload watching scoped to application source, not the entire checkout.
Large retained-data trees can consume substantial kernel watch/slab memory that
Python RSS does not show. Monitor the container cgroup as well as process RSS;
a live reload supervisor does not prove its server child or `/ready` is healthy.

Stop all ledger writers before replacement/restoration, preserve the current
file and sidecars, and verify a current consistent backup before replacing any
inode. Never overwrite the ledger from an older backup to hide corruption.
After recovery, check full integrity, protected original rows, exact interrupted
job identity/payload, terminal status, indexed sources and pending stream entries.
Native access to a closed offline snapshot is different from native access to
the shared live WAL file. Keep full scans and heavyweight diagnostic imports out
of tightly allocated serving containers.

## Restart

Stop workers and Beat before changing the ledger or restoring a backup.
Compose is the sole supported managed local stack:

```sh
make up
make stack-status
curl --fail http://127.0.0.1:8000/ready
```

`make services`/`make start`/`make stack-up` are aliases for that path.
`make restart` stops/rebuilds/restarts it; `make down` stops application and
infrastructure containers without deleting data volumes. `make local-stop`
stops only infrastructure. Do not also run foreground workers or another Beat.
Docker Desktop must start at login on macOS; Compose cannot wake a sleeping
machine or start the Docker engine after a reboot by itself.

Startup waits for infrastructure and API `/ready` rather than only open ports.
Mint the local search key with `make local && make es-api-key` on a fresh setup
before starting the application stack. Running containers use `unless-stopped`;
an unhealthy healthcheck alone does not trigger a restart. Workers have a
60-second stop grace before Docker may terminate them; pause/drain submissions
before maintenance and rely on durable recovery for interrupted work.

After a default restart, confirm exactly one `operations@...` worker consumes
only the index and maintenance queues, and no acquisition/analytics/Beat process
is active. Other [profiles](guides-configuration-and-deployment#managed-stack-compose)
need explicit approval/capacity review. Duplicate workers can cause unnecessary redelivery
and database contention. RabbitMQ uses the repository configuration in
`elastic-start-local/config/rabbitmq.conf`; its seven-day consumer timeout
allows a long-running task to survive extended laptop sleep while retaining
protection against permanently abandoned consumers.

## Retiring Native Agents

The launchd installer is removed. Startup refuses known old registrations or
plists, even if an agent is currently unloaded. This migration is **manual**:
pause submissions, record active jobs, and allow work to drain first. Do not
start Compose until old foreground API/worker/Beat processes are also stopped
from their owning terminals or by a verified owned PID.

Run this from the checkout that installed the agents. It verifies each plist's
working directory, unloads only the four known labels, and moves registrations
into a timestamped backup instead of deleting them. A missing/mismatched owner
stops the migration; inspect that registration manually rather than guessing.
It does not delete jobs, archives, models, queues or Docker volumes.
For a loaded label, first inspect `launchctl print gui/$(id -u)/LABEL` and confirm
its working directory also matches the verified plist; do not unload a different
checkout's agent.

```sh
# Retire legacy agents only after pausing submissions and draining work.
(
  set -eu
  repo_root=$(pwd -P)
  retired="$HOME/Library/LaunchAgents/retired-congress-tracker-$(date -u +%Y%m%dT%H%M%SZ)"
  mkdir "$retired"
  for name in ingest-recovery index maintenance beat; do
    label="com.congress-tracker.$name"
    plist="$HOME/Library/LaunchAgents/$label.plist"
    service="gui/$(id -u)/$label"
    if [ ! -f "$plist" ]; then
      if launchctl print "$service" >/dev/null 2>&1; then
        printf 'Loaded agent has no verifiable plist: %s\n' "$label" >&2
        exit 1
      fi
      continue
    fi
    owner=$(/usr/libexec/PlistBuddy -c 'Print :WorkingDirectory' "$plist")
    if [ "$owner" != "$repo_root" ]; then
      printf 'Agent belongs to another checkout: %s\n' "$label" >&2
      exit 1
    fi
    if launchctl print "$service" >/dev/null 2>&1; then
      launchctl bootout "$service"
    fi
    mv "$plist" "$retired/"
  done
)
```

Keep the checkout at its original absolute path during the transition.
Compose mounts that path alongside `/workspace`, preserving existing absolute
archive references; archives outside the checkout need matching explicit
mounts. Back up the ledger/archives first and verify mounts before resuming.
The new scheduler keeps its own state at `data/celerybeat-schedule`; retain any
old root-level `celerybeat-schedule*` files as backup rather than assuming native
and Linux dbm formats are interchangeable. Review due/recovered jobs at cutover;
a new scheduler clock can enqueue overlapping work, which the durable job
identities must deduplicate.
`launchctl bootout` can return before the registration disappears. Poll only
that exact label with a bounded timeout, then verify every recorded PID's start
time/ownership and absence; a completed bootout is not proof that all children
are gone. Suspended old-code processes must not be blindly resumed with
`SIGCONT`. Stop and investigate unexpected live identities rather than running
process-name kills or retrying teardown without checking its effects.
Use `make up`, `make stack-status`, and the Docker-side checks above afterward. The old
native targets now fail with this migration guidance; no agent is uninstalled
or service switched by an ordinary startup/test run.


## Recovery


### Exclusive staging within existing capacity

Declared stack capacity does not establish spare memory inside a running worker.
For an explicitly approved external, staging-only recovery experiment, an idle
operations consumer can temporarily yield its allocation to a bounded acquisition
process. This is an operator procedure, not an additional default profile or a
packaged application job.

- Verify the exact consumer is responsive and has no active, reserved or scheduled
  tasks. Obtain approval for the index/maintenance consumption gap; queued work
  waits while existing-data reads remain available.
- Seal acquisition identities, metadata, originals and implementation hashes
  first. Pin the existing image and retain its original command, queues and
  memory allocation. Check host capacity and disk before pausing the consumer.
- Stop that consumer before starting the isolated process. Never overlap both
  allocations, start dependencies implicitly or bypass request, memory, disk,
  archive, completeness or identity guards.
- Keep acquisition checkpoints separate from the durable application ledger.
  Staged data must not change serving sources, failed jobs, aliases or analytics
  pointers. Archive audit and preservation-aware conditional repair remain
  separate gates.
- On completion, failure or a handled interruption, stop the owned acquisition
  container before restoring the original consumer. Retain logs and exit/OOM
  evidence, and verify the restored consumer responds through the broker.
- A host outage or unhandled process kill can prevent automatic cleanup. Inspect
  both containers before manual recovery; confirm acquisition is stopped before
  starting the operations consumer. Do not run normal stack startup concurrently
  with an exclusive recovery window.

This pause-and-stage procedure is not a continuous ingestion/indexing or
high-availability acceptance result.

Before requeueing exhausted jobs, create a timestamped ledger backup:

```sh
backup="data/jobs.sqlite3.pre-recovery-$(date -u +%Y%m%dT%H%M%SZ)"
docker compose -f docker-compose.fullstack.yml exec -T backend \
  python - "$backup" <<'PY'
import sqlite3
import sys
from contextlib import closing
from pathlib import Path

from cdm.config import get_config

source = Path(get_config().ledger.job_db_path).resolve()
target = Path(sys.argv[1]).resolve()
target.touch(exist_ok=False)
with (
    closing(sqlite3.connect(source.as_uri() + "?mode=ro", uri=True)) as live,
    closing(sqlite3.connect(target)) as snapshot,
):
    live.backup(snapshot)
    if snapshot.execute("PRAGMA integrity_check").fetchone() != ("ok",):
        raise RuntimeError(f"Backup integrity check failed: {target}")
PY
```

The ledger uses WAL: copying only its main file while it is live can omit
committed rows. The backup API includes committed WAL contents in a consistent
standalone snapshot. For a coordinated ledger **and** archive backup, pause all
writers and keep their original paths/layout; independently consistent SQLite
files are not automatically an atomic cross-store snapshot. Preserve each
archive's `records.sqlite3` with the same backup API. This is not a replacement
for Elasticsearch index/alias/model-artifact backups.

Run the online backup in the existing container, not through a native connection
to its live WAL file. The resulting closed snapshot may be inspected offline.

Use the recovery task for stale worker messages and transient failures. It is
single-flight and rate-limited; do not bulk requeue vendor 4xx, malformed XML,
validation, disk-I/O, or expected non-indexed failures.

Check only the relevant job identities through bounded Docker-side reads.
Do not invoke the native full-ledger status/health scripts while Docker writers
are active.

For acknowledged Redis streams, replay from the durable `records.sqlite3`
archive or re-ingest the source package. Do not blindly redispatch an index job
whose stream entries have already been acknowledged.

## Rollback

Rollback is a maintenance operation:

1. Stop workers, Beat, and API/admin writers; close all SQLite connections.
   Use `make down` for the managed stack; stop any old native/foreground writers
   explicitly as described above before restoring.
2. Preserve the current ledger, WAL/SHM sidecars, and archives; record the reason.
3. Verify the intended backup with `PRAGMA integrity_check`.
4. Restore the backup only after the verification succeeds.
5. Start services and run the health check.
6. Confirm queue state and OpenSearch aliases before resuming work.

Example managed-ledger restoration after all application writers are stopped.
The one-off container mounts the same project volume and starts no dependencies;
verify its project/configuration and available capacity first. Replace the
snapshot argument with the intended closed backup:

```sh
docker compose -p congresstracker -f docker-compose.fullstack.yml \
  run --rm --no-deps -T --entrypoint python backend \
  - /workspace/data/jobs.sqlite3.pre-recovery-TIMESTAMP <<'PY'
import shutil
import sqlite3
import sys
from contextlib import closing
from datetime import UTC, datetime
from pathlib import Path

from cdm.config import get_config

source = Path(sys.argv[1]).resolve(strict=True)
target = Path(get_config().ledger.job_db_path).resolve()
if source == target:
    raise RuntimeError("Backup must differ from the live ledger path")
with closing(sqlite3.connect(source.as_uri() + "?mode=ro", uri=True)) as snapshot:
    if snapshot.execute("PRAGMA integrity_check").fetchall() != [("ok",)]:
        raise RuntimeError("Backup integrity failed")
before = target.parent / ("pre-restore-" + datetime.now(UTC).strftime("%Y%m%dT%H%M%SZ"))
before.mkdir()
for path in (target, Path(str(target) + "-wal"), Path(str(target) + "-shm")):
    if path.exists():
        path.rename(before / path.name)
shutil.copy2(source, target)
PY
```

Do not restore over an open database or leave the previous database's sidecars
beside a restored snapshot. Restore matching archives to the paths recorded in
job payloads; do not silently point restored jobs at newer/unrelated archives.

Never delete corrupt GovInfo manifests or source archives during cleanup.
Manifest recovery quarantines corrupt files using a `.corrupt-*` suffix so the
original artifact remains available for investigation.

## Production Cutover Gate

Do not move the legislation read/write aliases until:

- the target index has complete, verified multi-Congress coverage;
- all remaining failures have a documented disposition;
- SQLite integrity and dependency health are clean;
- no queue backlog or active recovery sweep remains; and
- representative reads and writes have been tested against the target index.

## Source Contract Preview and Staging

Start with read-only evidence, never a live corpus rewrite:

```sh
uv run --frozen python scripts/reconcile_govinfo_bulk.py \
  --archive-root data/full_history/govinfo \
  --target-index congress-legislation-read --max-records 100 \
  --report-path /tmp/congress-source-preview.json
```

This inventories the target and reads at most 100 combined parent/text payloads.
It neither submits a job nor indexes documents. If search is intentionally
unavailable, use `--archives-only` **instead of** `--target-index`; the report
explicitly lacks alias/mapping evidence. It is not a successful serving inventory.
Keep reports outside source package directories.

Only after reviewing source conflicts, quarantine, field authority, counts and
coverage gaps may an operator explicitly request an existing, unaliased physical
staging target:

```sh
uv run --frozen python scripts/reconcile_govinfo_bulk.py \
  --archive-root data/full_history/govinfo \
  --target-index congress-source-shadow --write-staging \
  --report-path /tmp/congress-source-staging.json
```

This submits durable work scanning the selected archive root without a preview
limit; it is not read-only. `--max-records` cannot accompany `--write-staging`.
The helper rechecks physical target/alias safety before writes. Do not select
live indices, start old workers, or assume this command creates mappings.
No automatic cutover is provided.

`completed` means the selected replay finished, not that upstream discovery,
hydration or indexing is globally complete. Reports deliberately retain partial
source coverage and `promotable=false`. Unknown support/count/freshness evidence
must remain explicit. Required scope is every implemented resource across
source-supported history; daily current-Congress checks and the 24-hour freshness
target are acceptance requirements, not newly certified scheduler behavior.
See the [source semantics](guides-ingestion#govinfo-replay-and-reconciliation).

### Sealed Graph Repair Rehearsal

This command family is tooling/isolated validation only. Use the worker-capable
Python environment from the repository root. Confirm the recorded worker hold
and serving index/delete/failure counters before and after read-only capture.
Never use the ordinary graph-build command for this procedure; it publishes.

```bash
# New directories only; never reuse an incomplete or successful output directory.
uv run python scripts/stage_graph_repair.py capture --bundle /absolute/new/bundle
uv run python scripts/stage_graph_repair.py verify --bundle /absolute/new/bundle

# Supply an explicitly provisioned disposable cluster, NOT the serving endpoint.
uv run python scripts/stage_graph_repair.py rehearse \
  --bundle /absolute/new/bundle --output /absolute/new/rehearsal \
  --staging-url http://127.0.0.1:19397
```

Capture performs only search-store reads and local file writes; it does not
download CSVs, add mappings or publish pointers. A cluster UUID check rejects
the serving cluster even if supplied through a different URL. Rehearsal creates
and deletes only nonce-owned scratch indices on the different cluster, with
one primary shard and no replicas. It never accepts arbitrary restore targets.
The caller owns provisioning/stopping that disposable cluster; live search is
not stopped by these commands.

| Artifact | Contract |
| --- | --- |
| `manifest.json` | Final capture completion marker, typed config/counts, timestamp and SHA-256/size seals. |
| `state.json` | Source cluster UUID, physical mappings/settings/aliases and raw per-signal pointer images. |
| `source.jsonl` | Complete captured configured scope, with IDs, source, sequence numbers and primary terms. |
| Six CSVs | Frozen Congress 114 House/Senate members, roll calls and positions; no network refresh. |
| `repairs.jsonl`, `diffs.jsonl` | Exact candidate sources and reviewed before/after fields; unrelated metadata preserved. |
| `candidate-edges.jsonl`, `candidate-pointer.json` | Exported stage-only graph, sealed by the acceptance report. |
| `acceptance.json` | Written only after successful candidate checks, exact isolated rollback and scratch cleanup; binds the input manifest seal. |

Failed captures/rehearsals may retain partial local files but have no success
marker. Do not delete their contents indiscriminately or treat candidate files
alone as acceptance. Missing, changed, unexpected or symlinked bundle artifacts
fail verification. Checksums detect corruption/drift, not authorization or
signatures. Preserve bundles/reports locally rather than committing corpus data.

The full retained-input rehearsal passed with 12,621 source records, 1,824
Congress 114 repairs and 116,450 voting edges over Congresses 113-119; 48,655
edges carry searchable Congress 114 evidence. Original cloned source bodies
and all raw pointers were restored; owned scratch indices were removed.
Serving write counters stayed zero and all 19 original processes remained held.
This does not certify replica durability, current upstream freshness or a live
restore. Before any separately approved live repair, revalidate captured
document versions, aliases, pointers, backups and resource budgets.
Additive mapping fields cannot simply be removed for rollback.

### Bounded Live Schema and Source Repair

This is a separately approved operation, not part of the staging command.
The [source-repair CLI](https://github.com/hbeychaner/usa-congress-monitor/blob/3b96442115c49c2adf9ea4a4f3f882ce7ff39c99/scripts/repair_graph_sources.py) exposes only
`prepare`, `apply` and `rollback`; it cannot publish graph pointers.

```bash
# New evidence directory: full physical graph backup and different-cluster restore proof.
uv run python scripts/repair_graph_sources.py prepare \
  --bundle /absolute/sealed/bundle --rehearsal /absolute/accepted/rehearsal \
  --evidence /absolute/new/live-evidence --staging-url http://127.0.0.1:19397

# Only after explicit gate-two approval and worker/budget/precondition revalidation.
uv run python scripts/repair_graph_sources.py apply \
  --bundle /absolute/sealed/bundle --evidence /absolute/new/live-evidence

# Separate source rollback decision; additive mapping fields remain installed.
uv run python scripts/repair_graph_sources.py rollback \
  --bundle /absolute/sealed/bundle --evidence /absolute/new/live-evidence
```

`prepare` is read-only on serving Elasticsearch. It verifies the accepted
candidate seals and CSV derivation, exact source versions, cluster/topology/
pointer identity and exactly eight missing mapping paths. It streams the
**entire physical graph index**, including historical versions, to
`graph-before.jsonl` (default bound: 2,000,000 records), then restores and verifies
every raw source/ID/count on a fresh owned index on a different cluster. Bounded
real-time multi-get batches avoid loading the complete graph into memory.
Only successful restore and cleanup produce `repair-plan.json`.

`apply` revalidates the input/backup seals, every graph before-image/version,
the complete scoped source corpus, health and topology before any write.
It creates exclusive `repair-started.json`, adds only the approved mapping
properties, then replaces approved existing source IDs with sequence/primary-term
preconditions. Each acknowledged write is flushed/fsynced to
`repair-receipts.jsonl`. Any rejection or uncertain response stops the operation;
there is no success-shaped partial completion or automatic retry.
`repair-applied.json` appears only after exact whole-scope source verification,
unchanged unrelated versions, unchanged graph sources/versions/pointers and
the expected receipt identity set pass.

`rollback` restores only receipted source writes using exact body/version checks
and CAS. Its own fsynced `rollback-receipts.jsonl` allows an interrupted,
acknowledged rollback to resume under an advisory file lock. A lost response,
truncated journal, unknown write, changed pointer or concurrent source version
fails closed: inspect and explicitly reconcile rather than guessing ownership.
No live mapping is deleted, no index recreated and no alias changed. Mapping
rollback requires a separately approved reconstructed/restored-index cutover;
the isolated restore proves raw source/schema reconstruction, not replica,
alias-cutover or power-loss durability. Yellow health with available primaries
does not certify replica protection.


### Sealed Voting-Only Graph Promotion

The [promotion CLI](https://github.com/hbeychaner/usa-congress-monitor/blob/3b96442115c49c2adf9ea4a4f3f882ce7ff39c99/scripts/promote_voting_graph.py) is distinct from ordinary
graph builds. Its `stage`, `accept`, `publish` and `rollback` operations are
restricted to the gate-one voting candidate and the successfully applied
gate-two source repair. Keep the worker hold in effect throughout.

```bash
# New directory; installs create-only edges but does not publish a pointer.
uv run python scripts/promote_voting_graph.py stage \
  --bundle /absolute/sealed/bundle --repair-evidence /absolute/live-evidence \
  --candidate /absolute/accepted/rehearsal --output /absolute/new/promotion

# After real read-only shadow API/browser acceptance, seal its measured report.
uv run python scripts/promote_voting_graph.py accept \
  --bundle /absolute/sealed/bundle --repair-evidence /absolute/live-evidence \
  --output /absolute/new/promotion \
  --browser-report /absolute/new/promotion/browser-before.json

# Revalidates source versions, history, candidate receipts and serving evidence.
uv run python scripts/promote_voting_graph.py publish \
  --bundle /absolute/sealed/bundle --repair-evidence /absolute/live-evidence \
  --output /absolute/new/promotion

# Separate rollback decision: restores the raw old voting pointer, not sources.
uv run python scripts/promote_voting_graph.py rollback \
  --bundle /absolute/sealed/bundle --repair-evidence /absolute/live-evidence \
  --output /absolute/new/promotion
```

`stage` verifies frozen CSV derivation, exact acknowledged repaired-source
versions, original pointer/topology identity, accepted candidate seals and the
complete historical graph. It validates every voting edge before writing:
unique computed IDs, distinct endpoints, finite bounded scores, vote-count
consistency and full Congress scope. A version collision is rejected.
Create-only bulk actions prevent overwriting existing IDs. After refresh, every
candidate body/version is captured in `voting-staged-documents.jsonl`; complete
history/source preservation and exact searchable nested Congress counts must
pass before `voting-staged.json` is written. A partial failure leaves an
unpublished orphan and exclusive evidence, never a success marker. Do not retry
blindly or delete it without separately reviewing identity/ownership.

Before publication, serve the real API against those physical edges using a
read-only, voting-pointer-pinned container; other signals retain their original
pointers. Do not mock members, edges or analysis statuses. In `frontend/app`,
run the opt-in `live-voting.spec.ts` against an unused local API/preview port:

```bash
BROWSER_BASE_URL=http://127.0.0.1:4176 \
BROWSER_API_BASE_URL=http://127.0.0.1:18400 \
GRAPH_VOTING_ACCEPTANCE_MEMBER=MEMBER_FROM_PROMOTION_PLAN \
GRAPH_VOTING_ACCEPTANCE_VERSION=VERSION_FROM_PROMOTION_PLAN \
PLAYWRIGHT_JSON_OUTPUT_NAME=/absolute/new/promotion/browser-before.json \
npm run test:browser -- live-voting.spec.ts --reporter=list,json
```

The test selects Congress 114 through the UI and requires the exact graph
version, available voting analysis, a rendered canvas, finite scores, positive
voting links and no browser errors at desktop 1280x900 and narrow 320x740.
`accept` parses the actual Playwright report and its embedded API response for
both viewports; failed/skipped/retried/missing/wrong-version results cannot
be accepted. Its report seal is bound to the exact staged graph. This is
observed serving acceptance, not corpus freshness or global completeness.

`publish` uses the original raw voting pointer's sequence/primary-term CAS,
not the ordinary unconditional publication method. It saves the acknowledged
new pointer and then rechecks all historical bodies/versions, candidate receipts,
source versions, sibling pointers and aliases before `voting-promoted.json`.
An interrupted/lost response never establishes rollback ownership. Intent and
receipt files are exclusive and fsynced; failures require explicit reconciliation,
not automatic retry. `rollback` requires the acknowledged promoted pointer and
CAS-restores the exact original raw source. Both old and candidate edges remain;
there is no pruning, source rollback, alias cutover or worker restart.
Repeat the real API/browser check without pointer pinning after publication.


## Controlled Pipeline Acceptance

The [contracts workflow](https://github.com/hbeychaner/usa-congress-monitor/blob/3b96442115c49c2adf9ea4a4f3f882ce7ff39c99/.github/workflows/contracts.yml) runs explicitly
selected synthetic suites against disposable Elasticsearch 9.3.1 and Redis 7.
It does not run the broader integration directory, which includes upstream API
tests. Never point these suites at production or an existing source-data cluster.
The query-budget fixture requires an empty cluster and creates canonical aliases;
the other fixtures own UUID-prefixed indexes, streams, and an ingest pipeline.
SQLite ledgers/archives live in pytest temporary directories. Cleanup removes only
fixture-owned service objects, not source records or other Redis keys.

For local reproduction, choose unused loopback ports and unique container names.
These example names must refer only to services you create for this test:

```sh
docker run -d --name congress-acceptance-es --cpus=1 --memory=1536m \
  -p 127.0.0.1:19393:9200 \
  -e discovery.type=single-node -e xpack.security.enabled=false \
  -e xpack.ml.enabled=false -e http.max_content_length=8mb \
  -e 'ES_JAVA_OPTS=-Xms512m -Xmx512m' \
  docker.elastic.co/elasticsearch/elasticsearch:9.3.1
docker run -d --name congress-acceptance-redis --cpus=0.5 --memory=192m \
  -p 127.0.0.1:16393:6379 redis:7-alpine \
  redis-server --save '' --appendonly no --maxmemory 96mb \
  --maxmemory-policy noeviction
curl --retry 30 --retry-all-errors --retry-delay 2 --max-time 10 --fail \
  'http://127.0.0.1:19393/_cluster/health?wait_for_status=yellow&timeout=5s'
docker exec congress-acceptance-redis redis-cli ping
```

Run only the safe selectors below. The HTTP limit and
`PERSPECTIVE_PUBLICATION_TEST_MAX_BYTES` must match: 8 MiB / 8,388,608 bytes.
Do not export a global integration opt-in and then run all integration tests.

```sh
RUN_INTEGRATION_TESTS=1 \
PIPELINE_TEST_SEARCH_URL=http://127.0.0.1:19393 \
PIPELINE_TEST_REDIS_URL=redis://127.0.0.1:16393/0 \
INDEXING_TEST_URL=http://127.0.0.1:19393 \
TOPIC_PUBLICATION_TEST_URL=http://127.0.0.1:19393 \
GRAPH_PUBLICATION_TEST_URL=http://127.0.0.1:19393 \
PERSPECTIVE_PUBLICATION_TEST_URL=http://127.0.0.1:19393 \
PERSPECTIVE_PUBLICATION_TEST_MAX_BYTES=8388608 \
QUERY_READS_TEST_URL=http://127.0.0.1:19393 \
uv run pytest -q \
  tests/integration/test_pipeline_failures.py \
  tests/integration/test_indexing_projection.py \
  tests/integration/test_topic_publication_integration.py \
  tests/integration/test_graph_publication_integration.py \
  tests/integration/test_perspective_publication_integration.py \
  tests/integration/test_query_reads_integration.py \
  -W error::UserWarning
```

After testing, stop/remove only your disposable containers and their volumes:

```sh
docker stop congress-acceptance-es congress-acceptance-redis
docker rm -v congress-acceptance-es congress-acceptance-redis
```

### Recovery Ownership

These are distinct responsibilities, not five interchangeable retry systems.

| State/boundary | Owner and action | Guard/evidence |
| --- | --- | --- |
| Broker delivery/worker loss | Celery late acknowledgement/redelivery; `JobStore.mark_running` claims the durable job. | Duplicate terminal/active claims skip. Redelivery is not evidence that a source task completed. |
| Raised task failure | `TaskRetrier` records the failure; `FailureClassifier` schedules only transient retries. | A permanent bulk rejection leaves every contributing owner failed, its stream entries unacknowledged, and the archive intact. |
| Silent RUNNING/RETRYING row | `JobRecoveryService` checks stale heartbeats and worker liveness under one Redis lock, then requeues/dispatches. | Live jobs are touched, analytics attempts are bounded; terminal failed analytics are not automatically restarted. |
| Orphan QUEUED row | The same recovery sweep redispatches stale jobs. | Separate ingest age, bounded batches, index queue-depth watermarks, and active GovInfo batch ownership prevent indiscriminate resubmission. |
| Redis pending entry | `RedisRecordStream` reclaims abandoned entries with `XAUTOCLAIM`; `StreamIndexer` retries the whole failed buffer. | A single shared `bulk_upsert` boundary raises on any item rejection before acknowledgement. Successful writes may be replayed idempotently. |
| Missing/trimmed stream body | `IndexJobRunner` invokes `ArchiveReplayer` when stream count is insufficient and pending count is zero. | The archive replay count must independently satisfy the expected snapshot count; stream and replay counts cannot be added because they may overlap. |
| Permanent rejected source | The existing FAILED ledger row and retained pending entries/archive are the disposition. | Error text includes all returned rejected IDs/index/status/reasons. Correct the cause and explicitly requeue; no new quarantine database, acknowledgement, source deletion or automatic retry is introduced. |

`bulk_upsert` now raises for partial failure instead of returning `errors=True`.
Successful return dictionaries retain their previous fields. Every production
caller uses the same boundary, so graph publication, Voteview counts, archive
completion and reconciliation reporting cannot accidentally ignore rejection.
This does not make a multi-item bulk atomic: successful items remain written,
and replay converges without treating that partial success as batch completion.

### Manual Serving Repair Safety

For presence-based historical recovery, first follow
[existence-first reconciliation](guides-ingestion#reconcile-existing-data-before-historical-acquisition).
Missing modern completeness evidence alone does not authorize re-downloading or
repairing an existing bill. The procedure below is for separately approved
changes to existing fields, not routine replay of already indexed identities.

Ordinary bill `bulk_upsert` uses additive merging with conflict retries; it is
not a version-conditional repair boundary. Never replay a staged candidate over
serving data with unconditional replacement.

For an explicitly approved bounded repair, retain checksummed original sources
and their sequence/primary terms, audit archive identities and versioned proof,
then compare real projections in an owned unaliased shadow index. Confirm
mapping compatibility, field preservation, stale-version rejection and
conditional rollback before changing serving rows. Refresh drained consumers
when the evidence schema has changed, then verify a live API canary.

A legacy count/URL descriptor is not a collection record. Ordinary additive
merging can mix it into an expanded record list; such a mixture must not be
certified complete. In an explicitly bounded repair, expand only a pure
descriptor whose bill/collection URL and count agree with a fully audited fresh
list, retaining the original descriptor in the sealed before-image. Extra fields,
real collection records, changed targets or count disagreements require explicit
conflict review, not replacement by assumption. Verify empty collections
explicitly and recheck all collection proof after projection. This procedure does
not change the default application's merge policy.

Apply only the accepted merged sources, conditional on their original versions.
Persist and fsync an intent before submission and the exact returned
acknowledgement afterward, including durable journal directory entries. Do not
blindly retry an uncertain write. An intent without acknowledgement requires
explicit reconciliation; any unexpected content/version or topology change
stops repair. Before resumption, verify acknowledged rows against their recorded
versions and untouched rows against their originals. Finish with exact readback
and API checks, without changing unrelated aliases or publication state.
Repair evidence is distinct from acquisition progress and job-ledger outcomes;
neither repaired documents nor legacy hydration labels prove an entire upstream
scope complete.

Use the configured API mount (`/api/v1` by default) for canary and final detail
checks. A missing route is not a reason to repeat an acknowledged write. Keep
endpoint configuration separate from sealed repair implementation and bind a
successful canary to the accepted plan and acknowledged source digest before
bulk continuation. Verify actual exposed collection content and hydration proof,
not just HTTP status or counts; source readback covers fields the DTO omits.
Retire only the exact owned, unaliased shadow after complete source/version and
API verification, retaining before-images, accepted candidates and journals.

Compare API values using the actual DTO's nullable/default semantics, while
retaining exact raw-source readback. Omitted text is not necessarily a stored
empty string. An omitted collection can match an empty API list only when
independently retrieved, versioned proof and normalized count validation certify
zero entries. Never turn unknown or nonzero missing data into a successful empty
result, or silently materialize missing fields in accepted sources.

### Failure Boundaries Covered

| Boundary | Executed application behavior |
| --- | --- |
| Mixed bulk success/failure | A real ingest pipeline rejects one of two documents sharing a bulk. The other document exists, both owners fail, and neither stream entry is acknowledged. |
| Abandoned pending entries | Redis `XCLAIM` ages pending IDs without sleeps; a fresh production `StreamIndexer` reclaims them with `XAUTOCLAIM`, retries both documents, and acknowledges only after success. Repeated draining creates no duplicates. |
| Archive handoff interruption | The fixture constructs the committed-archive/unpublished-stream state; the real `IndexJobRunner` restores both records and completes the durable job. |
| Trimmed/lost stream | Pending bodies are trimmed, or only the fixture-owned stream is deleted. The real runner clears reclaimable ghost entries and restores records from the archive. |
| Duplicate terminal delivery | A fresh runner skips a succeeded ledger claim; records and the terminal ledger row remain unchanged. |
| Incomplete archive | Expected counts cannot be satisfied; the runner raises rather than reporting success, including an archived record already counted from the stream. |
| Permanent batched rejection | Actual bulk rejection leaves every owner FAILED with rejected IDs in the ledger, no automatic retry, all entries pending, and source archives retained. |
| Killed writer and SQLite restore | A spawned writer commits a claim, archive records, and progress while keeping the ledger WAL open. The backup API captures both stores; SIGKILL stops the writer. Newer original files are preserved, snapshots restore to the original paths, and the real recovery service/index runner finishes archive replay without rerunning terminal work. |
| Projection/publication | Existing suites cover missing explicit targets, text arrival orders, partial topic writes, publication CAS/rollback, graph refresh/write failures, perspective write/HTTP-size rejection, and source preservation. |
| Measured query budgets | Existing real-index cases check the 100-hit activity page and response below 50,000 bytes, stable sorting, grouped search, and complete-or-reject vote joins. |

Most cases construct interrupted handoff states or inject server-side rejections.
The restore case really kills a writer process after committed writes, but it
does not kill a Celery task/source fetcher mid-execution or simulate power loss.
Worker-liveness and queue-depth probes are injected in that case; recovery uses
the real SQLite ledger/Redis lock and dispatcher, with transport recorded rather
than sending a source job. Paired backups are captured at a quiescent checkpoint.
RabbitMQ restart/redelivery, Elasticsearch/model snapshots, and a full-system
backup/restore drill remain outside this gate.
Durable admission/retry/cancellation/recovery is separately checked by existing
SQLite-backed unit tests in the same workflow. Production alias cutover/rollback,
image/resource/queue-routing release smoke (below), full restore, and
sustained-operation acceptance remain separate checks. No deployment is
authorized by passing this suite alone.

The opt-in pipeline fixture accepts `PIPELINE_TEST_SEARCH_URL`,
`PIPELINE_TEST_SEARCH_API_KEY` (optional for an authenticated search endpoint)
and `PIPELINE_TEST_REDIS_URL`. Supply credentials through the process environment,
never a committed command or file. The fixture creates UUID-owned
`pipeline-acceptance-*` indices/pipelines and scoped stream keys, and removes only
its own resources. Use a separate Redis database for the drill; never point a
test that flushes a database at application Redis. This fixture does not restart
the shared broker or search service.


## Release Image and Routing Acceptance

The existing **API contracts** workflow exposes **Run workflow** for manual
pre-release acceptance. The user selected this policy because rebuilding the
full Python/NLP image is expensive. Queue/deployment unit checks still run on
every push and PR; the manual image job depends on the normal contracts gate.
It has a 45-minute timeout, builds both production Dockerfiles locally, and never
logs into a registry, publishes images, deploys, or starts Beat.

Local reproduction from the repository root:

```sh
docker build --target api -f Dockerfile.prod -t congress-release-backend:smoke .
docker build -f Dockerfile.prod -t congress-release-worker:smoke .
docker build -f frontend/app/Dockerfile.prod \
  -t congress-release-frontend:smoke frontend/app
docker pull rabbitmq:3.13-alpine
UV_PROJECT_ENVIRONMENT=tmp/release-smoke-env \
  uv sync --frozen --only-group release
RUN_INTEGRATION_TESTS=1 \
RELEASE_TEST_BACKEND_IMAGE=congress-release-backend:smoke \
RELEASE_TEST_WORKER_IMAGE=congress-release-worker:smoke \
RELEASE_TEST_FRONTEND_IMAGE=congress-release-frontend:smoke \
UV_PROJECT_ENVIRONMENT=tmp/release-smoke-env \
  uv run --frozen --only-group release python -m pytest -q \
    tests/integration/test_release_images.py -W error::UserWarning
```

The separate environment avoids replacing the development environment. The
`release` dependency group installs only the host test driver, not training/NLP
packages. Application startup and worker imports execute inside the built images.
The opt-in `api` target excludes the `analysis` dependency group. The default,
last `analysis` target retains the full worker/training stack; existing build
and deployment commands therefore keep their previous capabilities. Both retain
spaCy, the same pinned English model and NumPy for query normalization. Do not
run a worker using the API-only image. No live image selection is changed by
these tests. Allow substantial free disk for the full image and build layers.
Image sizes are logged rather than substituted for an application resource SLA.

The fixture creates a UUID-named **internal** Docker network and bounded
containers: API/worker 1 CPU and 1,536 MiB each, nginx 1 CPU/128 MiB, RabbitMQ
1 CPU/512 MiB. It publishes no host ports, mounts no source data, generates
throwaway broker credentials, and removes only its containers, anonymous volumes,
and network on success or failure. The probe is streamed over stdin, not installed
into or copied into the runtime image.

| Check | Required outcome |
| --- | --- |
| API default command | Honors a nondefault Cloud Run `PORT`; `/health` is 200 with the expected model. |
| Unavailable dependency | Unreachable synthetic search endpoint makes `/ready` return typed 503, not readiness success. |
| Runtime resources | The image loads every packaged mapping family and contains no retained uv installer cache; running containers have the exact configured CPU/memory caps and are not OOM-killed. |
| Serving/analysis boundary | The API image has no installed or loaded BERTopic, Sentence Transformers, SciPy, scikit-learn or PyTorch. The full image retains all five; real spaCy normalization and OpenAPI hashes match between the images. A fresh-process unit regression also rejects direct training imports by the API/submission CLIs in a full environment. |
| nginx | Serves the compiled SPA and deep-link fallback, immutable JavaScript assets, and 404 for missing assets rather than successful SPA HTML. The production bundle has no localhost API fallback. |
| AMQP delivery | The actual `JobDispatcher` and Celery app publish every `JobKind`; the probe receives and acknowledges each exact task envelope from its expected queue **before any worker starts**. No source/analytics task executes. |
| Worker | A real singleton prefork worker registers every dispatched task, reports exactly one child process, and consumes all configured queues on the disposable broker. |
| Deployment parity | Unit checks cover both Compose files' consumer coverage and analytics bounds/shared ledger; all job kinds also check immediate/delayed dispatch with overridden queue names. |

This is a low-load startup/routing smoke, not the complete deployed worker
topology, an ingest/training execution, throughput/peak-memory benchmark, broker
crash/redelivery drill, backup restore, or production cutover. The existing
deployment configuration is not started. Passing the manual gate does not
authorize a deployment.
