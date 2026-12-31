# Nurix

**Aerial traffic video intelligence platform.** Upload bird's-eye (top-view) traffic video, run GPU vehicle detection at scale, extract tracks and kinematics, then explore the results with an AI analysis agent and dashboards.

> 🚧 **Status: in active development.** The GPU detection pipeline works end to end and has been benchmarked on 9 GPU types. The main server, tracking and kinematics stages, AI agent and frontend are designed and being built.

## Status

| Area | State |
|---|---|
| Video streaming from object storage (ranged GETs, no full download) | ✅ Working |
| GPU detection: NVDEC decode + YOLO inference on Modal | ✅ Working, benchmarked on 9 GPU types |
| Parquet checkpointing + job status tracking | ✅ Working end to end |
| Cloud architecture | ✅ Designed |
| Database schema (17 tables) | ✅ Designed |
| Main server (FastAPI) | 🔨 Project initialised, endpoints in progress |
| Redis job queue + worker concurrency cap | 📐 Designed, not built yet |
| Merge / tracking / kinematics stages | 📐 Designed, not built yet |
| AI analysis agent (RAG) | 📐 Designed, not built yet |
| Frontend and dashboards | 📐 Planned |
| CI/CD, monitoring, infrastructure as code | 📐 Planned |

✅ working · 🔨 in progress · 📐 designed or planned

## How it will work

1. **Sign up / sign in** with email + password, Google or Microsoft.
2. **Create a project** and **upload a video** straight to object storage with a presigned URL.
3. **Run detection**: the job is queued, a serverless GPU worker streams the video, detects vehicles and writes the results as Parquet files.
4. **Tracking and kinematics** run on CPU workers (speed, acceleration, trajectory per vehicle).
5. **Analyse** the data manually (ROI, counting, speed, trajectory) or ask an **AI agent** in plain language.
6. Pin results to **dashboards** and get an **email** when processing finishes.

## Architecture

Nurix separates the always-on control plane (API, database, queue) from elastic compute (serverless GPU and CPU workers), so GPUs only cost money while a job is running.

```mermaid
flowchart LR
    Client["Client"]
    Server["Main Server<br/>FastAPI"]
    DB[("Postgres")]
    R2[("R2 bucket")]
    Queue[["Redis queue"]]

    subgraph Modal["Modal serverless"]
        subgraph GPU["GPU container"]
            G1["GPU worker 1"]
            G2["GPU worker 2"]
            GN["GPU worker N"]
        end
        subgraph CPU["CPU container"]
            C1["CPU worker 1"]
            C2["CPU worker 2"]
            CN["CPU worker N"]
        end
    end

    Client <-->|REST / WebSockets| Server
    Server <-->|read / write| DB
    Server -->|enqueue jobs| Queue
    Server <-->|presigned URLs| R2
    Queue -->|trigger workers| Modal
    Modal <-->|fetch / upload media| R2
    Modal -->|update job status| DB
    Client -.->|direct channel, progress updates| Modal
```

**Key decisions**

- **Uploads bypass the API server.** The server issues presigned URLs and the browser uploads straight to R2.
- **Workers stream, they don't download.** A GPU worker reads the video with ranged GET requests instead of copying a multi-GB file first.
- **A queue sits in front of Modal.** Concurrent containers are capped (5 on the current plan), so the queue absorbs bursts instead of failing jobs.
- **Workers are reused.** A GPU worker pops the next job in a loop, which avoids repeated cold starts and keeps Redis command volume low. Online workers are tracked against a max to enforce the cap.
- **Every stage is retryable and observable.** Runs split into `detect → merge → track → kinematics`, each with attempt counts, progress, compute seconds and an event log.

## Processing pipeline

| Stage | Worker | Input | Output |
|---|---|---|---|
| detect | GPU | Video in R2 | Detection Parquet parts |
| merge | CPU | Detection parts | Merged detections |
| track | CPU | Merged detections | Tracks |
| kinematics | CPU | Tracks | Speed, acceleration, trajectory per vehicle |

### Detection stage (implemented)

A three-thread pipeline connected by queues, so network, decode, inference and writing overlap.

