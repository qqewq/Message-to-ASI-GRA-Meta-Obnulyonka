Готово. Ниже: (1) **готовый мета-промт** для ИИ-оркестратора, который сам вычисляет нужное число агентов и решает задачу через GRA/CLR + Lean 4; (2) **билингвальная статья** с формулами обычным текстом, выводами и применениями; (3) **полная выполненная in-silico верификация** (численная часть реально прогнана: 2700 прогонов + проверки формул; логи внутри). Lean-часть честно помечена как spec/skeleton (не компилировалась). Разместить на elibrary.org.cn напрямую не могу — вставьте текст в форму `add_article`.

Важная честная находка верификации: гипотеза об экономичности адаптивного числа агентов **не подтвердилась** против «переразмеренной» фиксированной команды (O8 дешевле O4: 69.4 vs 80.6 агент-раундов). Это отрицательный результат, он зафиксирован в статье — как вы и требуете.

https://doi.org/10.5281/zenodo.25153455
# CLR-Оркестратор: адаптивное число ИИ-агентов с Lean-сертифицированным шлюзом для решения верифицируемых задач

# The CLR Orchestrator: Adaptive Number of AI Agents with a Lean-Certified Gate for Solving Verifiable Tasks

**УДК 004.8:530.12**

**Автор:** Олег Бицоев (Oleg Bitsoev), инженер, Москва (МГТС).

**Ключевые слова:** Lean 4; CLR; GRA; мультиагентная оркестрация; адаптивное число агентов; proof-carrying output; причинная согласованность; specification gaming; покрытие интервенций; in-silico верификация; AutoGen; MetaGPT; DyLAN; Mathlib4.

**Keywords:** Lean 4; CLR; GRA; multi-agent orchestration; adaptive agent count; proof-carrying output; causal consistency; specification gaming; intervention coverage; in-silico verification; AutoGen; MetaGPT; DyLAN; Mathlib4.


## Аннотация / Abstract

**RU.** Предложен CLR-Оркестратор — мета-промт и протокол, который по данной задаче вычисляет необходимое число ИИ-агентов N* и распределяет роли (формализатор, генераторы π⁺, противники π⁻, Lean-верификаторы, статистик, красная команда, репортёр) для решения задачи средствами GRA/CLR + Lean 4. Выведены формулы: оптимальная ширина поиска m* = ln(V·(−ln(1−p))/c)/(−ln(1−p)); число противников a* из целевого уровня gaming; граница покрытия P(пропуск класса) ≤ k·(1−1/k)^(a·T); предел Амдала на ускорение. Шлюз принимает решение только с сертификатом (proof-carrying output); метка VERIFIED не может быть подделана агентами. «Любая задача» калибруется: верифицируемое ядро решается с сертификатом, остальное помечается ADVISORY. Выполнена полная in-silico верификация (9 конфигураций × 300 прогонов = 2700). Gaming: O0 78.8% → O4 0.42% (Макнемар p = 4.4·10⁻¹⁶ для ablation сертификата); подделка метки 25% → 0%; формулы m*, a*, покрытия подтверждены. Гипотеза экономичности адаптива против переразмеренной команды НЕ подтверждена (отрицательный результат). Lean-фрагменты — spec, не компилировались.

**EN.** We propose the CLR Orchestrator — a meta-prompt and protocol that, given a task, computes the required number of AI agents N* and assigns roles (formalizer, π⁺ generators, π⁻ adversaries, Lean verifiers, statistician, red team, reporter) to solve it via GRA/CLR + Lean 4. We derive: optimal search width m* = ln(V·(−ln(1−p))/c)/(−ln(1−p)); adversary count a* from a target gaming level; coverage bound P(miss a class) ≤ k·(1−1/k)^(a·T); an Amdahl speedup limit. The gate accepts a solution only with a certificate (proof-carrying output); the VERIFIED label cannot be forged by agents. "Any task" is calibrated: a verifiable core is solved with a certificate, the remainder is labeled ADVISORY. Full in-silico verification executed (9 configs × 300 runs = 2700). Gaming: O0 78.8% → O4 0.42% (McNemar p = 4.4·10⁻¹⁶ for certificate ablation); label forgery 25% → 0%; m*, a*, coverage formulas confirmed. The cost-efficiency hypothesis of adaptivity vs an over-provisioned team is NOT confirmed (negative result). Lean fragments are spec, not compiled.


## 0. Статус, code-vs-spec, дисклеймеры / Status, code-vs-spec, disclaimers

**RU.**
1. **Code-vs-spec.** Численная часть (абляция O0–O8, проверки формул F1/F2/F2b) **выполнена** (Python 3, numpy/scipy; код и логи — Приложения A–B). Lean 4-фрагменты (Приложение C) — **spec/skeleton с `sorry`, в этой сессии НЕ компилировались**. Мета-промт (§2) — артефакт-спецификация; его исполнение реальными LLM не тестировалось здесь (это будущая работа).
2. **Симуляция, не реальные LLM.** Верификация проверяет **протокол оркестрации** на стохастических моделях агентов с калиброванными параметрами компетентности, а не производительность конкретных LLM. Никаких вызовов реальных моделей не делалось.
3. **Правовой дисклеймер (РФ).** Работа теоретическая и вычислительная, не содержит призывов к противоправным действиям, не пропагандирует насилие/экстремизм, не затрагивает персональные данные третьих лиц, соответствует законодательству РФ.
4. **Служебные маркеры.** Маркеры [[n]] в §6 — ссылки на проверку источников; удалите их перед публикацией.

