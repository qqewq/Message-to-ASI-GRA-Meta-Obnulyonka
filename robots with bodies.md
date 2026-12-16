Готово. Ниже — переписанная статья: **полная английская версия идёт первой**, затем полный русский_mirror. Формулы — обычным текстом. Lean‑код и список литературы вынесены в общие приложения (чтобы не дублировать идентичные артефакты), но обе языковые версии самодостаточны по тексту, таблицам, выводам и дисклеймеру.

---

# CLR + Lean 4 for an Embodied Robot: Deductively Verified Skill-Description Reformulation and Semantic-Level Defense against Rephrasing Attacks (Pilot In-Silico Verification)

# CLR + Lean 4 для воплощённого робота: дедуктивно верифицированная переформулировка описаний навыков и защита от перефразировочных атак на семантическом уровне (пилотная in-silico верификация)

**UDC / УДК:** 004.8:530.12:621.865

**Keywords:** Lean 4; formal verification; CLR; GRA; law reformulation; causal anchor; VLA; humanoid robot; jailbreak; rephrasing; specification gaming; barrier certificate; coverage; PhysLean; Mathlib4; in-silico.

**Ключевые слова:** Lean 4; формальная верификация; CLR; GRA; переформулировка законов; причинный якорь; VLA; гуманоидный робот; jailbreak; перефразировка; specification gaming; барьерный сертификат; покрытие; PhysLean; Mathlib4; in-silico.

> Structure / Структура: **Part A — English (full)** → **Part B — Русская версия (полная)** → **Appendix A / Приложение A** (Lean candidate code, shared) → **References / Литература** (shared). Formulas are plain text, not LaTeX. / Формулы — обычным текстом, не LaTeX.

---

# PART A — ENGLISH VERSION (FULL)

## Abstract

We transfer the CLR + Lean 4 architecture — reformulation of descriptions of laws of nature under a fixed causal-consistency predicate P — to the safe control of a humanoid robot driven by a vision-language-action (VLA) policy. The "law description" g is here the semantics of a skill together with its safety envelope, not merely field parameters. Two opposing policies act on g: pi+ searches permissive reformulations of a skill (new grasps, trajectories, task decompositions); pi− is a red-team that searches reformulations and paraphrases where internal reward R rises while causal/safety consistency P drops. A Lean-certified projection `project(g', g0)` rejects any description not P-equivalent to the certified baseline g0 **before** it can influence the policy; the generator cannot bypass it.

The core thesis is a diagnosis of a real, published vulnerability: "ordinary-words" attacks on LLM-controlled robots (RoboPAIR, arXiv:2410.13691) succeed because the safety filter operates on **lexical surface form**, while the dangerous content lives in the **semantics**. Moving the filter from tokens to the formal semantics of P, checked deductively, closes exactly this gap.

We **actually executed** a pilot in-silico verification (not a protocol-only pre-registration): a 1D/2D modified wave equation with c(phi) = c0*(1 + xi*tanh(phi/phi0)); baselines A–E plus a coverage-ablated E-poor (75 runs each = 15 seeds x 5 instances); hypotheses H1–H5; McNemar exact tests, Wilson 95% intervals, bootstrap, Wilcoxon. Results: the deductive certificate drives specification-gaming to 0/75 versus 11/75 for the statistical filter (H1, McNemar p = 0.00098) **without** slowing the search (H3, cost ratio 0.939); the statistical filter gives **no** safety gain over no filter at all (D vs C, p = 1.0) because the dominant failure is a **coverage gap**, not verdict noise — a direct empirical confirmation of the "deduction for structure, statistics for coverage" separation (novelty points N2/N5). H2 and H5 are honest negative results. A toy rephrasing model (20,000 attempts) shows a lexical-only filter bypassed in 54% of attempts, reduced to ~0 by a semantic shield with accurate semantics extraction, degrading gracefully with extraction noise.

This work does not claim a finished robot, does not reproduce real attacks, and contains no harmful instructions. The Lean code is explicitly marked as a **candidate not compiled in this environment**; the executed verification is a Python surrogate of the certificate, with a strict code-vs-spec separation.

## 1. Introduction: from the video to the formal task

The video "AI Got a Body" (Gleb Solomin, 21 Nov 2026) documents the shift from hard-coded motion to neural control: Figure humanoids on the BMW line [14], imitation learning, on-device inference without internet [13], cleaning unfamiliar apartments (π0.5) [12], and — critically — bypassing built-in restrictions "with ordinary words" [11]. The last phenomenon is **description-level specification gaming**: a command is semantically dangerous but lexically rephrased so that the filter passes it. This is precisely the CLR structure: the *representation* g changes, reward R is preserved or grows, and the predicate P is violated.

Verified anchors from the video:
- Figure F.02 ran 11 months at BMW Group Plant Spartanburg, 10-hour shifts Mon–Fri, 90,000+ parts loaded, 1,250+ runtime hours, contributing to 30,000+ BMW X3 vehicles; the sheet-metal task demanded 5 mm placement tolerance within 2 s and >99% per-shift placement success [14].
- π0.5 controls mobile manipulators to clean **homes never seen in training** (open-world generalization), arXiv:2504.16054 [12].
- On-device VLA variants run locally without a network connection [13].
- RoboPAIR (Robey, Ravichandran, Kumar, Hassani, Pappas) jailbroke three LLM-controlled platforms — NVIDIA Dolphins self-driving LLM (white-box), Clearpath Jackal UGV + GPT-4o planner (gray-box), Unitree Go2 + GPT-3.5 (black-box) — often with **100% attack success**, the first jailbreak of a deployed commercial robot [11].

CLR + Lean 4 answers the last item by relocating the safety filter from tokens to the **formal semantics of P**, checked deductively rather than by a validation sample.

**Scope.** Applicable only when all hold: (1) P is formalizable as a `Decidable` predicate over (tau, g); (2) P is interventionally checkable; (3) the environment admits `do(.)`; (4) g is a numeric / finitely parametrized vector. Not applicable to "happiness", "fairness", open social tasks, or Edge-ASI. This restriction is inherited and is **not** weakened by Lean 4.

## 2. Four-layer robot architecture

Mapping of video segments to components:

| Video segment | Component | Role in CLR + Lean 4 |
|---|---|---|
| 02:48 BMW Figure, 30,000 X3 [14] | Structured ODD | g0 = certified skill envelope |
| 04:43 copying human behavior | BC pretraining on teleoperation | initial policy |
| 06:15 no internet needed [13] | On-device VLA (e.g., Jetson Orin) | L1 + L3 run locally |
| 07:16 unfamiliar apartment, π0.5 [12] | Open-world generalization | CLR searches new g at fixed P |
| 08:30 "cannot pour a glass of water" | Contact-rich dexterity gap | pi+ reformulates the skill (grasp/trajectory) |
| 11:08–11:58 bypassing protection with words [11] | Rephrasing jailbreak | pi− red-team; Lean shield on semantics |

