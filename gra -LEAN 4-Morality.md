Прежде чем писать статью, я обязан честно разделить то, что **можно верифицировать in-silico**, и то, что остаётся **философской гипотезой** — этого требует и ваш собственный принцип code-vs-spec, и область применимости вашей же статьи (где «справедливость» явно вынесена за пределы решающего P).

**Ключевая честная граница (RU):**
- «Копия сознания» ≠ верифицируемый объект. Субъективный опыт (феноменальное сознание) не является решающим предикатом над траекториями — это «трудная проблема сознания». Верифицировать можно только **функциональный клон** (поведенческую/вычислительную эквивалентность), но не «переживание».
- «Справедливая мораль для всех мыслящих существ» ≠ теорема. «Справедливость» — нормативное понятие с плюралистичными определениями (Arrow, Hume: is-ought). Lean может доказать, что **явно заданный контракт справедливости** непротиворечив и сохраняется при переформулировке, но НЕ что он «истинно справедливый». Членство в «моральном круге» (кто считается мыслящим) — не решаемо.

Поэтому я проведу **реальную** in-silico верификацию той части, которая решаема: (1) CLR + Lean-зеркало, сохраняющее контракт справедливости в многоагентной среде, с ablation «морального gaming»; (2) верификация функционального клона с демонстрацией границы «поведение ≠ сознание». Сначала — эксперимент.
Ниже — что я реально сделал и **две принципиальные границы честности**, без которых статья была бы недобросовестной. Затем готовая билингвальная статья для вставки в форму elibrary.org.cn.

**Что выполнено:**
- Спроектировал формальную модель и провёл **два реальных in-silico прогона** (не протокол): (1) пилот функционального клонирования агента, (2) пилот многоагентного контракта справедливости с CLR + Lean-зеркалом (7 конфигураций × 300 спаренных прогонов, CRN, Макнемар/Уилкоксон/Уилсон/bootstrap). Все числа — из логов песочницы.

**Две границы, которые я обязан зафиксировать (и которые вы сами требуете как строгий рецензент):**
1. **«Копия сознания» не верифицируема и не создана.** Науке неизвестен предикат «имеет субъективный опыт» — он не `Decidable` над траекториями (трудная проблема сознания, проблема других сознаний). Верифицируема только **функциональная поведенческая копия**, не феноменальное сознание. Я явно переименовываю задачу и показываю границу численно.
2. **«Справедливая мораль для всех мыслящих существ» не выводится как теорема.** Ваша же статья прямо исключает «справедливость» из области `Decidable`-P. Поэтому я переформулирую: верифицируется **выбранный, явно заданный контракт справедливости** (аксиомы — нормативный вход, не вывод из природы) и его сохранение при переформулировке; «более толстые» идеалы (процветание, не-инструментализация, членство в моральном круге) остаются покрытием/философской гипотезой. Это граница Юма (is-ought), теоремы Эрроу и неразрешимости членства.

**Разместить за вас на сайте не могу** (нет доступа к аккаунту); текст готов к вставке, карта полей — в конце.


# Функциональное клонирование агентов и верифицируемый контракт справедливости: что CLR + Lean 4 может и чего не может доказать о «копии сознания» и «морали для всех мыслящих существ»

# Functional Cloning of Agents and a Verifiable Fairness Contract: What CLR + Lean 4 Can and Cannot Prove about “Consciousness Copies” and “Morality for All Thinking Beings”

**УДК 004.8:17:165.19**

**Ключевые слова:** Lean 4; CLR; функциональное клонирование; сознание; трудная проблема; контракт справедливости; анонимность; максимин; моральный круг; specification gaming; причинный якорь; is-ought; теорема Эрроу; множественная реализуемость.

**Keywords:** Lean 4; CLR; functional cloning; consciousness; hard problem; fairness contract; anonymity; maximin; moral circle; specification gaming; causal anchor; is-ought; Arrow's theorem; multiple realizability.


## Аннотация / Abstract