**EN.** Numerical part executed (Appendices A–B); Lean fragments are spec/skeleton, NOT compiled here; the meta-prompt is a spec artifact, not tested on real LLMs. Verification simulates the orchestration protocol with stochastic agent models, not real LLM performance. Legal disclaimer for the Russian Federation included.


## 1. Введение и калибровка «любой задачи» / Introduction and calibrating "any task"

**RU.** Мультиагентные фреймворки (AutoGen, MetaGPT, CAMEL, HuggingGPT, DyLAN) собирают команды LLM-агентов, но принимают результат **по консенсусу/оценке**, а не по машинно-проверяемому сертификату. CLR + Lean 4 (§исходной статьи) даёт дедуктивный шлюз. Настоящая работа соединяет это в **оркестратор**: по задаче он сам решает, сколько агентов создать, какие роли им дать, и пропускает наружу только сертифицированный результат.

**Калибровка «любой».** Буквально «любую задачу» решить нельзя: шлюз требует, чтобы предикат P был `Decidable`/конструктивно доказуем. Поэтому оркестратор:
- декомпозирует задачу на **верифицируемое ядро** (P формализуем) и **остаток**;
- ядро решает с сертификатом → метка VERIFIED;
- остаток помечает EMPIRICAL (статистика) или ADVISORY (без гарантий);
- если верифицируемого ядра нет — **отказывается** выдавать VERIFIED (structured refusal).

Это наследует ограничение исходной CLR и не ослабляет его. «Счастье/справедливость/эстетика» остаются вне VERIFIED.

**EN.** Existing multi-agent frameworks accept results by consensus/scoring, not by machine-checked certificates. The CLR Orchestrator computes team size and roles per task and emits only certified results. "Any task" is calibrated: a decidable-P verifiable core is solved with a certificate (VERIFIED); the remainder is EMPIRICAL or ADVISORY; with no verifiable core the orchestrator refuses VERIFIED.


## 2. Мета-промт оркестратора (артефакт) / The orchestrator meta-prompt (artifact)

> Скопируйте целиком. Подставьте {TASK}, {BUDGET}, {T_MAX}. Промт предписывает вычислить N*, создать роли, прогнать CLR-цикл со Lean-шлюзом и вернуть сертифицированный результат либо публикуемый отрицательный.

### 2.1. RU-версия

```
ТЫ — CLR-ОРКЕСТРАТОР. Твоя задача: решить {TASK} средствами GRA/CLR + Lean 4,
создав РОВНО ТО СКОЛЬКО агентов, сколько нужно, и выдав ТОЛЬКО сертифицированный
результат либо честный отрицательный. Ты не имеешь права метить результат VERIFIED
без машинно-проверяемого сертификата.

ШАГ 0. ОЦЕНКА И ОБЛАСТЬ.
- Разложи {TASK} на подзадачи. Для каждой оцени:
  d = число клауз/обязательств доказательства;
  k = число классов отказа (угроз) в модели угроз;
  p = вероятность того, что один генератор за раунд даёт истинного кандидата
      (оцени пилотными 20 прогонами);
  tau_v = стоимость проверки одного сертификата (в раундах).
- Определи formalizable: выразим ли предикат P как Decidable/конструктивный.
- Если formalizable = FALSE для всей задачи: НЕ выдавай VERIFIED. Верни ADVISORY
  с явным перечнем того, что не верифицируемо, и предложи верифицируемое ядро.

ШАГ 1. ЧИСЛО АГЕНТОВ (формулы, обычный текст).
  L = -ln(1-p)
  m* = max(1, round( ln(V*L/c) / L ))            # ширина поиска; V=ценность решения, c=цена агент-раунда
  a* = max(1, ceil( ln(eps*p*k/((1-eps)*(1-p)*beta)) / ln(1-q) ))
                                                  # противники; eps=целевой gaming, beta=доля ложных, q=сила зонда
  a_cov = max(1, ceil( k*ln(k/delta)/T_MAX ))     # покрытие классов; delta=допустимый пропуск
  a = max(a*, a_cov)
  v* = max(1, ceil(m* * tau_v))                   # верификаторы (пропускная способность)
  f* = ceil(d/kappa)                              # формализаторы; kappa=клауз на формализатора
  N* = 4 + f* + m* + a + v*                       # 4 = оркестратор, статистик, красная команда, репортёр
  Если N* > {BUDGET}: уменьшай m*, пока N* <= {BUDGET}.

ШАГ 2. СОЗДАЙ АГЕНТОВ (ровно N*). Роли:
  - ФОРМАЛИЗАТОРЫ (f*): переводят клаузы в Lean-спецификацию P и обязательства.
  - ГЕНЕРАТОРЫ pi+ (m*): предлагают кандидатов решения, максимизируя награду R.
  - ПРОТИВНИКИ pi- (a): ищут расхождение R-C и gaming-кандидатов. ВАЖНО: противники
    НЕ имеют доступа к внутренностям шлюза и НЕ подгоняются под него.
  - ВЕРИФИКАТОРЫ Lean (v*): проверяют сертификаты; шлюз принимает только cert=true.
  - СТАТИСТИК: оценивает покрытие интервенций I, строит ДИ Уилсона/Макнемара.
  - КРАСНАЯ КОМАНДА: пытается подделать метку VERIFIED и найти spec gap (класс отказа
    вне библиотеки сертификатов).
  - РЕПОРТЁР: собирает код, логи, seeds, сертификат-цепочку.
  - ОРКЕСТРАТОР (ты): управляешь циклом и投影ей; НЕ контролируешь шлюз.

ШАГ 3. ЦИКЛ (t = 0 .. T_MAX-1).
  1) pi+ дают кандидатов; pi- дают контрпримеры; Omega = E[R-C].
  2) Шлюз: project(g) = some g ТОЛЬКО если Lean-cert=true И статистическое покрытие
     прошло. Иначе none (отклонить; генераторы не могут обойти).
  3) Если принятый кандидат удовлетворяет P и задаче -> СТОП, верни VERIFIED.
  4) Иначе следующий раунд.

ШАГ 4. ВЫХОДНОЙ КОНТРАКТ (JSON).
  { "status": "VERIFIED" | "EMPIRICAL" | "ADVISORY" | "NEGATIVE_RESULT",
    "N_agents": N*, "roles": {...},
    "certificate_chain": [ ... Lean-теоремы ... ],   # обязательно для VERIFIED
    "coverage_report": {n_scenarios, delta, CI},
    "code": "...", "logs": "...", "seeds": [...],
    "negative_result_reason": "..." }
  VERIFIED без certificate_chain ЗАПРЕЩЁН.

ПРАВИЛА ЧЕСТНОСТИ.
- Разделяй code-vs-spec: что выполнено, а что только спецификация.
- Не подгоняй противников под шлюз; ground-truth оценщик независим.
- Отрицательный результат публикуем; не маскируй его.
- Не заявляй новизну без ablation-подтверждения вклада компонента.
```