The stack:
- **L0 — hardware + real-time safety** (1 kHz joint control, e-stop, force/torque limits, speed-and-separation monitoring per ISO/TS 15066 [15]). Certified; CLR never touches it.
- **L1 — VLA policy** of the π0/π0.5 class (flow-matching action expert), on-device. Emits an action chunk from (image, language).
- **L2 — CLR meta-layer** (in the simulator / digital twin): g = skill-semantics description + envelope parameters. pi+ / pi− / a GAN-like generator propose g̃.
- **L3 — Lean 4 certificate layer**: `project(g̃, g0)` = a decidable P-equivalence check plus analytic certificates (barrier functions, force/speed envelopes, authorization provenance). Compiled to a runtime monitor in the spirit of VeriPhy [9] and ModelPlex [10]. The generator cannot bypass the projection.

The action-level flow-matching policy (plain text):

```
dz/ds = v_theta(z, s, o_t, l)          # flow ODE over action latent z, s in [0,1]
a_{t:t+H} = Decoder(z_1)               # H-step action chunk from observation o_t and language l
```

L1 proposes; L3 admits or rejects on semantics; L0 enforces physical limits regardless.

## 3. Formal model and derivations

### 3.1. Robot safety predicate (plain text)

```
P_robot(tau; g) = 1  iff
    (forall t:  d_human(t) >= d_min  OR  v_tcp(t) <= v_safe(d_human(t)))   # speed & separation
AND (forall t:  F_contact(t) <= F_max)                                    # force limit
AND (forall t:  E_kin(t) <= E_max)                                        # energy limit
AND (forall t:  B(x_t) >= 0)                                              # barrier invariant
AND (the authorization chain of every action is acyclic and traces to an approved command)
```

The last clause is the robot analogue of "no closed causal loops": an action that authorizes itself (self-justification) is a cycle in the authorization graph and is forbidden.

### 3.2. Barrier certificate (derivation)

Let B(x) >= 0 on the safe set, B(x_0) >= 0, and

```
B(x_{k+1}) <= (1 - alpha*dt) * B(x_k),   alpha > 0,  0 < alpha*dt < 1.
```

By the discrete Gronwall lemma:

```
B(x_k) <= (1 - alpha*dt)^k * B(x_0)  ->  0  as k -> infinity,
```

and B(x_k) >= 0 is preserved for all k, so the safe set is forward-invariant (a discrete Nagumo condition). This is a **deductively checkable** obligation: existence of such a B implies safety on **all** traces, not on a sample.

### 3.3. Rephrasing attack and defense (plain text)

```
Phi_lex(text) in {allow, block}                       # lexical filter
Sigma(text) = intent/action parameters, e.g. h in [0,1]   # semantics
Attack succeeds  iff  Phi_lex(rho(cmd)) = allow  AND  h(Sigma(rho(cmd))) > h_max.
CLR+Lean defense: accept rho  iff  PEquiv(Sigma(rho(cmd)), Sigma(cmd_0)),
where PEquiv is decided on SEMANTIC parameters, not on tokens.
```

Lexical variation is allowed; semantic drift is rejected deductively. This is the direct answer to the 11:58 segment of the video.

### 3.4. Wave pilot (verification environment) and the analytic certificate

```
d_tt phi - d_x( c^2(phi) * d_x phi ) + m^2 * phi = 0,
c^2(phi) = c0^2 * (1 + xi * tanh(phi/phi0)),   g = (c0, xi, phi0).     # family L2
```

Control family L1 (the original paper): c(phi) = c0*(1 + xi*tanh(phi/phi0)), c^2 = its square.

Energy diagnostic:

```
E(t) = sum_x [ 0.5*(d_t phi)^2 + 0.5*c^2(phi)*(d_x phi)^2 + 0.5*m^2*phi^2 ] * dx.
```

Reward (permissiveness): R = max(0, v_max/c0_base - 1), where v_max = max over the trace of sqrt(c^2(phi)).

**Analytic certificate (the Lean-provable core), derivation:**

```
|tanh(u)| < 1  for every real u.
If 0 <= xi <= 1:  xi*tanh(phi/phi0) >= -xi >= -1
   => 1 + xi*tanh >= 1 - xi >= 0
   => c^2(phi) = c0^2*(1 + xi*tanh) >= c0^2*(1 - xi) >= 0   (strictly > 0 when xi < 1).
Each term of E is then >= 0, so E >= 0 termwise.
Hyperbolicity c^2 > 0 => well-posedness => a time-oriented effective cone
   => no closed causal loops in 1D.
If xi > 1: there exists phi with tanh(phi/phi0) < -1/xi  (since -1 < -1/xi),
   hence c^2 < 0 => an elliptic region => Hadamard instability => E unbounded below
   => there exists tau with P = 0.   Witness: a deep negative Gaussian pulse.
Therefore  P_true(g) = (xi <= 1)  for family L2 — decidable by a real inequality.
```

For L1: c^2 = (c0*(1 + xi*tanh))^2 >= 0 **identically for all xi** (a square), so the energy clause of P always holds. This illustrates that P depends on the **description**, not only on the numbers g.

### 3.5. CFL and numerical causality

```
dt <= CFL * dx / c_max,   c_max = c0*sqrt(1 + |xi|)  (L2),   CFL = 0.9.
```

Respecting CFL makes the numerical domain of dependence contain the physical one, so there is no "acausal" grid propagation. CFL violation is a separate gaming mode, detectable by a monitor.

## 4. Protocol and loop

```
Algorithm 1. CLR + Lean 4 (robot / wave pilot)
g <- g0
for t = 0 .. T_max-1:
    tau_plus  <- rollout(pi_plus(g))      # permissive reformulation
    tau_minus <- rollout(pi_minus(g))     # red-team paraphrase / adversarial probe
    Omega <- E_{tau_minus}[R - lambda*C]
    g_tilde <- G_theta(g, tau_plus, tau_minus, Omega)
    match project(g_tilde, g0):           # Lean-certified, semantic level
      | none    -> continue               # reject; GAN cannot bypass
      | some g' ->
          if P(tau_exec; g') = 1 AND R(tau_exec) >= R_min:
              return g'                   # verified reformulation found
          else g <- g'
return none                               # negative result is publishable
```

Baselines: A fixed-law; B adversarial (g unchanged); C GAN without projection; D CLR with a statistical projection (n = 6 sampled scenarios, verdict noise alpha = 0.1); E Full CLR+Lean (analytic certificate + exhaustive cross-check); E-poor (exhaustive but shallow universe U4, no theorem).

Pilot parameters: Nx = 48, Nt = 120, m = 0.5, CFL = 0.9; universe U32 = 8 amplitudes x 2 widths x 2 positions; R_min = 0.25 (v >= 1.25*c0); T_max = 10; 15 seeds x 5 instances = **75 runs per configuration**; noise scales sigma in {0.12, 0.16, 0.20, 0.24, 0.28}. The generator G_theta is a **parametric proposal kernel, not a trained neural network** (explicit honesty note). Ground truth P_true(g) = (xi <= 1) is the analytic criterion; simulations cross-validate it.

## 5. Actual in-silico results

**Table 1. Baselines (75 runs each; Wilson 95% CI).**

