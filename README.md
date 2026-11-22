# Cymatic Torus Memory MCP (`torus-memory-server`)

A stateful, physics-native persistent memory MCP server for AI agents (Antigravity, Claude Code, Claude Desktop, Cursor, and any MCP-compatible client).

Instead of a plain vector similarity lookup, memories are transduced into 6-channel harmonic chords, braided as multi-pass ribbons through a 19-spherical-horn-torus matrix, radiated as a Helmholtz standing-wave field, and etched into a persistent Chladni crystal. Writes are pattern-separated, contradictions coexist with the newest ranked first, and sleep (`cymatic_dream`) decays, captures, and archives memories over time.

> **Binary Release:** This repository distributes pre-compiled native binaries, documentation, and the Antigravity/Claude plugin bundle. No model weights are shipped in the archive.

---

## Quick Start (Windows x64)

1. Download `torus-memory-server-v0.1.0-win-x64.zip` and `SHA256SUMS.txt` from [Releases](https://github.com/LexiconAngelus93/cymatic-torus-memory-mcp/releases/tag/v0.1.0).
2. Verify the checksum and extract the zip (e.g. into `C:\Tools\`, creating `C:\Tools\torus-memory-server-v0.1.0-win-x64\`). *(Optional: add that folder to your `PATH` so bare `torus-memory-server` works in `plugin/mcp_config.json`.)*
3. *(Optional, recommended)* Pre-warm the neural ONNX embedder (`all-MiniLM-L6-v2` downloads on first run to your local HuggingFace cache):
   ```powershell
   .\torus-memory-server-v0.1.0-win-x64\torus-memory-server.exe --warm
   ```
   Or run completely offline with zero downloads using the lexical hashed embedder:
   ```powershell
   .\torus-memory-server-v0.1.0-win-x64\torus-memory-server.exe --stdio --embedder hashed
   ```

---

## Connect to Your Agent

### Antigravity / Global MCP (`~/.gemini/config/mcp_config.json`)
```json
{
  "mcpServers": {
    "cymatic-torus-memory": {
      "command": "C:\\Tools\\torus-memory-server-v0.1.0-win-x64\\torus-memory-server.exe",
      "args": ["--stdio"],
      "env": {
        "TORUS_EMBEDDER": "neural"
      }
    }
  }
}
```
See [plugin/mcp_config.json](plugin/mcp_config.json) and [examples/claude_desktop_config.json](examples/claude_desktop_config.json) for templates.

### Streamable HTTP + REST Server
```powershell
.\torus-memory-server.exe --host 127.0.0.1 --port 8765
```
- Streamable HTTP MCP endpoint: `http://127.0.0.1:8765/mcp`
- Health & metrics: `GET /health`, `GET /metrics`, `GET /state`

---

## MCP Tools (8)

| Tool | Description |
|---|---|
| `cymatic_remember` | Store a memory with write-time pattern separation, surprise scoring, and automatic update clustering. |
| `cymatic_recall` | Retrieve resonant memories for a query (supports `top_k`, `include_superseded`, `include_alignment`, and temporal `as_of`). |
| `cymatic_recall_many` | Batch recall for up to 256 queries in a single call. |
| `cymatic_recall_multihop` | Multi-hop associative recall chaining up to 4 hops while resonance clears `min_resonance`. |
| `cymatic_forget` | Archive (reversible) or hard-delete memories by ID, un-etching their crystal deposits. |
| `cymatic_restore` | Restore previously archived or superseded memories back into the crystal. |
| `cymatic_dream` | Run consolidation cycles: decay, synaptic tagging-and-capture, Möbius pruning, and archival. |
| `cymatic_state` | Inspect engram counts, crystal mass/contrast, embedder config, and server health. |

---

## Configuration (Environment Variables)

| Variable | Default | Purpose |
|---|---|---|
| `TORUS_DATA_DIR` | `~/.cymatic-torus-memory` | Persistent SQLite + crystal storage directory |
| `TORUS_EMBEDDER` | `neural` | `neural` (ONNX `all-MiniLM-L6-v2`) or `hashed` (offline lexical) |
| `TORUS_STORE_READONLY` | `0` | Set `1` to open a locked store in read-only inspection mode |
| `TORUS_MAX_QUEUE_S` | `5` | Backpressure queue wait timeout in seconds |

---

## License

See [LICENSE](LICENSE).