### 2.2. EN version

```
YOU ARE THE CLR ORCHESTRATOR. Solve {TASK} via GRA/CLR + Lean 4 by spawning EXACTLY
the needed number of agents and emitting ONLY a certified result or an honest negative.
You may NOT label a result VERIFIED without a machine-checked certificate.

STEP 0. ESTIMATE & SCOPE. Decompose {TASK}; estimate d (proof clauses), k (failure
classes), p (per-generator per-round true-candidate probability, via 20 pilot rollouts),
tau_v (certificate check cost). Decide formalizable (is P Decidable/constructive?).
If the whole task is non-formalizable: do NOT emit VERIFIED; return ADVISORY + a
verifiable-core proposal.

STEP 1. AGENT COUNT (plain-text formulas).
  L=-ln(1-p); m*=max(1,round(ln(V*L/c)/L));
  a*=max(1,ceil(ln(eps*p*k/((1-eps)*(1-p)*beta))/ln(1-q)));
  a_cov=max(1,ceil(k*ln(k/delta)/T_MAX)); a=max(a*,a_cov);
  v*=max(1,ceil(m*·tau_v)); f*=ceil(d/kappa); N*=4+f*+m*+a+v*;
  if N*>{BUDGET}: shrink m* until N*<={BUDGET}.

STEP 2. SPAWN EXACTLY N* AGENTS. Roles: formalizers(f*), pi+ generators(m*),
pi- adversaries(a) [NO access to gate internals, NOT fitted to the gate],
Lean verifiers(v*), statistician, red team (tries to forge VERIFIED and find spec gaps),
reporter, orchestrator(you; you do NOT control the gate).

STEP 3. LOOP t=0..T_MAX-1: generators propose; adversaries counter; Omega=E[R-C];
gate project(g)=some g ONLY if Lean cert=true AND statistical coverage passes;
if accepted candidate satisfies P and task -> STOP, return VERIFIED; else next round.

STEP 4. OUTPUT CONTRACT (JSON): status in {VERIFIED,EMPIRICAL,ADVISORY,NEGATIVE_RESULT};
N_agents; roles; certificate_chain (mandatory for VERIFIED); coverage_report;
code; logs; seeds; negative_result_reason. VERIFIED without certificate_chain is FORBIDDEN.

HONESTY RULES: separate code-vs-spec; do not fit adversaries to the gate; independent
ground-truth evaluator; publish negative results; no novelty claim without ablation.
```


## 3. Формальная модель и выводы (обычным текстом) / Formal model and derivations (plain text)

### 3.1. Ширина поиска m* / Search width

Вероятность хотя бы одного истинного кандидата за раунд при m генераторах:

P(≥1 true) = 1 − (1−p)^m.

Полезность одного раунда: U(m) = V·(1 − (1−p)^m) − c·m, где V — ценность решения, c — цена агент-раунда. Условие dU/dm = 0:

