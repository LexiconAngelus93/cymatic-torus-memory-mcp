# Cymatic Torus Memory MCP (`cymatic-torus-memory-mcp`)

Standalone MCP server packaging (`torus-memory-server`) for Antigravity, Claude Code, Claude Desktop, and Cursor.

## 1. Antigravity Theme, Skills & MCPs
- **Theme:** `ai-memory-arch` (bound in `.agents/theme.json`; attach `agent-plugin-dev` when packaging plugin updates, `mcp-scicomp` for math/neural verification).
- **Skills:** `cymatic-torus-memory`, `ai-model-memory-arch`, `triton-kernels`, `cuda-kernels`.
- **Plugins / MCPs:** `pyright-lsp`, `rust-analyzer-lsp`, `cymatic-torus-memory`, `scicomp-math-mcp`, `scicomp-neural-mcp`, `superpowers`.

## 2. Local Windows Workspace & Commands
- **Live local MCP:** Configured in `~/.gemini/config/mcp_config.json` pointing to `C:\Users\Lexi\Documents\Repos\CTM\.venv\Scripts\python.exe -m torus_memory.cortex.mcp_server --stdio`.
- **Validation:** Verify `plugin/plugin.json` and `plugin/mcp_config.json` parse cleanly after edits.

## 3. Binding Invariants & Domain Rules
1. **CTM parity:** Keep MCP tool names, schemas, and `plugin/skills/cymatic-torus-memory/` in sync with `C:\Users\Lexi\Documents\Repos\CTM`.
2. **Portability:** Keep `examples/claude_desktop_config.json` and `plugin/mcp_config.json` free of hardcoded user secrets.

## 4. Git, Branching & Hygiene Rules
- **Remote:** `LexiconAngelus93/cymatic-torus-memory-mcp` (`main` branch, author `Lexiconangelus93 <lxmcvay@gmail.com>`).
- **No secrets:** Never commit API tokens or local `.cache/` data.

## 5. Repository Map (Context Pointers)
- `plugin/` — `plugin.json`, `mcp_config.json`, and `skills/cymatic-torus-memory/`.
- `examples/` — `claude_desktop_config.json` reference configuration.
- `README.md` & `LICENSE` — Public documentation and licensing.
