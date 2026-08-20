---
name: geobase-worker-create-3d-tiles
description: "Create and validate create3dTiles worker jobs. Triggers on 3D Tiles, pg2b3dm, i3dm.export, PostGIS buildings to glTF tileset, OGC 3D Tiles 1.1 — not live MVT or PMTiles."
metadata:
  author: geobase
  version: "0.1.0"
---

# Worker: Create 3D Tiles

## When to use this skill

- Tile one **3D PostGIS table** to [OGC 3D Tiles 1.1](https://www.ogc.org/standard/3dtiles/) (glTF 2.0 content) via `create3dTiles`
- Batched meshes (`POLYGON Z` / `MULTIPOLYGON Z` / `POLYHEDRALSURFACE Z` / `TIN`) with pg2b3dm **2.27.0** — including 3DBAG LoD1.2 and LoD2.2. Same `create3dTiles` job; not a new worker type.
- Instanced points (`POINT Z`) with i3dm.export **2.18.1** + a glTF model in Storage
- Studio path: **Tile Server → Tables → Create 3D Tiles** (batched; instanced still uses the API)
- **Not** live 2D vector MVT (`@geobase-tileserver`), PMTiles archives (`@geobase-worker-archive-to-pmtiles`), GeoEmbeddings fill-extrusion “3D”, raster COG (`@geobase-titiler`), or image+GCP photogrammetry

Pins: pg2b3dm 2.27.0, i3dm.export 2.18.1, tileset `asset.version` `1.1`. Never `releases/latest`.

OpenAPI: `{origin}/worker/doc` and `{origin}/worker/ui`.

## Secrets (human in the loop)

Worker HTTP needs **`GEOBASE_SERVICE_ROLE_KEY`**. Agents cannot obtain it. Ask the user to put it in a gitignored **`.env.secrets`**. Do not paste keys in chat. See `@geobase` → **Secrets (human in the loop)**.

Shared worker pool callers also need an org **Services API key** plus a `projectTarget` object (Studio injects this).

## Required inputs

- `@geobase` → private-beta / Studio path if CLI unavailable
- `project_ref`
- `GEOBASE_SERVICE_ROLE_KEY` in local secrets (or org Services key for shared pool)
- Storage bucket **`3dtiles`** (Studio auto-creates; otherwise create it first)
- Payload JSON:
  - `table` (required) — `^[A-Za-z_][A-Za-z0-9_]*$`
  - `schema` (optional; default `public`)
  - `kind` (optional; default `batched`) — `batched` | `instanced`
  - `model.bucket` / `model.path` (required when `kind` is `instanced`)

## Storage layout

| Object | Role |
|--------|------|
| `3dtiles/{table}/tileset.json` | Tileset root |
| `3dtiles/{table}/content/*` | glTF / glb tiles (plus `subtrees/` when implicit tiling) |
| `3dtiles/{table}.snapshot.json` | Snapshot metadata (overwrite on re-run) |

This is a **tree**, not one signed URL. Viewers must send Storage `apikey` / `Authorization` on **every** tileset and content fetch (`3d-tiles-renderer` `requestHeaders`; Cesium `Resource` headers). Use password login, then pass the session access token (or the project anon key). Never a password or `service_role` in the browser. Objects stay private.

On success, snapshot fields are mirrored on job `metadata.snapshot` (`tilesetUrl`, `rows`, `bytes`, `toolVersions`, `authHeadersHint`).

## Size guards (fail fast)

Errors start with `[3dtiles size guard]`. Env `0` disables that check. Guards run **before** spawning pg2b3dm / i3dm.export.

| Env | Default |
|-----|---------|
| `THREE_D_TILES_MAX_ROWS` | `500000` |
| `THREE_D_TILES_MAX_RELATION_BYTES` | `536870912` (512 MiB) |
| `THREE_D_TILES_MAX_OUTPUT_BYTES` | `536870912` (512 MiB) |
| `THREE_D_TILES_MAX_FILES` | `50000` |

Confirm table row count and relation size before submit.

## Procedure

1. Session / project: `geobase-cli whoami`, `geobase-cli projects refs` (or Studio `project_ref`).
2. Env: `geobase-cli projects env <ref> --persona web --format dotenv` for non-secrets; user sources `.env.secrets` for service role.
3. **Human checkpoint:** confirm Storage bucket `3dtiles` exists and table is within size guards.
4. Validate identifiers: `table` and optional `schema` match `^[A-Za-z_][A-Za-z0-9_]*$`.
5. Verify table exists and has 3D geometry (batched: polygon/solid Z; instanced: point Z + model).
6. Submit:
   - `POST https://${GEOBASE_PROJECT_REF}.geobase.app/worker/jobs/create3dTiles`
   - headers: `apikey` + `Authorization: Bearer` = service role; `Content-Type: application/json`
   - Studio proxy: `POST /api/projects/{ref}/jobs/create3dTiles`
   - shared pool: `POST https://services.geobase.app/worker/jobs/create3dTiles` with org Services key + `projectTarget`
7. Poll: `GET .../worker/jobs/create3dTiles/<job_id>` — 5s then backoff (10s / 20s / 30s).
8. On `success`: verify `metadata.snapshot` (`tilesetUrl`, `asset` version 1.1 via fetching tileset.json with auth headers, `bytes`, `rows`, `toolVersions`) and Storage objects under `3dtiles/{table}/`.

Multi-table Studio selection runs **one batched job per table** (client loop). Instanced jobs need an explicit `model`.

### Example payload (batched)

```json
{ "table": "buildings", "kind": "batched" }
```

### Example payload (instanced)

```json
{
  "table": "trees",
  "kind": "instanced",
  "model": { "bucket": "3dtiles-models", "path": "tree.glb" }
}
```

### Submit rule (mandatory)

Only submit when bucket `3dtiles` exists, identifiers are valid, and the table is within fleet size guards (or user approved limit changes). Re-runs overwrite `3dtiles/{table}/` and `{table}.snapshot.json`. Do not use `releases/latest` for the CLIs.

## Failure handling

- Auth → refresh service role or org Services key in `.env.secrets`
- Missing bucket → create Storage bucket `3dtiles` before retry (or use Studio Tile Server → Tables)
- `[3dtiles size guard]` → fewer rows or raise env limits with user approval
- Legacy `.b3dm` / `.i3dm` content → worker image pins are wrong; fleet ops, not a payload fix
- Instanced missing model → add `model.bucket` and `model.path`
- Preserve failed `job_id` and truncated `result` for debugging

## Related skills

- `@geobase-tileserver` — live 2D vector MVT from PostGIS tables (not OGC 3D Tiles)
- `@geobase-worker-archive-to-pmtiles` — 2D PMTiles snapshot of a table
- `@geobase-project-db-data-import` — load 3D (or 2D-to-extrude) geom into Postgres first
- `@geobase-worker-osm-import` / `@geobase-worker-overture-import` — populate tables before tiling
- `@geobase` — secrets, project ref, routing
