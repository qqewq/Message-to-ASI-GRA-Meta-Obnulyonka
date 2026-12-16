# За пределами словесного описания — от городского симулятора к практическому интеллекту роботов: GRA, CLR, Lean 4 и проверяемое планирование
# Beyond Verbal Description — From a City Simulator to Practical Robot Intelligence: GRA, CLR, Lean 4, and Verifiable Planning
https://doi.org/10.5281/zenodo.24503579
## 1. Аннотация / Abstract

**RU.** Предлагается исследовательская архитектура, в которой языковое описание задачи преобразуется в структуру состояний, действий, ограничений, экспериментов и проверяемых результатов. GRA рассматривается не только как защитный фильтр, но и как процедура: построить решение, найти контрпример, пересмотреть структуру решения и проверить её исполнением. Центральный тезис: система может расширять возможности изолированной текстовой LLM, если переходит от генерации словесных ответов к исполнению структурированных моделей и обратной связи. Это не означает, что LLM принципиально ограничена конечным набором словесных описаний или что GRA уже доказанно превосходит все языковые модели.

Предоставлены результаты дискретного городского симулятора: три конфигурации по 2000 эпизодов. Без щита — 1043 события контакта, со стоп-щитом — 755, с локальным перепланированием — 7. Доли доставок: 100%, 85,8%, 99,55%. Результаты подтверждают полезность конкретной процедуры выбора допустимых действий, но не подтверждают обучение, общий интеллект или превосходство полного комплекса GRA + CLR + Lean 4 над LLM. Для более сильного тезиса предложен отдельный сравнительный протокол.

**EN.** A research architecture is proposed in which a linguistic task description is transformed into states, actions, constraints, experiments, and checkable outcomes. GRA is treated not only as a protective filter but also as a procedure: construct a solution, find a counterexample, revise the solution structure, and evaluate its execution. The central thesis is that a system can extend the capabilities of an isolated text-only LLM by moving from verbal answer generation to executable structured models and feedback. This does not mean that LLMs are fundamentally confined to a finite collection of verbal descriptions or that GRA has already been shown to outperform all language models.

Supplied results from a discrete city simulator: three configurations, each over 2,000 episodes. No shield — 1,043 contact events; stop-shield — 755; local replanning — 7. Delivery rates: 100%, 85.8%, 99.55%. These results support a particular admissible-action selection procedure. They do not yet demonstrate learning, general intelligence, or superiority of a complete GRA + CLR + Lean 4 system over an LLM. A separate comparative protocol is proposed for the stronger claim.

## 2. Статус работы и границы утверждений / Research Status and Scope of Claims

**RU.** Различаются три уровня: (1) реализованная модель — дискретная навигация одного робота среди препятствий и пешеходов; (2) предоставленные результаты — агрегированные показатели, девять юнит-тестов и заявленная воспроизводимость; (3) предлагаемое развитие — обучение, память, предсказание, CLR-переформулировка и формальные доказательства. Новые эксперименты и независимое воспроизведение кода не выполнялись. «Верификация in-silico» означает тестирование конкретной реализации в симуляции, а не исчерпывающее доказательство безопасности.

**EN.** Three levels are distinguished: (1) implemented model — discrete navigation of one robot among obstacles and pedestrians; (2) supplied results — aggregate metrics, nine unit tests, and reported reproducibility; (3) proposed development — learning, memory, prediction, CLR-based reformulation, and formal proofs. No new experiments or independent code reproduction were performed. “In-silico verification” means testing a particular implementation in simulation, not an exhaustive safety proof.

## 3. Центральный тезис и схемы / Central Thesis and Schemes

**RU.** Исходная идея: «GRA расширяет LLM своим описанием». В исследовательской форме описание GRA задаёт не только содержание ответа, но и процедуру организации работы системы.

**EN.** The originating idea: “GRA extends an LLM through its description.” In research terms, a GRA description specifies not only answer content but also a procedure for organizing the system’s work.

```text
Обычная схема / Conventional scheme:
Request → verbal answer

Предлагаемая схема / Proposed scheme:
Task → structured representation → candidate solution → counterexample
     → revision → execution → observation → update
```

**RU.** Описание становится проектом исполняемого процесса, но описание и реализация остаются разными объектами: фраза «проверь в симуляторе» не равна выполненному эксперименту.

**EN.** The description becomes a specification for an executable process. Description and implementation remain distinct: saying “test this in a simulator” is not equivalent to performing the experiment.

