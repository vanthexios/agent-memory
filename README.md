> **Upstream Attribution:** Vanthex English Edition of [openJiuwen-ai/agent-memory](https://github.com/openJiuwen-ai/agent-memory), originally developed by its upstream authors and distributed under the **Apache-2.0** license. All original `LICENSE`, `NOTICE`, and copyright notices are preserved intact.

<p align="center">
  <a href="https://vanthex.io">
    <img src="./assets/vanthex-logo.png" alt="Vanthex Logo" width="220" />
  </a>
</p>

<h1 align="center">Agent Memory — Vanthex English Edition</h1>

<p align="center">
  Persistent memory subsystem for AI agents with Python SDK, CLI, HTTP/gRPC server, and MCP access layers.<br />
  <strong>Maintained English Distribution by <a href="https://vanthex.io">Vanthex Labs, Inc.</a></strong>
</p>

<p align="center">
  <a href="https://vanthex.io"><img src="https://img.shields.io/badge/Website-vanthex.io-111111?style=flat-square" alt="Website" /></a>
  <a href="https://vanthex.io/docs/"><img src="https://img.shields.io/badge/Docs-vanthex.io%2Fdocs-111111?style=flat-square" alt="Docs" /></a>
  <a href="https://github.com/vanthexios"><img src="https://img.shields.io/badge/GitHub-vanthexios-181717?style=flat-square&logo=github" alt="GitHub" /></a>
  <a href="https://x.com/vanthex"><img src="https://img.shields.io/badge/X-@vanthex-000000?style=flat-square&logo=x" alt="X" /></a>
  <a href="https://www.linkedin.com/company/vanthex/"><img src="https://img.shields.io/badge/LinkedIn-Vanthex-0A66C2?style=flat-square&logo=linkedin" alt="LinkedIn" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-Apache--2.0-2563EB?style=flat-square" alt="License" /></a>
</p>

---

## Overview

Agent Memory provides structured long-term memory ingestion, retrieval, and access-controlled context assembly for autonomous agents. Supports multi-modal sources (dialogs, documents, code, execution traces) behind Python, CLI, HTTP, and MCP interfaces.

## Key Capabilities

- **Multi-Layer Access**: Query and write memories through CLI, Python SDK, HTTP/gRPC API, or MCP.
- **Scoped Security Context**: Built-in `AuthContext` and role-based request scoping per user/tenant.
- **Server + CLI Tooling**: Bundled scripts start a local memory server at `http://127.0.0.1:8080`.
- **Extensible Storage**: Modular ingestion and retrieval pipeline for episodic and semantic memory.

## Quick Start

### Clone Repository

```bash
git clone https://github.com/vanthexios/agent-memory.git
cd agent-memory
```

### Installation & Setup

```bash
# Minimal core + Python SDK
pip install -e .

# Include development dependencies
pip install -e ".[dev]"
```

### Basic Usage

```bash
# Start local memory API server (default http://127.0.0.1:8080)
scripts/run-server.sh

# Search stored memories via CLI
scripts/run-cli.sh --server http://127.0.0.1:8080 search "deployment" -u demo
```

## License

Distributed under the **Apache-2.0** license. See [`LICENSE`](./LICENSE) and `Open_Source_Software_Notice.txt` for full legal terms and preserved original copyright notices.

---

## Vanthex Official Links & Support

| Channel | Link |
| --- | --- |
| Website | [https://vanthex.io](https://vanthex.io) |
| Documentation | [https://vanthex.io/docs/](https://vanthex.io/docs/) |
| GitHub | [https://github.com/vanthexios](https://github.com/vanthexios) |
| X (Twitter) | [https://x.com/vanthex](https://x.com/vanthex) |
| LinkedIn | [https://www.linkedin.com/company/vanthex/](https://www.linkedin.com/company/vanthex/) |
| Community | [https://vanthex.io/community/](https://vanthex.io/community/) |
| System Status | [https://status.vanthex.io/](https://status.vanthex.io/) |
| Contact | [founder@vanthex.io](mailto:founder@vanthex.io) · [support@vanthex.io](mailto:support@vanthex.io) |