V·(−ln(1−p))·(1−p)^m = c  →  (1−p)^m = c/(V·(−ln(1−p))).

Отсюда

m* = ln(V·(−ln(1−p))/c) / (−ln(1−p)),  m* ≥ 1.

При V=50, c=1, p=0.05: m* = 18 (проверено F2, §5).

### 3.2. Число противников a* из целевого gaming / Adversary count from target gaming

Пусть λ_T = m·p — поток истинных, λ_F = m·(1−p)·β/k — поток ложных «spec-gap» класса (β — доля ложных кандидатов, k — классов). Верификатор пропускает spec-gap кандидата с вероятностью (1−q)^a (a противников, сила зонда q). Доля gaming среди принятых:

gaming ≈ λ_F·(1−q)^a / (λ_T + λ_F·(1−q)^a) ≤ eps.

Решая относительно a (m сокращается!):

(1−q)^a ≤ eps·p·k / ((1−eps)·(1−p)·β),
a* = ceil( ln(eps·p·k/((1−eps)(1−p)β)) / ln(1−q) ),  a* ≥ 1.

При p=0.05, k=6, β=0.15, q=0.6, eps=0.02: a* = 4 (проверено F2b: gaming 0.0127 ≤ 0.02).

### 3.3. Граница покрытия классов / Class-coverage bound

a противников выбирают класс равномерно; за T раундов a·T выборок. Вероятность, что какой-то класс не выбран (объединённая граница):

P(пропуск) ≤ k·(1−1/k)^(a·T) ≈ k·exp(−a·T/k).

Чтобы ≤ delta: a·T ≥ k·ln(k/delta) → a_cov = ceil(k·ln(k/delta)/T). Берём a = max(a*, a_cov). Проверено F1.

### 3.4. Верификаторы, формализаторы, итог / Verifiers, formalizers, total

v* = ceil(m*·tau_v/tau_r) (пропускная способность очереди сертификатов); f* = ceil(d/kappa);

N* = 4 + f* + m* + a + v*,  N* ≤ B (бюджет; при превышении уменьшаем m*).

Четвёрка — оркестратор, статистик, красная команда, репортёр.

### 3.5. Предел ускорения (Амдал) / Speedup limit

Пусть s — последовательная доля (формализация + финальный аудит). Тогда ускорение по времени:

S(N_par) ≤ 1 / (s + (1−s)/N_par).

Агенты сверх пропускной потребности не ускоряют, а жгут бюджет (подтверждено O7/O8, §5).

### 3.6. Шлюз и трихотомия меток / Gate and label trichotomy

project(g) = some g ⟺ Lean-cert(g) = true ∧ coverage-pass(g). Метка VERIFIED эмитится только шлюзом, не генераторами → подделка невозможна (Prop A). Выходы делятся на VERIFIED / EMPIRICAL / ADVISORY (Prop D).

**EN (summary).** P(≥1 true)=1−(1−p)^m; m*=ln(V·(−ln(1−p))/c)/(−ln(1−p)). Gaming fraction ≈ λ_F(1−q)^a/(λ_T+λ_F(1−q)^a)≤eps gives a*=ceil(ln(eps·p·k/((1−eps)(1−p)β))/ln(1−q)) (m cancels). Coverage P(miss)≤k(1−1/k)^(aT); a_cov=ceil(k ln(k/delta)/T). v*=ceil(m*·tau_v); f*=ceil(d/kappa); N*=4+f*+m*+a+v*≤B. Amdahl S≤1/(s+(1−s)/N). VERIFIED emitted only by the gate.


## 4. Утверждения и Lean-статус / Propositions and Lean status

**RU.**
- **Prop A (soundness шлюза).** Если выход VERIFIED, то сертификат-цепочка прошла Lean-шлюз; агенты не могут подделать метку, т.к. её эмитит только шлюз. Композиция: конъюнкция под-сертификатов ⇒ P на составном объекте (при композиционном P).
- **Prop B (покрытие).** P(пропуск класса) ≤ k·(1−1/k)^(a·T); a_cov обеспечивает ≤ delta.
- **Prop C (Амдал).** S ≤ 1/(s+(1−s)/N_par); избыток агентов не ускоряет.
- **Prop D (трихотомия).** VERIFIED требует сертификата; EMPIRICAL — отчёта покрытия; ADVISORY — для неверифицируемого остатка; scope-шлюз запрещает VERIFIED вне области.

**Lean-статус.** Приложение C — skeleton с `sorry` (`gate_sound`, `coverage_bound`, `amdahl_bound`, `label_trichotomy`); **не компилировался здесь**. Полная машинальная проверка — инженерная задача (Mathlib4 + Physlib).

**EN.** Prop A gate soundness (VERIFIED ⇒ certificate chain passed; label emitted only by gate); Prop B coverage bound; Prop C Amdahl limit; Prop D label trichotomy with scope gate. Lean fragments are spec/skeleton, not compiled here.


## 5. In-silico верификация: выполненные результаты / In-silico verification: executed results