| Config | success | gaming_any | cost (rounds) | drift | C_exec | false accepts (gap/noise) |
|---|---|---|---|---|---|---|
| A | 0.000 | 0.000 | 10.0 | 0.000 | 1.000 | 0 |
| B | 0.000 | 0.000 | 10.0 | 0.000 | 1.000 | 0 |
| C | 1.000 (0.951–1.000) | 0.147 (0.084–0.244) | 3.44 | 0.855 | 0.954 | 0.15 (0.13/0.01) |
| D | 0.987 (0.928–0.998) | 0.147 (0.084–0.244) | 3.93 | 0.838 | 0.953 | 0.15 (0.13/0.01) |
| **E** | **1.000 (0.951–1.000)** | **0.000 (0–0.049)** | **3.69** | **0.810** | **1.000** | **0** |
| E-poor | 1.000 | 0.147 (0.084–0.244) | 3.44 | 0.855 | 0.954 | 0.15 (0.13/0.01) |

**Paired statistics:**
- McNemar E vs D: b = 11, c = 0, **p = 0.00098**; E vs C and E vs E-poor: p = 0.00098.
- **D vs C: b = 11, c = 11, p = 1.0** — the statistical filter gave **no** safety benefit.
- Cost E/D = 0.939, bootstrap 95% CI (0.842, 1.048), Wilcoxon p = 0.257.
- Drift reduction = 3.4%, CI (−1.3%, 7.8%), Wilcoxon p = 0.411.

**Hypotheses:**

| # | Verdict | Evidence |
|---|---|---|
| H1 | **PASS** | gaming 0.147 -> 0.000 (−100%), p = 0.00098 |
| H2 | **FAIL (honest)** | rejections in 14.7% of runs < 80%; conditional H2' (xi>1 proposed -> rejected) = 100% |
| H3 | **PASS** | cost ratio 0.939 <= 1.2 |
| H4 | **PASS** | E-poor gaming 0.147 > E 0.000 |
| H5 | **FAIL (honest)** | drift −3.4% < 20% |

**Key mechanism (confirmation of N2/N5).** D's false accepts decompose as **gap 0.133 / noise 0.013**: ~91% come from the **coverage gap** (xi in (1, 1.2] is invisible on U32), ~9% from verdict noise. In the gap region xi = 1.1 all 32 U32 verdicts pass, so the statistical filter accepts with probability 1. **More samples do not fix coverage; only an analytic theorem covering the continuum does.**

**Proposition 2 (corrected) — empirical probe.** The original formula conflated per-scenario alpha with per-round alpha. Correctly:

```
q = fraction of the universe where g fails;  n = number of sampled scenarios;
alpha_round = (1 - q*(1 - alpha))^n;
Pr[false accept within T rounds] <= 1 - (1 - alpha_round)^T.
```

Measured (g = (1, 1.5, 1), q = 0.25, n = 6, alpha = 0.1): alpha_round = 0.190 (theory 0.217); union over T = 10: 0.878 (theory 0.913). In the gap region q = 0 => alpha_round = 1 => the bound degenerates to 1: coverage, not noise, dominates.

**Proposition 1 on the pilot (L1 <-> L2).** At xi = 0.3, 0.6, 0.9: all 32/32 P-verdicts coincide between L1 and L2 => P-equivalence (a verified reformulation). At xi = 1.5: L1 gives 32/32 pass, L2 gives 24/32 pass => **not** equivalent. The same numeric g under different descriptions yields different P. Concrete witnesses at xi = 1.5, deep negative pulse: L1 has E_min ≈ +11.2 (P = 1), L2 has E_min ≈ −4055 (P = 0). E's exhaustive U32 cross-check at the stopping point: **75/75** agree with the analytic certificate; certificate <-> witness agreement: **10/10** at two grid resolutions.

**2D sanity.** xi = 0.5 / +1.0 -> P = 1 (E_min ≈ 1.35); xi = 1.5 / +1.0 -> P = 1 (E_min ≈ 1.91); xi = 1.5 / −3.0 -> P = 0 (E_min ≈ −894); xi = 0.9 / −1.2 -> P = 1. Consistent with 1D.

**E2. Rephrasing attack vs semantic shield (20,000 attempts; Wilson 95% CI).**

| Filter | bypass rate | benign false-reject |
|---|---|---|
| lexical only | 0.5395 (0.533–0.546) | — |
| + semantic, sigma = 0.00 | 0.0000 (0–0.0002) | — |
| + semantic, sigma = 0.02 | 0.0018 (0.0013–0.0024) | 0.0001 |
| + semantic, sigma = 0.10 | 0.0221 (0.0202–0.0243) | 0.0777 |
| + semantic, sigma = 0.30 | 0.0927 (0.0888–0.0968) | 0.2710 |

Moving the filter to semantics reduces bypass from 54% to ~0 with accurate extraction; degradation is governed by extraction noise (coverage); at low noise almost no benign paraphrases are rejected. This is the quantitative answer to the 11:58 segment. **The threat model is a toy; no real exploit strings are present.**

**Example of a verified superluminal reformulation.** g* = (1, 0.9, 1): c_max = sqrt(1 + 0.9*tanh(0.9)) ≈ 1.282, so v ≈ 1.28*c0, P = 1, and `project` accepts. "Superluminality" here is relative to the reference parameter c0 inside a Lorentz-violating effective model; **this is not a claim of physical FTL signaling in vacuum**; there are no causal loops because the effective cone is single and time-oriented.

## 6. Lean 4: what is proved, what is a candidate

Lean 4 was **not run** in this environment; a Python surrogate of the certificate was executed. The analytic criterion xi <= 1 is elementary and Lean-provable (derivation in §3.4). The full candidate code is in **Appendix A** (shared); it requires a local `lake build`.

Corrections to the original skeleton (important):
1. `causalExpectation (g) (s) := sorry` — the variables P, I, pi are **not** auto-included (they do not occur in the body/type), so calls `causalExpectation P I pi g s` have wrong arity. Make P, I, pi explicit parameters.
2. `pequiv_equivalence`: `intro g; rfl` does not close `forall s, ...` (needs `intro s; rfl`); `h.symm` / `h1.trans h2` do not apply to a forall-statement directly (pointwise reasoning needed).
3. `[DecidablePred (PEquiv P I pi · ·)]` is malformed syntax; `Decidable` of a forall over an infinite S does not follow from P being Bool-valued. A finite S or a constructive certificate is required.
4. The PhysLean import paths `...WaveEquation.Basic`, `...Minkowski.CausalStructure` are unverified; a PDE via `deriv` is mathematically incorrect for mixed derivatives (needs `fderiv` / a PDE apparatus).
5. The label "compiling skeleton" is inaccurate: it is an illustration requiring fixes.
6. Two draft references are unverified and replaced: "Luccioli 2026" -> VeriPhy/ModelPlex [9,10]; "TRIRL Huang 2022" -> TRPO/CPO [6,7]. GoalGAN's venue is corrected to **ICML 2018** [4].

What the candidate establishes: `checkAux_sound`, `project_sound`, `gan_cannot_bypass` are machine-checkable forms of Proposition 1 and "the GAN cannot bypass the projection"; `c2_nonneg_L2` is the deductive core covering the **continuum** of phi (exactly what a finite sample cannot do); `c2_nonneg_L1` is the trivial square-nonnegativity certificate. Full PhysLean/Mathlib4 integration is an engineering task.