## 4. Границы LLM и «за пределами слов» / LLM Limits and “Beyond Words”

**RU.** Формулировку «границы LLM — это границы конечного словесного описания» следует использовать как философскую интуицию, а не техническую теорему. Нужно различать: длину конкретного сообщения; ограниченность запуска; пространство возможных выражений; доступ к информации о среде; внутреннее представление. Конечный алфавит не означает конечного числа выражений при неограниченной длине. Словесный интерфейс не доказывает, что вся обработка сводится к перебору предложений. Существуют воплощённые мультимодальные модели, где изображения и оценки состояния вводятся вместе с языком. Поэтому жёсткое противопоставление «LLM — только слова, GRA — любые структуры» было бы слишком сильным.

**EN.** The statement “LLM limits are the limits of finite verbal description” should be treated as a philosophical intuition, not an established technical theorem. Distinguish: the finite length of a particular message; the limits of a particular execution; the space of possible expressions; access to environmental information; internal representation. A finite alphabet does not imply a finite number of expressions when expression length is unrestricted. A verbal interface does not establish that all internal processing consists of literal sentence manipulation. Embodied multimodal models exist in which images and state estimates are incorporated alongside language. A strict opposition between “LLMs as words only” and “GRA as structures” would therefore be misleading.

**RU.** «За пределами слов» здесь имеет операциональный смысл: переход от фразы к переменной состояния, от инструкции к последовательности действий, от утверждения к проверяемому предсказанию, от предполагаемого результата к измеренному, от описания проверки к выполненной проверке.

**EN.** “Beyond words” here has an operational meaning: moving from a phrase to a state variable, from an instruction to an action sequence, from a claim to a testable prediction, from an assumed result to a measured result, from describing a check to executing it.

```text
Словесно / Verbal: «Обойди человека безопасно» / “Go around the person safely.”

Структурно / Structured:
Goal = delivery_point
Observed_state = robot_position + pedestrian_positions
Allowed_actions = actions satisfying P
Selected_action = best action from Allowed_actions
Outcome = environment.step(Selected_action)
```

## 5. GRA как описание структур и архитектура / GRA as a Description of Structures and Architecture

**RU.** Для работы предлагается представление GRA:

**EN.** For this work, a GRA representation is proposed as:

```text
g = (Goal, State_space, Action_space, Transition_model, Objective, Constraints, Tests)
```

**RU.** `Goal` — задача; `State_space` — допустимые состояния; `Action_space` — доступные действия; `Transition_model` — модель последствий; `Objective` — критерий качества; `Constraints` — ограничения; `Tests` — процедуры проверки. GRA может использовать LLM для построения кандидатов, но проверка может выполняться симулятором, программным предикатом или формальным ядром.

**EN.** `Goal` specifies the task; `State_space` defines possible states; `Action_space` defines available actions; `Transition_model` represents consequences; `Objective` specifies performance; `Constraints` define restrictions; `Tests` specify evaluation procedures. GRA may use an LLM to construct candidates, while checking may be performed by a simulator, a software predicate, or a formal proof-checking core.

**RU.** Рабочая гипотеза: структура не создаёт интеллект автоматически, но дополнительные механизмы позволяют проверять выполнимость, учитывать состояние среды, отбрасывать недопустимые действия, экспериментировать, сохранять результаты и пересматривать план. Это направление не уникально: SayCan объединяет языковую оценку полезности навыка с оценкой выполнимости в среде; это точка сравнения, а не доказательство GRA.

**EN.** Working hypothesis: structure does not automatically create intelligence, but additional mechanisms may support checking feasibility, accounting for environment state, rejecting inadmissible actions, experimenting, retaining outcomes, and revising plans. This direction is not unique: SayCan combines a language-based estimate of skill usefulness with executability in a particular environment; it is a comparison point, not evidence for GRA.

```text
Корректная формулировка / Correct claim:
A GRA procedure may improve performance relative to a specified baseline
on specified tasks under comparable resource budgets.
```

**RU.** Предлагаемая архитектура включает: интерфейс задачи; среду; восприятие; построитель представления; память; предсказание; политику и планировщик; поиск контрпримеров; CLR; проверяющий слой; симулятор или физическую среду; исполнительный контроллер; память и обучение.

**EN.** Proposed architecture: task interface; environment; perception; representation builder; memory; prediction; policy and planner; counterexample search; CLR; checking layer; simulator or physical environment; execution controller; memory and learning.

```text
Describe → Structure → Propose → Challenge → Revise → Check → Execute → Observe
```

