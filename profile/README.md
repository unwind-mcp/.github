# unwind-mcp

**Security infrastructure for AI agents. See everything. Block the dangerous. Undo the rest.**

AI agents can read your email, write files, send messages, and call APIs. When something goes wrong — a prompt injection, a hallucinated command, an overeager automation — there's usually no audit trail, no undo button, and no way to know what happened.

We're building the layer that fixes that.

---

### [unwind](https://github.com/unwind-mcp/unwind) · `pip install unwind-mcp`
Deterministic security engine for AI agents. 15-stage enforcement pipeline, tamper-evident flight recorder, smart snapshots with one-command rollback, and a real-time trust dashboard. Every check is deterministic. Single-digit millisecond overhead.

### [ghostmode](https://github.com/unwind-mcp/ghostmode) · `pip install ghostmode`
See what your AI agent would do, without letting it do anything. Zero-config dry-run proxy for MCP servers. Writes are intercepted, reads pass through, nothing changes.

### [craft-auth](https://github.com/unwind-mcp/craft-auth) · `pip install craft-auth`
Transport-layer command authentication for AI agents. Cryptographic proof of origin, sequence, and integrity for every command. Zero dependencies, pure Python stdlib.

---

Built by [Brug AI](https://brugai.com) · AGPL-3.0
