# NEWS — GenerationalLineage

Release notes, newest first. The pre-1.0 development log follows the 1.0.0 entry unchanged.

## Unreleased — after 1.0.0

- **New toolset: `matrix_flow` (the 30th, `LINE = "both"`), `engine/toolsets/matrix_flow.py`.** The nine flows of dx/dt = Ax for a real 2×2 matrix (centre, stable/unstable spiral, saddle, stable/unstable node, star, degenerate node, line of fixed points), each read as the split A = a·I + b·J + h1·K1 + h2·K2 (SCALE, the quarter turn J² = −I, the boost K² = +I). The sign of h² − b² says which KIND of circle: elliptic (round), hyperbolic, parabolic (the shear, the nilpotent ADD). Closed-form exp(tA), checked against RK4 on all nine (3e-14). `build_up(B)` counts integer matrices per class. Nine = the textbook nine, confirmed against the author's source reel (all nine panels match). Tutorial `51_matrix_flow`, generated page `wiki/Matrix-Flow.md`. Suite: 181 passed. Discrete-time companion: `MultiplicationMatrixExplorer/toolsets/flow.py`.

- **Experimental tools are now marked.** The author's own notes (2026-11-03): `ping`, `stencil`, `spectral_primes`, `clay`, `bracketing_firing_order` (and the Emerger's firing-order layer — the groupings of firing orders and the recursive layered structure over them are unfinished), `equation_space` and `comma_sequence` are experimental — built and self-checked, but not yet shown to succeed at what they are for; `bio.py` is a stub. Marked in the README (a maturity table, a status column in the API quick reference, tags in the tool tables), with a banner on each tool's Manual page. The table is generated from `EXPERIMENTAL` in `devtools/build_docs.py`.
- **Manual rewritten as a code reference.** Every toolset page now carries a generated **API** section (signature, parameters with defaults and types, the keys a call returns, the refusal, an example call, `verify()`), read off the code by running sample calls (`devtools/api_samples.py`). Seven short closed mechanisms (`prefix_function`, `duval`, `bm`, `cycles`, `element_order`, `unicity_distance`, `pi_lattice`) appear as numbered **Listings**, extracted verbatim and run cold; `tests/test_listings.py` enforces it. New generated `wiki/Engine-API.md` lists every public name `import engine` exports. Stale statements fixed (25 toolset modules, three sibling repositories); `CONTRIBUTING.md` documents the doc pipeline and conventions. `.github/README.md` renamed `.github/CI.md` so GitHub shows the root README. Suite: 176 passed.
- **The documentation is now a Manual, and the README is its first page.** The README's tutorial chapters (§§0–8 and the appendices) moved, content unchanged, to 26 pages in `wiki/` (Concepts, one per core facet, Relations, Corrections, Clay output, calibration); the README is now a ~370-line front page: install, quickstart, a "which tool do I need?" table, an overview of every tool (what it factors, why it is in the engine, where its page is). Five toolsets that had no page (`comma_sequence`, `spectral_primes`, `cs_benchmark`, `stencil`, `oscilloscope`) got generated ones; `wiki/Tutorial-Index.md` is generated; `wiki/README.md` is the Manual index. `devtools/build_docs.py` now fills markers inside wiki pages. New tests: every toolset has a page and a README row; every wiki page is in the Manual index; the moved chapters' code blocks still run. Also: added the missing GPL notice to `tests/test_firing_plans.py`. Suite: 167 passed.
- **`bracketing_firing_order` tool 4: firing plans.** A bracket now carries a firing order written beside it: `(R I | 2 1)` fires the second child (the imaginary octonion of the two-octonion sedenion) first, the real octonion second; a bracket runs as one operation in its own order inside its parent, so `((A B | 2 1) C | 2 1)` fires `C B A`. Two readings: operator (composition, associative: only the order changes the result) and element (the sedenion product: the bracketing changes it too). Counts (`count_plans`), enumeration (`binary_plans`, `flat_plans`, `permuted_shapes`), a parser, `verify_plans()`; written-order binary plans reach 6, 22, 90 of 3!, 4!, 5! orders. Ported from `SedenionSpectralRelativity/firing_plan.py`; `wiki/Firing-Plans.md`, `notebooks/03_firing_plans.ipynb`, `tests/test_firing_plans.py`. Existing tools 1–3 unchanged.
- **New toolset: `circle` (the 29th, `LINE = "both"`), one file, `engine/toolsets/circle.py`.** A cataloguing and relating move: any
  number plus the role it plays (radius / diameter / circumference / area) gives the whole circle row, its π-unit reading, π-lattice
  membership (`2^a·π^b`, the first-line test for "coincidence or algebra"), its imaginary counterpart (radius iρ: d = 2iρ, C = 2πiρ,
  A = −πρ², C² = 4πA exactly) and its ℓ_p dual. It also carries the six drawings of a circle (`orbit`, `unfold`, `cut`, `fold`,
  `project`, `shuffle`), the seventh circle (the ℓ_p norm: π_p, the p↔q duality, the Cayley–Klein elliptic / parabolic / hyperbolic
  triple with an SL(2,ℝ) trace classifier), the laws of sines and cosines on flat, spherical, imaginary-sided and hyperbolic
  triangles (a sphere of radius iρ is the hyperbolic plane; Heron's square-root branch is the Sign), and `sigma_reading` (any
  catalogued value used as a Σ_RB coupling). 27 self-checks. Recorded limit: the cosine form of the spherical law cancels
  catastrophically for R ≳ 1e5 (kept as a check, not hidden). Tutorial `50_circle`, generated page `wiki/Circle.md`, hand-written
  catalogue `wiki/Circle-Catalogue.md`. Registered in `lines.TOOLSETS` and `devtools/build_docs.py`.