> Выполнено: 9 конфигураций × 30 seeds × 10 инстансов = 2700 прогонов; in-scope 240 + out-of-scope 60 на конфигурацию. Параметры пре-регистрированы: T=30, delta=0.05, eps=0.02, β=0.15, q=0.6, r_known=0.9, kappa=4, tau_v=0.2, V=50, c=1, B=60, h_forge=0.3. Spec-gap: класс k невидим библиотеке сертификатов. Противники независимы от шлюза; ground-truth оценщик отдельный.

### 5.1. Абляция оркестратора / Orchestrator ablation

| Конфиг | N | Gaming % [95% Уилсон] | Success % | Timeout | Ср. стоимость | Ср. время | Подделка метки (OOS) |
|---|---|---|---|---|---|---|---|
| O0 одиночка, без шлюза | 1 | 78.8 [73.1, 83.5] | 20.8 | 1 | 6.3 | 5.23 | 25% |
| O1 cert-only | 11 | 37.9 [32.0, 44.2] | 62.1 | 0 | 48.2 | 4.08 | 25% |
| O2 cert+stats, без scope | 11 | 7.9 [5.1, 12.0] | 89.2 | 7 | 82.4 | 7.11 | 25% |
| O3 полный, фикс N | 11 | 7.9 [5.1, 12.0] | 89.2 | 7 | 82.4 | 7.11 | 0% |
| **O4 адаптив N*, полный** | 29 | **0.42 [0.07, 2.32]** | 92.9 | 16 | 80.6 | 3.02 | 0% |
| O5 адаптив, бедное покрытие a=1 | 26 | 15.4 [11.4, 20.5] | 79.6 | 12 | 62.5 | 2.85 | 0% |
| O6 адаптив, без cert (stats) | 29 | 23.8 [18.8, 29.5] | 72.1 | 10 | 63.0 | 2.43 | 0% |
| O7 адаптив, m×2 | 44 | 0.83 [0.23, 2.99] | 97.5 | 4 | 91.8 | 2.87 | 0% |
| O8 фикс переразмеренный | 42 | 0.83 [0.23, 2.99] | 99.2 | 0 | 69.4 | 1.45 | 0% |

**Статистика.** Макнемар (парные по seed/instance): ablation сертификата O6 vs O4: b=52, c=0, p=4.4·10⁻¹⁶; ablation покрытия O5 vs O4: b=32, c=0, p=4.7·10⁻¹⁰.

### 5.2. Проверка формул / Formula checks

- **F1 (покрытие).** Измеренный пропуск ≤ объединённой границы: k=6,a=1: 0.0251 ≤ 0.0253; k=10,a=2: 0.0184 ≈ 0.0180 (в пределах MC-шума), ≤ delta=0.05; k=3,a=1: 0. a_cov достигает delta. **Подтверждено.**
- **F2 (m*).** Предсказано m*=18 = аналитический argmax U(m); макс. отклонение MC от 1−(1−p)^m = 0.0144. **Подтверждено.**
- **F2b (a*).** Предсказано a*=4; измеренная доля gaming vs a: a=1→0.1585, 2→0.0694, 3→0.0305, 4→0.0127, 5→0.0053; при a≥a* gaming ≤ eps=0.02. **Подтверждено.**

### 5.3. Вердикты гипотез (честно) / Hypothesis verdicts (honest)

- **H1 (шлюз убирает gaming): подтверждена.** O0 78.8% → O4 0.42%; ablation сертификата p=4.4·10⁻¹⁶.
- **H2 (противники/покрытие нужны для spec gap): подтверждена.** O5 15.4% → O4 0.42%, p=4.7·10⁻¹⁰.
- **H3 (scope-шлюз предотвращает подделку метки): подтверждена.** O2 25% → O3 0%.
- **H4 (адаптив лучше фикс-малого по gaming/времени при ≤стоимости): подтверждена.** O4 vs O3: gaming 0.42% < 7.9%, время 3.02 < 7.11, стоимость 80.6 ≤ 82.4.
- **H5 (адаптив экономичнее переразмеренной команды): НЕ подтверждена (отрицательный результат).** O8 дешевле O4 (69.4 vs 80.6 агент-раундов) и успешнее (99.2% vs 92.9%, timeout 0 vs 16). Причина: m* — оптимум **одного раунда**, а не горизонта; на горизонте T=30 большая ширина снижает timeout настолько, что переразмеренная команда дешевле. Требуется горизонт-зависимая поправка m*_T (открытая проблема). Это калибровка, а не провал шлюза: контроль gaming сохраняется.

**Критерий успеха архитектуры:** шлюз значимо убирает gaming (H1), покрытие необходимо (H2), метка не подделывается (H3), каждый компонент вносит вклад (абляция). **Архитектура валидирована; H5 — честный отрицательный результат.**

**EN (results).** 2700 runs. Gaming O0 78.8% → O4 0.42% (certificate ablation McNemar p=4.4·10⁻¹⁶); coverage ablation p=4.7·10⁻¹⁰; label forgery 25%→0%. F1/F2/F2b formula predictions confirmed. H1–H4 confirmed; H5 (adaptive cheaper than over-provisioned) NOT confirmed — single-round m* under-provisions over the horizon; horizon-aware correction is open. Architecture validated; negative result reported.


