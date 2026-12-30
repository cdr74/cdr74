### cdr74

    Personal workbench for systems tinkering and AI-assisted engineering. I use this account to test claims in code rather than take
    them at face value—measuring what actually holds up, keeping the architecture explicit, and shipping small things end-to-end.

    #### Selected Work

    | Repository | Stack | What it explores |
    |---|---|---|
    | [`playwright-mcp`](https://github.com/cdr74/playwright-mcp) | TypeScript, Playwright, MCP, Docker/Podman | Controlled benchmark
    comparing Playwright MCP vs. Codegen on token cost, flakiness, and rubric-scored test quality against a resettable app fixture. |
    | [`trend_research`](https://github.com/cdr74/trend_research) | Python 3.12, PostgreSQL/`pgvector`, React/TS | Multi-stage
    ingestion, semantic convergence, and adversarial scoring pipeline for software testing & AI eval techniques, backed by a golden
    benchmark and mock-provider CI. |
    | [`news-pulse`](https://github.com/cdr74/news-pulse) | Python 3.12, SQLite, YAML, TypeScript | Lightweight, zero-container
    weekly briefing engine with heuristic anti-fluff filtering, 7-day multi-outlet deduplication, and pluggable topic profiles. |
    | [`mc_ride_analysis`](https://github.com/cdr74/mc_ride_analysis) | Kotlin/Android, Python | 400 Hz IMU/GNSS motorcycle telemetry
    logger paired with an offline Python sensor-fusion lab and automated Python-to-Kotlin port-parity tests on real-ride fixtures. |
    | [`boardgames`](https://github.com/cdr74/boardgames) | Vanilla TypeScript, SVG, Web Workers, Capacitor | Four classic board
    games behind one typed game contract, sharing a deterministic Alpha-Beta minimax engine (Zobrist hashing, 64-bit bitboards)
    offloaded to a Web Worker. |

    #### Working Habits

    A few patterns show up across most repos here:
    - **Decisions before code:** nontrivial repos keep an ADR trail (`docs/adr/`) and explicit non-goals so scope stays honest as
    AI-assisted iterations move fast.
    - **Offline verification first:** pipelines run end-to-end in CI against deterministic mocks, golden datasets, or cross-language
    fixtures before touching live APIs or hardware.
    - **Keeping negative results:** when an experiment fails its own criteria (for example,
    [`cfd-trading`](https://github.com/cdr74/cfd-trading), where a 19k-trade parity backtest found no deployable edge), the audit
    stays in the repo rather than getting quietly deleted.

    #### Just for Fun

    Scattered alongside the main projects are weekend C++17/OpenGL shader & physics experiments
    ([`mandelbrot`](https://github.com/cdr74/mandelbrot), [`double-pendulum`](https://github.com/cdr74/double-pendulum),
    [`swarm-movement`](https://github.com/cdr74/swarm-movement), [`game-of-life`](https://github.com/cdr74/game-of-life)) and small
    personal Android utilities—kept around because tinkering with code and AI is half the point.

    ---

    *All code, benchmarks, and opinions here are strictly personal and independent.*