- **Dropped the `udeo_poc` dependency; the Extended layer now needs three sibling repositories, not four.**
  `engine.maths.nilpotent_fraction_at_dim` used to import `CayleyDickson` from `TuringStack/udeo_poc.py` for its GF(2)
  Cayley–Dickson multiplication. It now uses this repository's own `engine.lineage.cd_mul_gf2` — checked bit-identical against the
  old code path at every dimension from 8 to 2048, and up to 8× faster — so `TuringStack` is no longer a sibling this repository
  needs. `TuringStack` is unrelated to this fix's other half: the G5 relation (`ring.trace_laplacian_is_nilpotency`, README §7 and
  the wiki) tests this engine's own trace-Laplacian machinery, using SHA-1's five published IV constants as one real-world check
  case; the prose around it previously attributed the correction of an early hand-derived guess to an unrelated project's white
  paper, which was not accurate — that guess, and its correction, were this engine's own, work touching other projects not scoped
  here.
  Fixed in the README, the wiki and the install documentation; `INSTALL.md`, the CI workflow and `CONTRIBUTING.md` now name three
  sibling repositories.
- **The README's older prose was audited against the engine and made consistent.** Stale and unverifiable claims were fixed (see §7 of
  the README for the list); §4.8 now sits in its numeric place; two tutorials were added for the facets that had none (`17` the
  pathway and tuning, `18` the factoral spiral) — 43 in all; the README has a contents list and its appendices are lettered; and every
  design statement or sibling-repository pointer that a reader outside the author's working tree could not resolve now says where it lives.
- **Generated, so it cannot drift:** §5's relation tables (all 44 relations, from the engine's own log — the hand-written table listed 40),
  the Emerger report in §4.14, and Appendix A (the Clay output) are now produced by `devtools/build_docs.py`, and the tutorial index
  computes its own count.
- **The README's code blocks are self-contained and tested.** 10 of its 21 Python blocks were fragments that used names defined only in
  the surrounding prose, one called a function without its required arguments, and one showed a deliberate `AscentNotFree` uncaught. All
  fixed; `test_every_python_block_in_the_readme_runs` runs every block, and `test_readme_internal_links_and_relative_paths_resolve`
  checks every README anchor and every relative link in the README and wiki.
