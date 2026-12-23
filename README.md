# Recall AI

![Recall AI, Microsoft Imagine Cup 2026 semifinalist. Handwritten ledgers to digital inventory.](docs/media/recall-banner.png)

**How much sugar came into the shop?** The ledger says “Sugar 20 kg” on one line and “साखर 20 kg” on another. In the demo, the shopkeeper photographs the page and sees one entry in inventory — **Sugar, 40 kg**.

Recall AI is an Android inventory prototype for Indian neighbourhood grocery stores. It reads handwritten stock entries in Hindi, Gujarati and Marathi, remembers each shop’s corrections and sends unfamiliar products to the owner for review.

**[Watch the 55-second demo](docs/media/recall-demo.mp4)** · **[Microsoft Imagine Cup 2026 semifinalist](https://techcommunity.microsoft.com/blog/StudentDeveloperBlog/ai-in-action-meet-the-2026-imagine-cup-semifinalists/4495567)**

[Offline sync](#when-one-scan-counted-twice) · [Pilot findings](#what-the-pilot-revealed) · [Architecture](#architecture) · [Run locally](#run-locally)

## Restock · Follow one page from camera to inventory

![The ledger stays on the left. On the right, Sugar appears at 40 kg, Harpic goes to review and the owner adds it to inventory at 35 pieces.](docs/media/recall-workflow.gif)

**Follow the Harpic line.** The scanner reads **35 pieces**, but the shop has no matching product. Open **Inbox → Map Item**, check the quantity and search for **Harpic**. When the search comes up empty, choose **Add “Harpic” as New Item**. The **Live Vault** now shows five products, including Harpic at 35 pieces.

[Ledger photo](docs/media/ledger.png) · [First four products](docs/media/matched.png) · [Review inbox](docs/media/review.png) · [New item](docs/media/custom.png) · [Final inventory](docs/media/inventory.png)

<details>
<summary><strong>Compare the original page with the final inventory</strong></summary>

The two sugar entries appear on separate lines, with wheat between them. The inventory combines the sugar quantities and keeps wheat at 50 kg.

<img src="docs/media/ledger.png" width="42%" alt="Handwritten restock ledger with Sugar and साखर at 20 kg each"> <img src="docs/media/inventory.png" width="42%" alt="Live Vault showing Sugar at 40 kg, Wheat at 50 kg and Harpic at 35 pieces">

</details>

## Product matching · Remember each shop’s corrections

If the owner maps **साखर** to **Sugar**, the next scan containing **साखर** can use that shop’s saved mapping. Another shop keeps its own mappings.

The [matching function](https://github.com/Sarvesh5273/Recall-AI/blob/61496431b8febae4dcb9751a2da7c8668a625f0d/backend/main.py#L185-L313) looks up saved corrections first. It batches the remaining names into one GPT-4o mini request for product matching. The backend accepts a model suggestion only if the product ID exists in the catalogue and the model reports a score of at least 85 out of 100. The phone checks unresolved entries against local matches before showing them for review.

## When one scan counted twice

During offline sync testing, disconnecting the phone and reconnecting it exposed a bug. The same scan could update inventory twice. For a restock of 35 units, that would mean adding 70.

The fix was to give each saved scan a stable ID. **A retry keeps the same ID, even if the phone never received the first response.**

1. The [Android sync worker](https://github.com/Sarvesh5273/Recall-AI/blob/61496431b8febae4dcb9751a2da7c8668a625f0d/RecallMobile/src/utils/SyncWorker.ts#L163-L202) sends the saved `scan_id` with the photo.
2. Before starting OCR, [FastAPI tries to create a marker in Cosmos DB](https://github.com/Sarvesh5273/Recall-AI/blob/61496431b8febae4dcb9751a2da7c8668a625f0d/backend/main.py#L364-L381) for that shop and scan. If the marker already exists, the API skips processing the duplicate.
3. When the first request enters the queue, the API returns a `job_id`. The phone uses it to poll for the result.

**What if the retry arrives while the first request is still running?** The API currently returns `200 OK` with `Already processed` for an existing marker, even when its status is still `processing`. The [phone clears the pending scan on success](https://github.com/Sarvesh5273/Recall-AI/blob/61496431b8febae4dcb9751a2da7c8668a625f0d/RecallMobile/src/utils/SyncWorker.ts#L202-L239), so it can lose track of the original job.

The next fix is to return the original job ID for an in-progress retry and let the phone resume polling. A regression test should pause the first job, submit the same scan again and verify that both requests lead to one stock update and the same result.

## What the pilot revealed

After interviews with more than 15 shop owners, the team tested Recall for 15 days at one grocery store. The app was designed for handwritten Hindi, Gujarati and Marathi entries. Across about 20 scans, the team estimated handwriting recognition at **80–85%**. The sample was small and the estimate informal. Recognition was too inconsistent for daily stockkeeping.

A correct product match can still hide a quantity error. If the scanner reads **35** as **85**, remembering the right product name will still leave the shop with 50 extra units on screen.

The next evaluation should use real ledger pages collected with permission and score three things separately — the handwritten name, the quantity and the final product match.

## Architecture

```mermaid
flowchart TD
    A["Android · React Native + WatermelonDB"] -->|Sync when online| B["FastAPI on Azure App Service"]
    B -->|Existing scan ID| D["Already processed"]
    B -->|New scan| Q{"Queue available?"}
    Q -->|Yes| W["Redis + RQ worker · Google Cloud Vision"]
    Q -->|No| S["Inline OCR · Sarvam"]
    W --> E["Extract items and quantities"]
    S --> E
    E --> M["Look up shop corrections"]
    M -->|Known name| I["Cosmos DB · update stock"]
    M -->|Remaining names| G["Azure OpenAI · batch product matching"]
    G -->|Accepted| I
    G -->|Unresolved| R["Local matching and owner review"]
    R -->|Confirmed| I
    R -.->|Save correction| M
```

The [ledger endpoint](https://github.com/Sarvesh5273/Recall-AI/blob/61496431b8febae4dcb9751a2da7c8668a625f0d/backend/main.py#L396-L455) normally hands the scan to an [RQ worker](https://github.com/Sarvesh5273/Recall-AI/blob/61496431b8febae4dcb9751a2da7c8668a625f0d/backend/job_queue.py#L114-L180). If queue submission fails, the API processes the scan inline. The two paths use different OCR providers, so the same handwriting can produce different results.

<details>
<summary><strong>View full system architecture</strong></summary>

![Recall AI architecture from phone sign-in and catalogue sync through scan processing, product matching, owner review and inventory updates.](docs/media/recall-architecture.svg)

[Open the full-size vector diagram](docs/media/recall-architecture.svg)

The [sync worker](RecallMobile/src/utils/SyncWorker.ts) searches the shop’s custom products automatically. If it cannot resolve an entry, the [review screen](RecallMobile/src/screens/MatchModal.tsx) lets the owner search both the master catalogue and custom products.

</details>

## Run locally

[![Backend CI](https://github.com/Sarvesh5273/Recall-AI/actions/workflows/backend-ci.yml/badge.svg)](https://github.com/Sarvesh5273/Recall-AI/actions/workflows/backend-ci.yml)

[Backend CI](https://github.com/Sarvesh5273/Recall-AI/blob/main/.github/workflows/backend-ci.yml) runs Ruff and pytest for backend changes. On pushes to `main`, the Docker build runs after both checks pass.

<details>
<summary><strong>Start the API, Redis and worker with Docker Compose</strong></summary>

A full scan requires external services. Docker Compose starts the local processes only.

```sh
git clone https://github.com/Sarvesh5273/Recall-AI.git
cd Recall-AI
cp .env.example backend/.env
```

Fill in `backend/.env` using the [environment template](https://github.com/Sarvesh5273/Recall-AI/blob/main/.env.example). Configure Azure Cosmos DB, Blob Storage, Azure OpenAI, Sarvam and Twilio. Add `GOOGLE_VISION_API_KEY` for queued OCR. Keep credentials out of version control.

```sh
docker compose up --build
```

Check [API health](http://localhost:8000/health) or open the [interactive API docs](http://localhost:8000/docs). The [Compose configuration](https://github.com/Sarvesh5273/Recall-AI/blob/main/docker-compose.yml) connects the worker to the `recall-ledger` queue.

</details>

<details>
<summary><strong>Run backend checks</strong></summary>

From the repository root, use Python 3.9 to match CI. Set the test environment variables listed in the workflow’s “Run tests” step.

```sh
cd backend
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pip install pytest==8.4.2 ruff==0.15.0
ruff check .
pytest tests/ -v --tb=short
```

The [duplicate scan test](https://github.com/Sarvesh5273/Recall-AI/blob/61496431b8febae4dcb9751a2da7c8668a625f0d/backend/tests/test_process_ledger.py#L21-L56) checks the API response when Cosmos DB reports an existing marker.

</details>

[Android client](https://github.com/Sarvesh5273/Recall-AI/tree/main/RecallMobile) · [FastAPI backend](https://github.com/Sarvesh5273/Recall-AI/tree/main/backend) · [Admin portal](https://github.com/Sarvesh5273/Recall-AI/tree/main/admin-portal)

## License

Proprietary. © 2026 Recall AI. All rights reserved.