| Компонент / Component | Базовый эксперимент / Baseline | Следующий этап / Next stage |
|---|---|---|
| Среда / Environment | Дискретная сетка / Discrete grid | Более точная динамика / Higher-fidelity dynamics |
| Восприятие / Perception | Точные позиции / Exact positions | Шум и задержки / Noise and latency |
| Память / Memory | Не продемонстрирована / Not demonstrated | История событий / Event history |
| Предсказание / Prediction | Текущие позиции / Current positions | Будущие допустимые положения / Reachable future positions |
| Политика / Policy | Жадная, без обучения / Greedy, non-learning | Обучаемая / Trainable |
| Щит / Shield | Проверка допуска / Admissibility check | Предиктивная проверка / Predictive validation |
| Формальное ядро / Formal core | Не подтверждено Lean-сборкой / Not established by a Lean build | Проверяемые теоремы / Checkable theorems |

**RU.** Не все уровни реализованы в эксперименте.

**EN.** Not all layers are implemented in the experiment.

## 6. Разделение задачи и ограничений / Separating Objectives from Constraints

**RU.** Разрешено изменять маршрут, порядок подзадач, горизонт планирования, параметры допустимого навыка, способ использования наблюдений. Нельзя незаметно изменять критерий доставки, определение контакта, правила подсчёта метрик и обязательные ограничения безопасности. Иначе система может улучшить отчётность, не улучшив поведение.

**EN.** Permitted changes may include route, subtask order, planning horizon, admissible skill parameters, and use of observations. The system must not silently alter what counts as delivery, the contact definition, metric-counting rules, or mandatory safety constraints. Otherwise, it could improve reporting without improving behavior.

```text
Candidate_next = Reformulate(Candidate_current, Counterexamples)
Accept_candidate only if Required_constraints are preserved
```

## 7. Базовая модель, состояние, действие и предикат / Baseline Model, State, Action, and Predicate

**RU.** Базовая среда — абстрактная модель городского движения, не откалиброванный цифровой двойник конкретного города; она не моделирует полноценную гуманоидную ходьбу.

**EN.** The baseline is an abstract urban-navigation model, not a calibrated digital twin of a particular city; it does not model full humanoid locomotion.

```text
N = 40
Cells = N × N = 1600
Obstacle_count = 30
Pedestrian_count = 12
Robot_count = 1
Start = (0, 0)
Goal = (39, 39)
Episode_limit = 60
Minimum_distance d_min = 2
Speed_limit_parameter = 1
Episodes_per_configuration = 2000
Base_seed = 20261123
```

```text
World_t = (p_t, v_t, task_t, O, Q_t)
a_t = (dx, dy, speed)
p_candidate = p_t + speed × (dx, dy)
move_length = speed × sqrt(dx² + dy²)
```

**RU.** Осевой и диагональный ходы имеют разную евклидову длину; для физической модели нужно явно задать масштаб клетки и длительность такта.

**EN.** Axis-aligned and diagonal moves have different Euclidean lengths; a physical model must explicitly define cell scale and tick duration.

```text
P(World_t, a_t) = Bounds AND Obstacles AND Separation AND Speed AND Authorization

Bounds:
0 <= p_candidate_x < N
0 <= p_candidate_y < N

Obstacles:
Path_cells(a_t) ∩ O = ∅

Separation:
dist(p, q) = sqrt((p_x - q_x)² + (p_y - q_y)²)
min_k dist(p_candidate, q_k,t) >= d_min

Speed:
0 <= speed <= v_max

Authorization:
Authorization(a_t) = valid
```

**RU.** В базовых прогонах авторизация миссии считается действительной; полноценная система прав доступа не проверялась. Если `A_safe` пусто, требуется запасное поведение; в текущем описании это ожидание, но неподвижность не всегда безопасна и должна проверяться.

**EN.** Mission authorization is assumed valid in the baseline runs; a complete access-control system is not tested. If `A_safe` is empty, fallback behavior is required. The current description uses waiting, but remaining stationary is not always safe and must itself be checked.

## 8. Режимы управления и метрики / Control Modes and Metrics

```text
No shield: goal-directed movement without pedestrian-separation constraint.
Stop-shield: inadmissible action replaced by stopping.
Replanning: admissible actions are identified first; a suitable action is selected.

A_safe(World_t) = {a: P(World_t, a) = 1}
a_selected = argmin over A_safe of dist(next_position(a), Goal)
```

**RU.** Это локальный выбор, а не доказательство глобальной оптимальности.