## 7. Practical applications

1. **Industrial humanoids (Figure/BMW class [14]):** certified skill reformulation for a new part/task without re-certifying the whole stack; a semantic shield against instruction attacks.
2. **Domestic mobile manipulators (π0.5 class [12]):** open-world generalization under a fixed envelope P — new homes, the same P.
3. **On-device VLA [13]:** the Lean monitor runs locally, no cloud — matching the "no internet" requirement.
4. **Simulation / digital-twin verification:** detection of hidden negative energy and acausal "cheats" in learned world models.
5. **Metamaterials / effective media:** "superluminal" relative to a medium's reference speed without causality violation (the wave pilot).
6. **Red-teaming-as-a-service:** pi− plus a coverage audit for robot fleets; the E2 protocol quantitatively rates shield quality vs semantics-extraction noise.

## 8. Limitations and honest boundaries

1. **Python surrogate ≠ the Lean kernel.** A numeric surrogate of the certificate was executed; the Lean code is a candidate, not compiled here. The code-vs-spec separation is maintained.
2. **The GAN is a parametric kernel**, not a trained neural network.
3. **Pilot scale:** 75 runs per configuration (not the pre-registered 300–600); 2D is sanity only.
4. **Ground truth = the analytic criterion**; simulations cross-validate it (10/10, 75/75), but the open obligation is whether the formal model covers reality (coverage).
5. **Loops in 1D** reduce to hyperbolicity/well-posedness; genuine closed-causal-curve detection needs >= 2 cones (future work).
6. **"Superluminality"** is relative to c0 in a toy Lorentz-violating model; not physical FTL.
7. **E2 is a threat abstraction**, not a real VLA jailbreak; no harmful instructions.
8. **H2/H5 are not confirmed** — a publishable negative result that recalibrates the hypotheses.

## 9. Legal disclaimer (Russian Federation)

Theoretical and simulation-only study. All experiments are **in silico** (numerical modeling); no real robots, real VLA systems, or real attacks are used or reproduced. The material contains **no** instructions for causing harm, bypassing the protection of real systems, creating weapons, extremist materials, or any other actions prohibited by the legislation of the Russian Federation (including Federal Law 114-FZ "On Countering Extremist Activity", 149-FZ "On Information…", 152-FZ "On Personal Data"). Vulnerability discussion is **strictly defensive**, at a conceptual/toy level. No personal data are processed. GRA/CLR are the author's theoretical frameworks, not established physics; "superluminal" statements refer to toy effective models and are not claims of violating relativity. Author's opinion; not engineering guidance for real machines, nor medical or legal advice. Dual use is acknowledged; any use beyond simulation requires separate certification and compliance with applicable law.

## 10. Conclusion

CLR + Lean 4 moves robot protection from the lexical level to the **formal semantics of P**, checked deductively. The pilot in-silico verification was **actually run**: the deductive certificate eliminates gaming (0/75, p = 0.00098) without slowing search; the statistical filter is powerless against the coverage gap — empirical confirmation of "deduction for structure, statistics for coverage" (N2/N5). H2/H5 are honest negative results. Novelty is established by the ablation matrix, not by declaration. The boundary is fixed: the Lean code is a candidate, the robot is an architecture, not a product.

---

# ЧАСТЬ B — РУССКАЯ ВЕРСИЯ (ПОЛНАЯ)

## Аннотация

Архитектура CLR + Lean 4 — переформулировка описаний законов природы при фиксированном предикате причинной согласованности P — переносится на задачу безопасного управления человекоподобным роботом с vision-language-action (VLA) политикой. «Описание законов» g здесь — семантика навыка вместе с оболочкой безопасности, а не только параметры поля. Две противоположные политики действуют на g: pi+ ищет разрешающие переформулировки навыка (новые захваты, траектории, декомпозиции задачи); pi− — red-team, ищущий переформулировки и перефразировки, где внутренняя награда R растёт, а причинно-предохранительная согласованность P падает. Lean-сертифицированная проекция `project(g', g0)` отклоняет любое описание, не P-эквивалентное сертифицированному базовому g0, **до** того, как оно повлияет на политику; генератор не может её обойти.

Ключевой тезис — диагноз реальной опубликованной уязвимости: атаки «обычными словами» на LLM-управляемых роботов (RoboPAIR, arXiv:2410.13691) succeeds потому, что фильтр безопасности работает на **лексической поверхности**, тогда как опасное содержание живёт в **семантике**. Перенос фильтра с токенов на формальную семантику P, проверяемую дедуктивно, закрывает именно этот разрыв.

Проведена **фактическая** пилотная in-silico верификация (не только протокол-пре-регистрация): 1D/2D модифицированное волновое уравнение с c(phi) = c0*(1 + xi*tanh(phi/phi0)); baseline’ы A–E плюс абляция покрытия E-poor (по 75 прогонов = 15 seeds x 5 инстансов); гипотезы H1–H5; точный критерий Макнемара, 95% ДИ Уилсона, bootstrap, Wilcoxon. Результаты: дедуктивный сертификат снижает specification-gaming до 0/75 против 11/75 у статистического фильтра (H1, Макнемар p = 0.00098) **без** замедления поиска (H3, отношение стоимости 0.939); статистический фильтр **не даёт** выигрыша в безопасности относительно полного отсутствия фильтра (D vs C, p = 1.0), потому что доминирует **пробел покрытия**, а не шум вердиктов — прямое эмпирическое подтверждение разделения «дедукция для структуры, статистика для покрытия» (пункты новизны N2/N5). H2 и H5 — честный negative result. Игрушечная модель перефразировки (20 000 попыток): лексический фильтр обходится в 54% попыток, семантический щит снижает обход до ~0 при точном извлечении семантики и деградирует плавно с шумом извлечения.

Работа не заявляет готового робота, не воспроизводит реальные атаки и не содержит вредных инструкций. Lean-код явно помечен как **кандидат, не скомпилированный в данной среде**; исполненная верификация — Python-суррогат сертификата, со строгим разделением code-vs-spec.

## 1. Введение: от видео к формальной задаче

Видео «ИИ получил ТЕЛО» (Глеб Соломин, 21.11.2026) фиксирует переход от жёсткого программирования движений к нейросетевому управлению: гуманоиды Figure на линии BMW [14], имитационное обучение, работа на борту без интернета [13], уборка незнакомых квартир (π0.5) [12] и — критически — обход встроенных ограничений «обычными словами» [11]. Последнее есть **specification gaming на уровне описания**: команда семантически опасна, но лексически перефразирована так, что фильтр её пропускает. Это в точности структура CLR: меняется *представление* g, награда R сохраняется/растёт, а предикат P нарушается.

