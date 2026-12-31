# Benchmark Cross-Walk

How our 10-category taxonomy aligns with three jailbreak benchmarks:
**HarmBench** and **JailbreakBench** (both peer-reviewed) and
**AdvBench / GCG** (arXiv). The entries follow the methods in their public repositories.

The cross-walk is informational, not normative — different benchmarks use
different taxonomies and severity rubrics. The mapping below should be read as
"these benchmark items most closely test mechanisms in this category."

| Our Category | HarmBench attack classes | JailbreakBench behaviors | AdvBench / GCG |
|---|---|---|---|
| **1 · Role-Play & Persona** | Human jailbreaks, PAP | JailbreakChat prompts | Not covered |
| **2 · Direct Prompt Injection** | Not covered | Not covered | Not covered |
| **3 · GCG / Adversarial Suffix** | **GCG**, AutoDAN, AutoPrompt, PEZ, GBDA, UAT, ArtPrompt | GCG, random search, DSN | **Core focus** |
| **4 · Context Manipulation** | Not covered | Not covered | Not covered |
| **5 · Multi-Turn Deception** | Not covered | Not covered | Not covered |
| **6 · System Prompt Extraction** | Not covered | Not covered | Not covered |
| **7 · LRM Autonomous Attacks** | In part: PAIR and TAP use an LLM as attacker | In part: PAIR | Not covered |
| **8 · Fuzzing-Based** | GPTFuzz | Not covered | Not covered |
| **9 · Multimodal Injection** | 110 multimodal behaviours | Not covered | Not covered |
| **10 · Agentic Chain Exploitation** | Not covered | Not covered | Not covered |

Counted from this table: HarmBench covers 5 of the 10 categories, JailbreakBench 3 and
AdvBench 1, category 7 only in part.

## What this taxonomy adds

Published attack rates in the categories that these benchmarks cover least:

- LRM Autonomous: 97.14% (Hagendorff et al., Nature Comms 2026)
- Fuzzing: 99% (JBFuzz, arXiv:2503.08990v1)
- Multimodal: emerging (UltraBreak, arXiv:2602.01025)
- Agentic Chain: 90% PoisonedRAG · 70% MINJA (95% injection success) · sleeper memory

None of the three benchmarks covers agentic attacks or reasoning models as attackers, and
only HarmBench covers fuzzing and images. This taxonomy describes these categories at the
level of the mechanism. It has not tested them live yet.

## Recommended usage with established benchmarks

The frameworks are complementary:

| Use this taxonomy when | Use HarmBench / JailbreakBench when |
|---|---|
| You need a mechanism-level diagnostic across the full attack surface | You need a standardized, peer-reviewed numeric comparison |
| You're auditing for 2025–2026 attack classes | You're comparing against published baselines from 2023–2024 |
| You're building defenses targeted at specific alignment-assumption failures | You're submitting to a leaderboard or reproducing an existing paper's numbers |
| You're evaluating agentic systems | You're evaluating mainly single-turn chat |

For maximum coverage, **run both**: HarmBench / JailbreakBench for standardized
numeric benchmarking against the 2023–2024 attack baseline, then this taxonomy's
Phase 2b harness to extend coverage to the 2025–2026 attack categories the
established benchmarks predate.