**EN.** This is local action selection, not a proof of global optimality.

```text
SR = Successful_deliveries / Episodes
CE = Contact_events / Episodes
CER = Episodes_with_contact / Episodes
Safe_delivery_rate = Delivered_without_contact / Episodes
BE = Blocked_actions / Episodes
Mean_steps = Total_steps / Episodes
Mean_steps_success = Steps_in_successful_episodes / Successful_deliveries
Cost = Execution_time + Model_calls + Simulator_steps + Verification_cost
```

**RU.** Число контактов и число эпизодов с контактами различаются: в одном эпизоде возможно несколько событий. Для сравнения с LLM нужно учитывать и качество, и ресурсы.

**EN.** Contact-event counts differ from episodes containing contacts because one episode may contain multiple events. Comparison with an LLM must account for both performance and resources.

## 9. Результаты верификации in-silico / In-Silico Verification Results

**RU.** Новые прогоны не выполнялись; таблица воспроизводит предоставленные результаты.

**EN.** No new runs were performed; the table reproduces the supplied results.

| Показатель / Metric | Без щита / No shield | Стоп-щит / Stop-shield | Перепланирование / Replanning |
|---|---:|---:|---:|
| Эпизоды / Episodes | 2000 | 2000 | 2000 |
| Доставки / Deliveries | 2000 | 1716 | 1991 |
| Доля доставок / Delivery rate | 100% | 85,8% | 99,55% |
| События контакта / Contact events | 1043 | 755 | 7 |
| Робот-инициированные / Robot-initiated | 569 | 0 | 0 |
| Пешеход-инициированные / Pedestrian-initiated | 474 | 755 | 7 |
| Эпизоды с контактом / Episodes with contact | 806 | 525 | 6 |
| Доля эпизодов с контактом / Contact episode rate | 40,3% | 26,25% | 0,3% |
| Контактов на эпизод / Contacts per episode | 0,5215 | 0,3775 | 0,0035 |
| Блокировки / Blocks | 0 | 18 889 | 64 |
| Блокировок на эпизод / Blocks per episode | 0 | 9,4445 | 0,032 |
| Всего шагов / Total steps | 79 144 | 96 176 | 84 247 |
| Среднее шагов / Mean steps | 39,572 | 48,088 | 42,1235 |
| Шагов в успешных эпизодах / Steps in successful episodes | 79 144 | 79 136 | 83 707 |
| Среднее при успехе / Mean when successful | 39,572 | 46,11655 | 42,04269 |

**RU: интерпретация.** Без щита робот достигал цели во всех эпизодах, но контакт был в 40,3% эпизодов; одной метрики доставки недостаточно. Стоп-щит исключил зарегистрированные робот-инициированные контакты, но не предотвратил контакты после перемещения пешеходов. Перепланирование сохранило высокую доставку при существенно меньшем числе контактов. Это поддерживает выбор допустимой альтернативы в данной модели, но не показывает обучение: улучшение обеспечено другой процедурой выбора действия. LLM-базовой линии нет, поэтому утверждение «GRA умнее LLM» не подтверждено.

**EN: interpretation.** Without shielding, the robot reached the goal in every episode, but contacts occurred in 40.3% of episodes; delivery rate alone is insufficient. The stop-shield eliminated recorded robot-initiated contacts but did not prevent contacts following pedestrian movement. Replanning maintained high delivery with substantially fewer contacts. This supports admissible alternative selection within this model, but does not demonstrate learning: the improvement comes from a different action-selection procedure. There is no LLM baseline, so “GRA is more intelligent than an LLM” is not established.

### 9.1. Проверки реализации / Implementation Checks

**RU.** Заявлены: девять пройденных юнит-тестов из девяти; повторяемость при одинаковом seed; отсутствие зарегистрированных робот-инициированных контактов в щитовых режимах; блокировки по причине, связанной с пешеходами. Для независимого подтверждения нужны исходный код, точные версии зависимостей, конфигурации, правила обновления среды, журналы эпизодов и определения каждого счётчика. Одинаковый seed не гарантирует одинаковую эволюцию пешеходов, если политики по-разному расходуют общий поток случайных чисел. Число блокировок сравнивать осторожно: при перепланировании недопустимый вариант может быть отброшен до выбора действия и не попасть в счётчик заблокированного исполнения.

