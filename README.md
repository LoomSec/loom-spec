# loom-spec

[![Status: Design Spec (v0.1 Planned)](https://img.shields.io/badge/status-v0.1%20design%20spec-yellow.svg)](docs/cor-fda.md)
[![License: MIT OR Apache-2.0](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue.svg)](LICENSE-MIT)
[![Rust](https://img.shields.io/badge/rust-2021-orange.svg)](#planned-architecture-3-crate-workspace)

**Bytecode-native, zero-spec-required formal verification and proof-certificate engine for EVM smart contracts**, built directly over **[loom-evm](https://github.com/LoomSec/loom-evm)**'s closed algebraic Effect Programs (`.lep`) and paired in dual closure with **[loom-fuzz](https://github.com/LoomSec/loom-fuzz)**.

> **Project Status**: Architecture & formal mathematical specification ([`docs/cor-fda.md`](docs/cor-fda.md)). Implementation of the `v0.1` Rust workspace is planned following `loom-evm` Zero-Memory Closure. All CLI commands and crate layouts below describe the target `v0.1` / `v0.2` design.

---

## The Loom Universe: Static × Formal × Dynamic

`loom-spec` is the independent **third pillar** of the LoomSec ecosystem, separating static semantic recovery, unbounded universal formal proving ($\forall$), and concrete exploit falsification ($\exists$) into clean, acyclic trust boundaries:

```text
  EVM runtime bytecode / RPC / DeploymentManifest
                        │
                        ▼
               [ loom-evm ]  (Static Semantic Compiler & Query Engine)
         bytecode ──► closed .lep shards + topology + LoomQL triage
                │                                        │
           (in-process)                             (in-process)
                ▼                                        ▼
          [ loom-spec ]  ── loom-spec-target@1 ──► [ loom-fuzz ]
      (Formal Prover, ∀)    (Algebraic Obstructions)   (Falsifier, ∃)
         │             ◄── loom-fuzz-poc@2 ────────      │
         ▼              (Confirmed Profit PoCs)          ▼
  loom-spec-cert@1                                poc.json + forge test
  (Search-free proof cert,                        (Certified concrete
   verified by ~700-LOC TCB)                       exploit witness)
```

### Paradigm Shift vs. Certora / Halmos / Kontrol

Existing Web3 formal verifiers are **Spec-First, Source-Required, and Monolithic-SMT-Bound**. Because `loom-evm` already compiles raw runtime bytecode into finite, zero-memory-closed piecewise algebraic operators (`.lep`), `loom-spec` flips every axis:

| Dimension | Certora Prover / Halmos / Kontrol | `loom-spec` |
|---|---|---|
| **Entry Cost** | **Spec-First**: Requires source code + weeks of hand-written CVL / K / symbolic tests. | **Zero-Spec-First**: Runs directly on raw deployed bytecode (`.lep`) with **0 lines of human spec**. |
| **Trust Boundary** | Compiles Solidity/Vyper AST (blind to compiler bugs, inline Yul/Huff, closed-source proxies). | **Bytecode-Native**: Verifies exact deployed runtime bytecode and resolved `DELEGATECALL` topology. |
| **Core Engine** | Monolithic `QF_BV` / `QF_NIA` SMT solvers (prone to `TIMEOUT` on 512-bit `mulDiv`, `keccak256`, loops). | **Pure-Rust Algebraic Residual Reduction (COR-FDA)**: Milliseconds to seconds per contract; **zero LLM, zero Python, zero mandatory SMT**. |
| **Failure Mode** | `UNKNOWN` or spurious `havoc` counterexamples from unreachable garbage storage states. | **Dual-Certificate Closure**: Every obligation ends in a search-free proof certificate, a real-state `forge test` PoC via `loom-fuzz`, or a fail-closed minimal obstruction. |
| **Protocol Logic** | Requires manual templates or per-standard rules. | **Zero Case-by-Case Templates**: Never hardcodes ERC20, ERC4626, Uniswap, or Curve semantics — purely algebraic over `.lep` operators. |

---

## Mathematical Core: Closed-Operator Residual & Fractional-Defect Algebra (COR-FDA)

Traditional verifiers treat a contract as an unstructured state-transition system $(S, \to)$ and throw SMT at $\{I\}\, e\, \{I\}$. In `.lep`, every contract branch $b$ is already a **closed piecewise algebraic operator** $\Phi_b$ over hash-consed `Term` DAGs, McCarthy `StorageChain` overlays, and dominating guard scopes.

`loom-spec` reduces **every** formal obligation to **one unified mathematical primitive** — the exact symbolic residual of two closed `.lep` operators $\Phi_1, \Phi_2$ evaluated on an observable $V$ over the key-preserved state space $\mathcal{F}(\mathcal{C})$:

$$\mathcal{R}(V;\, \Phi_1, \Phi_2) \;:=\; V \circ \Phi_1 - V \circ \Phi_2 \;\in\; \mathbb{Q}(\mathcal{T}_{\text{canon}})[\vec{\varepsilon}]$$

### 1. IR-Level Arithmetic & Storage Normalization (Zero Protocol Templates)

Before reasoning, `loom-spec-ir` lifts EVM-level encoding artifacts into exact algebraic primitives:
- **Key-Preserving Storage Fibers**: Peels `Term::Keccak` / `MemoryChain` patterns (Solidity `keccak(k||s)`, Vyper `keccak(s||k)`, dynamic arrays, ERC-7201 roots) with full key tuples $\vec{k}$ preserved, plus `TNum`-derived packed bit-slices $(s, [\ell, h])$ and `DELEGATECALL` proxy/facet pushouts.
- **Fractional-Defect Division Lifting**: Lifts integer division (including certified 512-bit CRT + Newton-Hensel `mulDiv` idioms, failing closed on unrecognized custom routines) into exact rational quotients minus bounded rounding defects:
  $$q_i = \frac{N_i}{D_i} - \varepsilon_i, \qquad \varepsilon_{\text{Floor}} \in [0, 1),\quad \varepsilon_{\text{Ceil}} \in (-1, 0],\quad \varepsilon_{\text{Nearest}} \in \left[-\tfrac{1}{2}, \tfrac{1}{2}\right]$$

### 2. Three Universal Algebraic Checks Over $\mathcal{R}$

Without recognizing any token standard or DeFi protocol by name, `loom-spec` evaluates three purely mathematical properties:

1. **Transition Stability — Conservation & Monotonicity** ($\mathcal{R}(V;\, \Phi_b, \mathrm{id}) = 0$ or $\ge 0$):
   - **Aliasing-Diagonal Splitting + 4-Pass Polynomial RREF** ($O(|\Sigma|\cdot|\mathcal{F}|^3)$, $< 5\text{ ms}$): Partitions multi-write mapping branches along $k_i = k_j$ vs $k_i \ne k_j$, then computes four small rational kernels (global, off-diagonal, unprivileged, leave-one-entry-out) to simultaneously prove unbounded multi-tx conservation laws and pinpoint single-entry accounting bugs, self-transfer aliasing diagonals, packed-slot bleed, and proxy/Diamond storage collisions.
   - **Multilinear $2^k$ Hyperbox Positivity**: For nonlinear rational observables (ratios, products, chained fee/index divisions with $k \le 4$ rounding defects), clearing denominators yields a multilinear residual polynomial $P_b(\varepsilon_1, \dots, \varepsilon_k)$ whose exact minimum lies on one of the $2^k \le 16$ hyperbox corners — proving monotonicity across unbounded sequences with zero SMT, or emitting exact negative-corner disproof constraints.
   - **Stateful Reentrancy Composition**: Evaluates the exact 3-phase composite residual $\mathcal{R}(V;\, \Phi_{e,c}^{\text{post}} \circ \Phi_g \circ \Phi_{e,c}^{\text{pre}},\, \mathrm{id})$ on `reentrant_feasible` call cuts.
2. **Mid-State Cut Consistency** ($\mathcal{R}(V;\, \Phi_{e,c}^{\text{pre}}, \Phi_e) = V(W_{\text{mid}}) - V(W_{\text{post}}) = 0$):
   - Models exact EVM mid-call `BALANCE(this)` debit semantics (ETH deducted at `CALL` entry before callee execution) and token hook pre/post-debit cuts.
   - Algebraically refutes structural Read-Only Reentrancy false positives on CEI-safe functions ($\mathcal{R}^{\text{torn}} \equiv 0$ identically), and computes signed mid-state drift + consumer guard relaxation when non-zero.
3. **Rational Pole Sensitivity** (Boundary Singularity of $V = P / Q$):
   - For any rational observable $V = P/Q$, checks whether the denominator $Q$ can approach $0^+$ at a reachable boundary while an unprivileged perturbation channel $\mathcal{U}(P, Q)$ exists that changes $P$ with $\Delta Q = 0$ (external balance channel OR internal unprivileged branch) — causing unbounded local sensitivity $|\partial V / \partial P| = 1/Q$.
   - Uniformly captures vault first-depositor inflation, zero-stake reward spikes, and lending-index singularities under a single domain-agnostic mathematical condition.

---

## Honest 4-Value Verdict Lattice & Tiny-TCB Verification

Runtime bytecode alone lacks constructor initialization $W_0$. `loom-spec` never hides open assumptions behind a misleading green checkmark; every obligation reports one of **four fail-closed verdicts**:

| Verdict | Mathematical Meaning | Artifact Emitted |
|---|---|---|
| **`PROVED_INVARIANT`** | Inductive step proved across all `.lep` branches **and** base case $I(W_0)$ discharged via `--creation-code` or pinned `--rpc --block`. | `loom-spec-cert@1` |
| **`PROVED_CONSECUTION`** | Inductive step $\forall W, b:\; I(W) \Rightarrow I(F_b(W))$ proved unconditionally; `base_case_status: "open_obligation"` logged explicitly. | `loom-spec-cert@1` |
| **`DISPROVED`** | Obstruction confirmed by `loom-fuzz` with concrete on-chain witness and green `forge test` PoC. | `loom-fuzz-poc@2` + Foundry PoC |
| **`OBSTRUCTED`** | Fail-closed unproved branch (e.g., transcendental Newton loop, unresolved dynamic `DELEGATECALL`, widened guard). `loom-fuzz` timeout **never** upgrades to `PROVED_*`. | `loom-spec-target@1` |

### Search-Free Proof Certificates (`~700-LOC` Checker TCB)

`loom-spec-prover` compiles every proved obligation into **search-free explicit witnesses** (rational weight vectors, exact `BigInt` branch residual identities, explicit `GuardId` substitution/no-wrap traces, $2^k$ corner sign tables, and 1-step `TNum`/interval lock contradiction meets).

`loom-spec-checker` links **only** `loom-evm`'s read-only `.lep` codec and `tnum` primitives — **zero solver search, zero SMT, zero `revm`, zero `ReducedProduct` fixpoints** — enabling independent third-party certificate verification in milliseconds.

---

## Planned Architecture (3-Crate Workspace)

Target `v0.1` footprint: **~3,000–3,500 LOC pure Rust**, requiring only **3 thin read-only `pub` accessors** on `loom_evm::lq::model::Store` (`dominating_guards`, `callback_world`, `cross_links`).

| Crate (`v0.1` Planned) | Responsibility |
|---|---|
| `loom-spec-ir` | In-process `.lep` / `DeploymentManifest` ingestion, key-preserving `Term::Keccak` storage fiber peeling, `TNum` packed bit-slice extraction, certified `mulDiv512` arithmetic normalization, and `loom-spec-cert@1` / `loom-spec-target@1` schemas. |
| `loom-spec-prover` | Zero-spec COR-FDA engine: 4-pass RREF conservation & aliasing-diagonal obstruction discovery, $2^k$ multilinear fractional-defect hyperbox prover, post-callback torn-state & stateful reentrancy residual engine, rational pole sensitivity, and search-free witness compilation. |
| `loom-spec-checker` + `loom-spec-cli` | Tiny-TCB (~700 LOC) search-free certificate verifier and lean CLI orchestrator with optional `--falsify` handoff to `loom-fuzz`. |

---

## Planned CLI & Roadmap

### `v0.1` MVP (2 Commands — Zero Spec, Zero DSL)

```sh
# 1. Zero-spec formal proving over .lep (or multi-contract manifest) + optional loom-fuzz falsification
loom-spec prove Vault.lep [--manifest protocol.json] \
  [--creation-code <HEX> | --rpc <URL> --block <N>] \
  [--falsify] [--out <DIR>]

# 2. Independent tiny-TCB verification of an emitted proof certificate
loom-spec verify spec.cert.json --shard Vault.lep
```

### `v0.2` Planned Follow-Up

- `loom-spec diff V1.lep V2.lep [--falsify]` — zero-spec upgrade & patch equivalence proving via the same residual operator $\mathcal{R}(V;\, \Phi_b^{V_2}, \Phi_b^{V_1})$.
- `loom-spec draft` + thin declarative `.lspec` custom assertions (no Turing-complete scripting).

---

## Documentation

- [`docs/cor-fda.md`](docs/cor-fda.md) — Complete formal specification of **COR-FDA**, soundness lemmas, polynomial-time algorithms, data contracts (`loom-spec-cert@1`, `loom-spec-target@1`), and v0.1 implementation guardrails.

---

## License

Dual-licensed under **MIT OR Apache-2.0**.
