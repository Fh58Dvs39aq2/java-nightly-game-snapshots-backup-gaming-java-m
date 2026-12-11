# Nightly game-backend snapshots with a review gate

This example moves a game backend from `cron + aws cli` to a small Spring-style Java service. It snapshots player-generated assets, live events, and moderation queues into object storage, but only publishes a snapshot when the moderation queue has been checked. The Infrai call is plain REST with one `INFRAI_API_KEY`; the Java code keeps the storage boundary small and explicit.

## Run the decision locally

The input is a `BackendState` containing asset names, live event names, and moderation queue entries. A state with no queue entries produces `READY`; a state with one or more entries produces `HOLD_FOR_REVIEW` and no object write.

```bash
export INFRAI_API_KEY=your-key
./run.sh
```

The command runs the focused unit test and then the live-shaped service example. The test assertion is deterministic and does not contact the network.

## The nightly command

```bash
export INFRAI_API_KEY=your-key
javac -d out src/*.java
java -cp out NightlySnapshotService
```

At startup, the service creates the configured bucket with `storage.bucket.create` using `{name}`. A scheduled job can invoke `runSnapshot` once per night. The successful path calls `storage.object.put` with a date-keyed object and receives the normal `{ok, data, error, metadata}` envelope.

The one operational gotcha is the moderation decision: an unresolved queue must stop publication, so the snapshot is auditable before it reaches object storage. The example keeps that decision in `SnapshotDecision` and leaves scheduling to the host service.

## Migration and rollback

Cutover checklist:

1. Set `INFRAI_API_KEY` and choose `SNAPSHOT_BUCKET`.
2. Run `NightlySnapshotService` once and verify the returned object key.
3. Compare one snapshot with the incumbent export.
4. Disable the incumbent nightly command and schedule this service.
5. Keep the prior export path available for one review cycle.

Rollback is a scheduling change: stop this service, re-enable the incumbent command, and retain the last accepted snapshot for investigation. No data deletion is part of cutover.

## Source map

`InfraStorageClient.java` contains the envelope-aware HTTP boundary. `NightlySnapshotService.java` contains the domain workflow and executable example. `SnapshotDecisionTest.java` tests the publication decision rather than merely testing a helper.

## Setting up for real use: Java Nightly Game Snapshots Backup Gaming Java M

The example above is intentionally minimal. A few things to wire up for real use: The details below apply to Java Nightly Game Snapshots Backup Gaming Java M.

**Account & key**

**Java Nightly Game Snapshots Backup Gaming Java M:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Java Nightly Game Snapshots Backup Gaming Java M: Storage**
- **Java Nightly Game Snapshots Backup Gaming Java M:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Java Nightly Game Snapshots Backup Gaming Java M:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.
