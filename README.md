# Qdrant Edge Skill

A custom skill designed to provide expert guidance and code patterns for building applications with **Qdrant Edge** — the embedded, offline-capable vector search engine for edge devices.

> **Note & Disclaimer:**
> 1. This is **not an official** Qdrant skill.
> 2. It was prepared based on the Qdrant Edge beta version. Please be aware that APIs and functionalities may undergo changes, so it's always good to check the official docs.
> 3. This skill was generated using **Claude Sonnet 4.6 Extended Thinking** with the following prompt:
> 
> ```text
> I want to create a “skill” to be used in coding agents such as Claude Code, Gemini CLI, and Antigravity for Qdrant Edge. 
> The relevant sources are:
> https://qdrant.tech/documentation/edge/
> https://qdrant.tech/documentation/edge/edge-quickstart/
> https://qdrant.tech/documentation/edge/edge-fastembed-embeddings/
> https://qdrant.tech/documentation/edge/edge-data-synchronization-patterns/
> https://qdrant.tech/documentation/edge/edge-synchronization-guide/
> https://github.com/qdrant/qdrant/tree/master/lib/edge/python/examples
> 
> Create the necessary “skill” accordingly.
> ```
## Overview

This skill equips AI assistants with deep knowledge about [`qdrant-edge-py`](https://pypi.org/project/qdrant-edge-py/), enabling them to help developers implement efficient, on-device vector search without requiring network connectivity. It covers local storage operations, on-device embedding generation with `fastembed`, and robust synchronization patterns between edge clients and centralized servers.

## Features

This skill contains comprehensive documentation and code patterns for:

*   **Core Workflow**: Initialization, configuring local `EdgeShard` instances, and basic CRUD operations (upsert, query, retrieve, scroll).
*   **On-Device Embeddings**: Generating embeddings entirely locally (without internet) using `fastembed` and integrating them directly into the Qdrant Edge instance.
*   **Data Synchronization**: Server-to-Edge synchronization using full and partial snapshots, and Edge-to-Server asynchronous dual-write patterns.
*   **Best Practices**: Avoiding common pitfalls, ensuring proper resource closure, offline-first design, and managing edge constraints.

## Directory Structure

*   `SKILL.md`: The core metadata and primary guide that triggers the skill, containing the essential configuration and code snippets for Qdrant Edge.
*   `references/fastembed.md`: Detailed guidance on using `fastembed` to generate text and image embeddings directly on edge devices.
*   `references/synchronization.md`: Complete synchronization patterns, demonstrating how to keep edge data in sync with a remote Qdrant server.

## Triggering the Skill

The skill is automatically invoked when discussing:
- `Qdrant Edge`
- `qdrant-edge-py`
- `EdgeShard`
- `on-device vector search`
- `offline vector search`
- `embedded vector database`
- Synchronizing vector data between an edge device and a remote server.

## Resources

- [Qdrant Edge Documentation](https://qdrant.tech/documentation/edge/)
- [qdrant-edge-py on PyPI](https://pypi.org/project/qdrant-edge-py/)
- [Python Examples (GitHub)](https://github.com/qdrant/qdrant/tree/master/lib/edge/python/examples)
