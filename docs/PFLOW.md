# libpetri for pflow

This page is the pflow project's survey of libpetri and the record of how pflow
uses it. It is the only documentation this fork adds. **No libpetri source is
modified**; the bridge to pflow nets lives in
[`pflow-rs/crates/pflow-libpetri`](https://github.com/pflow-xyz/pflow-rs/tree/main/crates/pflow-libpetri)
and depends on `libpetri-core` and `libpetri-verification` as they are.

Upstream: <https://github.com/debe/libpetri> (Apache-2.0). This fork keeps
`LICENSE` and adds `NOTICE`. The `pflow` branch is rebaseable on upstream
`main`: it touches only `docs/PFLOW.md` and `NOTICE`.

## Why the bridge is a pflow-rs crate and not part of the fork

* A fork→pflow-rs dependency would be a cycle (pflow-rs would depend on the fork
  for the engine and the fork on pflow-rs for the bridge).
* libpetri's Rust crates are edition 2024 and the verifier shells out to `z3`;
  neither belongs in pflow-rs's wasm-capable crates. A separate crate keeps
  that cost opt-in.
* The fork stays a pure upstream plus docs, so rebasing never conflicts.

## What libpetri is (Rust crate, as surveyed)

**Net model.** Coloured Time Petri Net. `PetriNet` is structure only (places,
transitions); an initial marking is separate (a verifier `MarkingState`).

| Element | libpetri |
|---|---|
| Input | `One`, `Exactly(n)`, `All`, `AtLeast(n)`; at most one input arc per place per transition (CORE-030) |
| Output | `Place`, `And`, `Xor`, `Timeout`, `ForwardInput`; **one token per named place**, a place twice in one AND is refused (IO-011/015) |
| Contextual arcs | Inhibitor (place empty), Read (place holds at least one token), Reset |
| Time | `Immediate`, `Deadline`, `Delayed`, `Window`, `Exact`, in milliseconds |
| Other | priority; ν-net `match_spec` (names as the only observable of a token); no place capacity |

**Composition** (`libpetri-core`: `compose.rs`, `interface.rs`, `subnet_def.rs`,
`fusion.rs`, `rewriter.rs`):

* `SubnetDef` + `Interface` (ports for places, channels for transitions).
* `SubnetDef::instantiate(prefix)` renames every element to `prefix/name`.
* `PetriNetBuilder::compose_with(instance, bindings)` with `bind_port` /
  `bind_channel`; `compose_auto`, `compose_direct`.
* `fuse(FusionSet)`: place identification, applied at `build()`.
* `map_transitions`: rewrite a transition (pflow uses it to add a gate arc).
* Channel binding merges transitions with `rewriter::merge_transitions`
  (`pub(crate)`): the caller's name wins, arcs are unioned, inputs on one place
  are summed (`One + One -> Exactly(2)`), outputs are wrapped in `And`,
  conflicting timings panic. The builder does not dedupe a transition added twice.
* Composition reports user errors by **panicking**; the bridge uses `catch_unwind`.

**Verifier** (`libpetri-verification`, feature `z3`, native only). `SmtVerifier`
over `SmtProperty` (`DeadlockFree`, `MutualExclusion`, `PlaceBound`,
`Unreachable`, …) returns `Verdict::{Proven{method}, Violated{counterexample},
Unknown{reason}}`. It shells out to the `z3` executable (≥ 4.8.0; `LIBPETRI_Z3`
or `PATH`) and, for small nets, enumerates the state space (VER-017).

## Lean 4 proofs (`lean/`)

* Toolchain: Lean `v4.32.2`; **Mathlib `v4.32.2` is the only direct dependency**.
  Policy: import individual Mathlib modules, never `import Mathlib`. A cold
  `lake build` is about 18 minutes on four vCPUs (peak 4 to 37 GB for the
  Reference/Novel prefixes); CI uses `lake exe cache get` (about 850 MB unpacked).
* 688 `.lean` files, about 270k lines. **32 files import Mathlib directly; 378 of
  689 modules depend on it transitively; 311 do not.**
* Source has no `sorry`, no `admit`, no `axiom`, no `native_decide`. CI audits
  every constant against the three standard axioms (`propext`, `Quot.sound`,
  `Classical.choice`), replays with `leanchecker`, and lists 610 `#print axioms`.
  `Classical` is used (28 files); "axiom-free" means "standard three only".
* Models are hand-written, not extracted. `fidelity.toml` pins 387 Rust items to
  the Lean modules modelling them (a change tripwire, not a proof of equality).

What is proved (names are Lean declarations):

| Claim | Where | Scope |
|---|---|---|
| The verifier's abstraction covers every run: `proposition_one` (`ReachC net m0 m → ReachA net (α m0) (α m)`) | `Libpetri/Soundness.lean` | untimed flat net, `WellFormed`; `ForwardDeposit` extends it to multi-token deposits; `Seam.chc_proven_sound`, `InFlight`, `ReapAware.rest_sound` extend to named places, interleaving, timed runs |
| Executor refines reference: `precompiled_refines_bitmap_immediate`, `marking_agreement` | `Libpetri/Refinement.lean` | untimed/immediate sync fragment |
| Composition (MOD blocks): `refInst`, `refCompose`, `refMerge`, `refFuse`, `fires_mapT`, `enabled_mapT`, `mod023_sameView`, `mod050_iff_factor` | `Reference/Compose*.lean`, `Reference/Fuse.lean`, `Spec/Req/MOD_*.lean` | stated for abstract implementation functions, each with a witness, a non-vacuity example and killed mutants |
| Coloured/ν nets: `coloured_simulates`, `routeA_safety_sound_*`, `routeB_*` | `Novel/RouteA`, `Novel/RouteB` | a ν payload is observable only through equality of names |
| Time: `successor_sound`, `timed_run_sound`, `empty_iff_flagged` (DBM) | `Novel/TimedScg`, `Novel/Dbm.lean` | millisecond grid; real-valued time is not modelled |
| Invariants/siphons: `farkas_output_semiflow`, `commoner`, `invariant_strengthening_sound`, `state_equation_reach_eq` | `Novel/Farkas`, `Novel/Commoner`, `Strengthening`, `StateEquation` | soundness only; completeness of the Farkas enumeration is not proved |
| Reference verifier: `explored_eq_reachable`, `verdict_proven_iff`, `verdict_violated_run`, `explore_agrees_enumeration` | `Reference/*` | closed untimed nets; JSON loader and SHA-256 are unverified |

## How pflow uses it

`pflow-libpetri` holds a pflow net as a real libpetri net, composes with
libpetri's operators, and writes a pflow net back.

* **Structure** goes into the libpetri net and is read back **from it** (not from
  stored data), so editing the libpetri net changes the pflow net.
* **Everything else** (layout, labels, per-element JSON-LD objects, ordered
  arcs, number spellings, libpetri timing, priorities, deferred capacities)
  is held in a `Residue` and is not interpreted. This is what makes
  `pflow net → libpetri → pflow net` byte-identical (same document, same CID,
  same `shape_cid`).
* Features libpetri cannot say are **refused, naming the feature**; nothing is
  silently approximated unless the caller opts in (`lenient`).

### Mapping

| pflow | libpetri | Note |
|---|---|---|
| place `id` | `Place` (`id`, or `id@k` per colour) | colours are unfolded to one place per colour |
| initial marking | `MarkingState` | whole non-negative counts only |
| normal arc place→transition, weight w | `Exactly(w)` (`One` when w = 1) | |
| normal arc transition→place, weight 1 | `Out::Place` / `And` | |
| inhibitor arc, weight 1 | `Inhibitor` | |
| read arc, weight 1 | `Read` | |
| place capacity | complement place `p#cap` (or refused) | exact unless a transition returns two or more tokens net |
| link `token` / `data` (place fusion) | `FusionSet` | |
| link `event` (transition fusion) | `bind_channel` (folded for classes larger than two) | |
| link `guard` | extra `Read` / `Inhibitor` arc via `with_gate` + `map_transitions` | only threshold 1 / 0 |
| libpetri timing | residue `TimingSpec` | pflow documents have no time |

### Semantic mismatches (what is refused, and why)

1. **Output weights above 1.** A libpetri output names a place, not a count.
   `explode`, `inert`, `knapsack`, `sir`, `with-parents` and the composite
   `epidemic` are refused. (The Lean `ForwardDeposit` model does allow
   multiplicity, but no Rust API exposes it.)
2. **Inhibitor/read thresholds above 1.** libpetri tests "empty" and "at least one".
3. **Capacity.** libpetri places are unbounded. Capacities are encoded as complement
   places on composition; a transition that needs two tokens back on the
   complement is refused (`batch-line`), and an initial marking above its capacity
   is refused.
4. **Guards.** pflow guard expressions on transitions have no libpetri form.
5. **Consuming and reading one place** in one transition (EXEC-012) is refused.
6. **Time.** pflow has no timing; libpetri carries it in the residue only. A
   timed pflow schema is **not** part of this change. Two timed transitions that
   an event link merges must agree or libpetri panics (surfaced as a refusal).
7. **Colours.** pflow per-colour arc vectors are unfolded; an inhibitor or read arc
   over several colours is ambiguous and refused. libpetri's ν match specs have no
   pflow counterpart.
8. **Deadlock.** libpetri's `DeadlockFree` is violated by a quiescent marking that
   still holds a token; pflow also counts an empty marking as dead. The
   composition answer reports both side by side and does not equate them.
9. **Fractional/negative markings** are refused.

### What the composition tool returns

For a `PetriNetBundle`: the composed pflow net, its `cid` and `shape_cid`, the
libpetri operators used, a cross-check of `shape_cid` against pflow's own
flatten (they agree on every composite golden libpetri can express: `default`,
`queue-chain`, `saga-queue`, `light-gate`, `breaker-bucket`), and the libpetri
verifier's verdicts as a **witness** beside `bundle_prove`.

## Reusing the Lean proofs from pflow-lean

pflow-lean's tokens are Σ types (data plus evidence; a black token is a Σ over
`Unit`). libpetri's Lean firing rule never inspects a payload (input guards were
removed, IO-006), so every count-level theorem applies to any token type through
`α` (the count projection). Evidence is not tracked in libpetri's Lean.

