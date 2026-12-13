<div align="center">

# SANGAMESH K
### **Systems, Backend & Full-Stack Engineer**
*Building databases, network protocols, and developer infrastructure from scratch — **100 Days of Open Source**.*

<br/>

<a href="https://github.com/sangamesh-k-dev/tinycache">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=20&duration=2600&pause=1100&color=00F2FE&center=true&vCenter=true&width=760&lines=100+Days+of+Open+Source+%7C+Day+01%3A+TinyCache;Go+%E2%80%A2+TCP+Networking+%E2%80%A2+RESP2+%E2%80%A2+LRU+%E2%80%A2+TTL;Databases%2C+Concurrency+%26+Systems+Internals;Standard-Library-First+Engineering+%26+Real+Benchmarks" alt="Engineering Focus" />
</a>

<br/><br/>

[![Challenge](https://img.shields.io/badge/100_Days_of_Open_Source-Day_01%2F100-00F2FE?style=for-the-badge&logo=opensourceinitiative&logoColor=black)](https://github.com/sangamesh-k-dev/tinycache)
[![Language](https://img.shields.io/badge/Go-Standard_Library-00ADD8?style=for-the-badge&logo=go&logoColor=white)](https://github.com/sangamesh-k-dev/tinycache)
[![Focus](https://img.shields.io/badge/Systems-Databases_%26_TCP-2EA44F?style=for-the-badge&logo=databricks&logoColor=white)](https://github.com/sangamesh-k-dev/tinycache)
[![CI](https://img.shields.io/badge/Verified-Tests_%2B_Race_%2B_Fuzz-EF4444?style=for-the-badge&logo=githubactions&logoColor=white)](https://github.com/sangamesh-k-dev/tinycache/actions)

</div>

---

### About Me

* **Currently building:** **100 Days of Open Source** — implementing core databases, caching engines, network servers, and developer tools from scratch in Go.
* **Engineering philosophy:** Understand every layer — TCP framing, mutex synchronization, memory accounting, expiration, eviction, and reproducible benchmarking — before reaching for abstractions.
* **Also building:** Production mobile & full-stack ecosystems (**Flutter**, **React Native**, **Next.js**, **NestJS**, **PostgreSQL**).
* **Reach me:** [sangamesh.sylonow@gmail.com](mailto:sangamesh.sylonow@gmail.com) · [linkedin.com/in/sangamesh-karsanga](https://www.linkedin.com/in/sangamesh-karsanga)

---

### Connect

<div align="center">

<a href="https://www.linkedin.com/in/sangamesh-karsanga">
  <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
</a>
&nbsp;
<a href="mailto:sangamesh.sylonow@gmail.com">
  <img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail" />
</a>
&nbsp;
<a href="https://github.com/sangamesh-k-dev">
  <img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
</a>

</div>

---

### 100 Days of Open Source — Project Log

| Day | Project | Stack | Key Engineering Internals | Release |
| :---: | :--- | :--- | :--- | :---: |
| **01** | **[TinyCache](https://github.com/sangamesh-k-dev/tinycache)** | `Go` · `TCP` · `RESP2` | Thread-safe KV cache, 18 Redis-subset commands, binary-safe parser, lazy/active TTL, $O(1)$ LRU eviction, CLI & benchmarks | [`v0.1.0`](https://github.com/sangamesh-k-dev/tinycache/releases/tag/v0.1.0) |

---

### Featured Project — [TinyCache](https://github.com/sangamesh-k-dev/tinycache) (`Day 01/100`)

> **Stack:** Go 1.22+ (Standard Library) · TCP (`net`) · RESP2 Protocol · `sync.Mutex` · `container/list` LRU · GitHub Actions CI

```text
tinycache-cli / redis-cli / Go Client
        │  TCP · 127.0.0.1:6380 · RESP2
        ▼
  Bounded Goroutine TCP Server ──▶ Buffered RESP2 Parser ──▶ 18-Command Registry
                                                                   │
                                                                   ▼
                                           Thread-Safe Store (Map + O(1) LRU + TTL)
```

* **Zero External Dependencies:** Built from scratch using Go's standard library (`net`, `bufio`, `sync`, `container/list`).
* **Verified Quality:** `gofmt`, `go vet`, unit & TCP integration tests (`75–96%` coverage), `go test -race` on Linux CI, and `189k+` `FuzzParse` fuzz executions.
* **Measured Performance (`windows/amd64`, Go `1.27.4`):** `99.57 ns/op` (`StoreSet`), `95.24 ns/op` (`StoreGet`), `29.88 µs` median / `45.37 µs` p95 TCP loopback latency.

---

### Core Technical Stack

<div align="center">

![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

</div>

<br/>

<div align="center">
  <sub>Built in public · Day by day · Systems engineering from first principles.</sub>
</div>