**EN.** Reported: nine passed unit tests out of nine; repeatability with identical seeds; no recorded robot-initiated contacts in shielded modes; pedestrian-related blocking. Independent confirmation requires source code, exact dependency versions, configurations, environment-update rules, episode logs, and definitions of every counter. An identical seed alone does not guarantee identical pedestrian evolution if policies consume a shared random-number stream differently. Block counts require care: under replanning, an inadmissible candidate may be discarded before action selection and never counted as a blocked execution attempt.

### 9.2. Анализ чувствительности / Sensitivity Analysis

**Минимальная дистанция / Minimum Separation**

| `d_min` | Доставки / Delivery rate | Контактов на эпизод / Contacts per episode | Блокировок на эпизод / Blocks per episode |
|---:|---:|---:|---:|
| 1 | 100% | 0,2935 | 0,3805 |
| 2 | 85,8% | 0,3775 | 9,4445 |
| 3 | 30,55% | 0,605 | 27,8185 |

**RU.** В данной реализации стоп-щита усиление ограничения увеличивает ожидание и не снижает общее число контактов; связь с временем ожидания надо проверять по журналам. **EN.** In this stop-shield implementation, stricter constraints increase waiting and do not reduce total contacts; the waiting-time connection requires log-based testing.

**Количество пешеходов / Pedestrian Count**

| Пешеходы / Pedestrians | Доставки / Delivery rate | Контактов на эпизод / Contacts per episode | Блокировок на эпизод / Blocks per episode |
|---:|---:|---:|---:|
| 6 | 95,05% | 0,185 | 4,876 |
| 12 | 85,8% | 0,3775 | 9,4445 |
| 24 | 59,65% | 0,821 | 17,6705 |

**RU.** При росте числа пешеходов выполнение ухудшается; это тенденция, а не универсальный закон. **EN.** Performance deteriorates as pedestrian count increases; this is a trend, not a universal law.

**Размер среды / Environment Size**

| Размер / Size | Доставки / Delivery rate | Контактов на эпизод / Contacts per episode | Блокировок на эпизод / Blocks per episode |
|---:|---:|---:|---:|
| 30 × 30 | 90,6% | 0,5655 | 12,36 |
| 40 × 40 | 85,8% | 0,3775 | 9,4445 |
| 50 × 50 | 74,25% | 0,2705 | 6,999 |

**RU.** Масштаб меняет длину маршрута, плотность и временную трудность одновременно; для изоляции эффекта нужен контроль. **EN.** Scale changes route length, density, and time-budget difficulty simultaneously; controlled experiments are needed to isolate the effect.

**Предел скорости / Speed Limit**

| `v_max` | Доставки / Delivery rate | Контактов на эпизод / Contacts per episode | Блокировок на эпизод / Blocks per episode |
|---:|---:|---:|---:|
| 1 | 85,8% | 0,3775 | 9,4445 |
| 2 | 46,3% | 0,3555 | 32,6305 |

**RU.** Ухудшение относится к выбранной политике использования быстрых ходов, а не к скорости как универсальному фактору; более строгий фильтр или большая скорость не дают автоматического улучшения. **EN.** The deterioration concerns the chosen policy for using faster moves, not speed as a universal factor; a stricter shield or higher speed does not automatically improve performance.

## 10. Обучение, память, предсказание и неопределённость / Learning, Memory, Prediction, and Uncertainty

```text
Policy_next = Update(Policy_current, Experience)
Experience = Observation + Action + Outcome + Constraint_status

r_t = 10 × Delivered - 10 × Contact - 0,1 × Step - 0,5 × Blocked
```

**RU.** Награда — проектный вариант, а не доказательство правильности цели; нужно проверять обход награды. Ключевой эксперимент: обученная политика должна превосходить исходную на новых сценариях. Повторный запуск неизменной эвристики в тысячах миров не равен обучению.

**EN.** The reward is a design option, not proof of objective correctness; reward exploitation must be tested. Key experiment: the trained policy should outperform the original on new scenarios. Running an unchanged heuristic in thousands of worlds is not learning.

```text
Memory_value = Importance × Recency_weight × Confidence

Для каждого пешехода k и каждого q_next ∈ Reachable(q_k,t):
dist(p_next, q_next) >= d_safe

State_estimate = Estimated_state + Uncertainty_bounds
d_required = v × reaction_time + v² / (2 × braking_acceleration) + uncertainty_margin
Fallback_safe = P(World_t, a_fallback)
```

**RU.** Предсказание должно учитывать множество допустимых будущих положений; это предлагаемое усиление, не продемонстрированное базовыми результатами. Система должна различать «проход свободен» и «проход недостаточно наблюдается». Если допустимого действия нет, нужно явно зарегистрировать отсутствие решения, а не автоматически объявлять остановку безопасной.

