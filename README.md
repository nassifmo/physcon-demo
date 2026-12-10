# PhysCon (`pcc-phys/v2`) — Two-Page Brief + Achievements & Live WebAssembly Demo

- **Start Here — [Two-Page Brief + Achievements (PDF)](https://nassifmo.github.io/physcon-demo/PhysCon_Brief_and_Achievements.pdf)** *(Plain-language problem & solution brief, cloud scale-up budget, and all 11 verified achievements)*
- **Interactive Demo — [Live 113.5 KB WebAssembly Playground](https://nassifmo.github.io/physcon-demo/)** *(Runs client-side in microseconds with zero GPU and zero answer key)*

---

## Overview

**PhysCon** compiles LLM scientific derivations (`<phys_step>`) into Proof-Carrying Code (`pcc-phys/v2`) certificates verified deterministically in **5.2 to 183.6 microseconds on CPU** (`0.00 GB` GPU, zero ground-truth answer key required) across Python, thread-safe C11, and a standalone **113.5 KB WebAssembly (`pcc_phys_v2.wasm`)** binary.

- **Mechanized Soundness:** **20 Lean 4 (v4.14.0) theorems** (`0 sorry`, `0` custom axioms) + **4 Z3 IEEE-754 Binary64 proofs**.
- **Unspoofable RLVR Referee:** **0.0% spoof false-accept rate** on N=50 blinded derivations vs. **52.0%** on a `Qwen3-4B` LLM reward judge (`~2.1 s/item`).
- **Token-Efficient Self-Repair:** **100.0% accuracy**, **0 false-safe commits**, and **72.5% fewer tokens** than `Majority@4` across N=640 episodes.
- **Continuum Sub-Grid Safety:** Catches **100/100** hidden inter-grid curve violations across 10 scientific fields in **0.13 s** in C11.

**Author:** Mohamad Nassif (AUB ECE / University of Toronto affiliation — `mohamad.nassif@mail.utoronto.ca`)
