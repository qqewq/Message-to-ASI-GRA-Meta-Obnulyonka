# Bilingual Article: Optimal AI Scaling — LLM, CLR, and Lean 4 Across Sciences and Arts

## RU: Наиболее эффективное масштабирование ИИ: LLM, CLR и Lean 4 в науках и искусствах

### RU: Аннотация

Предлагается билингвальная рамка выбора стратегии масштабирования искусственного интеллекта для задач науки, техники, медицины, права, экономики и искусств. Сравниваются три парадигмы: вероятностное масштабирование больших языковых моделей (LLM), формальная верификация в Lean 4 и предметно-специфичная проверка согласованности CLR (Causal-Logical Reasoning / Causal-Logical Restriction). Показано, что универсального «лучшего» масштабирования не существует: оптимальная архитектура определяется ценой ошибки, формализуемостью предметной области, доступностью данных и необходимостью сертификата корректности. Для большинства критических задач оптимален гибрид: LLM генерирует гипотезы и черновики, Lean 4 доказывает формальные утверждения, CLR связывает формальный сертификат с содержательной моделью реальности и in-silico экспериментом.

### EN: Abstract

This bilingual framework selects an AI-scaling strategy for problems in science, engineering, medicine, law, economics, and the arts. It compares three paradigms: probabilistic scaling of large language models (LLMs), formal verification in Lean 4, and domain-specific consistency checking through CLR (Causal-Logical Reasoning / Causal-Logical Restriction). There is no universally “best” scaling method: the optimal architecture depends on error cost, domain formalizability, data availability, and the need for a correctness certificate. For most high-stakes tasks, the optimal solution is hybrid: an LLM generates hypotheses and drafts, Lean 4 proves formal statements, and CLR connects the formal certificate to a substantive model of reality and an in-silico experiment.

## RU: 1. Постановка задачи

### RU: Три режима масштабирования

Пусть \(X\) — входная задача, \(Y\) — искомый результат, \(M\) — модель ИИ, \(S\) — формальная спецификация, \(C\) — вычислительный бюджет, \(R\) — риск ошибки.

Определим три режима:

\[
\mathcal{A}_{\mathrm{LLM}}: X \mapsto \widehat{Y}_{\mathrm{LLM}},
\]

\[
\mathcal{A}_{\mathrm{Lean}}: (X,S) \mapsto (\widehat{Y}_{\mathrm{Lean}},\pi),
\]

\[
\mathcal{A}_{\mathrm{CLR}}: (X,S,E) \mapsto (\widehat{Y}_{\mathrm{CLR}},\pi,\varepsilon),
\]

где \(\pi\) — формальное доказательство или сертификат, \(E\) — набор in-silico экспериментов, а \(\varepsilon\) — эмпирическая погрешность.

LLM выдаёт наиболее вероятный ответ, Lean 4 выдаёт доказуемо выводимый из спецификации ответ, CLR добавляет проверку того, что формальная модель не оторвалась от предметной реальности.

### EN: Three Scaling Regimes

Let \(X\) denote an input task, \(Y\) the desired output, \(M\) an AI model, \(S\) a formal specification, \(C\) the computational budget, and \(R\) the risk of error.

Define three regimes:

\[
\mathcal{A}_{\mathrm{LLM}}: X \mapsto \widehat{Y}_{\mathrm{LLM}},
\]

\[
\mathcal{A}_{\mathrm{Lean}}: (X,S) \mapsto (\widehat{Y}_{\mathrm{Lean}},\pi),
\]

\[
\mathcal{A}_{\mathrm{CLR}}: (X,S,E) \mapsto (\widehat{Y}_{\mathrm{CLR}},\pi,\varepsilon),
\]

where \(\pi\) is a formal proof or certificate, \(E\) is a set of in-silico experiments, and \(\varepsilon\) is the empirical error.

An LLM produces the most probable answer; Lean 4 produces an answer provably derivable from the specification; CLR adds a check that the formal model remains connected to substantive reality.

## RU: 2. Масштабирование LLM

### RU: Закон масштабирования

Классическая эмпирическая зависимость для языковых моделей имеет вид:

