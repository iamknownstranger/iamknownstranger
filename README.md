# Hi, I’m Chandra

I’m a quantitative developer. I build Python infrastructure for market data, risk, and research, along with applied AI tools that query those systems.

[My website](https://iamknownstranger.github.io/) · [LinkedIn](https://www.linkedin.com/in/chandra-sekhar-mullu/) · [Email me](mailto:sekharmullu@gmail.com)

### What I’m building here

**[Wedge](https://github.com/iamknownstranger/wedge)** is a multi-venue paper trading desk and replayable risk benchmark. In the [hosted sandbox](https://wedgex.streamlit.app/), compare live order books, route simulated orders, and inspect session P&L. The local Tundra and IglooDB pipeline serves risk views through read-only MCP queries.

**[IglooDB](https://github.com/igloodb/igloodb)** is an experimental single-node SQL federation engine built with Rust, DataFusion, and Arrow. It queries PostgreSQL alongside Parquet and caches eligible results in memory. I built it using AI coding tools. The source checkout includes a JSON CLI and read-only MCP tools. The [quickstart](https://igloodb.github.io/docs/quickstart/) runs without a database. For the query engine, start with [filter pushdown](https://github.com/igloodb/igloodb/blob/main/crates/igloo-query/src/pushdown.rs) and its [differential tests](https://github.com/igloodb/igloodb/blob/main/tests/pushdown.rs).

**[Portfolio Pulse](https://github.com/iamknownstranger/portfolio-pulse)** is a Python investment research workspace for portfolio analytics and backtesting. Its [AI Research Copilot](https://github.com/iamknownstranger/portfolio-pulse#ai-research-copilot) uses deterministic tools and shows the read-only SQL it ran. The [backtest engine](https://github.com/iamknownstranger/portfolio-pulse/blob/main/common/backtesting.py) tracks execution timing, costs, cash, and holdings. See the [methodology](https://github.com/iamknownstranger/portfolio-pulse/blob/main/docs/BACKTEST_RESEARCH.md) and [accounting regression tests](https://github.com/iamknownstranger/portfolio-pulse/blob/main/tests/test_backtesting_regressions.py) for the simulation assumptions.

### What I’ve worked on

On Millennium’s Enterprise Risk Technology team (July 2022–February 2026), I designed and built a distributed stress-calculation framework covering 2M+ positions and 4,000 scenarios. I also worked on a self-service Ray/Dask compute grid, an Arrow-based risk library with Python and Java bindings, and a data orchestration library used by more than 100 developers. Before that, I built real-time AI backend services at Marsview.ai, acquired by Eltropy.

If you’re building trading tools, research platforms, or market data systems, or want to talk open source, [send me an email](mailto:sekharmullu@gmail.com).