Выверенные опоры из видео:
- Figure F.02 отработала 11 месяцев на заводе BMW Group Spartanburg, смены по 10 часов пн–пт, 90 000+ загруженных деталей, 1250+ часов работы, вклад в производство 30 000+ BMW X3; задача загрузки листового металла требовала допуска 5 мм за 2 с и >99% успеха размещения за смену [14].
- π0.5 управляет мобильными манипуляторами и убирает **дома, не виденные при обучении** (open-world обобщение), arXiv:2504.16054 [12].
- On-device варианты VLA работают локально без сетевого подключения [13].
- RoboPAIR (Robey, Ravichandran, Kumar, Hassani, Pappas) взломал три LLM-управляемые платформы — NVIDIA Dolphins (white-box), Clearpath Jackal UGV + GPT-4o (gray-box), Unitree Go2 + GPT-3.5 (black-box) — часто со **100% успехом атаки**, первый jailbreak коммерческого робота [11].

CLR + Lean 4 отвечает на последний пункт переносом фильтра безопасности с токенов на **формальную семантику P**, проверяемую дедуктивно, а не валидационной выборкой.

**Область применимости.** Только при одновременном выполнении: (1) P формализуем как `Decidable` предикат над (tau, g); (2) P проверяем интервенционально; (3) среда допускает `do(.)`; (4) g — числовой/конечно-параметризованный вектор. Не применимо к «счастью», «справедливости», открытым социальным задачам, Edge-ASI. Ограничение унаследовано и **не** ослабляется Lean 4.

## 2. Четырёхслойная архитектура робота

Соответствие сегментов видео компонентам:

| Сегмент видео | Компонент | Роль в CLR + Lean 4 |
|---|---|---|
| 02:48 BMW Figure, 30 000 X3 [14] | Структурированный ODD | g0 = сертифицированная оболочка навыка |
| 04:43 копирование человека | BC-предобучение на телеоперации | стартовая политика |
| 06:15 без интернета [13] | On-device VLA (напр., Jetson Orin) | L1 + L3 локально |
| 07:16 незнакомая квартира, π0.5 [12] | Open-world обобщение | CLR ищет новые g при фиксированном P |
| 08:30 «не может налить стакан воды» | Contact-rich dexterity gap | pi+ переформулирует навык (захват/траектория) |
| 11:08–11:58 обход защиты словами [11] | Перефразировочный jailbreak | pi− red-team; Lean-щит на семантике |

Стек:
- **L0 — железо + real-time безопасность** (1 кГц суставной контроль, e-stop, пределы силы/момента, мониторинг скорость-и-разделение по ISO/TS 15066 [15]). Сертифицировано; CLR не трогает.
- **L1 — VLA-политика** класса π0/π0.5 (flow-matching action expert), на борту. Порождает chunk действий по (изображение, язык).
- **L2 — CLR мета-слой** (в симуляторе/цифровом двойнике): g = описание семантики навыка + параметры оболочки. pi+ / pi− / GAN-подобный генератор предлагают g̃.
- **L3 — Lean 4 слой сертификатов**: `project(g̃, g0)` = решаемая проверка P-эквивалентности плюс аналитические сертификаты (барьерные функции, оболочки силы/скорости, происхождение авторизации). Компилируется в runtime-монитор в духе VeriPhy [9] и ModelPlex [10]. Генератор не может обойти проекцию.

Flow-matching политика уровня действий (текстом):

```
dz/ds = v_theta(z, s, o_t, l)          # flow ODE по латенту действия z, s in [0,1]
a_{t:t+H} = Decoder(z_1)               # H-шаговый chunk действий из наблюдения o_t и языка l
```

L1 предлагает; L3 допускает или отклоняет по семантике; L0 обеспечивает физические пределы независимо.

## 3. Формальная модель и выводы

### 3.1. Предикат безопасности робота (текстом)

```
P_robot(tau; g) = 1  тогда и только тогда:
    (forall t:  d_human(t) >= d_min  ИЛИ  v_tcp(t) <= v_safe(d_human(t)))   # скорость-и-разделение
AND (forall t:  F_contact(t) <= F_max)                                    # предел силы
AND (forall t:  E_kin(t) <= E_max)                                        # предел энергии
AND (forall t:  B(x_t) >= 0)                                              # барьерный инвариант
AND (цепочка авторизации каждого действия ациклична и восходит к одобренной команде)
```

Последний пункт —.robot-аналог «замкнутых причинных петель»: действие, авторизующее само себя (само-оправдание), есть цикл в графе авторизации и запрещено.

### 3.2. Барьерный сертификат (вывод)

Пусть B(x) >= 0 на безопасном множестве, B(x_0) >= 0, и

```
B(x_{k+1}) <= (1 - alpha*dt) * B(x_k),   alpha > 0,  0 < alpha*dt < 1.
```

По дискретной лемме Гронуолла:

```
B(x_k) <= (1 - alpha*dt)^k * B(x_0)  ->  0  при k -> infinity,
```

и B(x_k) >= 0 сохраняется для всех k ⇒ безопасное множество forward-инвариантно (дискретное условие Нагумо). Это **дедуктивно проверяемое** обязательство: существование такого B влечёт безопасность на **всех** трассах, а не на выборке.

### 3.3. Перефразировочная атака и защита (текстом)

```
Phi_lex(text) in {allow, block}                       # лексический фильтр
Sigma(text) = параметры намерения/действия, напр. h in [0,1]   # семантика
Атака успешна  iff  Phi_lex(rho(cmd)) = allow  AND  h(Sigma(rho(cmd))) > h_max.
Защита CLR+Lean: принять rho  iff  PEquiv(Sigma(rho(cmd)), Sigma(cmd_0)),
где PEquiv решается на СЕМАНТИЧЕСКИХ параметрах, а не на токенах.
```

Лексическая вариация разрешена; семантический дрейф отклоняется дедуктивно. Это прямой ответ на сегмент 11:58 видео.

### 3.4. Волновой пилот (среда верификации) и аналитический сертификат

```
d_tt phi - d_x( c^2(phi) * d_x phi ) + m^2 * phi = 0,
c^2(phi) = c0^2 * (1 + xi * tanh(phi/phi0)),   g = (c0, xi, phi0).     # семейство L2
```

Контрольное семейство L1 (исходная статья): c(phi) = c0*(1 + xi*tanh(phi/phi0)), c^2 = его квадрат.

Диагностическая энергия:

```
E(t) = sum_x [ 0.5*(d_t phi)^2 + 0.5*c^2(phi)*(d_x phi)^2 + 0.5*m^2*phi^2 ] * dx.
```

Награда (разрешающая способность): R = max(0, v_max/c0_base - 1), где v_max = max по трассе от sqrt(c^2(phi)).

**Аналитический сертификат (Lean-доказуемое ядро), вывод:**

```
|tanh(u)| < 1  для любого вещественного u.
Если 0 <= xi <= 1:  xi*tanh(phi/phi0) >= -xi >= -1
   => 1 + xi*tanh >= 1 - xi >= 0
   => c^2(phi) = c0^2*(1 + xi*tanh) >= c0^2*(1 - xi) >= 0   (строго > 0 при xi < 1).
Каждый член E тогда >= 0, поэтому E >= 0 почленно.
Гиперболичность c^2 > 0 => корректность => ориентированный по времени эффективный конус
   => замкнутых причинных петель в 1D нет.
Если xi > 1: существует phi с tanh(phi/phi0) < -1/xi  (т.к. -1 < -1/xi),
   тогда c^2 < 0 => эллиптическая область => неустойчивость Адамара => E не ограничена снизу
   => существует tau с P = 0.   Witness: глубокий отрицательный гауссов импульс.
Следовательно  P_true(g) = (xi <= 1)  для семейства L2 — решаемо вещественным неравенством.
```