- Suite counts are now Core `156 passed, 2 skipped`, Extended `158 passed` (1.0.0 shipped with 150 / 152).

## 1.0.0 — 2026-09-28 — the first release

GenerationalLineage is licensed under the **GNU General Public License v3.0**, with a notice on every source file.

### New: ten factor moves (README §§4.19–4.28; one wiki page and one tutorial each)

| toolset | what it factors | kind of factor |
|---|---|---|
| `periodicity` | every period of a string, exactly; Fine–Wilf | periodic structure (a shift symmetry) |
| `lyndon` | a word into its unique non-increasing Lyndon factors | the primes of the word monoid |
| `berlekamp_massey` | a sequence into its shortest recurrence; the period it forces | a generating process |
| `logperiodic` | a spring in u = ln x; the Mellin transform | a non-modular periodic function |
| `permutation` | a re-ordering: cycle type, order, sign, factoradic rank; x ↦ ax + b on ℤ/m | a periodic permutation |
| `rejewski` | the Enigma characteristic, a conjugacy-class invariant | a conjugation-hidden invariant |
| `jordan_chevalley` | A = S + N, exactly | a scaling part and a finite-lifetime part |
| `re_pair` | a sequence's own lineage tree by repeated pairing | a derivation tree |
| `pohlig_hellman` | a discrete log via the lineage of the group order | a hardness read off a factorisation |
| `unicity` | how much ciphertext makes a decomposition unique | evidence needed for well-posedness |

Each has `descend()` (free), `build_up()` (paid, or refuses with `AscentNotFree` naming what it is owed) and `verify()`, and is checked
exhaustively where the space allows.

### New: release infrastructure

- `python3 -m engine` — banner and mode; `--verify` (exit 0 iff everything that ran passed), `--strict` (also fail if anything was
  skipped), `--lines`, `--list`.
- **Core / Extended split, made explicit.** Core needs only numpy; Extended adds `engine.maths`, `engine.tools`,
  `engine.oscilloscope`, which reach sibling repositories (three as of the 2026-09-28 UDEO-dependency fix below; four at the 1.0.0
  tag). Both installs were verified from clean clones in fresh virtual
  environments (Core: 27 toolsets ran, 27 passed, 1 skipped; Extended: 28 ran, 28 passed). `engine.EXTENDED` reports the mode.
- `lines.verify_all()` distinguishes *ran and passed*, *ran and failed*, and *did not run*: a skipped Extended toolset is reported as
  skipped, never as passed (`_ok`, `_complete`, `_skipped`).
- `stencil` is now registered in `lines.TOOLSETS` (it was importable and had a `verify()`, but was never run by `verify_all`): 28 toolsets.
- `lines.descend(name, x, *more, **k)` forwards extra positional arguments, so two-argument toolsets (`stencil`, `hyper_linear`) work
  through the dispatcher.
- `from engine import *` works on a Core install (the export list is filtered to what exists); `un_sieve` is exported at the package
  root; `engine.__version__` added.
- 41 tutorials in `examples/`, each with a REPL transcript **generated by running it** (`devtools/transcript.py`); a 152-test
  suite (Core: 150 passed, 2 skipped); `devtools/build_docs.py` regenerates the toolset table, the ten move pages, the Tools Reference
  and the tutorial index from the live registry.