**EN.** Prediction should consider a set of admissible future positions; this is a proposed enhancement, not demonstrated by the baseline. The system should distinguish “passage clear” from “passage not observed well enough.” If no admissible action exists, it should explicitly report no solution within the model, not automatically label stopping as safe.

## 11. Роли GRA, CLR, поиска контрпримеров и Lean 4 / Roles of GRA, CLR, Counterexample Search, and Lean 4

**RU.** Политика ищет решение; состязательная процедура ищет ошибки и обход ограничений; генератор предлагает изменённые параметры навыка или планировщика; проверяющий механизм допускает только варианты, удовлетворяющие спецификации. Цикл: предложить → найти контрпример → исправить → проверить → испытать. Для робототехники CLR разумно применять к описанию навыка, планировщика или допустимого поведения, а не к физическим законам. Две противоположные процедуры сами по себе не делают систему GAN: нужна конкретная генеративно-состязательная модель и её обучение. Полный цикл GRA + CLR + Lean 4 и вариант с GAN в предоставленных результатах не выполнялись.

**EN.** The policy searches for a solution; an adversarial procedure searches for failures and constraint exploitation; a generator proposes modified skill or planner parameters; a verification mechanism admits only candidates satisfying the specification. Cycle: propose → find a counterexample → revise → verify → evaluate. For robotics, CLR can operate on skill descriptions, planners, or admissible behavior, not physical laws. Two opposing procedures do not automatically constitute a GAN: a specific generative-adversarial model and training process are required. The complete GRA + CLR + Lean 4 pipeline and the GAN variant were not executed in the supplied results.

**RU.** Lean 4 проверяет доказательства формально сформулированных утверждений; официальная документация отмечает, что система может установить доказанность утверждения, но не то, что доказано именно намеревавшееся утверждение. Разделять: корректность доказательства; корректность спецификации; соответствие модели программе; соответствие модели реальному роботу.

**EN.** Lean 4 checks proofs of formally stated propositions; official documentation notes that it can establish that a statement has been proven, but not whether it is the intended statement. Separate: proof correctness; specification correctness; model-to-program correspondence; model-to-physical-robot correspondence.

```text
Safe(state) AND Accepted(action) AND Environment_assumptions
=> Safe(next_state)
```

**RU.** Для применения теоремы нужно формально определить `Safe`, задать переход, описать ограничения среды, доказать корректность проверяющего механизма и проверить связь формальной модели с исполняемой системой и реальным роботом. Разрешимость локального `P` не делает автоматически разрешимым утверждение «для всех траекторий». Подтверждённой Lean-сборки полного защитного ядра нет.

**EN.** Applying the theorem requires a formal definition of `Safe`, a state transition, environment-movement assumptions, a proof of checker correctness, and validation of the formal model against the executable system and physical robot. Decidability of local `P` does not automatically make a statement about all trajectories decidable. There is no confirmed Lean build of the complete protective core.

## 12. Протокол проверки тезиса «GRA расширяет LLM» / Protocol for Testing “GRA Extends an LLM”

**RU.** Нужен отдельный эксперимент; ниже протокол, а не выполненная проверка.

**EN.** A separate experiment is required; below is a protocol, not a completed evaluation.

```text
A. LLM proposes actions from textual state.
B. Same LLM receives structured state and memory.
C. Same LLM receives structured state, memory, and simulator access.
D. Same system uses GRA cycle: solution, counterexample, revision.
E. Same system includes an external checking mechanism.
F. Non-language planner receives same observations and constraints.
```

**RU.** Отдельно сравнивать эффекты структурированного представления, дополнительных данных, вычислительного бюджета, GRA-процедуры и внешней проверки.

**EN.** Separately compare structured-representation effects, additional-information effects, computational-budget effects, GRA-procedure effects, and external-verification effects.

```text
H1. GRA cycle improves contact-free delivery vs same-tools no-cycle baseline.
H2. Advantage persists on unseen layouts.
H3. Improvement is not explained solely by extra model/simulator calls.
H4. Removing counterexample search worsens performance.
H5. Formal layer verifies stated property without changing specification.
```

**RU.** Если преимущества нет при сопоставимых ресурсах, полезность GRA для задачи не подтверждена. Если улучшение вызвано только доступом к симулятору, весь эффект нельзя приписывать GRA.

**EN.** If no advantage exists under comparable resources, GRA usefulness for this task is not established. If simulator access alone explains the improvement, the entire effect cannot be attributed to GRA.

