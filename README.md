<div align="center">

# Shailendra Singh (`@ai-geek-orbit`)
### Distributed Systems & Applied AI Infrastructure Architect

**12+ Years Building High-Throughput FinTech Engines, Low-Latency Pipelines & Multi-Agent Systems**

[![.NET 10](https://img.shields.io/badge/.NET_10-512BD4?style=flat-square&logo=dotnet&logoColor=white)](https://github.com/ai-geek-orbit)
[![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white)](https://github.com/ai-geek-orbit)
[![Python](https://img.shields.io/badge/Python_3.12+-3776AB?style=flat-square&logo=python&logoColor=white)](https://github.com/ai-geek-orbit)
[![C++20](https://img.shields.io/badge/Modern_C%2B%2B20-00599C?style=flat-square&logo=cplusplus&logoColor=white)](https://github.com/ai-geek-orbit)
[![Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)](https://github.com/ai-geek-orbit)
[![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)](https://github.com/ai-geek-orbit)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)](https://github.com/ai-geek-orbit)

</div>

---

### Architectural Focus & Engineering Philosophy

I specialize in designing deterministic, fault-tolerant backend systems where **sub-millisecond latency**, **strict concurrency control**, and **observability** are non-negotiable. Currently bridging 12+ years of mission-critical FinTech and API reconciliation architecture with production **Agentic AI Infrastructure**:

* **Multi-Agent Orchestration & MCP:** Designing stateful tool-routing gateways, sandboxed execution runtimes, and deterministic guardrails over the Model Context Protocol (MCP).
* **Low-Latency Inference & Caching:** Reducing token overhead and p99 tail latency through semantic caching, dynamic model routing, and speculative decoding workflows.
* **Automated Evals & Reliability:** Building regression-tested evaluation harnesses to measure agent tool-selection accuracy, hallucination rates, and cost-per-trajectory in CI/CD.
* **Systems-First Engineering:** Prioritizing manual root-cause debugging, memory/GC optimization, and clean architectural boundaries over fragile boilerplate.

---

### Reference System Architecture: Production AI & Event Backbone

```mermaid
flowchart LR
    Client["Client / Event Stream"] --> Gateway["MCP & Inference Gateway\n(.NET 10 / C++20)"]
    Gateway --> Cache[("Redis\nSemantic Cache & Rate Limiter")]
    Gateway --> Router{"Complexity & Cost\nDynamic Router"}
    Router --> FastModel["Low-Latency Worker\n(Fast Inference)"]
    Router --> ReasoningModel["Deep Reasoning Agent\n(Multi-Step Planning)"]
    FastModel & ReasoningModel --> Bus["Apache Kafka\nAsync Event Backbone"]
    Bus --> Evals["Automated Eval & Telemetry\n(Python / OpenTelemetry)"]
```

---

### Pinned Flagship Repositories (Systems & AI Engineering)

| Repository | Stack | Architectural Problem Solved & Target Benchmarks |
| :--- | :--- | :--- |
| **[`mcp-high-throughput-gateway`](https://github.com/ai-geek-orbit/mcp-high-throughput-gateway)** | `C# / .NET 10` `Redis` `Docker` | Production MCP gateway enforcing token-bucket rate limits, semantic caching, circuit breakers, and multi-tenant tool routing (**p99 overhead less than 4ms**). |
| **[`agent-eval-harness`](https://github.com/ai-geek-orbit/agent-eval-harness)** | `Python` `AsyncIO` `OpenTelemetry` | Automated evaluation pipeline scoring multi-agent tool accuracy, trajectory latency, and regression drift across model upgrades. |
| **[`low-latency-inference-router`](https://github.com/ai-geek-orbit/low-latency-inference-router)** | `C++20` `Python` `gRPC` | Dynamic LLM traffic router classifying prompt complexity in real time to balance speed vs. reasoning depth with zero-drop failover. |
| **[`dsa-systems-patterns-cpp-python`](https://github.com/ai-geek-orbit/dsa-systems-patterns-cpp-python)** | `C++20` `Python` | Production-grade concurrency primitives (lock-free ring buffers, thread-safe LRU, token-bucket limiters) and algorithmic patterns with complexity proofs. |

---

### Upstream Open-Source Focus

Active contributor and systems researcher across core AI agent and low-latency execution ecosystems:

* **Agent Runtimes & Protocols:** [`google/adk-python`](https://github.com/google/adk-python) · [`google/mcp`](https://github.com/google/mcp) · [`microsoft/agent-framework`](https://github.com/microsoft/agent-framework)
* **Guardrails & Observability:** [`NVIDIA/NeMo-Guardrails`](https://github.com/NVIDIA/NeMo-Guardrails) · [`mlflow/mlflow`](https://github.com/mlflow/mlflow)
* **Event-Driven & Low-Latency Engines:** [`nautechsystems/nautilus_trader`](https://github.com/nautechsystems/nautilus_trader)

---

### Core Technology Matrix

| Domain | Technologies & Patterns |
| :--- | :--- |
| **AI Systems & Agents** | Model Context Protocol (MCP), Multi-Agent Orchestration, Automated Evals, Hybrid RAG, Semantic Caching, Speculative Decoding |
| **Languages** | C# (.NET 8/10), Python (AsyncIO, FastAPI), Modern C++20, TypeScript / JavaScript, SQL |
| **Distributed Infra** | Apache Kafka, Redis, Microservices, Event Sourcing, FinTech Reconciliation Engines, Lock-Free Concurrency |
| **Cloud, Security & Ops** | Docker, Linux Performance Tuning, Caddy / Reverse Proxies, Azure, Oracle Cloud (OCI), OpenTelemetry |

---

### GitHub Engineering Telemetry

<div align="center">

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=ai-geek-orbit&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0D1117)
![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=ai-geek-orbit&layout=compact&theme=tokyonight&hide_border=true&bg_color=0D1117)

</div>