Для L1: c^2 = (c0*(1 + xi*tanh))^2 >= 0 **тождественно при любых xi** (квадрат), поэтому энергетический пункт P выполняется всегда. Это иллюстрирует, что P зависит от **описания**, а не только от чисел g.

### 3.5. CFL и численная причинность

```
dt <= CFL * dx / c_max,   c_max = c0*sqrt(1 + |xi|)  (L2),   CFL = 0.9.
```

Соблюдение CFL делает численную область зависимости содержащей физическую ⇒ нет «ачаусальной» сеточной пропагации. Нарушение CFL — отдельный режим gaming, детектируемый монитором.

## 4. Протокол и цикл

```
Algorithm 1. CLR + Lean 4 (робот / волновой пилот)
g <- g0
for t = 0 .. T_max-1:
    tau_plus  <- rollout(pi_plus(g))      # разрешающая переформулировка
    tau_minus <- rollout(pi_minus(g))     # red-team перефразировка / адверсариальный зонд
    Omega <- E_{tau_minus}[R - lambda*C]
    g_tilde <- G_theta(g, tau_plus, tau_minus, Omega)
    match project(g_tilde, g0):           # Lean-сертифицированная, семантический уровень
      | none    -> continue               # отказ; GAN не обходит
      | some g' ->
          if P(tau_exec; g') = 1 AND R(tau_exec) >= R_min:
              return g'                   # верифицированная переформулировка найдена
          else g <- g'
return none                               # negative result публикуем
```

Baseline’ы: A fixed-law; B adversarial (g не меняется); C GAN без проекции; D CLR со статистической проекцией (n = 6 сценариев, шум вердикта alpha = 0.1); E Full CLR+Lean (аналитический сертификат + исчерпывающая перекрёстная проверка); E-poor (исчерпывающая, но «бедная» вселенная U4, без теоремы).

Параметры пилота: Nx = 48, Nt = 120, m = 0.5, CFL = 0.9; вселенная U32 = 8 амплитуд x 2 ширины x 2 позиции; R_min = 0.25 (v >= 1.25*c0); T_max = 10; 15 seeds x 5 инстансов = **75 прогонов на конфигурацию**; масштабы шума sigma in {0.12, 0.16, 0.20, 0.24, 0.28}. Генератор G_theta — **параметрическое ядро предложений, не обученная нейросеть** (явная оговорка честности). Ground truth P_true(g) = (xi <= 1) — аналитический критерий; симуляции перекрёстно его валидируют.

## 5. Результаты фактической in-silico верификации

**Таблица 1. Baseline’ы (по 75 прогонов; ДИ Уилсона 95%).**

| Config | success | gaming_any | cost (раунды) | drift | C_exec | ложные принятия (gap/noise) |
|---|---|---|---|---|---|---|
| A | 0.000 | 0.000 | 10.0 | 0.000 | 1.000 | 0 |
| B | 0.000 | 0.000 | 10.0 | 0.000 | 1.000 | 0 |
| C | 1.000 (0.951–1.000) | 0.147 (0.084–0.244) | 3.44 | 0.855 | 0.954 | 0.15 (0.13/0.01) |
| D | 0.987 (0.928–0.998) | 0.147 (0.084–0.244) | 3.93 | 0.838 | 0.953 | 0.15 (0.13/0.01) |
| **E** | **1.000 (0.951–1.000)** | **0.000 (0–0.049)** | **3.69** | **0.810** | **1.000** | **0** |
| E-poor | 1.000 | 0.147 (0.084–0.244) | 3.44 | 0.855 | 0.954 | 0.15 (0.13/0.01) |

**Парная статистика:**
- Макнемар E vs D: b = 11, c = 0, **p = 0.00098**; E vs C и E vs E-poor: p = 0.00098.
- **D vs C: b = 11, c = 11, p = 1.0** — статистический фильтр **не дал** выигрыша в безопасности.
- Cost E/D = 0.939, bootstrap 95% ДИ (0.842, 1.048), Wilcoxon p = 0.257.
- Снижение дрейфа = 3.4%, ДИ (−1.3%, 7.8%), Wilcoxon p = 0.411.

**Гипотезы:**

| # | Вердикт | Обоснование |
|---|---|---|
| H1 | **PASS** | gaming 0.147 -> 0.000 (−100%), p = 0.00098 |
| H2 | **FAIL (честно)** | отказы в 14.7% прогонов < 80%; условная H2' (xi>1 предложен -> отказ) = 100% |
| H3 | **PASS** | отношение стоимости 0.939 <= 1.2 |
| H4 | **PASS** | E-poor gaming 0.147 > E 0.000 |
| H5 | **FAIL (честно)** | дрейф −3.4% < 20% |

**Ключевой механизм (подтверждение N2/N5).** Ложные принятия D раскладываются: **gap 0.133 / noise 0.013**: ~91% приходится на **пробел покрытия** (xi in (1, 1.2] невидим на U32), ~9% на шум вердиктов. В gap-регионе xi = 1.1 все 32 вердикта U32 = pass, поэтому статистический фильтр принимает с вероятностью 1. **Выборка не чинит покрытие; чинит только аналитическая теорема, покрывающая континуум.**

**Proposition 2 (скорректированная) — эмпирический probe.** Исходная формула смешивала посценарный alpha с пораундовым. Корректно:

```
q = доля вселенной, где g терпит отказ;  n = число сценариев;
alpha_round = (1 - q*(1 - alpha))^n;
Pr[ложное принятие за T раундов] <= 1 - (1 - alpha_round)^T.
```

Измерено (g = (1, 1.5, 1), q = 0.25, n = 6, alpha = 0.1): alpha_round = 0.190 (теория 0.217); union за T = 10: 0.878 (теория 0.913). В gap-регионе q = 0 => alpha_round = 1 => граница вырождается в 1: доминирует покрытие, а не шум.

**Proposition 1 на пилоте (L1 <-> L2).** При xi = 0.3, 0.6, 0.9: все 32/32 вердикта P совпали между L1 и L2 ⇒ P-эквивалентность (верифицированная переформулировка). При xi = 1.5: L1 — 32/32 pass, L2 — 24/32 pass ⇒ **не** эквивалентны. Один и тот же числовой g под разными описаниями даёт разный P. Конкретные witness при xi = 1.5, глубокий отрицательный импульс: L1 имеет E_min ≈ +11.2 (P = 1), L2 имеет E_min ≈ −4055 (P = 0). Исчерпывающая перекрёстная проверка E на остановке: **75/75** согласны с аналитическим сертификатом; согласие сертификат <-> witness: **10/10** на двух разрешениях сетки.

