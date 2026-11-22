---
name: cymatic-torus-memory
description: Persistent, physics-native AI agent memory backed by the 19-Torus Braided Cymatic Memory Matrix MCP server. Use whenever storing, recalling, updating, forgetting, or consolidating persistent facts across sessions.
---

# Cymatic Torus Memory MCP

Use the `cymatic-torus-memory` MCP tools to maintain persistent memory across conversations:

- **`cymatic_remember(content, salience_boost, supersedes, update_policy, metadata)`** — Store facts, user preferences, architectural decisions, or project context. Identical facts rehearse in place; contradicting updates automatically cluster with newest ranked first.
- **`cymatic_recall(query, top_k, include_superseded, include_alignment, as_of)`** — Call before answering questions that depend on prior sessions, history, or stored facts. Use `as_of` (ISO-8601 timestamp) for point-in-time queries.
- **`cymatic_recall_many(queries, top_k, include_superseded, as_of)`** — Batch up to 256 queries in one call.
- **`cymatic_recall_multihop(query, hops, min_resonance, top_k)`** — Follow associative links across up to 4 hops.
- **`cymatic_forget(memory_ids, hard)`** / **`cymatic_restore(memory_ids)`** — Reversibly archive (or hard-delete) and restore archived or superseded memories.
- **`cymatic_dream(cycles)`** — Periodically run consolidation cycles to decay noise and strengthen reinforced memories.
- **`cymatic_state()`** — Inspect memory count, crystal health, and active embedder.