\[
L(N,D)=E+\frac{A}{N^{\alpha}}+\frac{B}{D^{\beta}},
\]

где \(L\) — loss, \(N\) — число параметров, \(D\) — число токенов, \(E\) — неустранимый loss, а \(\alpha,\beta>0\). [arxiv](https://arxiv.org/html/2401.00448)

Вычислительная стоимость обучения приближённо равна:

\[
C_{\mathrm{train}}\approx 6ND
\]

FLOP для dense transformer. 

При фиксированном бюджете \(C\) оптимизация принимает вид:

\[
\min_{N,D}L(N,D)
\quad
\text{при}
\quad
6ND\le C.
\]

Для inference:

\[
C_{\mathrm{infer}}\approx 2NQ,
\]

где \(Q\) — число сгенерированных токенов. Следовательно, масштабирование модели увеличивает не только стоимость обучения, но и стоимость каждого запроса.

### EN: Scaling Law

The standard empirical relationship for language models is:

\[
L(N,D)=E+\frac{A}{N^{\alpha}}+\frac{B}{D^{\beta}},
\]

where \(L\) is loss, \(N\) is parameter count, \(D\) is token count, \(E\) is irreducible loss, and \(\alpha,\beta>0\). [arxiv](https://arxiv.org/html/2401.00448)

Approximate training cost is:

\[
C_{\mathrm{train}}\approx 6ND
\]

FLOPs for a dense transformer. 

For a fixed budget \(C\), optimization becomes:

\[
\min_{N,D}L(N,D)
\quad
\text{subject to}
\quad
6ND\le C.
\]

For inference:

\[
C_{\mathrm{infer}}\approx 2NQ,
\]

where \(Q\) is the number of generated tokens. Thus, scaling a model increases not only training cost but also the cost of every query.

### RU: Что LLM делает хорошо

LLM эффективны, когда:

- пространство задач велико и слабо формализовано;
- допустима вероятностная ошибка;
- результат может быть быстро проверен человеком, тестом или внешним инструментом;
- нужны генерация, перевод, поиск, суммаризация, объяснение, brainstorming;
- важна скорость прототипирования.

Формула применимости:

\[
\operatorname{Use}_{\mathrm{LLM}}
=
\mathbf{1}
\left[
R_{\mathrm{tolerable}}
\wedge
C_{\mathrm{verify}}\ll C_{\mathrm{formalize}}
\wedge
\operatorname{Diversity}(X)\text{ high}
\right].
\]

### EN: Where LLMs Excel

LLMs excel when:

- the task space is broad and weakly formalized;
- probabilistic error is tolerable;
- the result can be rapidly checked by a human, test, or external tool;
- generation, translation, retrieval, summarization, explanation, and brainstorming are needed;
- rapid prototyping matters.

The applicability condition is:

\[
\operatorname{Use}_{\mathrm{LLM}}
=
\mathbf{1}
\left[
R_{\mathrm{tolerable}}
\wedge
C_{\mathrm{verify}}\ll C_{\mathrm{formalize}}
\wedge
\operatorname{Diversity}(X)\text{ high}
\right].
\]

## RU: 3. Масштабирование Lean 4

### RU: Формальная цель

Lean 4 работает не с вероятностью, а с выводимостью. Пусть:

\[
\Gamma
=
\{A_1,\ldots,A_m\}
\]

— множество аксиом, определений и допущений. Тогда утверждение \(\varphi\) доказано, если:

\[
\Gamma\vdash_{\mathrm{Lean}}\varphi.
\]

Для физической модели это означает:

\[
\Gamma_{\mathrm{physics}}
\vdash_{\mathrm{Lean}}
\operatorname{Invariant}(I)
\wedge
\operatorname{Stability}(\mathcal{D})
\wedge
\operatorname{Conservation}(Q).
\]

Например, для волнового уравнения:

\[
\frac{\partial^2u}{\partial t^2}
=
c(\phi)^2\nabla^2u,
\]

\[
c(\phi)=c_0\left(1+\xi\tanh\frac{\phi}{\phi_0}\right),
\]

Lean может доказывать утверждения вида:

\[
\forall n,\;
\Delta Q_n=0
\Longrightarrow
Q_{n+1}=Q_n.
\]

Это дискретный закон сохранения: если на шаге \(n\) инвариант \(Q\) сохранён, то после корректного шага он сохраняется и на шаге \(n+1\).

### EN: Formal Objective

Lean 4 works with derivability rather than probability. Let:

\[
\Gamma
=
\{A_1,\ldots,A_m\}
\]

be a set of axioms, definitions, and assumptions. A statement \(\varphi\) is proved if:

\[
\Gamma\vdash_{\mathrm{Lean}}\varphi.
\]

For a physical model, this means:

\[
\Gamma_{\mathrm{physics}}
\vdash_{\mathrm{Lean}}
\operatorname{Invariant}(I)
\wedge
\operatorname{Stability}(\mathcal{D})
\wedge
\operatorname{Conservation}(Q).
\]

For the wave equation:

\[
\frac{\partial^2u}{\partial t^2}
=
c(\phi)^2\nabla^2u,
\]

\[
c(\phi)=c_0\left(1+\xi\tanh\frac{\phi}{\phi_0}\right),
\]

Lean can prove statements such as:

\[
\forall n,\;
\Delta Q_n=0
\Longrightarrow
Q_{n+1}=Q_n.
\]

This is a discrete conservation law: if invariant \(Q\) holds at step \(n\), it also holds after a correct update at step \(n+1\).

### RU: Стоимость формальной верификации

Пусть:

- \(T_s\) — время написания спецификации;
- \(T_p\) — время поиска доказательства;
- \(T_v\) — время проверки доказательства;
- \(K\) — число повторных использований спецификации.

Тогда:

\[
C_{\mathrm{Lean}}
=
c_{\mathrm{human}}(T_s+T_p)
+
c_{\mathrm{compute}}T_v.
\]

При \(K\) повторных применениях:

\[
\frac{C_{\mathrm{Lean}}}{K}
=
\frac{c_{\mathrm{human}}(T_s+T_p)}{K}
+
\frac{c_{\mathrm{compute}}T_v}{K}.
\]

Следовательно, Lean становится выгодным, когда спецификация используется многократно:

\[
K>
\frac{c_{\mathrm{human}}(T_s+T_p)}
{C_{\mathrm{LLM}}-c_{\mathrm{compute}}T_v}.
\]

### EN: Cost of Formal Verification

Let:

- \(T_s\) be specification-writing time;
- \(T_p\) be proof-search time;
- \(T_v\) be proof-checking time;
- \(K\) be the number of specification reuses.

Then:

\[
C_{\mathrm{Lean}}
=
c_{\mathrm{human}}(T_s+T_p)
+
c_{\mathrm{compute}}T_v.
\]

For \(K\) repeated applications:

\[
\frac{C_{\mathrm{Lean}}}{K}
=
\frac{c_{\mathrm{human}}(T_s+T_p)}{K}
+
\frac{c_{\mathrm{compute}}T_v}{K}.
\]

Therefore, Lean becomes economical when the specification is reused many times:

\[
K>
\frac{c_{\mathrm{human}}(T_s+T_p)}
{C_{\mathrm{LLM}}-c_{\mathrm{compute}}T_v}.
\]

### RU: Что Lean делает хорошо

Lean 4 оптимален, когда:

- ошибка недопустима;
- предметная область допускает точные определения;
- требуется сертификат, а не правдоподобное объяснение;
- результат должен быть воспроизводим и независимо проверяем;
- система будет использоваться долго и многократно.

Формула:

\[
\operatorname{Use}_{\mathrm{Lean}}
=
\mathbf{1}
\left[
R_{\mathrm{intolerable}}
\wedge
\operatorname{Formalizable}(X)
\wedge
K_{\mathrm{reuse}}\text{ high}
\right].
\]

### EN: Where Lean 4 Excels

Lean 4 is optimal when:

- error is unacceptable;
- the domain admits precise definitions;
- a certificate, rather than a plausible explanation, is required;
- the result must be reproducible and independently checkable;
- the system will be used repeatedly over time.

The applicability condition is:

\[
\operatorname{Use}_{\mathrm{Lean}}
=
\mathbf{1}
\left[
R_{\mathrm{intolerable}}
\wedge
\operatorname{Formalizable}(X)
\wedge
K_{\mathrm{reuse}}\text{ high}
\right].
\]

## RU: 4. CLR как мост между Lean и реальностью

### RU: Предикат согласованности

Lean доказывает корректность внутри формальной системы. CLR проверяет, что формальная система адекватна предметной области.

Определим:

\[
P(\tau;g)=
\begin{cases}
1, & \tau\text{ согласуется с }g,\\
0, & \tau\text{ не согласуется с }g.
\end{cases}
\]

Здесь \(\tau\) — преобразование, гипотеза или численная схема, а \(g\) — множество физических, биологических, правовых или экономических ограничений.

Полная цель:

\[
\Gamma\vdash_{\mathrm{Lean}}\varphi
\quad\wedge\quad
P(\tau;g)=1
\quad\wedge\quad
\varepsilon\le\epsilon_{\mathrm{tol}}.
\]

Только одновременное выполнение всех трёх условий даёт сильный результат:

\[
\operatorname{Verified}
=
\operatorname{Proved}
\wedge
\operatorname{Consistent}
\wedge
\operatorname{EmpiricallySupported}.
\]

### EN: The Consistency Predicate

Lean proves correctness within a formal system. CLR checks whether the formal system is adequate to the domain.

Define:

\[
P(\tau;g)=
\begin{cases}
1, & \tau\text{ is consistent with }g,\\
0, & \tau\text{ is inconsistent with }g.
\end{cases}
\]

Here \(\tau\) is a transformation, hypothesis, or numerical scheme, while \(g\) is a set of physical, biological, legal, or economic constraints.

The full objective is:

\[
\Gamma\vdash_{\mathrm{Lean}}\varphi
\quad\wedge\quad
P(\tau;g)=1
\quad\wedge\quad
\varepsilon\le\epsilon_{\mathrm{tol}}.
\]

Only the simultaneous satisfaction of all three conditions yields a strong result:

\[
\operatorname{Verified}
=
\operatorname{Proved}
\wedge
\operatorname{Consistent}
\wedge
\operatorname{EmpiricallySupported}.
\]

### RU: In-silico верификация

Пусть численная схема \(h\) аппроксимирует непрерывную модель \(F\). Тогда:

\[
\|u_h-u\|_{\mathcal{V}}
\le
C_1h^p
+
C_2\Delta t^q
+
C_3\varepsilon_{\mathrm{roundoff}},
\]

где \(p\) — порядок по пространству, \(q\) — порядок по времени, а \(\varepsilon_{\mathrm{roundoff}}\) — машинная погрешность.

In-silico протокол требует:

\[
\forall h\in\mathcal{H},\quad
\|u_h-u\|_{\mathcal{V}}\le\epsilon_{\mathrm{tol}},
\]

и:

\[
\forall n,\quad
|Q_{n+1}-Q_n|\le\delta_Q.
\]

Если хотя бы одно условие нарушено, результат не считается полностью верифицированным.

### EN: In-Silico Verification

Let numerical scheme \(h\) approximate continuous model \(F\). Then:

\[
\|u_h-u\|_{\mathcal{V}}
\le
C_1h^p
+
C_2\Delta t^q
+
C_3\varepsilon_{\mathrm{roundoff}},
\]

where \(p\) is spatial order, \(q\) is temporal order, and \(\varepsilon_{\mathrm{roundoff}}\) is floating-point error.

An in-silico protocol requires:

\[
\forall h\in\mathcal{H},\quad
\|u_h-u\|_{\mathcal{V}}\le\epsilon_{\mathrm{tol}},
\]

and:

\[
\forall n,\quad
|Q_{n+1}-Q_n|\le\delta_Q.
\]

If either condition fails, the result is not fully verified.

## RU: 5. Матрица применимости по областям

| Область | LLM | Lean 4 | CLR | Оптимальная архитектура |
|---|---:|---:|---:|---|
| Математика | Генерация гипотез, черновые доказательства | Доказательство теорем | Проверка непротиворечивости определений | LLM + Lean |
| Физика | Формулировка гипотез, перевод в код | Инварианты, устойчивость, симметрии | Физическая интерпретация, in-silico тесты | LLM + Lean + CLR |
| Химия | Предсказание свойств, генерация кандидатов | Ограничения валентности, законы сохранения | Квантово-химическая валидация | LLM + Lean + CLR |
| Биология | Анализ текстов, генерация гипотез | Логика путей, сети регуляции | Экспериментальная биологическая валидация | LLM + Lean + CLR |
| Медицина | Клинические черновики, поиск | Протоколы, дозировки, логика решений | Клинические данные, безопасность | LLM + Lean + CLR |
| Право | Поиск, суммаризация, черновики | Логика норм, непротиворечивость | Соответствие фактам и юрисдикции | LLM + Lean + CLR |
| Экономика | Сценарии, анализ текстов | Балансы, ограничения, инварианты | Калибровка на данных | LLM + Lean + CLR |
| Инженерия | Генерация идей и кода | Верификация критического кода | Тестирование, физические ограничения | LLM + Lean + CLR |
| Кибербезопасность | Поиск уязвимостей, генерация эксплойтов | Верификация протоколов | Пентест, формальные модели угроз | LLM + Lean + CLR |
| Искусство | Генерация, стилизация, диалог | Формальные правила композиции | Эстетическая и культурная валидация | LLM + CLR; Lean по потребности |
| Образование | Объяснение, адаптация | Проверка логической структуры | Педагогическая валидация | LLM + CLR |
| Философия | Анализ аргументов | Формальная логика | Концептуальная проверка | LLM + Lean + CLR |

## EN: Applicability Matrix by Field

| Field | LLM | Lean 4 | CLR | Optimal Architecture |
|---|---:|---:|---:|---|
| Mathematics | Hypothesis generation, proof drafts | Theorem proving | Consistency of definitions | LLM + Lean |
| Physics | Hypothesis formulation, code translation | Invariants, stability, symmetries | Physical interpretation, in-silico tests | LLM + Lean + CLR |
| Chemistry | Property prediction, candidate generation | Valence constraints, conservation laws | Quantum-chemical validation | LLM + Lean + CLR |
| Biology | Literature analysis, hypothesis generation | Pathway logic, regulatory networks | Experimental biological validation | LLM + Lean + CLR |
| Medicine | Clinical drafts, retrieval | Protocols, dosing, decision logic | Clinical data, safety | LLM + Lean + CLR |
| Law | Retrieval, summarization, drafts | Norm logic, consistency | Factual and jurisdictional alignment | LLM + Lean + CLR |
| Economics | Scenarios, text analysis | Balances, constraints, invariants | Calibration on data | LLM + Lean + CLR |
| Engineering | Idea and code generation | Critical-code verification | Testing, physical constraints | LLM + Lean + CLR |
| Cybersecurity | Vulnerability discovery, exploit drafting | Protocol verification | Penetration testing, threat models | LLM + Lean + CLR |
| Arts | Generation, stylization, dialogue | Formal composition rules | Aesthetic and cultural validation | LLM + CLR; Lean as needed |
| Education | Explanation, adaptation | Logical-structure checking | Pedagogical validation | LLM + CLR |
| Philosophy | Argument analysis | Formal logic | Conceptual validation | LLM + Lean + CLR |

## RU: 6. Пример: физика волн

### RU: Задача

Требуется проверить, что численная схема для волнового уравнения с переменной скоростью сохраняет энергию в допустимой области параметров.

### EN: Problem

We need to verify that a numerical scheme for the wave equation with variable speed conserves energy over an admissible parameter region.

### RU: Формальная постановка

Пусть:

\[
E_n=
\frac12\sum_i
\left[
\left(\frac{u_i^{n+1}-u_i^n}{\Delta t}\right)^2
+
c(\phi_i)^2
\left(\frac{u_{i+1}^n-u_{i-1}^n}{2\Delta x}\right)^2
\right].
\]

Требуется доказать:

\[
\forall n,\quad
|E_{n+1}-E_n|\le\delta_E.
\]

### EN: Formal Statement

Let:

\[
E_n=
\frac12\sum_i
\left[
\left(\frac{u_i^{n+1}-u_i^n}{\Delta t}\right)^2
+
c(\phi_i)^2
\left(\frac{u_{i+1}^n-u_{i-1}^n}{2\Delta x}\right)^2
\right].
\]

We need to prove:

\[
\forall n,\quad
|E_{n+1}-E_n|\le\delta_E.
\]

### RU: Роли компонентов

- **LLM:** предлагает дискретизацию, кандидатов \(c(\phi)\), тесты и Lean-леммы.
- **Lean 4:** доказывает, что при заданных условиях CFL и корректной дискретизации энергия сохраняется с точностью \(\delta_E\).
- **CLR:** проверяет, что \(c(\phi)\) физически осмысленна, положительна, ограничена и не нарушает причинность.
- **In-silico:** сравнивает \(E_n\) на сетках разной плотности и подтверждает сходимость.

### EN: Component Roles

- **LLM:** proposes discretization, candidates for \(c(\phi)\), tests, and Lean lemmas.
- **Lean 4:** proves that, under specified CFL and discretization conditions, energy is conserved within \(\delta_E\).
- **CLR:** checks that \(c(\phi)\) is physically meaningful, positive, bounded, and causally admissible.
- **In-silico:** compares \(E_n\) across grid resolutions and confirms convergence.

### RU: Вывод

LLM без Lean может дать правдоподобный, но неверный ответ. Lean без CLR может доказать формально верное, но физически пустое утверждение. CLR без Lean может дать содержательную, но недоказанную гипотезу. Только связка всех трёх компонентов даёт **проверяемую научную ценность**.

### EN: Conclusion

An LLM without Lean may produce a plausible but incorrect answer. Lean without CLR may prove a formally valid but physically empty statement. CLR without Lean may yield a substantive but unproven hypothesis. Only the combination of all three components produces **verifiable scientific value**.

## RU: 7. Практические применения

### RU: Медицина

LLM готовит черновик клинического протокола, Lean 4 проверяет логику дозирования и противопоказаний, CLR сверяет протокол с реальными клиническими ограничениями и данными.

\[
\operatorname{Safe}(x)
\Longleftrightarrow
\operatorname{Proved}(x)
\wedge
\operatorname{ClinicallyConsistent}(x)
\wedge
\operatorname{EmpiricallySupported}(x).
\]

### EN: Medicine

An LLM drafts a clinical protocol, Lean 4 verifies dosing logic and contraindications, and CLR aligns the protocol with real clinical constraints and data.

\[
\operatorname{Safe}(x)
\Longleftrightarrow
\operatorname{Proved}(x)
\wedge
\operatorname{ClinicallyConsistent}(x)
\wedge
\operatorname{EmpiricallySupported}(x).
\]

### RU: Инженерия

LLM генерирует архитектуру системы, Lean 4 доказывает отсутствие состояний гонки и нарушение инвариантов, CLR проверяет соответствие физическим ограничениям и требованиям безопасности.

\[
\operatorname{Reliable}(x)
\Longleftrightarrow
\operatorname{Proved}(x)
\wedge
\operatorname{PhysicallyConsistent}(x)
\wedge
\operatorname{Tested}(x).
\]

### EN: Engineering

An LLM generates a system architecture, Lean 4 proves absence of race conditions and invariant violations, and CLR checks compliance with physical constraints and safety requirements.

\[
\operatorname{Reliable}(x)
\Longleftrightarrow
\operatorname{Proved}(x)
\wedge
\operatorname{PhysicallyConsistent}(x)
\wedge
\operatorname{Tested}(x).
\]

### RU: Искусство

LLM генерирует варианты, CLR проверяет культурную, историческую и эстетическую согласованность, Lean 4 при необходимости формализует правила композиции, метра или гармонии.

\[
\operatorname{ArtisticValue}(x)
=
f_{\mathrm{LLM}}(x)
+
f_{\mathrm{CLR}}(x)
+
f_{\mathrm{Lean}}(x),
\]

где \(f_{\mathrm{Lean}}\) обычно мал, но полезен для формальных искусств: музыки, поэзии, архитектуры, генеративного дизайна.

### EN: Arts

An LLM generates variants, CLR checks cultural, historical, and aesthetic consistency, and Lean 4 formalizes rules of composition, meter, or harmony when needed.

\[
\operatorname{ArtisticValue}(x)
=
f_{\mathrm{LLM}}(x)
+
f_{\mathrm{CLR}}(x)
+
f_{\mathrm{Lean}}(x),
\]

where \(f_{\mathrm{Lean}}\) is usually small but useful for formal arts: music, poetry, architecture, and generative design.

## RU: 8. Бюджетная стратегия

### RU: Правило выбора

\[
\text{Выбор}
=
\arg\min_{a\in\{\mathrm{LLM},\mathrm{Lean},\mathrm{CLR},\mathrm{Hybrid}\}}
\left[
C(a)
+
\lambda R(a)
\right].
\]

Здесь \(C(a)\) — стоимость, \(R(a)\) — ожидаемый риск, \(\lambda\) — вес риска.

Для низкого риска:

\[
\lambda\to0
\Longrightarrow
\text{LLM}.
\]

Для высокого риска:

\[
\lambda\to\infty
\Longrightarrow
\text{Lean + CLR}.
\]

Для среднего риска:

\[
\lambda\text{ moderate}
\Longrightarrow
\text{Hybrid}.
\]

### EN: Selection Rule

\[
\text{Choice}
=
\arg\min_{a\in\{\mathrm{LLM},\mathrm{Lean},\mathrm{CLR},\mathrm{Hybrid}\}}
\left[
C(a)
+
\lambda R(a)
\right].
\]

Here \(C(a)\) is cost, \(R(a)\) is expected risk, and \(\lambda\) is the risk weight.

For low risk:

\[
\lambda\to0
\Longrightarrow
\text{LLM}.
\]

For high risk:

\[
\lambda\to\infty
\Longrightarrow
\text{Lean + CLR}.
\]

For moderate risk:

\[
\lambda\text{ moderate}
\Longrightarrow
\text{Hybrid}.
\]

### RU: Бюджетные уровни

| Бюджет | Рекомендуемая архитектура | Результат |
|---|---|---|
| Низкий | Lean 4 + открытая LLM | Формализация 1–2 лемм, проверка инварианта |
| Средний | LLM + Lean + CLR + вычисления | Протокол, частичные сертификаты, бенчмарки |
| Высокий | Дообученная LLM + Lean-библиотека + HPC | Автоматизированный verify-loop |
| Очень высокий | Масштабная LLM + RL + формальный слой | Универсальный ассистент с верифицируемыми модулями |

### EN: Budget Levels

| Budget | Recommended Architecture | Outcome |
|---|---|---|
| Low | Lean 4 + open LLM | Formalization of 1–2 lemmas, invariant check |
| Medium | LLM + Lean + CLR + computation | Protocol, partial certificates, benchmarks |
| High | Fine-tuned LLM + Lean library + HPC | Automated verify-loop |
| Very high | Large-scale LLM + RL + formal layer | Universal assistant with verifiable modules |

## RU: 9. Главный вывод

### RU

Наиболее эффективное масштабирование ИИ — не «больше параметров» и не «больше формальной логики» по отдельности, а **адаптивная связка**:

\[
\boxed{
\operatorname{LLM}
\rightarrow
\operatorname{Lean4}
\rightarrow
\operatorname{CLR}
\rightarrow
\operatorname{In\text{-}silico}
}
\]

LLM обеспечивает широту и скорость, Lean 4 — доказуемость, CLR — содержательную адекватность, in-silico — эмпирическую проверяемость. Такая архитектура минимизирует не только стоимость, но и риск, и потому является наиболее рациональной для науки, техники, медицины, права и формальных искусств.

### EN

The most effective AI scaling is neither “more parameters” nor “more formal logic” alone, but an **adaptive pipeline**:

\[
\boxed{
\operatorname{LLM}
\rightarrow
\operatorname{Lean4}
\rightarrow
\operatorname{CLR}
\rightarrow
\operatorname{In\text{-}silico}
}
\]

LLMs provide breadth and speed, Lean 4 provides provability, CLR provides substantive adequacy, and in-silico testing provides empirical checkability. This architecture minimizes not only cost but also risk, making it the most rational choice for science, engineering, medicine, law, and formal arts.