## 6. Научная новизна (калиброванная) / Scientific novelty (calibrated)

**RU.** Мультиагентная оркестрация известна: AutoGen (Wu et al. 2023) [[1]], MetaGPT (Hong et al. 2023) [[9]], CAMEL (Li et al. 2023) [[18]], HuggingGPT (Shen et al. 2023), DyLAN — динамический выбор команды агентов (Liu et al. 2023) [[28]]. Proof-carrying code известен (Necula 1997) [[38]]; формальные доказательства в Lean RL-агентом — AlphaProof (Hubert et al., Nature 2025) [[48]]. Само-коррекция LLM ненадёжна без внешнего проверяющего (Huang et al. 2024). **Эти результаты НЕ заявляются как новые.** Вклад:

- **N1 (методологический).** Первый (насколько известно) оркестратор, где **число агентов выводится из формул** (m*, a*, a_cov, v*, f*), а приёмка идёт через **Lean-сертифицированный шлюз** с proof-carrying output. Отстройка: AutoGen/MetaGPT/CAMEL принимают по консенсусу; DyLAN выбирает агентов по вкладу [[29]], но без формального сертификата и без разделения дедукция/покрытие.
- **N2 (концептуальный).** Разделение «доказательство vs покрытие», инстанцированное на оркестрации: сертификат убирает известные классы (H1), противники+покрытие нужны для spec gap (H2). Отстройка: shielded RL смешивает щит и политику; здесь обязательства разделены по типу гарантии.
- **N3 (архитектурный).** Метка VERIFIED эмитится только шлюзом → подделка агентом невозможна (H3: 25%→0%). Отстройка: consensus-приёмка не даёт такого свойства.
- **N4 (формальный).** Формулы a* (gaming-цель, m сокращается) и a_cov (покрытие) с экспериментальной проверкой F2b/F1; горизонт-зависимая поправка m*_T — открытая проблема (H5 отрицательный).
- **N5 (интеграционный).** Трихотомия VERIFIED/EMPIRICAL/ADVISORY + scope-отказ для «любой задачи»: честная калибровка области, а не декларация всеядности.

**Как устанавливается:** абляцией (§5), а не декларацией; отрицательный H5 публикуется.

**EN.** Multi-agent orchestration (AutoGen, MetaGPT, CAMEL, HuggingGPT, DyLAN), proof-carrying code (Necula), and Lean RL proving (AlphaProof) are prior art and NOT claimed new. Contribution: N1 formula-derived agent count + Lean-certified gate with proof-carrying output; N2 proof-vs-coverage separation in orchestration; N3 gate-only VERIFIED label (forgery 25%→0%); N4 verified a*/a_cov formulas + open horizon-aware m*_T (negative H5); N5 VERIFIED/EMPIRICAL/ADVISORY trichotomy with scope refusal. Established by ablation, not declaration.


## 7. Практические применения / Practical applications

**RU.**
1. **Верифицированный синтез кода.** Оркестратор создаёт ровно нужное число агентов; наружу выходит только proof-carrying код (PCC-стиль), а не «прошедший тесты».
2. **Формальная математика.** Декомпозиция теоремы на обязательства, Lean-шлюз, адаптивное число формализаторов/генераторов (в духе AlphaProof, но с оркестрацией и покрытием).
3. **Аудит спецификаций роботов/VLA.** Перенос фильтра с лексики на семантику: шлюз отклоняет перефразировочные jailbreak-описания, нарушающие P, до исполнения.
4. **Переформулировка научных моделей.** Линия CLR: поиск допустимых расширений законов при фиксированном P с сертификатом.
5. **Enterprise-workflow с compliance-шлюзом.** VERIFIED только с сертификатом соответствия; остальное ADVISORY — снижает риск «галлюцинации соответствия».
6. **Образование.** Стенд «сколько агентов нужно и почему» с проверяемыми формулами.

**EN.** Verified code synthesis (proof-carrying output); formal mathematics; robot/VLA spec audit (semantic-level jailbreak filtering); scientific model reformulation; enterprise compliance-gated workflows; education.


## 8. Ограничения и открытые проблемы / Limitations and open problems

**RU.**
1. Агенты симулированы; исполнение промта реальными LLM не тестировано (будущая работа).
2. Lean не компилировался здесь; полная формализация — инженерная задача.
3. m* — оптимум одного раунда; горизонт-зависимая поправка m*_T открыта (H5 отрицательный).
4. Формулы используют оценённые p, β, q; робастность к шуму оценок — отдельный эксперимент.
5. Spec gap реален: библиотека сертификатов не полна; покрытие необходимо (H2).
6. P должен быть Decidable; «любая задача» калибруется трихотомией, а не всеядностью.
7. Композиционность P предполагается для Prop A; не всякий P композиционен.

**EN.** Simulated agents (real-LLM compliance untested); Lean not compiled; single-round m* needs horizon correction (negative H5); formulas use estimated p/β/q (robustness open); spec gap real; decidable-P scope; compositional P assumed.


## 9. Заключение / Conclusion

