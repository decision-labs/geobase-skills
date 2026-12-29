---
name: geobase-worker-csv-zip-import
description: "Create and validate csvZipImport worker jobs for gzip/zip CSV COPY, including 1-of-N chunks. Triggers on csvZipImport, CSV gzip zip import, chunked CSV append, preserve CSV headers, the_geom_webmercator."
metadata:
  author: geobase
  version: "0.1.0"
---

# Worker: CSV zip / gzip import

## When to use this skill

- Load tabular CSV from a worker-reachable `.csv.gz`, `.zip` of CSV, or `.csv` URL via `csvZipImport`
- Preserve quoted source headers and every geometry column (`the_geom` and `the_geom_webmercator`)
- Append 1-of-N compressed chunks into one existing schema/table
- **Not** for GIS files (shapefile zip, GeoJSON, GeoPackage, KML) — those stay on `ogr2ogrImport`
- **Not** for local `ogr2ogr` / `\copy` on the user's machine (`@geobase-project-db-data-import`)
- **Not** for OSM or Overture AOI jobs

Public contract: https://docs.geobase.app/reference/worker-jobs and `{WORKER_BASE_URL}/doc`.

## Secrets (human in the loop)

Worker HTTP needs **`GEOBASE_SERVICE_ROLE_KEY`** (local worker) or an org **Services API key** (shared pool). Agents cannot obtain either. Ask the user to put them in a gitignored **`.env.secrets`**. Do not paste keys in chat. See `@geobase` → **Secrets (human in the loop)**.

Shared-pool jobs also need `projectTarget` (`projectRef`, plus DB/service credentials as required by the pool). Studio injects this. Poll responses redact `projectTarget` secrets.

## Required inputs

- `@geobase` → private-beta / Studio path if CLI unavailable
- `project_ref`
- Worker-reachable `inputUrl` (signed Storage `imports` URL, or another URL the worker can fetch)
- Destination `schema` that **already exists** (default `public`; worker never CREATE SCHEMA)
- `tableName` when it cannot be inferred from the CSV filename
- Chunk fields when the object is split: `jobGroupId`, `chunkIndex`, `chunkCount`

## Base URL

Use the shared worker API. k8s staging **project hosts have no `/worker` route** (`https://{ref}.k8s.staging.geobase.app/worker` is 404). Live staging loads used:

```text
WORKER_BASE_URL=https://services.geobase.app/worker
```

Prefer `{WORKER_BASE_URL}` from `@geobase` / [Worker API](https://docs.geobase.app/reference/worker-api). Studio proxy: `POST /api/projects/{ref}/jobs/csvZipImport`.

## Size and upload

- Storage object cap is **50 MiB**. Keep each uploaded chunk under that.
- Objects over 50 MiB must be **chunked**, or fetched from a worker-reachable URL that is **not** Storage.
- Studio client upload may still advertise a higher cap; treat 50 MiB as the Storage limit.
- On k3s staging, TUS create `Location` may leak `:8000` (`http://{host}:8000/...`). Rewrite to public HTTPS (`https://{host}/storage/v1/upload/resumable/...`) before PATCH. Related: decision-labs/geobase#1002.

## Procedure

1. Confirm schema exists and `tableName` is a valid identifier (letters/digits/underscores, max 63). Do not use reserved names `import_chunks` or `import_csv_chunks`.
2. Collision check: `create` fails if the table exists; use `replace` only with user approval.
3. Choose one file vs chunks:
   - One object under 50 MiB (or a non-Storage URL): omit chunk fields.
   - Larger table: split into N gzip/zip CSV files. All chunks share `jobGroupId`. Send `jobGroupId`, `chunkIndex`, and `chunkCount` together. Chunked zips must contain a **single** CSV (`data` picks one member).
4. Modes: chunk 1 (or unchunked default) is `create` or `replace`. Later chunks default to `append` and must append. Append requires an exact CSV header match.
5. Submit `POST ${WORKER_BASE_URL}/jobs/csvZipImport` with JSON only. File bytes never POST to `/jobs/{task}`.
6. Poll `GET ${WORKER_BASE_URL}/jobs/csvZipImport/{job_id}` until `success` or `failed`. For chunks, poll until the last job reports `groupComplete: true`.
7. Validate `COUNT(*)`, quoted headers, and that both geometry columns are typed `geometry` when present.

### Unchunked example

```bash
curl -sS -X POST "${WORKER_BASE_URL}/jobs/csvZipImport" \
  -H "apikey: ${GEOBASE_SERVICE_ROLE_KEY}" \
  -H "Authorization: Bearer ${GEOBASE_SERVICE_ROLE_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "inputUrl": "https://example.com/forecast.csv.gz",
    "tableName": "forecast",
    "schema": "public",
    "mode": "create",
    "projectTarget": { "projectRef": "'"${GEOBASE_PROJECT_REF}"'" }
  }'
```

### Chunk 2 of 3

```json
{
  "inputUrl": "https://example.com/forecast.part2.csv.gz",
  "tableName": "forecast",
  "schema": "public",
  "mode": "append",
  "jobGroupId": "forecast-load-1",
  "chunkIndex": 2,
  "chunkCount": 3
}
```

If `idempotencyKey` is omitted on a grouped job, the worker derives:

```text
{jobGroupId}:{tableName}:{chunkIndex}:{sha256(source bytes)[:16]}
```

Re-POST of the same key skips COPY (`skipped: true`). A reused key on a different table, or the same `jobGroupId` + `chunkIndex` with a different key, fails.

## Load behaviour

- Unpack zip/gzip, then Postgres `COPY` into `{schema}.{table}`. Columns start as `text`; detected geometry columns are converted in the same destination transaction.
- Quoted source headers are kept (`Name` stays `Name`).
- A zip of several CSVs can create several tables unless `data` picks one. Several files for one table are chunks, not extra tables.
- A caller `idempotencyKey` is rejected on a multi-CSV zip.
- Chunk ledger is `geobase_worker.import_chunks` on the **worker control database**, not the tenant project DB.

## Success metadata

`tableName`, `schema`, `rowCount`, `copied`, `sourceBytes`, `format`, `columns`, `geometryColumns`, `tables`, `skipped`, `jobGroupId`, `chunkIndex`, `chunkCount`, `idempotencyKey`, `groupAppliedChunks`, `groupComplete`, `groupRowCount`.

## ogr2ogrImport envelope

PR follow-up extended the same 1-of-N fields to `ogr2ogrImport` for CSV/GeoJSON row files. Live staging gzip CSV tables were loaded with **`csvZipImport`**, not ogr2ogr. Do not treat ogr2ogr chunking as live-verified unless you re-check it.

## Failure handling

- 404 on `{project-host}/worker` → use the shared worker base
- Storage 413 / over 50 MiB → chunk or use a non-Storage URL
- TUS PATCH connection refused on `:8000` → rewrite Location to HTTPS
- Partial chunk group → inspect `groupAppliedChunks`; replay the missing index with the same key
- Header mismatch on append → stop; do not invent a new table
- Preserve failed `job_id` and truncated `result`

## Related skills

- `@geobase-project-db-data-import` — local files via ogr2ogr / `\copy`
- `@geobase-worker-osm-import` / `@geobase-worker-overture-import` — AOI imports
- `@geobase` — secrets, project ref, routing