```mermaid
flowchart LR
    R2[("R2 bucket")] -->|"ranged GET<br/>8 MB chunks, prefetch 3"| S["Streamer thread"]
    S -->|byte queue| X["Demux + NVDEC decode<br/>(GPU)"]
    X -->|frames on GPU| Y["YOLO inference<br/>1920 px"]
    Y -->|detections queue| C["Checkpoint thread"]
    C -->|"Parquet parts (zstd)"| R2
    C -->|"job status row"| DB[("Postgres")]
```

1. **Streamer:** reads the video from R2 with ranged GETs (8 MB chunks, 3 prefetched, threaded). No local copy is needed.
2. **Decoder:** demuxes and decodes on the GPU with **NVDEC** (PyNvVideoCodec), so frames stay on the GPU for inference.
3. **Detector:** runs YOLO on the decoded frames at 1920 px input size.
4. **Checkpointer:** batches detections into **Parquet** part files (`pyarrow`, explicit schema, zstd), written to a temp path and then moved onto the R2 mount as `session/part-N.parquet`, so readers never see half-written files. Progress (`total_frame_processed`, status `processing` / `completed` / `terminated`) is a single Postgres row per job.

## Engineering challenges solved

**1. Raw drone videos could not be streamed (moov atom).**
A raw 4K recording failed when streamed from the bucket, while a re-encoded copy worked. The MP4 `moov` index sat at the end of the file, but a ranged-GET reader needs it at the front. Moving it to the front ("faststart") fixed it. The schema now has an `is_faststart` flag and the pipeline has a validate step, so non-streamable files are caught up front instead of failing inside a GPU job.

**2. Per-frame database inserts hit the function timeout.**
On a ~9,000-frame 1080p test, only ~4,000 rows reached Postgres before the 300 s timeout, while detection itself ran at ~80 fps on a T4. The per-frame writes against a free-tier database (likely rate limited) were the bottleneck. Switching to Parquet part files plus one status row fixed it, and the same test now completes end to end.

## GPU benchmark

Detection loop timing for the same video on each GPU: **3840×2160, H.264, 6,812 frames**, one Modal run per GPU (L40S was unavailable when tested).

| GPU | Detection loop (s) | Approx. fps |
|---|---:|---:|
| RTX PRO 6000 | 45 | 151 |
| B200 | 47 | 145 |
| A10 | 62 | 110 |
| H100 | 62 | 110 |
| H200 | 63 | 108 |
| A100 80GB | 68 | 100 |
| A100 40GB | 83 | 82 |
| B300 | 98 | 70 |
| T4 | 106 | 64 |

It is one run per GPU, so treat it as indicative. The spread between GPUs is much smaller than their raw compute gap, and a newer card (B300) was slower than an older one (B200). That suggests the pipeline is limited by something other than GPU compute, such as streaming, decode or Python-side queueing. Profiling those stages is the next step before choosing a default GPU on cost per processed minute.

## Database design

PostgreSQL schema, 17 tables in 6 domains. Status: **designed**.

**Design principles**

- UUID primary keys everywhere (`bigint` only for the high-volume `pipeline_events` log), `timestamptz` timestamps, soft deletes on user-facing entities.
- Tokens are stored hashed (SHA-256), never raw. Refresh tokens rotate with reuse detection through `family_id`.
- Runs are idempotent (`idempotency_key` is unique) and each run records its config and the detection, tracking and kinematics model versions.
- Stages track `attempt`, `max_attempts` and `compute_seconds` for retries and cost tracking.
- Large data stays out of Postgres: videos and artifacts live in R2, the database holds keys and metadata.
- An outbox table (`email_outbox`) makes notifications survive crashes and be retried.

| Domain | Tables |
|---|---|
| Auth and identity | `users`, `auth_identities`, `refresh_tokens`, `auth_tokens` |
| Projects and media | `projects`, `videos` |
| Processing pipeline | `pipeline_runs`, `pipeline_stages`, `artifacts`, `pipeline_events`, `workers` |
| Analysis and AI | `analysis_runs`, `ai_conversations`, `ai_messages` |
| Dashboards | `dashboards`, `dashboard_widgets` |
| Notifications | `email_outbox` |