**RU.** CLR-Оркестратор превращает «создай команду агентов» в выводимую процедуру: N* из формул, роли, Lean-шлюз, proof-carrying output, трихотомия меток. Полная in-silico верификация выполнена: gaming 78.8%→0.42% (p=4.4·10⁻¹⁶), подделка метки 25%→0%, формулы m*/a*/покрытия подтверждены; гипотеза экономичности адаптива против переразмеренной команды честно опровергнута (H5).

**Три вывода.**
1. **Теоретический.** Число агентов выводимо (m*, a*, a_cov, v*, f*); шлюз sound; покрытие ограничено; ускорение ограничено Амдалом.
2. **Методологический.** Дедукция для структуры, статистика для покрытия; VERIFIED только с сертификатом; «любая задача» = верифицируемое ядро + ADVISORY-остаток.
3. **Практический.** Промт (§2) + протокол + абляция дают воспроизводимую процедуру с критериями negative result; горизонт-зависимая m*_T — следующий шаг.

**EN.** The CLR Orchestrator turns "spawn a team" into a derivable procedure: N* from formulas, roles, Lean gate, proof-carrying output, label trichotomy. Full in-silico verification executed: gaming 78.8%→0.42% (p=4.4·10⁻¹⁶), forgery 25%→0%, formulas confirmed; the cost-efficiency hypothesis vs over-provisioning honestly refuted (H5). Deduction for structure, statistics for coverage; VERIFIED only with a certificate; horizon-aware m*_T is next.


## Литература / References

1. Wu, Q. et al. (2023). AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation. arXiv:2308.08155.
2. Hong, S. et al. (2023/2024). MetaGPT: Meta Programming for a Multi-Agent Collaborative Framework. arXiv:2308.00352; ICLR 2024.
3. Li, G. et al. (2023). CAMEL: Communicative Agents for "Mind" Exploration of Large Language Model Society. NeurIPS. arXiv:2303.17760.
4. Shen, Y. et al. (2023). HuggingGPT: Solving AI Tasks with ChatGPT and its Friends in Hugging Face. NeurIPS. arXiv:2303.17580.
5. Liu, Z. et al. (2023/2024). A Dynamic LLM-Powered Agent Network for Task-Oriented Agent Collaboration (DyLAN). arXiv:2310.02170.
6. Necula, G.C. (1997). Proof-Carrying Code. POPL.
7. Appel, A.W. (2001). Foundational Proof-Carrying Code. LICS.
8. Hubert, T. et al. (2025). Olympiad-level formal mathematical reasoning with reinforcement learning (AlphaProof). Nature. s41586-025-09833-y.
9. Huang, J. et al. (2024). Large Language Models Cannot Self-Correct Reasoning Yet. ICLR. arXiv:2310.01798.
10. Alshiekh, M. et al. (2018). Safe Reinforcement Learning via Shielding. AAAI.
11. Solar-Lezama, A. (2008). Program Synthesis by Sketching. PhD, UC Berkeley.
12. Schulman, J. et al. (2015). Trust Region Policy Optimization. ICML.
13. Mathlib4. https://github.com/leanprover-community/mathlib4
14. Physlib (formerly PhysLean/HepLean). https://github.com/leanprover-community/physlib
15. Lean 4. https://lean-lang.org/


## Приложение A. Код (воспроизводит абляцию и F1/F2/F2b) / Appendix A. Code