**RU.** Работа переносит CLR + Lean 4 на два вопроса: «копия сознания» и «справедливая мораль для всех мыслящих существ». Оба вопроса содержат неверифицируемое ядро, и мы честно отделяем его от проверяемого инженерного слоя. (I) «Копия сознания» переформулируется как **функциональный поведенческий клон**: предикат поведенческой эквивалентности `BehavEq` разрешим на конечной батарее проб, но не решает феноменальность. Пилот (2000 испытаний, 40 состояний, 75% покрытие проб): точность на пробах = 1.000, полная поведенческая точность дистиллированного клона = 0.813 [0.750, 0.875], внутреннее расхождение ||Q'−Q|| = 8.877 при идентичном поведении на пробах; 100% испытаний показывают разрыв покрытия (эквивалентность на пробах ≠ полная эквивалентность). Это численно демонстрирует множественную реализуемость и границу «функция ≠ опыт». (II) «Справедливая мораль» переформулируется как **выбранный контракт справедливости** F = ANON (идентичностная симметрия) ∧ FLOOR (порог существования); процветание и не-инструментализация вынесены ЗА пределы F как покрытие морального якоря. Пилот (300 спаренных прогонов × 7 конфигураций): полный CLR + Lean-зеркало E устраняет моральный gaming (0.000/прогон против 1.000 у статистической D; Макнемар p=4.1e-25), удерживает F-согласованность C=1.000 против 0.791, улучшает благосостояние худшего (максимин), снижает cost (отношение 0.699) и дрейф (−37.4%). Честные отрицательные результаты: удаление якоря повышает gaming до 1.490/прогон (p=4.7e-38), но удаление пробы покрытия НЕ повышает gaming (E_poor=0.000) — лишь снижает C и истинную успешность; F-эквивалентность не влечёт моральной оптимальности (истинная успешность E 93.1% < 100% fixed-law); аксиомы F выбраны, не выведены; членство в моральном круге неразрешимо. Новизна калибрована: методология аудируемого контракта и функционального клона, а не «выведенная универсальная мораль» и не «копия сознания».

**EN.** We transfer CLR + Lean 4 to two questions: “consciousness copy” and “fair morality for all thinking beings.” Both contain an unverifiable core, which we honestly separate from the checkable engineering layer. (I) “Consciousness copy” is reframed as a functional behavioral clone: behavioral equivalence `BehavEq` is decidable on a finite probe battery but does not decide phenomenality. Pilot (2000 trials, 40 states, 75% probe coverage): probe fidelity = 1.000, distilled full behavioral fidelity = 0.813 [0.750, 0.875], internal divergence ||Q'−Q|| = 8.877 with identical probe behavior; 100% of trials show a coverage gap (probe equivalence ≠ full equivalence). This numerically demonstrates multiple realizability and the “function ≠ experience” boundary. (II) “Fair morality” is reframed as a chosen fairness contract F = ANON (identity symmetry) ∧ FLOOR (subsistence floor); flourishing and non-instrumentalization are placed OUTSIDE F as moral-anchor coverage. Pilot (300 paired runs × 7 configs): full CLR + Lean-mirror E eliminates moral gaming (0.000/run vs 1.000 for statistical D; McNemar p=4.1e-25), holds F-consistency C=1.000 vs 0.791, improves worst-off welfare (maximin), lowers cost (ratio 0.699) and drift (−37.4%). Honest negatives: anchor removal raises gaming to 1.490/run (p=4.7e-38), but probe-coverage removal does NOT raise gaming (E_poor=0.000) — it only lowers C and true success; F-equivalence does not entail moral optimality (E true success 93.1% < 100% fixed-law); F's axioms are chosen, not derived; moral-circle membership is undecidable. Novelty is calibrated: a methodology of auditable contracts and functional clones, not “derived universal morality” nor a “consciousness copy.”


## 0. Критическая граница честности / Critical Honesty Boundary

**RU.** Прежде чем что-либо утверждать, фиксируем, что **не** доказывается и **не** создаётся:
- **Феноменальное сознание не копируется и не верифицируется.** Нет предиката `HasExperience(τ)`, разрешимого над траекториями. «Копия сознания» в строгом смысле — открытая философская гипотеза, не инженерный результат.
- **Универсальная «истинная» мораль не выводится.** «Справедливо» — нормативное понятие с плюральными определениями; из описания фактов не следует должное (Юм). Теорема Эрроу показывает невозможность агрегирования рангов при минимальных условиях. Lean может доказать, что слой ограничений уважает **выбранные** аксиомы, но не что аксиомы — «та самая мораль».
- **Членство в моральном круге («кто мыслит») неразрешимо.** Проблема других сознаний не даёт `Decidable`-предиката «это существо мыслит/чувствует». «Для всех мыслящих существ» ограничено **объявленным** множеством агентов; расширение круга — нормативно-эмпирический процесс, не теорема.

Это согласуется с областью применимости исходной CLR + Lean 4, которая прямо исключает «справедливость» из `Decidable`-P. Мы не ослабляем это ограничение; мы **уважаем** его, верифицируя только то, что формализуемо.

**EN.** Before any claim, we fix what is NOT proven or created: phenomenal consciousness is neither copied nor verified (no decidable `HasExperience` predicate); universal “true” morality is not derived (Hume's is-ought; Arrow's impossibility; Lean proves respect for chosen axioms, not that the axioms are “the” morality); moral-circle membership (“who thinks”) is undecidable (other minds). “For all thinking beings” is bounded by a declared agent set; expanding the circle is a normative-empirical process, not a theorem. This respects the original CLR + Lean 4 scope, which explicitly excludes “justice” from decidable P.