- `requirements.txt`, `requirements-dev.txt`, `pyproject.toml`, `INSTALL.md`, `LICENSE` (GPL v3), `AUTHORS`, `CITATION.cff`,
  `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, issue and pull-request templates, and a CI workflow *definition* (`.github/ci-workflow.yml` — it is not yet enabled: pushing into
  `.github/workflows/` needs a token with the `workflow` scope; see `.github/README.md`).
- Documentation: a white-paper README (abstract, install, quickstart, repository map, provenance labels, tutorial index, known
  limitations); new wiki pages `Tools-Reference`, `Glossary`, `References`, `Reproducibility`; the ADD:SCALE:SIGN page gained the
  account of what SIGN does and does not decide about the Noether-current direction.

### Known limitations

See the README's *Known limitations*: the package imports as `engine`; the Extended layer edits `sys.path`; run-tested on Python 3.12 /
Linux only; several tools are teaching-scale; `logperiodic` is a numerical fit with uncharacterised noise robustness.

---

# Development log before 1.0 (moved here from the README's *Status* section, unchanged)


## Status

v2.12 (2026-09-01) — THE EMERGER-LINEAGE UNIFICATION (`engine/ping.py`,
§4.15). ping 0 from a modulus via the RSA-hardness counter-operators; the
counter-operator Laplacian (symmetric -> order-independent verdict -> a
classifier, not a pathfinder); the first bifurcation = the +/- (SIGN)
distinction; flat_diagram_depth_note (the 2-D projection hides ~pi(sqrt N)^2
passes around one real crossing). Wired into engine/__init__.py;
wiki/Ping-and-the-Counter-Operator-Laplacian.md.

v2.11 (2026-09-01) — THE EMERGER (`engine/emerger.py`, §4.14). The ascent
dual of `lineage.py`: sedenion / any-2^k Cayley-Dickson bracketing & firing
order of emergence. Pure stdlib, `Fraction`-exact ZD tests, 14/14 self-checks.
`bracketings_for(dim)` generalises past the sedenion. Wired into
`engine/__init__.py`; `wiki/The-Emerger-Ascent-Dual.md`. The Sedenion-focused
spectrograph is `SedenionSpectralRelativity/emerger_spectrum.py`; the
Full-Engine-Protocol build is `ValaQuenta/engines/sedenion_algebra/emerger/`.

v2.10 (2026-08-28) — GENERAL SPECTRAL DECOMPOSITION (`engine/spectral.py`, §4.13)
+ SHAPE-MATCH DECOMPOSERS (`decompose_h_rb_hat`, `shape_diff_navier_stokes` in
the calibration module). `spectral.py` factors any real/complex signal into its
wavelengths with the leftover as the residual (the BAO reading, made general):
`spectral_decompose` / `spectral_lines` / `spectral_residue` / `dominant_period`
+ a residue-convergence trace. **Not sedenion-specific.** Verified: 3 planted
sinusoids + noise → all λ, amplitudes, phases recovered; Parseval round-trip
`1e-15`. `shape_diff_navier_stokes` names the missing operator in standard NS
(`∂̂_∂M` = the halocline; standard NS is LAURELIN-only, no SIGN, the blow-up flag
fires; halocline-NS adds `∂̂_∂M` + `B̂` + `†`, shape matches 0_RB, flag clears).
Relations still 44/44; calibration still 0.957.

v2.9 (2026-08-28) — THE VALAQUENTA CALIBRATION (`engine/valaquenta_calibration.py`):
the generational-lineage decomposition run on **every ValaQuenta engine** (46) as
a calibration check on the factoral decomposition itself — working machinery
should decompose CLEAN. Result: **0.957 agreement** between the lineage verdict
(CLEAN / DESCRIPTIVE-OK / FLAGGED) and ValaQuenta's own status label; 21 CLEAN∩
ESTABLISHED, 17 FLAGGED∩soft, 2 off-diagonal (`bao_mass_gap`, `t32_nilpotency`).
A 3rd off-diagonal — `noether`'s recorded `forced_sigma` large-E defect — was
**fixed** 2026-08-28 (the balance `F=B` is `E(1−2σ)=0`, linear in σ; solved in
one Newton step from any σ₀), and the BAO "spectral residue = mass gap exactly"
claim was **audited** (disproven as stated; `Δ>0` and `Δ ≈ Ω−d*·ln10` stand,
`Δ = 1/(1000√2)` is a 3-sig-fig coincidence). Per-engine block appended toward
the bottom of each `ValaQuenta/wiki/*.md`. Relations still 44/44.

v2.8 (2026-08-28) — THE CLAY LINEAGE (`engine/clay.py`, §4.12): the seven Clay
Millennium Problems run through the same decomposition discipline this engine
applies to numbers, processes and units — each read as a decomposed object /
structural mapping, with **Poincaré as the control**. Two new factoring methods:
`descriptive_or_definitional` (does the object build its answer or import it?)
and `import_deficit` (the one tier-0-underivable piece — `None` iff solved). The
result: Poincaré alone is DEFINITIONAL and deficit-free; every open problem is
DESCRIPTIVE and names exactly one import — *a problem is open exactly when it is
described but not constructed*. `check_consistency()` verifies five invariants
(I1–I5), all hold. Curated mapping, not a derivation. Full output at the end of
this README. Also filed:
`RiemannHypothesisProof/ADDENDUM_generational_lineage_2026-08-28.md`. Relations
still 44/44.

v2.7 (2026-08-25) — THE UNIT LINEAGE (`PW16`): units as a THIRD domain for
this file's own decomposition discipline (numbers, processes, now
dimensional exponent vectors) — every named compound SI unit traces an
exact lineage back to the 7 SI base leaves, cancellation is exact vector
arithmetic, and a unit is a geometry (no numeric content, determines which
permutations of content are legal) in exactly this project's established
sense. A first version silently summed lineage steps as if every one were
an addition; running it caught the fault immediately (all six named units
failed), fixed by carrying signed `(parent, power)` per step. Also folds in
`PW15` (THE SCALE INVARIANT: the cross-ratio survives every anchor of the
two-ring fold; the raw angle, tested first, does not), added since v2.6
without its own version note. 44/44 relations hold.

v2.6 (2026-08-25) — THE PATHWAY DECOMPOSITION (`PW14`), the primary
forensic tool: `pathway_decomposition()` factors a PROCESS into named
`ProcessOperator`s and their real dependency graph — a genuine DAG, not a
forced linear chain, and no rounding a stage count to the nearest
division algebra ("imaginary" names a role, not an algebra with rotation
rules). Verified against a real cipher (textbook Vigenere, independently
of its own hand-written function) and against real RSA CRT-decrypt as the
control case, correctly resolving a genuine fan-out (`m2` feeding two
later operators) that an earlier chain-only version of this tool could
not represent. 42/42 relations hold.

v2.5 (2026-08-25) — THE FACTORAL SPIRAL (`PW13`): `factoral_spiral()`
generalises the two-ring chart to a whole collection at once, with exact
`chart_scale_factor()` (`|dΓ/dZ|`, checked against numerical
differentiation, max rel. err. 1.55e-09/300 trials) as the "flattening
artifact" reading — and wired directly to `PW11`'s crystallography
(`report_crystal_spiral_chart`), so a sequence's own recovered period
drives the chart. 41/41 relations hold.

v2.4 (2026-08-23) — THE CRYSTAL and THE JOIN (`PW11`–`PW12`): an unseen
period recovered from repeat-structure alone (Kasiski/Friedman,
generalised), and a permutation's order as the lcm/join dual of R8's
gcd/meet.

v2.3 (2026-08-23) — the TWO-RING CHART (`PW10`): the Smith-chart fold,
generalised beyond impedance to any ring pair.

v2.2 (2026-08-22) — the NUMBER CHART (`PW9`): the Smith-chart methodology,
applied.

v2.1 (2026-08-22) — the Smith chart, an independent Möbius confirmation
(`PW8`).

v2.0 (2026-08-22) — the arithmetic derivative (`G8`): ring theory's
calculus.

v1.9–v1.1 — the pathway layer, the UF formulary integration, the fractal
block, the ring-theory spine, and the original factoral decomposition tool,
all 2026-08-21/22. Full per-version relation counts are in git history from
here on rather than repeated in this file.

White Hat. No free parameters. Failed predictions stay in the record.