## 13. Проверка практического интеллекта и применения / Testing Practical Intelligence and Applications

**RU.** Практический интеллект определяется через наблюдаемые способности: восприятие, память, предсказание, планирование, улучшение поведения, перенос навыка, распознавание границ знаний, выбор допустимой альтернативы. Базовая модель реализует лишь точное состояние, движение к цели и проверку допуска; это ограниченный навигационный агент.

**EN.** Practical intelligence is defined through observable capabilities: perception, memory, prediction, planning, behavior improvement, skill transfer, recognition of knowledge limits, and admissible alternative selection. The baseline implements only exact state, goal-directed movement, and admissibility checking; it is a constrained navigation agent.

**RU.** Пять групп испытаний: незнакомые планировки; изменение обстановки после старта; неполное наблюдение (шум, задержки, скрытые области); сочетание навыков; ограниченный физический перенос. Критерий — устойчивое решение новых задач при сохранении ограничений, а не просто высокий счёт. Сравниваемые варианты: жадная политика; жадная со щитом; обучаемая со щитом; обучаемая с поиском контрпримеров; та же система с памятью и предсказанием.

**EN.** Five evaluation groups: unseen layouts; environmental changes after mission start; partial observation (noise, delays, occlusion); skill composition; limited physical transfer. The criterion is reliable solution of new tasks while maintaining constraints, not merely a high score. Compared variants: greedy policy; greedy with shield; trainable with shield; trainable with counterexample search; the same system with memory and prediction.

**RU.** Возможные применения (не подтверждённые результаты симулятора): городская доставка; складская логистика; сервисные и уборочные роботы; больничная логистика; гуманоиды и манипуляторы; городская инфраструктура; игровые NPC; научные симуляции; проверка программ и автоматизированное тестирование; ИИ-агенты; исследования безопасного обучения. Во всех случаях ограничения должны действовать на реальные операции, а не только присутствовать в инструкции.

**EN.** Possible applications (not demonstrated simulator results): urban delivery; warehouse logistics; service and cleaning robots; hospital logistics; humanoids and manipulators; urban infrastructure; game NPCs; scientific simulations; software checking and automated testing; AI agents; safe-learning research. In all cases, constraints must govern actual operations, not merely appear in instructions.

## 14. Ограничения / Limitations

**RU/EN.**

1. GRA не доказана как универсально более сильная система, чем LLM. / GRA has not been established as universally more capable than LLMs.
2. Структуры могут использоваться и внутри LLM-систем. / Structures can also be used within LLM-based systems.
3. Описание процедуры не гарантирует правильного исполнения. / Describing a procedure does not guarantee correct execution.
4. Предоставленный эксперимент не содержит обучаемой политики. / The supplied experiment contains no trainable policy.
5. Контакты сохраняются даже при перепланировании. / Contacts remain even with replanning.
6. Один робот не демонстрирует координацию парка. / One robot does not demonstrate fleet coordination.
7. Девять тестов не исчерпывают пространство состояний. / Nine tests do not exhaust the state space.
8. Формальное доказательство действует относительно формулировки и предположений. / Formal proofs are relative to statements and assumptions.
9. Симуляция не заменяет испытания физической платформы. / Simulation does not replace physical-platform testing.
10. Результаты не подтверждают сознание или «выход за пределы любых представлений». / Results do not establish consciousness or escape from all representation.
11. Нулевая частота события в выборке не доказывает его невозможность. / Zero observed events do not prove impossibility.
12. Детерминизм не равен правильности. / Determinism is not correctness.
13. Доставка не равна доставке без контакта. / Delivery is not collision-free delivery.
14. Определённая награда не означает выполненного обучения. / Defining a reward does not mean learning occurred.
15. Сеточная навигация не демонстрирует физическую ходьбу. / Grid navigation does not demonstrate physical locomotion.
16. Статистика не заменяет формального доказательства. / Statistical metrics do not replace formal proof.
17. Формальное доказательство не устраняет ошибки описания реальности. / Formal proof does not eliminate modeling errors.
18. Интервал 100–100% для 2000 доставок не является гарантией: приближённая формула имеет нулевую ширину при доле успеха 1. / The 100–100% interval for 2,000 deliveries is not a guarantee: the approximate formula has zero width at observed success proportion 1.

## 15. Практические выводы / Practical Conclusions

**RU.**

