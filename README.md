# Hi there, I'm zhyzx35607 👋

**AI Agent Systems · Full-Stack Engineering · Domain-Driven Platforms**

Building **verifiable AI agents** (bounded tool loops, deterministic state machines, citation & patch guards), **clinical & enterprise workflow platforms**, and **creative interactive systems**.

[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)](#)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?logo=typescript&logoColor=white)](#)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)](#)
[![Vue 3](https://img.shields.io/badge/Vue_3-4FC08D?logo=vuedotjs&logoColor=white)](#)
[![React 18](https://img.shields.io/badge/React_18-61DAFB?logo=react&logoColor=black)](#)
[![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)](#)
[![Spring Cloud](https://img.shields.io/badge/Spring_Cloud-6DB33F?logo=spring&logoColor=white)](#)
[![Rust / WASM](https://img.shields.io/badge/Rust-WebAssembly-000000?logo=rust&logoColor=white)](#)

---

## Featured Open-Source Matrix

### 1. Verifiable AI Agents & Runtime Systems

| Repository | Stack | What It Solves |
| :--- | :--- | :--- |
| **[TraceForge](https://github.com/zhyzx35607/TraceForge)** | Python · FastAPI · React · Docker | Evidence-backed incident investigation & repair workbench with hybrid lexical RRF search, SHA-256 digest-bound human approval, and isolated regression verification. |
| **[Warehouse Modeling Agent](https://github.com/zhyzx35607/warehouse-modeling-agent)** | Python · LangGraph · SQL · Vue 3 | Multi-stage data warehouse modeling workflow (ODS/DIM/DWD/DWS/ADS), deterministic SQL compilation, lineage tracking, and a zero-dependency CSV reconciliation lab. |
| **[Knowledge Navigator Agent](https://github.com/zhyzx35607/knowledge-navigator-agent)** | Python · FastAPI · SQLite FTS5 | Scoped personal research agent with bounded `search -> read -> final` loops, BM25 + optional embedding RRF recall, and live citation hash/staleness checks. |
| **[Report Workbench Agent](https://github.com/zhyzx35607/report-workbench-agent)** | Python · FastAPI · SQLite · SSE | Bounded tool-calling analytical workbench separating deterministic Decimal statistics & SVG charts from LLM interpretation, with serialized batch queues. |
| **[Agent Architecture Lab](https://github.com/zhyzx35607/agent-architecture-lab)** | Python 3.12 (Stdlib Only) | Four zero-dependency reference implementations: Deterministic StateGraph, Multi-Agent Handoff Runtime, Scoped Browser Research, and Approval-Bound Safe Coding. |
| **[Generic WeChat Agent (G4W)](https://github.com/zhyzx35607/generic-wechat-agent)** | Python · HNSW · Scheduler | Long-running personal assistant runtime featuring Conductor/Worker orchestration, persistent memory timelines, scheduled check-ins, and local knowledge ingestion. |

### 2. Healthcare AI & Clinical Decision Support

| Repository | Stack | What It Solves |
| :--- | :--- | :--- |
| **[Qingyan Eye Care (清眼)](https://github.com/zhyzx35607/qingyan-eye-care)** | Flutter · FastAPI · SQLite | Cross-platform ophthalmic consultation & auxiliary care system supporting streaming DeepThought reasoning, multi-role voice summaries, and 10-section EMR conflict checks. |
| **[MedGraph-Agent](https://github.com/zhyzx35607/medgraph-agent)** | Python · FastAPI · Knowledge Graph | Explainable five-stage clinical reasoning pipeline: positive/negated phenotype mapping, IC-weighted graph ranking, Shannon entropy differential questioning, and EMR safety guards. |

### 3. Enterprise Architecture, Visualization & Microservices

| Repository | Stack | What It Solves |
| :--- | :--- | :--- |
| **[SpatialAssetHub](https://github.com/zhyzx35607/spatial-asset-hub)** | FastAPI · Vue 3 · TypeScript · DXF | Full-lifecycle campus & workplace spatial asset platform with a pure-Python CAD/DXF polygon parser, quota warning engine, interactive SVG floorplan twin, and optimistic-lock workflows. |
| **[OrgFlow Studio](https://github.com/zhyzx35607/orgflow-studio)** | React 18 · TypeScript · FastAPI | Metadata-driven organizational collaboration & dynamic form engine featuring a zero-`eval` deterministic AST expression evaluator and multi-sign DAG approvals. |
| **[MetricDeck](https://github.com/zhyzx35607/metricdeck)** | Vue 3 · TypeScript · Custom SVG | Zero-bloat 1920×1080 adaptive executive telemetry studio ([Live Demo](https://zhyzx35607.github.io/metricdeck/)) built entirely on strongly-typed SVG geometry primitives. |
| **[Smart Canteen Microservices](https://github.com/zhyzx35607/smart-canteen-microservices)** | Java 17 · Spring Cloud Alibaba · K3S | End-to-end ordering & pickup queue microservices using Nacos, Gateway, Sentinel, Redis Lua stock deduction, RocketMQ delayed cancellation, and STOMP WebSockets. |

### 4. Audio, Games & Creative Engineering

| Repository | Stack | What It Solves |
| :--- | :--- | :--- |
| **[ManiaLab 2.0](https://github.com/zhyzx35607/ManiaLab)** | Python · Audio DSP · Playwright | Local charting workbench for 6–10K osu!mania focused on onset/stem evidence, LN-aware lane assignment, and vertical preview tooling. |
| **[StarSweep: Deep Space Scavenger](https://github.com/zhyzx35607/star-sweep)** | TypeScript · HTML5 Canvas · MiniProgram | Dual-platform space shooter playable directly in the browser or WeChat MiniProgram, backed by procedural Web Audio synthesis and a 60fps headless balance simulator. |
| **[Music Composer Agent](https://github.com/zhyzx35607/music-composer-agent)** | Spring Boot · Python · FluidSynth | Structured AI music generation & deterministic MusicXML/MIDI-to-WAV transformation pipeline with revision lineage tracking. |
| **[Tetris (Rust + WASM)](https://github.com/zhyzx35607/Tetris)** | Rust · WebAssembly · Vite | Responsive Canvas 2D Tetris engine compiled from Rust to WASM with 7-bag randomization, wall kicks, and synthesized audio. |
| **[Momo's Atelier](https://github.com/zhyzx35607/momos-atelier)** | Vue 3 · Vite · Web Animations | Scroll-driven interactive illustrator portfolio & visual diary with height-field water ripples and clip-path theme transitions. |

---

## Engineering Principles

- **Deterministic Core, Bounded Models**: Separate deterministic computation (SQL compilation, AST formulas, Decimal stats, CAD geometry, safety rules) from LLM reasoning, enforcing strict schemas, step budgets, and human-in-the-loop approvals.
- **Reproducible Offline First**: Every flagship repository ships with synthetic datasets, deterministic offline demos, and automated test suites (`pytest` / `vitest` / `flutter test`) so anyone can verify behavior without external API keys.
