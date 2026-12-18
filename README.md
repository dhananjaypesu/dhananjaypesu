## Dhananjay Narayan

Backend and distributed systems. B.Tech CSE at **PES University**, Bengaluru (2023–2027).

I learn a system by building it from the bottom up with no dependencies — then benchmarking it,
breaking it on purpose, and writing down what it actually cost. Four of the repositories below are
the layers of a database, taken one at a time.

```mermaid
flowchart TB
    Q["<b>quarry</b> — SQL engine<br/>lexer · binder · planner · volcano executor"]
    S["<b>lsmdb</b> — storage engine<br/>LSM-tree · WAL · bloom filters · compaction"]
    R["<b>raftkv</b> — consensus<br/>Raft · log replication · snapshots"]
    L["<b>lodestar</b> — vector search<br/>HNSW graphs · product quantization"]
    Q ==>|"imports it: predicates become byte ranges"| S
    R -.->|"the replication layer, built separately"| S
    L -.->|"the search problem with no total order to index by"| S
```

The solid edge is a real dependency — quarry is built on lsmdb and cannot run without it. The dotted
ones are not yet wired: raftkv replicates its own store, and putting lsmdb underneath it is the
obvious next step rather than something already done.

| Project | What it is | Measured |
|---|---|---|
| **[lsmdb](https://github.com/dhananjaypesu/lsmdb)** | LSM-tree storage engine — skip-list memtable, CRC'd write-ahead log with torn-tail recovery, bloom-filtered SSTables, leveled compaction, MVCC snapshots | 387K writes/s, 530K reads/s, 4.5× write amplification. Batching one 3 ms fsync across 100 writes raised durable throughput **90×** |
| **[quarry](https://github.com/dhananjaypesu/quarry)** | SQL database on top of lsmdb — lexer, Pratt parser, binder, access-path selection, volcano executor, transactions | 106K rows/s load, 120K point lookups/s. Order-preserving key encoding is what lets a `WHERE` clause become a byte range |
| **[raftkv](https://github.com/dhananjaypesu/raftkv)** | Raft consensus from scratch — leader election, log replication, snapshotting, linearizable reads via ReadIndex | **15×** write throughput (322 → 4,870 ops/s) after finding an fsync held inside the consensus lock — [the write-up](https://dhananjaypesu.github.io/writing/group-commit/) |
| **[lodestar](https://github.com/dhananjaypesu/lodestar)** | Approximate nearest-neighbour search — HNSW graphs, product quantization, lock-free concurrent search | Exact top-10 **951×** faster than brute force at 91% recall; still **198×** faster at 100% |

All four are Go with **zero external dependencies**, tested under the race detector in CI.

### How I test

Correctness claims in these repos are checked against an independent oracle rather than against the
system itself, because a system that is consistently wrong passes its own assertions:

- **lsmdb** runs 30,000 random operations against a plain Go map and requires agreement three times
  over — live, after compaction, and after a simulated crash and recovery.
- **quarry** runs 3,000 random SQL statements against a Go map, cross-checking every state through a
  full scan, an index scan, and a key range.
- **raftkv** injects network partitions and node crashes deterministically, proving a
  minority-partitioned leader can never commit and that logs reconverge after a heal.
- **lodestar** scores every recall assertion against brute-force ground truth.

The measurement I most enjoyed finding: in lodestar, a product-quantized index's recall **does not
respond to search effort at all** — flat across 16× the work — because the limit is the compressed
codes, not the graph walk. Rescoring survivors exactly turns the same curve into 0.26 → 0.96. Two
independent error sources, and only one of them is worth spending on.

### Open source

**18 pull requests merged** into seven projects I don't own. Most started as a bug I hit while using the tool:

| Project | Merged | What I changed |
|---|---|---|
| **[teams-for-linux](https://github.com/IsmaelMartinez/teams-for-linux)** ★5.3k | [1](https://github.com/IsmaelMartinez/teams-for-linux/pull/2893) | *Open config file* and *Open config folder* in the Settings menu |
| **[mockagents](https://github.com/mockagents/mockagents)** | [5](https://github.com/mockagents/mockagents/pulls?q=is%3Apr+is%3Amerged+author%3Adhananjaypesu) | Kept recorded cassettes loadable after a torn final line, skipped oversized lines instead of failing the whole import, stopped logging connection faults as HTTP 200, added `--redact` to imports |
| **[Opencollab-mcp](https://github.com/prakhar1605/Opencollab-mcp)** | [5](https://github.com/prakhar1605/Opencollab-mcp/pulls?q=is%3Apr+is%3Amerged+author%3Adhananjaypesu) | Told a rate-limited 403 apart from a denied one, reused one HTTP client instead of one per request, fixed both GitHub search queries |
| **[pharos-cli](https://github.com/Wpnx330/pharos-cli)** | [3](https://github.com/Wpnx330/pharos-cli/pulls?q=is%3Apr+is%3Amerged+author%3Adhananjaypesu) | `--version` on the root command, end-to-end tests for search flags, a changelog |
| **[Podiom](https://github.com/Podiom/Podiom)** | [2](https://github.com/Podiom/Podiom/pulls?q=is%3Apr+is%3Amerged+author%3Adhananjaypesu) | Documented the undocumented CLI commands |
| **[lyftr](https://github.com/Cawlumm/lyftr)** ★384 | [1](https://github.com/Cawlumm/lyftr/pull/139) | Normalised saved food names so one food is one favourite |
| **[teapot-lang](https://github.com/Sim20004/teapot-lang)** | [1](https://github.com/Sim20004/teapot-lang/pull/13) | `--version` for the interpreter CLI |

### Also built

| Project | What it is |
|---|---|
| **[skatesense](https://github.com/dhananjaypesu/skatesense)** | Capstone: recognises figure-skating jumps from video, feeding MediaPipe pose landmarks into a BiLSTM, and flags the frames where technique breaks down. Flask web app |
| **[minikv](https://github.com/dhananjaypesu/minikv)** | Redis-style key-value store in C11 — hash table from scratch, atomic-rename persistence, tested under AddressSanitizer and UBSan |
| **[pollcast](https://github.com/dhananjaypesu/pollcast)** | Live polls and audience Q&A for lectures and fests — the room joins by code or QR, results update on every screen in real time |
| **[churn-retention-ml](https://github.com/dhananjaypesu/churn-retention-ml)** | Churn model that decides *whom to call* on a fixed budget — **2.1×** the campaign profit of discounting everyone; served by a Flask API in Docker |
| **[resume-match](https://github.com/dhananjaypesu/resume-match)** | Scores a resume against a job description the way an ATS reads it, and lists what to fix — CLI, web app and JSON API |
| **[flask-secure-starter](https://github.com/dhananjaypesu/flask-secure-starter)** | Flask template that is secure by default — CSRF, scrypt, rate limits, CSP, safe uploads; most of its tests check that a specific attack is blocked |
| **[perihelion](https://github.com/dhananjaypesu/perihelion)** | A small orbital arcade game in TypeScript and canvas — **[play it](https://dhananjaypesu.github.io/perihelion/)** |

### Tools

- **Languages** Go · C · Python · TypeScript · JavaScript · Java · C++ · SQL
- **Systems** concurrency and the race detector · profiling · benchmarking · distributed systems · Docker · Linux
- **Web & data** Flask · Node.js · Express · React · PostgreSQL · MongoDB · Redis · pandas · scikit-learn

### Elsewhere

Bengaluru, India · [Website](https://dhananjaypesu.github.io) · [Writing](https://dhananjaypesu.github.io/writing/group-commit/) · [LinkedIn](https://www.linkedin.com/in/dhananjay-narayan-938869444) · [narayandhananjay7@gmail.com](mailto:narayandhananjay7@gmail.com)

Looking for **backend / SDE internship and new-grad** roles.