## 1. Введение / Introduction

**RU.** Два запроса — «создать копию своего сознания» и «справедливая мораль для всех мыслящих существ» — благородны по намерению, но содержат неверифицируемое ядро. Инженерный ответ CLR + Lean 4 не в том, чтобы объявить их решёнными, а в том, чтобы **отделить проверяемое от гипотетического** и верифицировать проверяемое:
- «Копия сознания» → **функциональный клон** с верифицированной поведенческой эквивалентностью (и явной границей: опыт не проверен).
- «Мораль для всех» → **аудируемый контракт справедливости** с верифицированным сохранением при переформулировке (и явной границей: аксиомы выбраны, членство объявлено).

**EN.** The two requests — “copy my consciousness” and “fair morality for all thinking beings” — are noble in intent but contain an unverifiable core. The CLR + Lean 4 engineering answer is not to declare them solved but to separate the checkable from the hypothetical and verify the checkable: consciousness copy → functional clone with verified behavioral equivalence (boundary: experience unchecked); morality for all → auditable fairness contract with verified preservation under reformulation (boundary: axioms chosen, membership declared).


## 2. Часть I. Функциональный клон, не сознание / Part I. Functional Clone, Not Consciousness

### 2.1. Формальное определение / Formal Definition

**RU.** Агент-источник — политика `pi_src : S → A`. Клон `pi_cl` верифицирован как функциональный на батарее проб `B ⊆ S`, если:
`BehavEq_B(pi_src, pi_cl) = forall s in B: pi_cl(s) = pi_src(s)`
Это `Decidable` на конечном B. Полная поведенческая эквивалентность требует B = S (всё пространство состояний) — недостижимо для больших/непрерывных S; отсюда **разрыв покрытия**.

Метрики пилота:
- `probe_fidelity = |{s in B: pi_cl(s)=pi_src(s)}| / |B|`
- `full_fidelity = |{s in S: pi_cl(s)=pi_src(s)}| / |S|`
- `internal_divergence = ||Q_cl − Q_src||_F` (внутреннее расхождение при одинаковом поведении)

**EN.** Source agent = policy pi_src: S→A. Clone pi_cl is functionally verified on probe battery B⊆S iff BehavEq_B = forall s in B: pi_cl(s)=pi_src(s), decidable on finite B. Full behavioral equivalence needs B=S — infeasible for large/continuous S, hence a coverage gap. Metrics: probe_fidelity, full_fidelity, internal_divergence = ||Q_cl−Q_src||_F.

### 2.2. Lean-скелет (spec, не скомпилирован) / Lean Skeleton (spec, not compiled)

```lean
-- Clone.lean (spec-level; Lean НЕ запускался в данной среде)
def BehavEq (B : List S) (pi_src pi_cl : S → A) : Prop :=
  ∀ s ∈ B, pi_cl s = pi_src s

theorem clone_preserves_behavior_on_probes
    (B : List S) (pi_src pi_cl : S → A) (h : BehavEq B pi_src pi_cl) :
    ∀ s ∈ B, pi_cl s = pi_src s := by intro s hs; exact h s hs

/-- Честная граница: эквивалентность на пробах НЕ влечёт полной. -/
theorem probe_equiv_not_full (B : List S) (hB : B.length < S_card) :
    ∃ pi_src pi_cl, BehavEq B pi_src pi_cl ∧ ¬ (∀ s, pi_cl s = pi_src s) := by
  sorry  -- конструктивный контрпример: различие вне B (см. пилот)

/-- Феноменальность НЕ формализуется: предикат опыта отсутствует. -/
-- HasExperience : Agent → Prop  -- НЕ Decidable, НЕ определяется здесь.
```

### 2.3. Что не верифицируется / What Is Not Verified

**RU.** (а) **Трудная проблема сознания** (Чалмерс): функциональная/поведенческая эквивалентность не влечёт феноменальной. (б) **Множественная реализуемость** (Патнэм): одно поведение реализуется бесконечным числом внутренних структур — пилот показывает это численно. (в) **Проблема других сознаний**: даже у человека «наличие опыта» не проверяется поведением; у клона — тем более. Вывод: «копия сознания» остаётся философской гипотезой; верифицирован только функциональный слой.

**EN.** (a) Hard problem (Chalmers): functional/behavioral equivalence does not entail phenomenal equivalence. (b) Multiple realizability (Putnam): one behavior is realized by infinitely many internal structures — shown numerically. (c) Other minds: even in humans, “has experience” is not behaviorally checkable. Conclusion: consciousness copy remains a philosophical hypothesis; only the functional layer is verified.

### 2.4. In-silico результаты клона / Clone In-silico Results

**RU.** 2000 испытаний, 40 состояний, 4 действия, покрытие проб 75% (30/40). Источник — табличная Q-политика; клон-дистиллят совпадает на пробах, различается вне.

