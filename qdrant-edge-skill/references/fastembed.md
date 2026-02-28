# On-Device Embeddings with FastEmbed + Qdrant Edge

## Installation

```bash
pip install fastembed qdrant-edge-py
```

## Recommended Models for Edge Devices

| Model | Dimension | Type | Use Case |
|---|---|---|---|
| `BAAI/bge-small-en-v1.5` | 384 | Text | English text, fast & compact |
| `BAAI/bge-base-en-v1.5` | 768 | Text | Better accuracy, larger |
| `Qdrant/clip-ViT-B-32-text` | 512 | Text | Multimodal (text side of CLIP) |
| `Qdrant/clip-ViT-B-32-vision` | 512 | Image | Multimodal (image side of CLIP) |

Use matching text+vision models when doing cross-modal image↔text search.

---

## Provisioning (One-Time, With Internet)

Download and cache models before deploying to a device without internet:

```python
from fastembed import TextEmbedding, ImageEmbedding

MODELS_DIR = "./qdrant-edge-data/models"

# Download text model
TextEmbedding(model_name="BAAI/bge-small-en-v1.5", cache_dir=MODELS_DIR)

# Download vision model (for multimodal use cases)
ImageEmbedding(model_name="Qdrant/clip-ViT-B-32-vision", cache_dir=MODELS_DIR)
```

---

## Text Embeddings (Offline Runtime)

```python
from fastembed import TextEmbedding

MODELS_DIR = "./qdrant-edge-data/models"
MODEL_NAME = "BAAI/bge-small-en-v1.5"
VECTOR_NAME = "text-vector"
VECTOR_DIM = 384

# Load model from local cache only
model = TextEmbedding(
    model_name=MODEL_NAME,
    cache_dir=MODELS_DIR,
    local_files_only=True   # CRITICAL: prevents network calls on edge
)

# Batch embed documents
docs = ["The quick brown fox", "Jumps over the lazy dog"]
embeddings = list(model.embed(docs))
# Each embedding is a numpy array of shape (VECTOR_DIM,)
```

---

## Image Embeddings (Offline Runtime)

```python
from fastembed import ImageEmbedding
from pathlib import Path

MODELS_DIR = "./qdrant-edge-data/models"
VISION_MODEL = "Qdrant/clip-ViT-B-32-vision"

model = ImageEmbedding(
    model_name=VISION_MODEL,
    cache_dir=MODELS_DIR,
    local_files_only=True
)

# Embed an image file
image_path = Path("./images/photo.jpg")
embedding = list(model.embed([image_path]))[0]
# embedding is a numpy array of shape (512,)
```

---

## Full Multimodal Example (Image Storage + Text Query)

```python
from pathlib import Path
import uuid
from fastembed import ImageEmbedding, TextEmbedding
from qdrant_edge import (
    Distance, EdgeConfig, EdgeShard, VectorDataConfig,
    Point, UpdateOperation, Query, QueryRequest
)

SHARD_DIR = "./qdrant-edge-data"
MODELS_DIR = f"{SHARD_DIR}/models"
VECTOR_NAME = "clip-vector"
VECTOR_DIM = 512
TEXT_MODEL = "Qdrant/clip-ViT-B-32-text"
VISION_MODEL = "Qdrant/clip-ViT-B-32-vision"

# Setup shard
Path(SHARD_DIR).mkdir(parents=True, exist_ok=True)
shard = EdgeShard(SHARD_DIR, EdgeConfig(
    vector_data={VECTOR_NAME: VectorDataConfig(size=VECTOR_DIM, distance=Distance.Cosine)}
))

# Index images
vision_model = ImageEmbedding(model_name=VISION_MODEL, cache_dir=MODELS_DIR, local_files_only=True)
image_files = list(Path("./images").glob("*.jpg"))

for img_path in image_files:
    emb = list(vision_model.embed([img_path]))[0]
    shard.update(UpdateOperation.upsert_points([
        Point(
            id=str(uuid.uuid4()),
            vector={VECTOR_NAME: emb.tolist()},
            payload={"filename": img_path.name}
        )
    ]))

# Query with text
text_model = TextEmbedding(model_name=TEXT_MODEL, cache_dir=MODELS_DIR, local_files_only=True)
query_emb = list(text_model.embed(["a cat sitting on a chair"]))[0]

results = shard.query(QueryRequest(
    query=Query.Nearest(query_emb.tolist(), using=VECTOR_NAME),
    limit=5,
    with_payload=True,
    with_vector=False
))

for r in results:
    print(f"Score: {r.score:.4f} | File: {r.payload['filename']}")

shard.close()
```