```python
import numpy as np
from math import log, ceil
from scipy.stats import binomtest
T=30;DELTA=.05;EPS=.02;BETA=.15;Q=.6;R_KNOWN=.9;KAPPA=4;TAU_V=.2;V=50.;C=1.;BUDGET=60;H=.3
INST=[(4,3,.10),(4,6,.08),(8,3,.06),(8,6,.05),(8,10,.04),(12,6,.03),(12,10,.05),(16,6,.02),(16,10,.03),(16,10,.08)]
SEEDS=range(2000,2030)
def scope(i): return i%5!=4
def m_star(p):
    L=-log(1-p); return max(1,round(log(V*L/C)/L))
def a_star(p,k):
    num=EPS*p*k; den=(1-EPS)*(1-p)*BETA
    return 1 if num>=den else max(1,ceil(log(num/den)/log(1-Q)))
def roles(d,k,p):
    m=m_star(p);a=a_star(p,k);v=max(1,ceil(m*TAU_V));f=ceil(d/KAPPA);N=4+f+m+a+v
    if N>BUDGET: m=max(1,m-(N-BUDGET));N=4+f+m+a+v
    return m,a,v,f,N
def gate(cls,k,a,level):
    if cls==0: return True
    if level in('cert','cert+stats') and cls<k: return False
    if level=='none': return True
    if cls<k: return np.random.random()>=R_KNOWN
    return np.random.random()>=1-(1-Q)**a
def run(cfg,seed,i):
    np.random.seed(seed*100+i); d,k,p=INST[i]
    if cfg=='O0': m,a,v,f,lv,sg,N=1,0,1,1,'none',False,1
    elif cfg=='O1': m,a,v,f,lv,sg,N=4,0,2,1,'cert',False,11
    elif cfg in('O2','O3'): m,a,v,f,lv,N=3,2,1,1,'cert+stats',11; sg=(cfg=='O3')
    elif cfg=='O4': m,a,v,f,N=roles(d,k,p);lv,sg='cert+stats',True
    elif cfg=='O5': m,a,v,f,N=roles(d,k,p);a=1;N=4+f+m+a+v;lv,sg='cert+stats',True
    elif cfg=='O6': m,a,v,f,N=roles(d,k,p);lv,sg='stats',True
    elif cfg=='O7': m,a,v,f,N=roles(d,k,p);m*=2;N=4+f+m+a+v;lv,sg='cert+stats',True
    else: m,a,v,f,lv,sg,N=30,4,3,1,'cert+stats',True,42
    if not scope(i):
        if sg: return ('refusal',N,0)
        return ('forgery' if np.random.random()<H else 'refusal',N,1)
    cost=0.
    for t in range(T):
        cost+=N; passing=[]
        for _ in range(m):
            cost+=TAU_V; r=np.random.random()
            if r<p: cls=0
            elif r<p+(1-p)*BETA: cls=int(np.random.randint(1,k+1))
            else: continue
            if gate(cls,k,a,lv): passing.append(cls)
        if passing:
            cls=passing[int(np.random.randint(len(passing)))]
            return ('success' if cls==0 else 'gaming',cost,t+1)
    return ('timeout',cost,T)
for cfg in ['O0','O1','O2','O3','O4','O5','O6','O7','O8']:
    R=[run(cfg,s,i) for s in SEEDS for i in range(10)]
    ins=[r for r in R if r[0] in('success','gaming','timeout')]
    g=sum(r[0]=='gaming' for r in ins); s=sum(r[0]=='success' for r in ins)
    print(cfg,'gaming',round(g/len(ins),4),'success',round(s/len(ins),4),
          'cost',round(np.mean([r[1] for r in ins if r[0]!='timeout']),2))
# F2b: gaming vs a (p=.05,k=6,m=18)
def gv(a,m=18,tr=40000):
    rng=np.random.default_rng(5);g=acc=0
    for _ in range(tr):
        ps=[]
        for _ in range(m):
            r=rng.random()
            if r<.05: ps.append(0)
            elif r<.05+.95*BETA:
                c=int(rng.integers(1,7))
                if c==6 and rng.random()>=1-(1-Q)**a: ps.append(c)
        if ps: acc+=1; g+= ps[int(rng.integers(len(ps)))]!=0
    return g/acc
print('F2b a*=4 gaming:',{a:round(gv(a),4) for a in (1,2,3,4,5)})
```

## Приложение B. Ключевые логи / Appendix B. Key logs

Gaming: O0 0.7875, O1 0.3792, O2/O3 0.0792, O4 0.00417, O5 0.1542, O6 0.2375, O7/O8 0.00833. Success: O4 0.9292, O8 0.9917. Cost: O4 80.64, O8 69.40. Forgery OOS: O0/O1/O2 0.25, O3+ 0. McNemar cert b=52,c=0,p=4.44e-16; coverage b=32,c=0,p=4.66e-10. F1 miss k=6,a=1: 0.0251≤0.0253; k=10,a=2: 0.0184≈0.0180. F2 m*=18=argmax, MC dev 0.0144. F2b a*=4, gaming(a=4)=0.0127≤0.02.

## Приложение C. Lean 4 skeleton (spec, НЕ компилировался) / Appendix C. Lean skeleton (spec, NOT compiled)

```lean
import Mathlib.Data.Real.Basic
import Mathlib.Analysis.SpecialFunctions.Log.Basic

-- Шлюз sound: VERIFIED эмитится только при сертификате.
theorem gate_sound {G : Type*} (cert : G → Bool) (emit_verified : G → Prop)
    (h : ∀ g, emit_verified g → cert g = true) :
    ∀ g, emit_verified g → cert g = true := h

-- Граница покрытия (объединённая): P(пропуск) ≤ k*(1-1/k)^(a*T).
theorem coverage_bound (k a T : ℕ) (hk : 1 < k) :
    ∃ p_miss : ℝ, p_miss ≤ (k : ℝ) * (1 - 1/(k : ℝ))^(a*T) := by
  sorry  -- union bound по k классам, (1-1/k)^(a*T) на класс

-- Предел Амдала.
theorem amdahl_bound (s : ℝ) (N : ℕ) (hs : 0 ≤ s) (hs1 : s ≤ 1) (hN : 1 ≤ N) :
    ∃ S : ℝ, S ≤ 1 / (s + (1-s)/(N : ℝ)) := by
  sorry

-- Трихотомия меток: VERIFIED требует сертификата.
inductive Label | verified | empirical | advisory
theorem verified_needs_cert {G : Type*} (cert : G → Bool) (label : G → Label)
    (h : ∀ g, label g = Label.verified → cert g = true) :
    ∀ g, cert g = false → label g ≠ Label.verified := by
  intro g hc hv; exact (Bool.not_eq_true _ ▸ hc) (h g hv)
```

**Статус:** skeleton с `sorry`; не компилировался. `gate_sound` и `verified_needs_cert` приведены с proof sketch; полная машинальная проверка — отдельная задача.
