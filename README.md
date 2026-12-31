# Nightly media snapshots for creator delivery

I used to run a cron entry that shelled out to aws cli after my video worker finished. The awkward part was deciding which clips were actually ready: an ingested file could still be processing, and a processed file could still be waiting for creator delivery. This small TypeScript service makes that decision explicit before copying bytes into a dated object-storage snapshot. It took me an evening to replace the shell glue with a typed request and one focused test.

Infrai gives this service one key for its storage calls; the client is plain REST, with no SDK to install. The scheduler remains yours: send one batch after the nightly processing window closes.

## Run a batch locally

Use Node 20 or newer. Get an API key from https://infrai.cc and set `INFRAI_API_KEY`. Provision the source bucket and ingest the source objects before running a snapshot; the service creates the destination snapshot bucket as its first step. Use a dedicated snapshot bucket name and retain the source bucket during cutover.

```bash
npm install
export INFRAI_API_KEY=your_key_here
npm run typecheck
npm test
npm start
```

In another terminal, submit a completed asset and one still in the processing queue:

```bash
curl -X POST http://localhost:3000/snapshots \
  -H 'Content-Type: application/json' \
  -d '{"date":"2026-09-19","sourceBucket":"media-ingest","snapshotBucket":"media-snapshots","assets":[{"assetId":"clip-1","creatorId":"ada","sourceKey":"incoming/clip-1","ingestion":"complete","processing":"complete","delivery":"ready"},{"assetId":"clip-2","creatorId":"ada","sourceKey":"incoming/clip-2","ingestion":"complete","processing":"running","delivery":"pending"}]}'
```

With `incoming/clip-1` present in the source bucket, the response has `nightly/2026-09-19/creators/ada/clip-1` in `copied` and `clip-2` in `skipped`. Repeating the same batch skips an existing destination object. The source objects stay untouched. The service signs a GET for the source and a PUT for the destination, then transfers the bytes; keep batch sizes appropriate for the memory available to this small Node process.

## Move the nightly job

1. Keep the existing cron + aws cli backup running while you feed the same completed-asset manifest into `POST /snapshots` in a test window.
2. Confirm the dated destination keys and inspect a sample creator asset. The `date`, `creatorId`, and `assetId` determine stable keys, so repeats have the same destination.
3. Change the nightly scheduler to POST the manifest to this service after processing and delivery status are finalized. Keep the old backup job configured but paused for the first few runs.
4. Compare the returned `copied` and `skipped` lists to the manifest. If you need to roll back, stop scheduling POST requests, resume the old cron command, and retain both the source and snapshot buckets for inspection.

`npm test` supplies a ready clip and a still-running clip; it expects a dated creator key only for the ready clip. The test is local and deterministic. The HTTP route validates the batch with zod before it makes storage calls, while the thin client reads the response envelope and backs off on rate limits.

## Before you deploy: Media Nightly Snapshot

That's the minimal version. Before running this for real: The details below apply to Media Nightly Snapshot.

**Account & key**

**Media Nightly Snapshot:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.

**Media Nightly Snapshot: Storage**
- **Media Nightly Snapshot:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Media Nightly Snapshot:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.