**Constraint: pflow-lean Core stays Mathlib-free.** Mathlib is acceptable for
*verifying*, so the plan is a **separate verification package** that requires
pflow-lean Core and Mathlib; pflow-lean's templated proof files import it only
when a property needs it.

Mathlib-free modules (can be vendored or depended on without Mathlib): `Basic`,
`Compile`, `Conservation`, `Enablement`, `Priority`, `Refinement`, `Ring*`,
`Sched`, `TimedCycle`, `RetrodictExec`, `MatchCache`, `Export.Styles`,
`Novel/ResetArc`, `Reference/{Archive,Replay,Sha256,Subscriptions}`. These cover
the precompiled-executor refinement axis.

Needs Mathlib (belongs in the verification package): `Soundness`
(`proposition_one`, only `Mathlib.Logic.Relation`), `ForwardDeposit`, `Seam`,
`Farkas`, `Commoner`, `Strengthening`, `StateEquation`, `Dbm`, `TimedScg`,
`Reference/{Semantics,Step,Search,Decide,Compose*,Fuse,Exec}`.

| pflow-lean need | libpetri result to reuse | Mapping |
|---|---|---|
| Refinement of an executor by the net | `precompiled_refines_bitmap_immediate` | place → `PlaceId`, arc weight k → `Card.exactly k` |
| "Verifier's abstraction covers all runs" for a Σ-token net | `proposition_one`, `ForwardDeposit.rows_reachability_simulated` | Σ payload erased by `α`; multi-weight outputs via the deposit rows (`fireAD`), not `Out` |
| Coloured tokens | `coloured_simulates`, `routeA_safety_sound_*` | colour = a name slot; equality is the only observation |
| Composition correctness | `refInst`, `refFuse`, `fires_mapT`, `mod023_sameView` | port → `Port` + `bindEntries`; place link → `FusionSet`; flat net is the target of a bundle-flatten theorem |
| Invariants | `farkas_output_semiflow`, `invariant_strengthening_sound` | pflow `P`-invariants as `Weight` rows |
| Time (if pflow adopts it) | `successor_sound`, `timed_run_sound` | a timed token is a Σ carrying its age as data |

Not in the Lean: place capacity, weighted inhibitor/read thresholds, dependent
evidence. Capacity must be a complement place (outside the proven fragment).

## Rebasing

```bash
git remote add upstream https://github.com/debe/libpetri.git
git fetch upstream && git rebase upstream/main   # on the pflow branch
```

Only `NOTICE` and `docs/PFLOW.md` differ from upstream.