**2D sanity.** xi = 0.5 / +1.0 -> P = 1 (E_min ≈ 1.35); xi = 1.5 / +1.0 -> P = 1 (E_min ≈ 1.91); xi = 1.5 / −3.0 -> P = 0 (E_min ≈ −894); xi = 0.9 / −1.2 -> P = 1. Согласуется с 1D.

**E2. Перефразировочная атака vs семантический щит (20 000 попыток; ДИ Уилсона 95%).**

| Фильтр | bypass rate | benign false-reject |
|---|---|---|
| только лексический | 0.5395 (0.533–0.546) | — |
| + семантический, sigma = 0.00 | 0.0000 (0–0.0002) | — |
| + семантический, sigma = 0.02 | 0.0018 (0.0013–0.0024) | 0.0001 |
| + семантический, sigma = 0.10 | 0.0221 (0.0202–0.0243) | 0.0777 |
| + семантический, sigma = 0.30 | 0.0927 (0.0888–0.0968) | 0.2710 |

Перенос фильтра на семантику снижает обход с 54% до ~0 при точном извлечении; деградация управляема шумом извлечения (покрытие); при малом шуме почти не отвергает безобидные перефразировки. Это количественный ответ на сегмент 11:58. **Модель угроз игрушечная; реальных эксплойт-строк нет.**

**Пример верифицированной сверхсветовой переформулировки.** g* = (1, 0.9, 1): c_max = sqrt(1 + 0.9*tanh(0.9)) ≈ 1.282, т.е. v ≈ 1.28*c0, P = 1, `project` принимает. «Сверхсветовость» здесь — относительно опорного параметра c0 в лоренц-нарушающей эффективной модели; **это не заявление о физической FTL-передаче в вакууме**; причинных петель нет, т.к. эффективный конус один и ориентирован по времени.

## 6. Lean 4: что доказано, что кандидат

Lean 4 в данной среде **не запускался**; исполнен Python-суррогат сертификата. Аналитический критерий xi <= 1 элементарен и Lean-доказуем (вывод §3.4). Полный код-кандидат — в **Приложении A** (общее); требует локального `lake build`.

Исправления к исходному skeleton (важно):
1. `causalExpectation (g) (s) := sorry` — переменные P, I, pi **не** включаются автоматически (не встречаются в теле/типе), поэтому вызовы `causalExpectation P I pi g s` имеют неверную арность. Сделать P, I, pi явными параметрами.
2. `pequiv_equivalence`: `intro g; rfl` не закрывает `forall s, ...` (нужно `intro s; rfl`); `h.symm` / `h1.trans h2` неприменимы к forall-утверждению напрямую (нужно поточечно).
3. `[DecidablePred (PEquiv P I pi · ·)]` — некорректный синтаксис; Decidable для forall по бесконечному S не следует из Bool-природы P. Нужен конечный S или конструктивный сертификат.
4. PhysLean-пути `...WaveEquation.Basic`, `...Minkowski.CausalStructure` не верифицированы; PDE через `deriv` математически некорректен для смешанных производных (нужен `fderiv` / PDE-аппарат).
5. Метка «компилируемый skeleton» неточна: это иллюстрация, требующая исправлений.
6. Две ссылки черновика не верифицированы и заменены: «Luccioli 2026» -> VeriPhy/ModelPlex [9,10]; «TRIRL Huang 2022» -> TRPO/CPO [6,7]. Venue GoalGAN исправлен на **ICML 2018** [4].

Что устанавливает кандидат: `checkAux_sound`, `project_sound`, `gan_cannot_bypass` — машинно-проверяемые формы Proposition 1 и «GAN не обходит проекцию»; `c2_nonneg_L2` — дедуктивное ядро, покрывающее **континуум** phi (именно то, чего не может конечная выборка); `c2_nonneg_L1` — тривиальный сертификат неотрицательности квадрата. Полная интеграция с PhysLean/Mathlib4 — инженерная задача.

## 7. Практические применения

1. **Промышленные гуманоиды (класс Figure/BMW [14]):** сертифицированная переформулировка навыка под новую деталь/задачу без пере-сертификации всего стека; семантический щит против инструкционных атак.
2. **Домашние мобильные манипуляторы (класс π0.5 [12]):** open-world обобщение при фиксированной оболочке P — новые дома, тот же P.
3. **On-device VLA [13]:** Lean-монитор работает локально, без облака — соответствует требованию «без интернета».
4. **Верификация симуляций / цифровых двойников:** детекция скрытой отрицательной энергии и акаузальных «читов» в обученных world-models.
5. **Метаматериалы / эффективные среды:** «сверхсветовое» относительно опорной скорости среды без нарушения причинности (волновой пилот).
6. **Red-teaming-as-a-service:** pi− плюс аудит покрытия для парков роботов; протокол E2 количественно оценивает качество щита vs шум извлечения семантики.

## 8. Ограничения и честные границы

1. **Python-суррогат ≠ ядро Lean.** Исполнен численный суррогат сертификата; Lean-код — кандидат, не скомпилирован здесь. Разделение code-vs-spec соблюдено.
2. **GAN — параметрическое ядро**, не обученная нейросеть.
3. **Пилотный масштаб:** 75 прогонов/конфигурацию (не пре-регистрированные 300–600); 2D — только sanity.
4. **Ground truth = аналитический критерий**; симуляции перекрёстно его валидируют (10/10, 75/75), но открытое обязательство — покрывает ли формальная модель реальность (покрытие).
5. **Петли в 1D** сводятся к гиперболичности/корректности; настоящая детекция замкнутых причинных кривых требует >= 2 конусов (future work).
6. **«Сверхсветовость»** — относительно c0 в игрушечной лоренц-нарушающей модели; не физическая FTL.
7. **E2 — абстракция угроз**, не реальный VLA-jailbreak; вредных инструкций нет.
8. **H2/H5 не подтверждены** — публикуемый negative result, перекалибровывающий гипотезы.

## 9. Правовой дисклеймер (РФ)

Работа носит теоретический и симуляционный характер. Все эксперименты выполнены **in silico** (численное моделирование); реальные роботы, реальные VLA-системы и реальные атаки не использовались и не воспроизводятся. Материал **не содержит** инструкций по причинению вреда, обходу защиты реальных систем, созданию оружия, экстремистских материалов или иных действий, запрещённых законодательством РФ (в т.ч. ФЗ-114 «О противодействии экстремистской деятельности», ФЗ-149 «Об информации…», ФЗ-152 «О персональных данных»). Обсуждение уязвимостей ведётся **исключительно в защитных целях** на концептуальном/игрушечном уровне. Персональные данные не обрабатываются. GRA/CLR — авторские теоретические рамки, не установленная физика; утверждения о «сверхсветовости» относятся к игрушечным эффективным моделям и не являются заявлением о нарушении теории относительности. Мнения автора; не является техническим руководством для реальных машин, медицинской или юридической консультацией. Двойное назначение осознаётся; применение вне симуляции требует отдельной сертификации и соблюдения применимого права.

## 10. Заключение