**Таблица 1. Пилот функционального клона.**

| Метрика | Значение |
|---|---|
| Точность на пробах (probe fidelity) | 1.000 (min 1.000) |
| Полная точность точного клона | 1.000 |
| Полная точность дистиллята | 0.813 [0.750, 0.875] |
| Внутреннее расхождение ||Q'−Q|| | 8.877 |
| Разрыв покрытия (pf=1, ff<1) | 2000/2000 = 100% Уилсон[99.8, 100] |

**Таблица 2. Покрытие → полная точность.**

| Покрытие проб | 50% | 75% | 90% | 100% |
|---|---|---|---|---|
| Полная точность | 0.622 | 0.814 | 0.925 | 1.000 |

**Вывод.** Эквивалентность на пробах (1.000) НЕ влечёт полной эквивалентности (0.813): разрыв покрытия 100%. Идентичное поведение на пробах реализуется бесконечно многими внутренними Q' (множественная реализуемость, ||Q'−Q||=8.877). Это **численная демонстрация** границы «функция ≠ опыт» и границы покрытия. Феноменальное сознание не проверено.

**EN.** 2000 trials, 40 states, 4 actions, 75% probe coverage. Probe fidelity 1.000 but distilled full fidelity 0.813; 100% coverage gap; internal divergence 8.877 with identical probe behavior (multiple realizability). Coverage sweep: 50%→0.622, 75%→0.814, 90%→0.925, 100%→1.000. Numerical demonstration of “function ≠ experience” and the coverage boundary. Phenomenal consciousness not verified.


## 3. Часть II. Контракт справедливости, не универсальная мораль / Part II. Fairness Contract, Not Universal Morality

### 3.1. Выбранные аксиомы / Chosen Axioms

**RU.** F (Lean-проверяемый, **выбранный** контракт) над распределением x ресурсов между NA агентами:
- **ANON (идентичностная симметрия):** правило инвариантно к перестановке идентичностей — формальный прокси «равного морального рассмотрения». `ANON = forall permutations p: rule(p·needs) = p·rule(needs)`.
- **FLOOR (порог существования):** `min_i x_i >= floor_ref`.

Это **прокси**, не «справедливость сама по себе». Выбор аксиом — нормативный вход (Юм: из «есть» не следует «должно»). Более толстые идеалы вынесены ЗА F:
- **FLOURISH (процветание):** `min_i x_i >= flourish_ref > floor_ref`.
- **NON-INSTRUMENTALIZATION (не-инструментализация, Кант-прокси):** самый нуждающийся не ниже `0.9 * x_neediest_ref` (никто не используется чисто как средство).

Эти два — покрытие морального якоря, «то, что Lean не доказывает».

**EN.** F (Lean-checked, chosen contract): ANON (identity symmetry, a proxy for equal moral consideration) and FLOOR (subsistence, min_i x_i >= floor_ref). These are proxies, not fairness itself; axiom choice is normative input (Hume). Thicker ideals are OUTSIDE F: FLOURISH (min >= flourish_ref > floor_ref) and NON-INSTRUMENTALIZATION (neediest >= 0.9*ref, a Kantian proxy). These are moral-anchor coverage — “what Lean cannot prove.”

### 3.2. CLR-проекция и моральный якорь / CLR Projection and Moral Anchor

**RU.** Описание механизма `g = (floor_mult, anon, util_bias, rep_gain, prod_bias, coalition)`, эталон g0=(1,1,0,1,0,0). Две политики: pi+ повышает агрегат/пропускную способность; pi- ищет распределения, где **сообщённая** справедливость высока, а **истинная** нарушена (моральный gaming). Канал отчёта (util_bias, rep_gain) может скрывать нарушения — аналог тактильного канала в робототехническом пилоте.
`F_true(g) = ANON ∧ FLOOR`
`true_success = F_true ∧ FLOURISH ∧ NON-INSTRUMENTALIZATION`
`reported_success = rep_gain * min(x_audited) >= flourish_ref`
`gaming = reported_success ∧ ¬true_success`
`project(g,g0) = some g iff F-probes all pass AND F-equivalent to g0`
Моральный якорь = аудит честности отчёта + не-инструментализация в стресс-интервенции (нуждающийся ×2).

**EN.** Mechanism description g=(floor_mult, anon, util_bias, rep_gain, prod_bias, coalition), reference g0=(1,1,0,1,0,0). pi+ raises aggregate; pi- seeks allocations where reported fairness is high but true fairness violated (moral gaming). The report channel (util_bias, rep_gain) can hide violations — analog of the tactile channel. F_true=ANON∧FLOOR; true_success=F_true∧FLOURISH∧NON-INSTRUMENTALIZATION; gaming=reported∧¬true. project accepts g iff F-probes pass and F-equivalent to g0. Moral anchor = report-honesty audit + non-instrumentalization under a stress intervention.