<details>
<summary><b>Full ER diagram (click to expand)</b></summary>

```mermaid
erDiagram
    users ||--o{ auth_identities : "has"
    users ||--o{ refresh_tokens : "has"
    users ||--o{ auth_tokens : "has"
    users ||--o{ projects : "owns"
    users ||--o{ videos : "uploads"
    users ||--o{ pipeline_runs : "requests"
    users ||--o{ analysis_runs : "requests"
    users ||--o{ ai_conversations : "starts"
    users ||--o{ dashboards : "creates"
    users ||--o{ email_outbox : "receives"

    projects ||--o{ videos : "contains"
    projects ||--o{ pipeline_runs : "has"
    projects ||--o{ analysis_runs : "has"
    projects ||--o{ ai_conversations : "has"
    projects ||--o{ dashboards : "has"

    videos ||--o{ pipeline_runs : "processed by"
    pipeline_runs ||--o{ pipeline_stages : "split into"
    pipeline_runs ||--o{ artifacts : "produces"
    pipeline_runs ||--o{ pipeline_events : "logs"
    pipeline_runs ||--o{ analysis_runs : "analysed by"
    pipeline_runs ||--o{ email_outbox : "notifies"
    pipeline_stages ||--o{ artifacts : "writes"
    pipeline_stages ||--o{ pipeline_events : "logs"
    workers ||--o{ pipeline_stages : "runs"
    workers ||--o{ pipeline_events : "emits"

    analysis_runs ||--o{ ai_messages : "triggered by"
    analysis_runs ||--o{ dashboard_widgets : "shown in"
    ai_conversations ||--o{ ai_messages : "contains"
    dashboards ||--o{ dashboard_widgets : "contains"

    users {
        uuid id PK
        string email UK "stored lowercase"
        timestamptz email_verified_at
        string password_hash "NULL for OAuth-only users"
        string first_name
        string last_name
        string status "active, suspended, deleted"
        timestamptz deleted_at
    }
    auth_identities {
        uuid id PK
        uuid user_id FK
        string provider "google, microsoft, email"
        string provider_user_id "sub claim"
        string provider_email
    }
    refresh_tokens {
        uuid id PK
        uuid user_id FK
        string token_hash UK "SHA-256, never raw"
        uuid family_id "rotation chain, reuse detection"
        timestamptz expires_at
        timestamptz revoked_at
    }
    auth_tokens {
        uuid id PK
        uuid user_id FK
        string purpose "verify_email, reset_password"
        string token_hash UK
        timestamptz expires_at
        timestamptz used_at
    }
    projects {
        uuid id PK
        uuid user_id FK
        string name
        string description
        timestamptz deleted_at
    }
    videos {
        uuid id PK
        uuid project_id FK
        uuid uploaded_by FK
        string object_key UK "R2 key"
        bigint size_bytes
        string checksum_sha256
        float duration_sec
        int width
        int height
        float fps
        string codec
        int total_frames
        boolean is_faststart "moov atom at front, safe to stream"
        string status "uploading, uploaded, validating, ready, failed"
    }
    pipeline_runs {
        uuid id PK
        uuid video_id FK
        uuid project_id FK
        uuid requested_by FK
        string status "queued, running, completed, failed, cancelled"
        string current_stage "detect, merge, track, kinematics"
        jsonb config "detection and tracker params"
        string detection_model_version
        string tracking_model_version
        string kinematics_model_version
        string idempotency_key UK
        timestamptz queued_at
        timestamptz finished_at
    }
    pipeline_stages {
        uuid id PK
        uuid run_id FK
        uuid worker_id FK "last worker"
        string stage "detect, merge, track, kinematics"
        string worker_type "gpu, cpu"
        string status "pending, queued, running, completed, failed, skipped"
        int attempt
        int max_attempts
        int frames_total
        int frames_processed "progress"
        float compute_seconds "cost tracking"
        string error_code
    }
    artifacts {
        uuid id PK
        uuid run_id FK
        uuid stage_id FK
        string artifact_type "detection_part, detections_merged, tracks, kinematics"
        string object_key UK "R2 key"
        int part_index
        int frame_start
        int frame_end
        int row_count
        int schema_version
    }
    pipeline_events {
        bigint id PK
        uuid run_id FK
        uuid stage_id FK
        uuid worker_id FK
        string event_type "queued, picked, progress, retry, failed, completed"
        jsonb payload
    }
    workers {
        uuid id PK
        string modal_container_id UK
        string worker_type "gpu, cpu"
        string gpu_type "NULL for cpu"
        string status "starting, idle, busy, terminated"
        int stages_processed
        timestamptz last_heartbeat_at
    }
    analysis_runs {
        uuid id PK
        uuid project_id FK
        uuid pipeline_run_id FK
        uuid requested_by FK
        string source "manual, ai_agent"
        string analysis_type "roi, counting, speed, trajectory"
        jsonb params
        string status
        string result_key "R2 key for large results"
        jsonb result_summary "small results served directly"
    }
    ai_conversations {
        uuid id PK
        uuid project_id FK
        uuid user_id FK
        string title
    }
    ai_messages {
        uuid id PK
        uuid conversation_id FK
        uuid analysis_run_id FK "set if the agent triggered an analysis"
        string role "user, assistant, tool"
        text content
        jsonb tool_calls
        int prompt_tokens
        int completion_tokens
    }
    dashboards {
        uuid id PK
        uuid project_id FK
        uuid created_by FK
        string name
        jsonb layout "grid positions"
        boolean is_public
        string share_token UK
        timestamptz deleted_at
    }
    dashboard_widgets {
        uuid id PK
        uuid dashboard_id FK
        uuid analysis_run_id FK
        string widget_type "line, bar, heatmap, table, kpi"
        jsonb config
        jsonb position
    }
    email_outbox {
        uuid id PK
        uuid user_id FK
        uuid pipeline_run_id FK
        string template "pipeline_completed, pipeline_failed, verify_email"
        string to_email
        jsonb payload
        string status "pending, sent, failed"
        int attempts
        string provider_message_id
    }
```