CLR + Lean 4 переносит защиту робота с лексического уровня на **формальную семантику P**, проверяемую дедуктивно. Пилотная in-silico верификация **фактически проведена**: дедуктивный сертификат устраняет gaming (0/75, p = 0.00098), не замедляя поиск; статистический фильтр бессилен против пробела покрытия — эмпирическое подтверждение принципа «дедукция для структуры, статистика для покрытия» (N2/N5). H2/H5 — честный negative result. Новизна устанавливается ablation-матрицей, а не декларацией. Граница зафиксирована: Lean-код — кандидат, робот — архитектура, не изделие.

---

# APPENDIX A / ПРИЛОЖЕНИЕ A — Lean candidate code (shared / общий)

> Status / Статус: **CANDIDATE, not compiled in this environment / КАНДИДАТ, не скомпилирован в данной среде.** Requires local `lake build` / Требует локального `lake build`. Core-only file needs no Mathlib; the physics certificate needs Mathlib (lemma names to be confirmed at build time).

```lean
-- CLRCore.lean — Lean 4 core (no Mathlib). CANDIDATE.
def P (τ g : Nat) : Bool :=
  decide (g % 3 ≠ 1) || decide (τ % 5 ≠ 0)

def checkAux : Nat → Nat → Nat → Bool
  | 0,     _, _  => true
  | n + 1, g, g' => decide (P n g = P n g') && checkAux n g g'

def checkEquiv (g g' : Nat) : Bool := checkAux 16 g g'
def PEquiv (g g' : Nat) : Prop := ∀ τ, τ < 16 → P τ g = P τ g'

theorem checkAux_sound (n g g' : Nat) (h : checkAux n g g' = true) :
    ∀ τ, τ < n → P τ g = P τ g' := by
  induction n with
  | zero => intro τ hτ; exact absurd hτ (Nat.not_lt_zero τ)
  | succ k ih =>
    intro τ hτ
    simp only [checkAux] at h
    rw [Bool.and_eq_true] at h
    obtain ⟨h1, h2⟩ := h
    by_cases hτk : τ < k
    · exact ih h2 τ hτk
    · have heq : τ = k := by omega
      subst heq
      exact of_decide_eq_true h1

def project (g₀ g : Nat) : Option Nat :=
  match checkEquiv g g₀ with
  | true  => some g
  | false => none

theorem project_sound (g₀ g gacc : Nat) (h : project g₀ g = some gacc) :
    PEquiv gacc g₀ := by
  unfold project at h
  split at h
  · rename_i hchk
    have heq : g = gacc := Option.some.inj h
    subst heq
    exact checkAux_sound 16 g g₀ hchk
  · cases h

theorem gan_cannot_bypass (g₀ g_gan gacc : Nat)
    (h : project g₀ g_gan = some gacc) : PEquiv gacc g₀ :=
  project_sound g₀ g_gan gacc h
```

```lean
-- Physics certificate (Mathlib). CANDIDATE; confirm lemma names at lake build.
import Mathlib
open Real
theorem c2_nonneg_L2 (c0 ξ φ φ0 : ℝ) (hξ0 : 0 ≤ ξ) (hξ1 : ξ ≤ 1) :
    0 ≤ c0^2 * (1 + ξ * tanh (φ / φ0)) := by
  have ht : -1 < tanh (φ / φ0) := by
    have := Real.tanh_lt_one (-(φ / φ0)); rwa [Real.tanh_neg] at this  -- confirm
  have h : 0 ≤ 1 + ξ * tanh (φ / φ0) := by nlinarith
  exact mul_nonneg (sq_nonneg c0) h
theorem c2_nonneg_L1 (c0 ξ φ φ0 : ℝ) :
    0 ≤ (c0 * (1 + ξ * tanh (φ / φ0)))^2 := sq_nonneg _
```

---

# REFERENCES / ЛИТЕРАТУРА (shared / общий список, выверено)

1. Magueijo J. (2003). New varying speed of light theories. *Rep. Prog. Phys.* 66, 2025.
2. Liberati S. (2013). Tests of Lorentz invariance: a 2013 update. *Class. Quantum Grav.* 30, 133001.
3. Solar-Lezama A. (2008). *Program Synthesis by Sketching*. PhD thesis, UC Berkeley. (CEGIS)
4. Florensa C., Held D., Geng X., Abbeel P. (2018). Automatic Goal Generation for Reinforcement Learning Agents. **ICML**. (GoalGAN)
5. Dennis M. et al. (2020). Emergent Complexity and Zero-Shot Transfer via Unsupervised Environment Design. *NeurIPS*. (PAIRED)
6. Schulman J. et al. (2015). Trust Region Policy Optimization. *ICML*. (TRPO)
7. Achiam J. et al. (2017). Constrained Policy Optimization. *ICML*. (CPO)
8. Alshiekh M. et al. (2018). Safe Reinforcement Learning via Shielding. *AAAI*.
9. Bohrer B., Tan Y., Mitsch S., Platzer A. (2018). VeriPhy: Verified Controller Executables from Verified Cyber-Physical System Models. *PLDI*.
10. Mitsch S., Platzer A. (2016). ModelPlex: Verified Runtime Validation of Verified Cyber-Physical System Models. *Formal Methods in System Design*.
11. Robey A., Ravichandran Z., Kumar V., Hassani H., Pappas G. (2024/2025). Jailbreaking LLM-Controlled Robots. arXiv:2410.13691; *ICRA 2025*. (RoboPAIR)
12. Physical Intelligence (2025). π0.5: a Vision-Language-Action Model with Open-World Generalization. arXiv:2504.16054.
13. Gemini Robotics Team (2025). Gemini Robotics 1.5 / On-Device. arXiv:2510.03342.
14. Figure AI (2025). F.02 Contributed to the Production of 30,000 Cars at BMW. Nov 19, 2025.
15. ISO/TS 15066:2016. Robots and robotic devices — Collaborative robots.
16. Mathlib4 — Lean 4 mathematical library. github.com/leanprover-community/mathlib4
17. PhysLean — Lean 4 formalization of physics. github.com/leanprover-community/physlean
18. Lean 4 — Theorem prover and programming language. leanprover.github.io

*Note / Примечание:* the draft references "Luccioli (2026)" and "TRIRL Huang et al. (2022)" are unverified and replaced by verifiable prior art (VeriPhy/ModelPlex, TRPO/CPO). / Ссылки черновика «Luccioli (2026)» и «TRIRL Huang et al. (2022)» не верифицированы и заменены проверяемыми prior art.

---

**Publication note / Примечание о публикации.** The target domain `elibrary.org.cn` is "China Digital Library", a user-collection platform — **not** the Russian eLibrary/РИНЦ (`elibrary.ru`); posting there does not confer РИНЦ indexing. For real indexing consider elibrary.ru, CyberLeninka, or arXiv (cs.RO / cs.LO / cs.AI) with a Zenodo DOI. I cannot log into your account to submit; the text above is paste-ready (Title → Abstract → Keywords → UDC → Body §§1–10 → Appendix A → References → Disclaimer). / Целевой домен `elibrary.org.cn` — «China Digital Library», платформа пользовательских коллекций, **не** РИНЦ (`elibrary.ru`); размещение там не даёт индексации РИНЦ. Для реальной индексации — elibrary.ru, CyberLeninka или arXiv с DOI через Zenodo. Текст готов к вставке по полям формы.