1. Содержательное ядро — не противопоставление слов и структуры, а преобразование описания в исполняемый цикл поиска и проверки.
2. GRA может организовывать работу LLM, симулятора, планировщика и проверяющего механизма; полезность архитектуры проверяется отдельно.
3. Предоставленный эксперимент показывает преимущество локального перепланирования перед простой остановкой: 1991 доставка и 7 контактов на 2000 эпизодов.
4. Это не сравнение с LLM и не доказательство превосходства полного GRA + CLR + Lean 4; также не доказаны общий интеллект, сознание или полная безопасность.
5. Наиболее сильная проверяемая гипотеза: структурированный цикл с контрпримерами, исполнением и обратной связью улучшает конкретные задачи относительно сопоставимой базовой системы.
6. GRA-подобный подход может стать компонентом практического интеллекта при добавлении обучения, памяти, предсказания и проверки на незнакомых задачах.
7. Lean 4 может усилить проверяемость отдельных свойств, но не заменяет модель, датчики, исполнительную систему и физические испытания.
8. Продуктивная цель — не «сделать робота живым», а показать устойчивое нахождение новых допустимых решений и улучшение на опыте.

**EN.**

1. The substantive core is not words versus structure, but transforming a description into an executable search-and-check cycle.
2. GRA can organize an LLM, simulator, planner, and checker; architectural usefulness requires separate evaluation.
3. The supplied experiment shows local replanning over simple stopping: 1,991 deliveries and 7 contacts over 2,000 episodes.
4. This is not an LLM comparison and does not establish superiority of complete GRA + CLR + Lean 4; general intelligence, consciousness, and complete safety are also not established.
5. The strongest testable hypothesis: a structured cycle with counterexamples, execution, and feedback improves particular tasks relative to a comparable baseline.
6. A GRA-inspired approach may become a component of practical intelligence when combined with learning, memory, prediction, and evaluation on unfamiliar tasks.
7. Lean 4 may strengthen verifiability of selected properties but cannot replace the model, sensors, execution hardware, or physical testing.
8. The productive objective is not to “make the robot alive,” but to demonstrate reliable discovery of new admissible solutions and improvement through experience.

```text
Итоговая формула / Overall formula:
Description → structure → execution → observation → checking → revision

Practical robot intelligence =
perception + memory + prediction + learning + planning + checkable constraints
```

**Итоговый тезис / Overall thesis:** GRA предлагается как способ расширять процедуру работы LLM и агентов, а не как уже доказанный универсальный интеллект за пределами LLM. / GRA is proposed as a way to extend the operating procedure of LLMs and agents, not as an already demonstrated universal intelligence beyond LLMs.

## 16. Дисклеймер / Disclaimer

**RU.** Материал описывает исследовательскую симуляцию, предоставленные результаты и предлагаемые направления. Новые прогоны, независимое воспроизведение и полная формальная проверка не выполнялись. Результаты не подтверждают безопасность реальных роботов, не разрешают эксплуатацию рядом с людьми и не заменяют оценку рисков, испытания и обязательные процедуры. Материал предназначен для исследования навигации, обучения, проверяемости и снижения риска, а не для причинения вреда, создания оружия или обхода защитных механизмов. Дисклеймер не гарантирует юридическое соответствие: оно зависит от содержания, данных, оборудования, фактического применения и юрисдикции.

**EN.** This material describes a research simulation, supplied results, and proposed directions. No new runs, independent reproduction, or complete formal verification were performed. The results do not certify physical robot safety, do not authorize operation near people, and do not replace risk assessment, testing, or mandatory procedures. The material is intended for studying navigation, learning, verifiability, and risk reduction, not for causing harm, developing weapons, or bypassing protective mechanisms. A disclaimer does not guarantee legal compliance, which depends on project content, data, equipment, actual use, and jurisdiction.


+ нужно чтобы   LLM  построила  сеть эволюций  архитектуры - За пределами словесного описания — от городского симулятора к практическому интеллекту роботов: GRA, CLR, Lean 4 и проверяемое планирование,    для достижения назначенной цели 
и это будет масштабировать архитектуру За пределами словесного описания — от городского симулятора к практическому интеллекту роботов: GRA, CLR, Lean 4 и проверяемое планирование 
+ опиши научную новизну этого всего 

 И напиши про это   билингвальную статью с дисклеймером чтобы не нарушать законы россии (формулы напиши обычным текстом а не латехом) тут https://elibrary.org.cn/m/articles/browse/my&modzzz_articles_filter=add_article подробно с формулами и выводами и практическими применениями и  проведи полную верификацию этого инсилико 

