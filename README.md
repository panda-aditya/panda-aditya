<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
  <img alt="Aditya Panda. SWE, systems, founder. Systems that have to be right." src="./assets/banner-dark.svg" width="100%">
</picture>

<p align="center">
  <a href="https://adityapanda.dev"><img src="https://img.shields.io/badge/Portfolio-adityapanda.dev-ff5a24?style=flat-square&labelColor=0b0c0b" alt="Portfolio"></a>
  <a href="https://adityapanda.dev/Aditya-Panda-Resume.pdf"><img src="https://img.shields.io/badge/R%C3%A9sum%C3%A9-PDF-ff5a24?style=flat-square&labelColor=0b0c0b" alt="Résumé (PDF)"></a>
  <a href="https://linkedin.com/in/itsadityapanda"><img src="https://img.shields.io/badge/LinkedIn-itsadityapanda-ff5a24?style=flat-square&labelColor=0b0c0b&logo=linkedin&logoColor=ece7dc" alt="LinkedIn"></a>
  <a href="mailto:pandakaditya@gmail.com"><img src="https://img.shields.io/badge/Email-pandakaditya%40gmail.com-ff5a24?style=flat-square&labelColor=0b0c0b&logo=gmail&logoColor=ece7dc" alt="Email"></a>
</p>

I build **order books, valuation engines and forecasting models**, and show the tests behind them. I'm a CSE undergraduate at **MIT Manipal** (class of 2029) and co-founder & CEO of **Forma Labs**.

**Open to SWE, quant-dev and quant-research internships for summer 2027.**

<div align="center">

| **375** | **291** | **99.5%** | **281 ns** |
|:---:|:---:|:---:|:---:|
| trading-engine tests | valuation-engine tests | of judged fills match Nasdaq<br>(lowest of 3 stocks) | P50 per order, risk + matching |

</div>

## Selected work

### [Lumina](https://github.com/panda-aditya/lumina-engine) &nbsp;·&nbsp; valuation engine
A valuation engine for US public equities that returns a **distribution of fair values instead of one number**, and tells you what growth the current price already assumes.

- SEC EDGAR filings → CAPM-discounted DCF → **5,000 Monte Carlo trials** for a P10–P90 range → reverse DCF for the growth the market is pricing in
- Backtested point-in-time on **300 companies from 2018 on**, delisted ones included; across 1,500 company-years, total model value came to **1.02×** total market value
- **291 backend + 14 frontend tests** in CI, with type checks, linting and a browser smoke test

`Python` `FastAPI` `NumPy` `Next.js` `TypeScript` &nbsp;→&nbsp; **[Live demo](https://lumina.adityapanda.dev)** · [Case study](https://adityapanda.dev/projects/lumina-engine) · [Code](https://github.com/panda-aditya/lumina-engine)

### [Fulcrum](https://github.com/panda-aditya/fulcrum) &nbsp;·&nbsp; order book & matching engine
An order and execution simulator in **C++20**, built to be measured rather than claimed: every session replays bit for bit, and its book is checked against Nasdaq's after every message.

- Price-time priority limit order book, matching engine, pre-trade risk and P&L behind one **deterministic venue API**
- Replays Nasdaq **LOBSTER** order-level data: **99.5–99.8%** of judged fills match on AAPL, AMZN and GOOG
- **2.8M calls/s, 281 ns P50** on the full risk → match → positions path · **375 GoogleTest cases**, ASan/UBSan, GCC/Clang/MSVC
- Runs in the browser, compiled to WebAssembly from the same sources

`C++20` `CMake` `GoogleTest` `WebAssembly` &nbsp;→&nbsp; **[Interactive demo](https://fulcrum.adityapanda.dev)** · [Case study](https://adityapanda.dev/projects/fulcrum) · [Code](https://github.com/panda-aditya/fulcrum)

### [Praxis](https://github.com/panda-aditya/praxis) &nbsp;·&nbsp; trading research platform
S&P 500 research built to be **honest about what it finds**: point-in-time data, results scored against every configuration tried, and a market-neutral book paper-traded every session behind Fulcrum's C++ risk checks.

- Point-in-time prices and filings, walk-forward and purged k-fold evaluation, and a **deflated Sharpe ratio over all 23 configurations tried**, reported even when it says "not significant"
- Dollar-, beta- and sector-neutral book of ~90 names, **live on paper since 14 Dec 2026**; every order passes Fulcrum's risk engine via pybind11
- Order-book research on Nasdaq data: mid-price prediction with a DeepLOB-style network, plus a market-making study

`Python` `C++` `pybind11` `PyTorch` &nbsp;→&nbsp; **[Live report](https://praxis.adityapanda.dev)** · [Case study](https://adityapanda.dev/projects/praxis) · [Code](https://github.com/panda-aditya/praxis)

<details>
<summary><b>Also built</b></summary>
<br>

- **[Glide](https://adityapanda.dev/projects/glide)**: real-time buggy tracker for the MIT Manipal campus, being rebuilt from prototype into a full-stack app *(in progress)*
- **[ASL Interpreter](https://adityapanda.dev/projects/asl-interpreter)**: two-way, real-time translation between American Sign Language and English, tuned for low-latency inference

</details>

## Experience

| Where | Role | When |
|---|---|---|
| **Forma Labs** | Co-Founder & CEO<br>Frontend-as-a-subscription for AI-native SaaS founders. I run clients, commercial terms and finance. | 2026&nbsp;–&nbsp;now |
| **Bloomunity** | Co-Founder<br>Backend for campus clean-up drives: volunteer registration and event tracking. | 2025&nbsp;–&nbsp;now |
| **Placement Cell, MIT Manipal** | Junior Coordinator<br>Internship and placement drives. | 2025&nbsp;–&nbsp;2026 |
| **Manipal Institute of Technology** | B.Tech, Computer Science & Engineering | 2025&nbsp;–&nbsp;2029 |

**Certificates:** Google Advanced Data Analytics · McKinsey Forward Learning Program · Yale: Financial Markets<br>
**Also involved:** AIESEC · IAESTE LC Manipal · E-Cell · The Consulting Club at Manipal

## Toolkit

| Area | Tools |
|---|---|
| **Languages** | `Python` `C++20` `C` `Java` `TypeScript` `JavaScript` `SQL` `Bash` |
| **Systems** | `Modern C++ (STL, atomics, jthreads)` `POSIX` `CMake` `GDB` `GoogleTest` `ASan / UBSan` |
| **AI / Data** | `PyTorch` `FinBERT` `NumPy` `Pandas` `OpenCV` `QuantLib` |
| **Web** | `FastAPI` `Next.js` `Firebase` `Supabase` `Leaflet.js` |
| **Tools** | `Git` `GitHub Actions` `GitLab` `Linux` `Jupyter` |

---

**Off the clock:** basketball, the gym and coffee. I've lived in New York, Mumbai and Chennai. Happy to talk about systems, markets, or what we're building at Forma Labs.