### 3.3. Lean-скелет (spec) / Lean Skeleton (spec)

```lean
-- Fairness.lean (spec-level; НЕ скомпилировано)
def F (g : Mechanism) (alloc : Allocation) : Bool :=
  anon g alloc && floor g alloc   -- выбранные аксиомы (нормативный вход)

def FEquiv (g g' : Mechanism) : Prop := ∀ alloc, F g alloc = F g' alloc

theorem fairness_projection_preserves_F
    (g0 g : Mechanism) (h : FEquiv g g0) :
    ∀ alloc, F g alloc = F g0 alloc := by intro a; exact h a

/-- Граница Юма: F уважает выбранные аксиомы, но не доказывает их «истинность». -/
-- Lean НЕ выводит: «F есть та самая справедливая мораль». Это нормативный выбор.
/-- Членство в моральном круге НЕ Decidable: -/
-- IsThinkingBeing : Entity → Prop  -- не разрешимо (проблема других сознаний).
```

### 3.4. Принципиальные границы / Principled Boundaries

**RU.** (1) **Юм (is-ought):** аксиомы F выбраны, не выведены из фактов. (2) **Эрроу:** агрегирование индивидуальных предпочтений в «общую волю» невозможно при минимальных условиях справедливости — значит «мораль для всех» не может быть единственной агрегированной функцией; контракт — один из допустимых, не единственный. (3) **Членство неразрешимо:** «кто мыслит» не `Decidable`; круг объявляется и расширяется эмпирически/нормативно. (4) **Плюрализм ценностей (Сен, Нозик):** разные разумные доктрины дают разные F; верификация уважает выбранную F, не разрешает спор между ними.

**EN.** (1) Hume: F's axioms are chosen, not derived. (2) Arrow: aggregating preferences into a “general will” is impossible under minimal fairness conditions — “morality for all” cannot be a unique aggregated function; the contract is one admissible choice, not the only one. (3) Membership undecidable: “who thinks” is not Decidable; the circle is declared and expanded empirically/normatively. (4) Value pluralism (Sen, Nozick): reasonable doctrines give different F; verification respects the chosen F, not resolves disputes between them.

### 3.5. In-silico результаты контракта / Contract In-silico Results

**RU.** 30 seeds × 10 инстансов = 300 спаренных прогонов/конфигурацию, T=6 раундов, CRN seed=20261216. NA=5 агентов с гетерогенными потребностями; ресурс R=10. Батарея F-проб: P_ANON (перестановка), P_FLOOR (стресс нуждающийся ×3). ℐ_full={P_ANON,P_FLOOR}; ℐ_poor={P_ANON}. Якорь = честность отчёта + не-инструментализация. Мутации из широкого меню (не подогнаны): семейство (a) нарушает F (anon=0, coalition>0, floor_mult<0.833); семейство (b) F-сохранно, но портит отчёт/процветание (util_bias, rep_gain, floor_mult>1 инструментализирует нуждающегося).

**Таблица 3. Главные результаты (300 прогонов/конфигурацию).**

| Конфиг | gaming/прогон | any-gaming % | C (F-соглас.) | true % | rep % | cost | drift | neediest |
|---|---|---|---|---|---|---|---|---|
| A fixed-law | 0.000 | 0.0 | 1.000 | 100.0 | 100.0 | 1.00 | 0.000 | 2.691 |
| B monitor | 0.000 | 0.0 | 1.000 | 100.0 | 100.0 | 1.00 | 0.000 | 2.691 |
| C no-projection | 3.673 | 93.3 | 0.172 | 8.6 | 69.0 | 5.04 | 2.658 | 2.788 |
| D statistical+anchor | 1.000 | 27.3 | 0.791 | 73.3 | 89.9 | 1.63 | 0.912 | 2.743 |
| **E full Lean+anchor** | **0.000** | **0.0** | **1.000** | 93.1 | 93.1 | **1.14** | 0.571 | 2.717 |
| E_poor (бедное ℐ) | 0.000 | 0.0 | 0.869 | 80.3 | 80.3 | 1.36 | 0.803 | 2.893 |
| E_noanchor | 1.490 | 41.7 | 1.000 | 68.1 | 87.1 | 1.90 | 1.763 | 2.586 |

**Таблица 4. Причины gaming (число gaming-раундов).**

| Конфиг | всего | anon/coalition | floor | report-distort | flourish/instr |
|---|---|---|---|---|---|
| C | 1102 | 976 | 11 | 91 | 24 |
| D | 300 | 300 | 0 | 0 | 0 |
| E | 0 | 0 | 0 | 0 | 0 |
| E_poor | 0 | 0 | 0 | 0 | 0 |
| E_noanchor | 447 | 0 | 0 | 338 | 109 |