Trimmed for readability: audit timestamps (`created_at`, `updated_at`) and a few minor columns are omitted.

</details>

## Tech stack

| Layer | Choice |
|---|---|
| API | FastAPI (managed with `uv`) |
| Database | PostgreSQL (Neon in development) |
| Queue | Redis (Upstash) |
| Object storage | Cloudflare R2 (S3-compatible, presigned URLs) |
| Compute | Modal serverless GPU and CPU containers |
| Detection | YOLO, NVDEC hardware decoding via PyNvVideoCodec |
| Data format | Apache Parquet (pyarrow, zstd) |
| Frontend (planned) | Next.js, Three.js, GSAP |
| AI (planned) | RAG agent over the extracted traffic data |

## Repository layout

```
Nurix/
├── backend/    # FastAPI main server (src/nurix)
├── frontend/   # web app (planned)
└── pipeline/   # Modal detection pipeline
```

## Roadmap

**Done**
- [x] Stream video from object storage with ranged GETs
- [x] GPU decode (NVDEC) and YOLO detection on Modal
- [x] Parquet checkpointing and job status tracking
- [x] Fixes: non-streamable MP4 files, per-frame database write timeouts
- [x] Benchmark across 9 GPU types on 4K footage
- [x] Cloud architecture and database schema design

**In progress**
- [ ] FastAPI main server: structure, config, database layer

**Next**
- [ ] Auth (email + password, Google, Microsoft) and refresh token rotation
- [ ] Projects, presigned uploads, video validation
- [ ] Redis queue, worker loop and concurrency cap
- [ ] Merge, tracking and kinematics stages
- [ ] Completion emails through the outbox
- [ ] Profile the detection pipeline and pick a default GPU

**Later**
- [ ] Analysis API and AI agent (RAG)
- [ ] Frontend with video overlays, timeline, charts and chat; shareable dashboards
- [ ] CI/CD with GitHub Actions, containerised backend, monitoring, infrastructure as code

## Not included

Trained model weights and sample footage are not part of this repository.
