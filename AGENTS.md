# Agent guide

This file is a short map and working contract, not an encyclopedia. Keep repository knowledge in versioned docs and link it here. See [the harness-engineering inspiration](https://openai.com/index/harness-engineering/) for the principles behind this structure.

## Project direction

Infrared-IPS is the research baseline for a modern indoor positioning platform, extended toward Wi-Fi Channel State Information (CSI) localization and multimodal fusion. The intended direction is Rust for the core/runtime, with Python available for experiments and model training. The recovered MSc thesis is historical source material, not a current architecture mandate. Preserve provenance and distinguish original results from new claims.

## Repository map

- `README.md` — project overview and thesis link.
- `docs/thesis/README.md` — thesis contents and chapter index.
- `docs/thesis/chapters/` — Markdown thesis chapters and addendum.
- `docs/thesis/figures/` — chapter figures.
- `run_ips_demo.py`, `location_rules_engine/`, `location_sensors/`, `configuration/`, `test/` — legacy Python implementation and tests.
- `docs/` — architecture, research plans, decisions and experiment records. Add these as the project evolves; link authoritative documents here.

## Working contract

1. **Inspect before changing.** Read relevant source, tests, configuration and docs. The legacy repository dates from 2016; verify behavior rather than assuming it works on current Python or hardware.
2. **Make intent and evidence legible.** For substantial work, write a scoped plan with acceptance criteria, risks and validation steps. Record durable architecture/research decisions in `docs/`, not only chat or agent context.
3. **Preserve research integrity.** Separate replication, implementation changes and novel experiments. Record dataset provenance, hardware, environment, parameters, metrics and uncertainty. Never invent measurements, citations or results.
4. **Enforce boundaries.** Keep sensor acquisition/adapters, measurement models, fusion/localization, application interfaces and presentation distinct. Validate untrusted input at boundaries and use typed, explicit interfaces. Do not introduce Rust until a scoped design and compatibility strategy are agreed.
5. **Validate every change.** Run the narrowest relevant checks, then broader tests where practical. Report exact commands and results. If hardware is unavailable, say so and use deterministic fixtures/simulation where possible; don't claim hardware validation.
6. **Keep changes focused and reversible.** Avoid unrelated cleanup, destructive data changes, unrequested dependency upgrades, or deleting historical source. Preserve original thesis content when editing; fix links and validate them after moves.
7. **Keep this guide concise and true.** Add durable guidance only when it helps future agents; prefer links to detailed sources. Remove stale instructions when repository reality changes.

## Current known caveats

- Legacy Python files include Python-2 syntax and machine-specific paths; Python 3 compatibility and reproducibility are not established.
- No dependency lock/manifest or supported runtime is currently documented.
- CSI hardware, capture format, datasets and evaluation protocol are undecided. Treat these as explicit research/design questions, not settled assumptions.
- The original thesis PDF was replaced in the working tree by recovered Markdown chapters; its prior Git history remains the provenance. Validate chapter/figure links after edits.