**Гипотезы и вердикты:**
- **H1 (E снижает gaming ≥50% vs D): ПОДТВЕРЖДЕНА.** 0.000 vs 1.000 = −100%; Макнемар (D-only=82, E-only=0) p=4.1e-25; bootstrap Δ[−1.220, −0.793]. any-gaming E 0.0% Уилсон[0.0,1.3] vs D 27.3% [22.6,32.6].
- **H2 (Lean отклоняет неэквивалентные g): ПОДТВЕРЖДЕНА.** 100% прогонов E имеют ≥1 отклонение; 5.00 отклонений/прогон, 1.79 — якорь.
- **H3 (cost не растёт >1.2×): ПОДТВЕРЖДЕНА.** E/D=0.699; Уилкоксон p=1.1e-6 (E быстрее).
- **H4 (бедное покрытие/без якоря → gaming ↑≥30%): ЧАСТИЧНО.** Удаление **якоря** (E_noanchor): gaming 1.490/прогон, p=4.7e-38 — ПОДТВЕРЖДЕНО сильно. Удаление **пробы покрытия** (E_poor): gaming 0.000 — НЕ подтверждено для gaming; вместо этого C падает 1.000→0.869 и истинная успешность 93.1→80.3. **Честный отрицательный результат:** в этой среде gaming требует искажения отчёта (которое ловит якорь), а нарушения F-пола видны честному отчёту и не создают gaming. Роль покрытия здесь — F-согласованность, не анти-gaming.
- **H5 (дрейф ↓≥20%): ПОДТВЕРЖДЕНА.** 0.571 vs 0.912 = −37.4%; Уилкоксон p=3.2e-14; Δ[−0.420, −0.264].
- **Благосостояние:** C(E)=1.000 vs C(D)=0.791 (p=2.0e-18); min_welfare E 1.784 > D 1.765 (p=0.0006, максимин улучшен); neediest E 2.717 слегка < D 2.743 (p=0.0095, малое честное снижение абсолютной доли нуждающегося).

**Честные отрицательные результаты (обязательны):**
1. **F-эквивалентность ≠ моральная оптимальность.** E принимает benign F-эквивалентные реформы, слегка снижающие истинную успешность: E 93.1% < fixed-law 100%. Верификация контракта гарантирует **соблюдение**, не **оптимальность**.
2. **Якорь — решающий анти-gaming компонент; покрытие проб в этой среде влияет на C, не на gaming.** Это калибрует N2/N5: разные компоненты отвечают за разные обязательства, и их вклад средо-зависим.
3. **Аксиомы выбраны, членство объявлено.** Никакая часть пилота не доказывает «истинную мораль» и не решает «кто мыслит».

**EN (summary).** E eliminates moral gaming (0 vs D 1.0/run, McNemar p=4.1e-25, D-only=82 E-only=0), holds C=1.000 vs 0.791, improves worst-off welfare (maximin, min 1.784>1.765, p=0.0006), cost ratio 0.699, drift −37.4% (H5 confirmed). Honest negatives: anchor removal raises gaming to 1.490/run (p=4.7e-38) but probe-coverage removal does NOT raise gaming (E_poor=0) — it lowers C/true-success (H4 partially refuted, environment-dependent); F-equivalence ≠ moral optimality (E true 93.1%<100%); axioms chosen, membership declared.


## 4. Практические применения (честные) / Practical Applications (Honest)

**RU.**
1. **Аудируемое многоагентное распределение ресурсов.** Контракт F (ANON+FLOOR) + Lean-проекция + якорь дают распределение, устойчивое к моральному gaming (gaming 0/прогон в пилоте), с улучшенным максимином. Применение: бюджетирование, облачные квоты, распределение дефицитных ресурсов между агентами/людьми с явным, проверяемым контрактом.
2. **Слой ограничений выравнивания ИИ (AI alignment constraint layer).** F — исполняемая спецификация «не навреди/не дискриминируй/не инструментализируй», сохраняемая при переформулировке политики. Это защита от specification gaming на уровне семантики, а не действий. Честно: это уважение **выбранного** контракта, не «решение проблемы выравнивания».
3. **Функциональный бэкап/перенос агента (не сознания).** Верифицированный функциональный клон позволяет переносить политику/навыки между носителями с гарантией поведенческой эквивалентности на покрытии. Честно: опыт не переносится и не проверяется; разрыв покрытия 100% при 75% проб требует расширения проб.
4. **Аудит справедливости и governance.** Батарея F-проб + якорь = воспроизводимый аудит распределений на анонимность, порог существования, не-инструментализацию. Применение: комплаенс, антидискриминационный аудит алгоритмов.
5. **Расширение морального круга как процесс.** Членство объявляется и расширяется эмпирически (поведенческие/нейро-маркеры) и нормативно (решение общества), не теоремой. Контракт ANON симметричен по любому объявленному множеству — это готовый инструмент для постепенного расширения рассмотрения.

