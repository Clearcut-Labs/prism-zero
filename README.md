<p align="center">
  <img src="assets/hero.svg" width="100%" alt="Prism Zero — local generation, explicit checks and deliberate training">
</p>

<h1 align="center">Prism Zero</h1>

<p align="center">
  <strong>Offline-first Python toolkit for generating candidates, verifying explicit rules, and curating local LoRA training data.</strong><br>
  Part of <a href="https://github.com/clearcut-labs">Clearcut Labs</a>
</p>

<p align="center">
  <a href="#quick-start"><img src="https://img.shields.io/badge/Mode-Offline_First-7c3aed?style=flat-square" alt="Offline-first"></a>
  <a href="VALIDATION.md"><img src="https://img.shields.io/badge/Checks-Explicit_Verifiers-10b981?style=flat-square" alt="Validation"></a>
  <a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/PRs-Welcome-0284c7?style=flat-square" alt="Contributing"></a>
</p>

<p align="center">
  <a href="#quick-start">Quickstart</a> •
  <a href="#how-it-works">Pipeline</a> •
  <a href="#routes">Routes</a> •
  <a href="VALIDATION.md">Validation</a> •
  <a href="CONTRIBUTING.md">Contribute</a>
</p>

---

## Routes

| Goal | Where to start |
| --- | --- |
| Try the pipeline with zero model downloads | Run the scripted demo in [Quickstart](#quick-start) |
| Understand what a pass guarantees | Read [Validation notes](VALIDATION.md) |
| Connect a local model checkpoint | Expand **Local models & LoRA training** below |

---

## Quick Start

```bash
git clone https://github.com/clearcut-labs/prism-zero.git
cd prism-zero
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -e .
```

Run the scripted verification demo (no model download required):

```bash
python -m prism_zero.cli --scripted-demo
```

---

## How It Works

<details open>
  <summary><strong>Verification & Curation Pipeline (Mermaid diagram)</strong></summary>

```mermaid
flowchart LR
  Prompt["Task Prompt"] --> Gen["Candidate Generator (Scripted / Local Model)"]
  Gen --> Check["Explicit Verifiers (AST, JSON Schema, Regex, Arithmetic)"]
  Check -->|"Fail & Budget Left"| Gen
  Check -->|"Pass"| Curate["Deduplicated JSONL Dataset"]
  Curate --> LoRA["Optional Local LoRA Training"]
```

</details>

<details>
  <summary><strong>What the Verifiers Check (and What They Don't)</strong></summary>

  1. **Generate** a candidate using the scripted demo or a trusted local checkpoint.
  2. **Check** configured rules such as Python syntax, JSON Schema, regex assertions, or exact arithmetic.
  3. **Retry** within the configured attempt budget when a candidate fails.
  4. **Export** accepted examples to deduplicated JSONL for separate review and optional training.

  > A pass establishes **only** that the configured checks passed. A correct answer does not prove the explanation is correct, and retrying a prompt can mask brittle behavior. See [VALIDATION.md](VALIDATION.md) for details.

</details>

<details>
  <summary><strong>Local Models, Dataset Contract & LoRA Training</strong></summary>

  - **Local models:** Point the runner at a local checkpoint only after verifying the scripted pipeline works end-to-end.
  - **Dataset contract:** Accepted outputs are written as deduplicated JSONL records for human inspection before any fine-tuning.
  - **LoRA training:** Keep training runs isolated from unverified outputs; review accepted examples first.

</details>

---

<p align="center">
  <sub>Maintained by <a href="https://github.com/clearcut-labs">Clearcut Labs</a> · <a href="https://github.com/clearcut-labs/Prism-Ai">Prism AI</a> · <a href="https://github.com/clearcut-labs/prism-docs">Docs Hub</a></sub>
</p>
