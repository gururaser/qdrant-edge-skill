# Qdrant Edge ↔ Server Synchronization Guide

## Overview

Three synchronization patterns:

| Pattern | Direction | When to Use |
|---|---|---|
| **Full Snapshot** | Server → Edge | Initial provisioning, fresh install |
| **Partial Snapshot** | Server → Edge | Periodic updates (only changed segments) |
| **Dual-Write + Queue** | Edge → Server | Aggregating data from many devices to central store |

---

## Prerequisites

```bash
pip install qdrant-edge-py qdrant-client requests
```

```python
QDRANT_URL = "https://your-cluster.qdrant.io"  # or http://localhost:6333
QDRANT_API_KEY = "your-api-key"
COLLECTION_NAME = "edge-collection"
SHARD_DIR = "./qdrant-edge-data"
SHARD_ID = 0   # server-side shard ID to sync from/to
```

---

## Pattern A: Full Snapshot — Server → Edge

Use this to initialize or fully reset an Edge Shard from a server collection.

```python
import requests, shutil, tempfile
from pathlib import Path
from qdrant_edge import EdgeShard

snapshot_url = f"{QDRANT_URL}/collections/{COLLECTION_NAME}/shards/{SHARD_ID}/snapshot"

data_dir = Path(SHARD_DIR)

with tempfile.TemporaryDirectory(dir=data_dir.parent) as tmp:
    snap_path = Path(tmp) / "shard.snapshot"

    # Stream download (snapshots can be large)
    with requests.get(snapshot_url, headers={"api-key": QDRANT_API_KEY}, stream=True) as r:
        r.raise_for_status()
        with open(snap_path, "wb") as f:
            for chunk in r.iter_content(chunk_size=8192):
                f.write(chunk)

    # Replace existing shard data
    if data_dir.exists():
        shutil.rmtree(data_dir)
    data_dir.mkdir(parents=True)

    # Unpack snapshot — loads config + vectors + payloads
    EdgeShard.unpack_snapshot(str(snap_path), str(data_dir))

# Open the shard (config is loaded from disk, no need to pass it)
shard = EdgeShard(SHARD_DIR)
```

**Notes:**
- The unpacked shard inherits the server collection's vector config and indexes.
- Each device/user can have its own EdgeShard from a different shard ID (for multitenancy).

---

## Pattern B: Partial Snapshot — Server → Edge (Incremental Updates)

Sends only changed segments. Much faster and cheaper than full snapshots for periodic syncs.

```python
import requests, tempfile
from pathlib import Path

# Capture what the edge shard currently has
manifest = shard.snapshot_manifest()

url = f"{QDRANT_URL}/collections/{COLLECTION_NAME}/shards/{SHARD_ID}/snapshot/partial/create"

data_dir = Path(SHARD_DIR)

with tempfile.TemporaryDirectory(dir=data_dir) as tmp:
    partial_path = Path(tmp) / "partial.snapshot"

    response = requests.post(
        url,
        headers={"api-key": QDRANT_API_KEY},
        json=manifest,       # tells the server what we already have
        stream=True
    )
    response.raise_for_status()

    with open(partial_path, "wb") as f:
        for chunk in response.iter_content(chunk_size=8192):
            f.write(chunk)

    # Apply only the changed segments
    shard.update_from_snapshot(str(partial_path))
```

**Recommended sync schedule**: run this in a background thread/process whenever connectivity is detected.

---

## Pattern C: Dual-Write Queue — Edge → Server

Write locally (always succeeds), then push to server when online.

### Setup

```python
from queue import Queue, Empty
from qdrant_client import QdrantClient, models
from qdrant_edge import EdgeShard, EdgeConfig, VectorDataConfig, Distance, Point, UpdateOperation
from pathlib import Path

VECTOR_NAME = "my-vector"
VECTOR_DIM = 384

# Initialize Edge Shard
Path(SHARD_DIR).mkdir(parents=True, exist_ok=True)
shard = EdgeShard(SHARD_DIR, EdgeConfig(
    vector_data={VECTOR_NAME: VectorDataConfig(size=VECTOR_DIM, distance=Distance.Cosine)}
))

# Server client
server = QdrantClient(url=QDRANT_URL, api_key=QDRANT_API_KEY)

# Ensure collection exists on server
if not server.collection_exists(COLLECTION_NAME):
    server.create_collection(
        collection_name=COLLECTION_NAME,
        vectors_config={VECTOR_NAME: models.VectorParams(size=VECTOR_DIM, distance=models.Distance.COSINE)}
    )

# In-memory queue (use SQLite/Redis for production — survives restarts)
upload_queue = Queue()
```

### Write Function

```python
def write_point(point_id, vector, payload=None):
    """Write to edge first (offline-safe), then enqueue for server sync."""
    point = Point(
        id=point_id,
        vector={VECTOR_NAME: vector},
        payload=payload or {}
    )
    shard.update(UpdateOperation.upsert_points([point]))

    # Enqueue for async server sync
    upload_queue.put(
        models.PointStruct(id=point_id, vector={VECTOR_NAME: vector}, payload=payload or {})
    )
```

### Background Sync Worker

```python
import time

def sync_worker(batch_size=10, interval_seconds=5):
    """Run in a background thread. Flush queue to server periodically."""
    while True:
        batch = []
        while len(batch) < batch_size:
            try:
                batch.append(upload_queue.get_nowait())
            except Empty:
                break

        if batch:
            try:
                server.upsert(collection_name=COLLECTION_NAME, points=batch)
            except Exception as e:
                # Put points back for retry
                for p in batch:
                    upload_queue.put(p)
                print(f"Sync failed, will retry: {e}")

        time.sleep(interval_seconds)

# Start in background
import threading
threading.Thread(target=sync_worker, daemon=True).start()
```

---

## Multitenancy Pattern

One Qdrant server collection can serve multiple independent edge devices. Each device gets its own EdgeShard initialized from a different shard ID:

```python
# Device A gets shard 0
snapshot_url_A = f"{QDRANT_URL}/collections/{COLLECTION_NAME}/shards/0/snapshot"

# Device B gets shard 1
snapshot_url_B = f"{QDRANT_URL}/collections/{COLLECTION_NAME}/shards/1/snapshot"
```

This enables personalized, isolated data per user/device while sharing server infrastructure. See [Tiered Multitenancy Docs](https://qdrant.tech/documentation/guides/multitenancy/#tiered-multitenancy).

---

## Production Checklist

- [ ] Use **persistent queues** (SQLite, Redis) for Edge→Server sync to survive crashes/restarts
- [ ] Implement **retry with backoff** for server sync failures
- [ ] Detect connectivity before attempting sync (`requests.get` with timeout)
- [ ] Handle **shard ID allocation** per device in your backend
- [ ] Use **partial snapshots** (not full) for periodic Server→Edge updates
- [ ] Always call `shard.close()` on shutdown (flushes writes to disk)
- [ ] Test offline behavior by disconnecting network during development