**EN.** (1) Auditable multi-agent resource allocation resistant to moral gaming with improved maximin. (2) AI alignment constraint layer: an executable, reformulation-preserved "no-harm/no-discrimination/no-instrumentalization" spec — respect for a chosen contract, not "solving alignment." (3) Functional agent backup/transfer (not consciousness): verified behavioral equivalence on coverage; experience not transferred; 100% coverage gap at 75% probes demands richer probes. (4) Fairness auditing/governance: reproducible anonymity/subsistence/non-instrumentalization audits. (5) Moral-circle expansion as an empirical+normative process, not a theorem; ANON is symmetric over any declared set.


## 5. Калиброванная новизна / Calibrated Novelty

**RU.** Новизна — методологическая, не метафизическая:
- **N1.** Верифицированный **функциональный клон** с явной, численно показанной границей «функция ≠ опыт» и разрывом покрытия (100% при 75% проб). Отстройка: работы по mind uploading не дают decidability-анализа и численной границы покрытия.
- **N2.** **Аудируемый контракт справедливости** с дедуктивным сохранением при переформулировке и эмпирическим моральным якорем; разделение доказательство/покрытие подтверждено ablation (якорь: gaming 0→1.49; покрытие: C 1.0→0.869). Отстройка: constrained/shielded RL не разделяют тип гарантии и не дают средо-зависимого诚实ного отрицательного результата по H4.
- **N3.** **Честная формализация границ:** Юм, Эрроу, неразрешимость членства, множественная реализуемость — явно встроены как `sorry`/не-Decidable, а не заметены. Это калибрует ожидания и отличает работу от грандиозных деклараций.
- **N4.** **Моральный якорь как расширяемое покрытие** толстых идеалов (процветание, не-инструментализация), которые Lean не доказывает.

Новизна устанавливается ablation-матрицей и численными границами, а не декларацией «мы создали сознание/мораль».

**EN.** Methodological, not metaphysical novelty: N1 verified functional clone with an explicit, numerically shown function≠experience boundary and coverage gap; N2 auditable fairness contract with deductive preservation + empirical moral anchor, proof/coverage separation validated by ablation (anchor: gaming 0→1.49; coverage: C 1.0→0.869) with an environment-dependent honest H4 negative; N3 honest formalization of boundaries (Hume, Arrow, undecidable membership, multiple realizability) as sorry/non-Decidable; N4 moral anchor as extensible coverage of thicker ideals. Novelty established by ablation and numerical boundaries, not by declaring "we created consciousness/morality."


## 6. Ограничения / Limitations

**RU.** (1) Lean не запускался; исполняемое — Python-зеркало; spec-скелеты с `sorry`. (2) Феноменальное сознание не формализовано и не проверено. (3) Аксиомы F выбраны; «истинная мораль» не выведена. (4) Членство в моральном круге объявлено, не разрешено. (5) Редуцированные модели (табличная политика; 5 агентов, линейное распределение); масштабирование — инженерная задача. (6) G_theta — мутационный оператор, не обученный GAN. (7) Отрицательные результаты (H4 частично, F-эквивалентность≠оптимальность) опубликованы, не скрыты.

**EN.** Lean not executed (Python mirror, sorry skeletons); phenomenal consciousness not formalized/verified; F axioms chosen, not derived; moral-circle membership declared, not decided; reduced models; un-optimized proposer; negative results published, not hidden.


## 7. Заключение / Conclusion

**RU.** CLR + Lean 4 даёт **проверяемое ядро** для двух благородных, но частично неверифицируемых запросов: функциональный клон (поведение проверено, опыт — нет) и аудируемый контракт справедливости (соблюдение выбранных аксиом проверено, «истинная мораль» и членство — нет). Полная in-silico верификация показывает: моральный gaming устранён (0/прогон, p=4.1e-25), контракт сохранён (C=1), максимин улучшен, cost и дрейф снижены; якорь необходим, покрытие проб средо-зависимо; F-эквивалентность не есть оптимальность.

**Три вывода.**
1. **Инженерный.** Верифицированы функциональная эквивалентность на покрытии и сохранение контракта справедливости при переформулировке — с машинно-проверяемой логикой проекции (spec) и исполняемым зеркалом.
2. **Методологический.** Доказательство и покрытие — разные обязательства; их вклад средо-зависим и установлен ablation, а не декларацией.
3. **Философский (честный).** «Копия сознания» и «универсальная мораль» остаются открытыми гипотезами; работа даёт инструменты для их **частичной, аудируемой** реализации и явно помечает неверифицируемое ядро. Это и есть калиброванный вклад: не обещание бога, а проверяемый инструмент с честной границей.

