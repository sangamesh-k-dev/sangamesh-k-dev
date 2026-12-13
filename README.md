# Hi, I'm Sangamesh K

**Systems & Backend Engineering · 100 Days of Open Source**

![Challenge](https://img.shields.io/badge/100_Days_of_Open_Source-Day_01%2F100-0969da?style=flat-square)
![Language](https://img.shields.io/badge/Go-Standard_Library-00ADD8?style=flat-square&logo=go&logoColor=white)
![Focus](https://img.shields.io/badge/Focus-Databases_%26_Networking-2ea44f?style=flat-square)

---

### What I'm Building

I'm taking on **100 Days of Open Source** — building foundational infrastructure from scratch to deeply understand how databases, network protocols, concurrency, memory management, and developer tools work under the hood.

- **From-scratch engineering:** Standard-library-first implementations over black-box wrappers
- **Verifiable quality:** Automated unit & integration tests, race detection, fuzzing, and CI
- **Honest benchmarking:** Real, reproducible measurements with documented trade-offs

---

### 100 Days of Open Source — Project Log

| Day | Project | Stack | Highlights | Release |
| :---: | :--- | :--- | :--- | :---: |
| **01** | **[TinyCache](https://github.com/nexussoftwareproducts/tinycache)** | Go · TCP · RESP2 | Redis-inspired in-memory KV cache: 18 commands, lazy/active TTL, $O(1)$ LRU eviction, CLI, fuzzing & benchmarks | [`v0.1.0`](https://github.com/nexussoftwareproducts/tinycache/releases/tag/v0.1.0) |

---

### Featured Project — [TinyCache](https://github.com/nexussoftwareproducts/tinycache)

- **Architecture:** Thread-safe storage engine (`sync.Mutex`), doubly-linked-list LRU under a logical byte budget, injectable `Clock` for deterministic TTL tests, bounded goroutine TCP server, and an interactive CLI (`tinycache-cli`)
- **Verified Quality:** `go vet`, `go test -race -cover` passing on GitHub Actions CI, plus `189k+` `FuzzParse` fuzz executions
- **Measured Performance (`windows/amd64`, Go `1.27.4`):** `~95–100 ns/op` direct store `Get`/`Set` · `29.88 µs` median / `45.37 µs` p95 TCP loopback latency

---

### Core Engineering Focus

`Go` · `TCP/IP Networking` · `Protocol Design (RESP2)` · `Concurrent Systems` · `Cache Eviction & TTL` · `Testing & Benchmarking` · `GitHub Actions CI`