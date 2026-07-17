---
name: geobase-worker-srai-embeddings
description: "Create GeoEmbeddings tables from OSM + H3 via createSraiEmbeddings (CountEmbedder, Hex2Vec, GeoVex). Triggers on SRAI, OSM embeddings, H3 embeddings, CountEmbedder, Hex2Vec, GeoVex, createSraiEmbeddings — not satellite/raster GeoAI."
metadata:
  author: geobase
  version: "0.3.0"
---

# Worker: SRAI GeoEmbeddings (OSM + H3)

## When to use this skill

- Submit or debug a `createSraiEmbeddings` worker job
- Build **vector / OSM-feature** embeddings on an H3 grid (SRAI), stored as a `geoembeddings.*` table
- After `@geobase-embeddings-create-via-workers` confirms worker-first creation

**Not this skill:** raster / satellite / GeoTIFF / DINOv* jobs → `@geobase-worker-geoai-embeddings` (`createGeoEmbeddings`).

Docs: [Automated SRAI pipeline](https://docs.geobase.app/guides/srai/automated_srai_pipeline)

## What SRAI produces

| Pipeline `fitterArgs.modelName` | Catalogue / registry id | Notes |
| ------------------------------- | ----------------------- | ----- |
| `count` | `srai-count-osm-v1` | CountEmbedder; dimension = OSM tag columns for the run |
| `hex2vec` | `srai-hex2vec-osm-v1` | Trains Hex2Vec on the fly |
| `geovex` | `srai-geovex-osm-v1` | Trains GeoVex on the fly; needs enough OSM features |

Regionalizer today: **H3 only** (`regionalizerArgs.dgg.kind: "h3"`). S2 is rejected by the worker schema.

## Secrets (human in the loop)

Worker HTTP needs **`GEOBASE_SERVICE_ROLE_KEY`**. Agents cannot obtain it. Ask the user to put it in a gitignored **`.env.secrets`** (or equivalent). Do not paste keys in chat. See `@geobase` → **Secrets (human in the loop)**.

## Required inputs

- `@geobase` → private-beta / Studio path if CLI unavailable
- `project_ref`
- `GEOBASE_SERVICE_ROLE_KEY` in local secrets file
- Payload: `tableName` + `pipeline` (+ optional `uploadArtifactsToStorage`, `pretrainedModelRunId`, `ownerUuid`)

## Pipeline shape (wire payload)

```json
{
  "tableName": "srai_berlin_count_v1",
  "pipeline": {
    "dataLoaderArgs": {
      "query": "Berlin, Germany",
      "filter": "base_osm"
    },
    "regionalizerArgs": {
      "dgg": { "kind": "h3", "resolution": 9 },
      "query": "Berlin, Germany"
    },
    "fitterArgs": {
      "modelName": "count"
    }
  },
  "uploadArtifactsToStorage": false
}
```

Rules:

- `dataLoaderArgs.query` and `regionalizerArgs.query` must match (place string **or** GeoJSON object).
- `filter` is one of:
  - preset string: `hex2vec` | `base_osm` | `geofabrik`
  - grouped: `{ "presetId": "base_osm"|"geofabrik", "fullGroups": [...], "partialGroups": { ... } }`
  - flat: `{ "filterValues": { "amenity": ["school"] } }`
- Table name: `^[a-z][a-z0-9_]{0,62}$`
- Prefer small AOI + moderate H3 resolution (e.g. 9) for first runs.

## Procedure

1. Session / project: `geobase-cli whoami`, `geobase-cli projects refs` (or Studio `project_ref`).
2. Env: `geobase-cli projects env <ref> --persona web --format dotenv` for non-secrets; user sources `.env.secrets` for service role.
3. Validate model intent against registry ids above (and Studio/worker model list). Payload uses short names (`count` / `hex2vec` / `geovex`); catalogue rows use `srai-*-osm-v1`.
4. Catalogue collision check via `@geobase-embeddings-catalogue-management` — do not overwrite an existing table name.
5. Capacity: `GET https://${GEOBASE_PROJECT_REF}.geobase.app/worker/capacity` with `apikey` + `Authorization: Bearer` = service role. Read `maxH3Cells`.
6. Estimate H3 cells from AOI + resolution; if over `maxH3Cells`, stop and ask the user for an approved smaller AOI / lower resolution. Never silently change the payload.
7. Submit: `POST https://${GEOBASE_PROJECT_REF}.geobase.app/worker/jobs/createSraiEmbeddings`
8. Poll: `GET .../worker/jobs/createSraiEmbeddings/<job_id>` — 5s then backoff (10s / 20s / 30s). OSM extract + Hex2Vec/GeoVex fit can run a long time; only fail on `failed` or repeated timeouts.
9. On `success`: confirm `geoembeddings.<tableName>` and catalogue entry; then apps use `@geobase-embeddings-rpc-applications` (`similarity_search`, etc.).

### Submit rule (mandatory)

Only submit when capacity check passed, estimated cells ≤ `maxH3Cells`, table checks passed, and model/filter match user intent.

## Failure handling

- Auth → login / refresh service role in `.env.secrets`
- Schema errors → fix `pipeline` (matched queries, H3-only dgg, valid filter)
- GeoVex feature-count errors → richer OSM filter / larger AOI or switch to `count` / `hex2vec`
- Overpass / OSM flakiness → smaller AOI, retry once
- Stalled job → keep polling with backoff before resubmit

## Related skills

- `@geobase-embeddings-create-via-workers` — routing before submit
- `@geobase-worker-geoai-embeddings` — raster GeoTIFF embeddings
- `@geobase-embeddings-catalogue-management` — list / visibility / delete
- `@geobase-embeddings-rpc-applications` — query embeddings after create
- `@geobase-embeddings-troubleshooting`
