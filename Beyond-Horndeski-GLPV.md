# Beyond Horndeski (GLPV)

hi_class support for the Gleyzes–Langlois–Piazza–Vernizzi (GLPV) extension of Horndeski gravity: the extra Lagrangian functions F₄, F₅ and the associated fifth α-function, α_H. This page documents one parametrized model (`propto_omega_bh`) and one covariant model (`glpv_galileon`), plus their known numerical issues.

> **Branch feature.** These models are not yet in the main release. They live on branch `v3-beyond_horndeski` in the development repository (`git fetch && git checkout v3-beyond_horndeski`). The underlying α_H machinery — the perturbation equations, the `beyond_horndeski_smg` background output column, and the F₄/F₅ slots in the G-function struct — is already present in the main release; what the branch adds are the two models that populate it.

## What GLPV theories are

Gleyzes, Langlois, Piazza & Vernizzi ([arXiv:1404.6495](https://arxiv.org/abs/1404.6495)) showed that the Horndeski Lagrangian can be extended by two additional terms, conventionally F₄(φ,X) and F₅(φ,X), that naively raise the order of the field equations but in fact propagate no extra degree of freedom — the equations remain effectively second order. At the level of linear perturbations the entire extension is captured by one new function of time on top of Horndeski's four: the *kinetic matter mixing* function α_H. Nonzero α_H mixes the scalar field's kinetic term with matter and, unlike the Horndeski αs, introduces higher gradient terms in the perturbation equations (see the numerical caveats below).

The reference for the hi_class implementation is Traykova, Bellini & Ferreira ([arXiv:1902.10687](https://arxiv.org/abs/1902.10687)), which both example model classes follow. Related references used by the shipped examples: Ezquiaga & Zumalacárregui ([arXiv:1710.05901](https://arxiv.org/abs/1710.05901), eq. 21) for the tuning that keeps gravitational waves luminal, and Barreira et al. ([arXiv:1406.0485](https://arxiv.org/abs/1406.0485)) / Renk et al. ([arXiv:1707.02263](https://arxiv.org/abs/1707.02263)) for covariant-Galileon cosmology.

## Parametrized model: `propto_omega_bh`

The [propto_omega parametrization](Parametrized-alphas) extended by α_H, with every α proportional to the smg density fraction:

α_i(t) = c_i · Ω_smg(t)  for i = K, B, M, T, H.

`parameters_smg` takes six entries, in this order:

| position | parameter | meaning |
|---|---|---|
| 1 | `c_K` | kineticity coefficient, α_K = c_K·Ω_smg |
| 2 | `c_B` | braiding coefficient, α_B = c_B·Ω_smg |
| 3 | `c_M` | Planck-mass run rate, α_M = c_M·Ω_smg |
| 4 | `c_T` | tensor speed excess, α_T = c_T·Ω_smg |
| 5 | `c_H` | kinetic matter mixing, α_H = c_H·Ω_smg |
| 6 | `M*^2_ini` | initial value of the effective Planck mass |

As for all parametrizations, the background is set independently through `expansion_model` (see [Expansion history](Expansion-history)); the shipped example uses `expansion_model = lcdm` with the usual self-consistent shooting for Ω_smg:

```
Omega_Lambda = 0
Omega_fld = 0
Omega_smg = -1

gravity_model = propto_omega_bh
#                 c_K, c_B, c_M, c_T, c_H, M*^2_ini
parameters_smg =   1.,  0.5, 0.2,  0., 0.3,  1.

expansion_model = lcdm
expansion_smg = 0.5
```

## Covariant model: `glpv_galileon`

The covariant Galileon supplemented by constant GLPV terms. In units of H₀ and M_p, the implemented functions are

- G₂ = c₂ X − ½ c₁ H₀² φ
- G₃ = −2 c₃ X / H₀²  (implemented through G₃,ₓ; same convention as the plain [covariant Galileon](Covariant-theories))
- G₄ = M_p²/2 + c₄ X² / H₀⁴
- G₅ ∝ c₅ X² / H₀⁶
- F₄ = b₄ / H₀⁴  (constant)
- F₅ = b₅ / H₀⁶  (constant)

(code: `gravity_smg/gravity_models_smg.c`, the `glpv_galileon` block of `gravity_functions_smg`; the branch stores b₄, b₅ in the `F4`/`F5` members of `struct G_functions_and_derivs`).

`parameters_smg` takes nine entries, in this order:

```
gravity_model = glpv_galileon
#                  xi,  c1, c2, c3,   c4, c5,    b4, b5, phi_ini
parameters_smg = 2.5e2,  0, -5, -1, 1e-4,  0, -1e-4,  0,       0
```

where ξ ≡ (H φ′)/(a H₀²) sets the initial field velocity. The model has a shift-symmetry tracker; with `attractor_ic_smg = yes` the code places the field on the attractor by solving the tracker condition 5c₅ξ³ + (18c₄ + 24b₄)ξ² − 6c₃ξ + c₂ = 0 and picking the root closest to the ξ you supplied (attractor initial conditions are not implemented for b₅ ≠ 0). The choice b₄ = −c₄ (with c₅ = b₅ = 0) sets α_T = 0 exactly, so gravitational waves are luminal (arXiv:1710.05901, eq. 21).

One submodel is available:

- `gravity_submodel = quartic_cg` — quartic GLPV Galileon on the tracker with c_g = c. Takes a single parameter, ξ. Internally c₃ = −1 (field normalization), c₂ and c₄ are fixed by Ω_smg and the tracker condition, b₄ = −c₄ tunes α_T = 0 (eq. 2.7 of arXiv:1902.10687), and c₁ = c₅ = b₅ = φ_ini = 0.

See [Covariant theories](Covariant-theories) for how covariant models differ from parametrizations in general (field evolution, tuning of Ω_smg, initial conditions).

## Shipped examples

Three example files come with the branch, in `gravity_models/`. All three run as-is on the branch (verified 2026-08-19):

| file | model | notes |
|---|---|---|
| `propto_omega_bh.ini` | `propto_omega_bh` | self-consistent Ω_smg shooting over an ΛCDM expansion; ships with `kineticity_safe_smg = 1e-2` (see caveats) |
| `glpv_galileon_4.ini` | `glpv_galileon`, explicit 9-parameter vector | quartic GLPV Galileon with the b₄ = −c₄ GW tuning; runs in `Omega_smg_debug` mode |
| `glpv_galileon_cg.ini` | `glpv_galileon` + `quartic_cg` submodel | single parameter ξ = 2.43; runs in `Omega_smg_debug` mode; restricts `P_k_max_h/Mpc = 0.4` |

The two Galileon examples run in `Omega_smg_debug` mode: the scalar evolves as a test field on top of a ΛCDM background at fixed Ω_smg, with no shooting, so the Galileon is not self-consistently the dark energy. This is because the self-consistent setup (Ω_Lambda = Ω_fld = 0, negative `Omega_smg`) currently fails during the background shooting for all Galileon-family models on this branch — an `evolver_ndf15` step-size error unrelated to the GLPV terms, inherited from the branch's base and since fixed on the main branch. After a rebase the examples should be able to shoot Ω_smg self-consistently like the plain Galileon inis do. See [Running hi_class](Running-hi_class) for what `Omega_smg_debug` does. Both Galileon examples also set `skip_stability_tests_smg = yes` (see [Stability and precision](Stability-and-precision)).

## Numerical caveats

These are known issues under active development; expect the details to change as the branch matures.

**Stiffness at high k.** With α_H ≠ 0 the perturbation equations become numerically stiff for k above roughly 0.5/Mpc, and the run can die with a "Step size too small" error. The threshold is roughly independent of the α_H amplitude: even when the αs themselves are tiny (early times, α ∝ Ω_smg), the α_H terms are amplified by (k/aH)⁴ factors. Tested mitigations:

- Restrict the k-range (`P_k_max_h/Mpc = 0.4` or similar). Works for both model classes; this is what `glpv_galileon_cg.ini` ships with.
- `kineticity_safe_smg = 1e-2`, a floor on α_K. Rescues the parametrized runs at a ~0.3% cost in P(k), but does not rescue the covariant Galileon runs. `propto_omega_bh.ini` ships with this enabled.

**Background sampling after rebase.** The branch still uses the upstream CLASS default `background_Nloga = 40000`, and the shipped `propto_omega_bh.ini` relies on that: it contains no explicit guard. The main release lowers the smg default to `background_Nloga = 3000` for performance, and on top of that default this example fails at high k — it then needs either `P_k_max_1/Mpc = 0.4` or an explicit `background_Nloga = 40000` in the ini. When the branch is rebased onto the current base, the example file should gain one of these guards.

**Stability tests.** The Galileon examples skip the stability tests (`skip_stability_tests_smg = yes`, `a_min_stability_test_smg = 1e-6`); as always, results obtained this way should be checked against the [stability diagnostics](Stability-and-precision) before being used in earnest.

## Where α_H shows up elsewhere

- The background output includes a `beyond_horndeski_smg` column with α_H(z) (plus `beyond_horndeski_over_phi_smg` and derivative columns for covariant models); see [Output files](Output-files).
- If you are implementing your own GLPV model, the F-functions and all their φ- and X-derivatives (`F4`, `F4_X`, `F4_XX`, ..., `F5`, ...) are members of `struct G_functions_and_derivs` in `gravity_smg/include/gravity_models_smg.h`, alongside the Horndeski G-functions; see [Extending hi_class](Extending-hi_class).