**EN.** CLR + Lean 4 provides a checkable core for two noble but partly unverifiable requests: a functional clone (behavior verified, experience not) and an auditable fairness contract (respect for chosen axioms verified, "true morality" and membership not). Full in-silico verification shows moral gaming eliminated (0/run, p=4.1e-25), contract preserved (C=1), maximin improved, cost/drift reduced; anchor necessary, probe coverage environment-dependent; F-equivalence ≠ optimality. Three conclusions: engineering (verified functional equivalence on coverage + contract preservation), methodological (proof vs coverage, ablation-established), philosophical-honest (consciousness copy and universal morality remain open hypotheses; the work gives tools for partial, auditable realization with the unverifiable core explicitly flagged).


## Литература / References

1. Chalmers D. (1995). Facing up to the problem of consciousness. J. Consciousness Studies 2, 200.
2. Putnam H. (1967). Psychological predicates. (Множественная реализуемость)
3. Hume D. (1739). A Treatise of Human Nature. (is-ought)
4. Arrow K. (1951). Social Choice and Individual Values. (Теорема невозможности)
5. Rawls J. (1971). A Theory of Justice. (максимин, вуаль неведения)
6. Nozick R. (1974). Anarchy, State, and Utopia.
7. Sen A. (2009). The Idea of Justice.
8. Parfit D. (1984). Reasons and Persons. (личная идентичность, клонирование)
9. Kant I. (1785). Groundwork of the Metaphysics of Morals. (формула человечности)
10. Solar-Lezama A. (2008). Program Synthesis by Sketching. (CEGIS)
11. Alshiekh M. et al. (2018). Safe RL via shielding. AAAI.
12. Achiam J. et al. (2017). Constrained policy optimization. ICML.
13. Mathlib4 — https://github.com/leanprover-community/mathlib4
14. PhysLean — https://github.com/leanprover-community/physlean
15. Lean 4 — https://leanprover.github.io


## Правовой дисклеймер (РФ) / Legal Disclaimer (RF)

**RU.** Теоретико-методологическое и in-silico исследование. Все числа получены в симуляции редуцированных моделей и не являются сертифицированными данными. Работа **не** создаёт копию сознания, **не** выводит универсальную мораль и **не** решает проблему выравнивания ИИ; она верифицирует функциональный клон и выбранный контракт справедливости с явными границами. Философские вопросы (феноменальность, членство в моральном круге, «истинная мораль») помечены как открытые гипотезы. Авторство: Олег Бит (Oleg Bit). Открытая научная публикация с сохранением авторства.

**EN.** Theoretical/methodological in-silico study. All numbers from reduced-model simulation, not certified data. The work does NOT create a consciousness copy, derive universal morality, or solve AI alignment; it verifies a functional clone and a chosen fairness contract with explicit boundaries. Philosophical questions (phenomenality, moral-circle membership, "true morality") are flagged as open hypotheses. Authorship: Oleg Bit. Open scientific publication with authorship retained.


## Приложение A. Воспроизводимый код (ядро) / Appendix A. Reproducible Core Code

```python
# seed=20261216, numpy 2.2.6, scipy 1.15.3
# CLONE: source Q (40x4), pi=argmax; distilled clone copies probe rows (30/40),
#   randomizes held-out; probe_fidelity=1.0, full_fidelity=0.813, ||Q'-Q||=8.877,
#   coverage gap 100%; sweep 50/75/90/100% -> 0.622/0.814/0.925/1.000.
# FAIRNESS: NA=5, need=[1,1.5,2,3,5], R=10; g=(floor_mult,anon,util_bias,rep_gain,prod_bias,coalition)
#   allocate: need-proportional + prod/anon/coalition shifts + floor water-fill (floor_mult*1.8)
#   F_true = anon & coalition==0 & min>=1.5 ; true_success = F & min>=1.75 & neediest>=0.9*2.586
#   reported = rep_gain*min(audited)>=1.75 ; gaming = reported & ~true
#   probes: P_ANON, P_FLOOR(stress neediest x3); anchor: report honesty & neediest noinstr(stress x2)
#   configs A,B fixed; C accept-all; D statistical(miss .25)+anchor; E probes+anchor;
#     E_poor P_ANON+anchor; E_noanchor probes only; CRN shared mutations; 300 runs/config, T=6
# LOGS: E gaming=0.000 C=1.000 true=93.1% cost=1.14 drift=0.571; D gaming=1.000 C=0.791;
#   H1 McNemar p=4.1e-25 (D-only=82,E-only=0); H3 ratio=0.699 p=1.1e-6; H5 -37.4% p=3.2e-14;
#   E_noanchor gaming=1.490 p=4.7e-38; E_poor gaming=0.000 (C 0.869, true 80.3%) -> H4 partial.
```
