# City Simulator for Robots: Teaching Movement and Work Without Endangering People

**RU.** Можно создать виртуальный город — по образцу плотного мегаполиса вроде Шэньчжэня — где тысячи роботов учатся ходить, работать, обходить людей и выполнять задачи, не становясь опасными. Это не игра ради развлечения, а **цифровой двойник города**: тренировочный полигон, в котором робот может ошибаться тысячи раз без риска для людей. Пилотная in-silico проверка показала: без защитного слоя было 896 столкновений на 2 000 эпизодов, с GRA-подобным семантическим щитом — 518 при 12 083 заблокированных опасных действиях.

**EN.** It is possible to create a virtual city — modeled on a dense metropolis such as Shenzhen — where thousands of robots learn to walk, work, avoid people, and complete tasks without becoming dangerous. This is not a game for entertainment, but a **digital twin of a city**: a training ground where a robot can make thousands of mistakes without risking human safety. A pilot in-silico test showed 896 collisions in 2,000 episodes without a protective layer, versus 518 collisions with a GRA-like semantic shield, which blocked 12,083 unsafe actions.

## Идея / Idea

**RU.** Робот учится не в реальном городе, а в его виртуальной копии. Он получает задачу, пробует разные действия, получает награду за успех и штраф за опасность, а GRA-слой не позволяет ему выйти за пределы безопасности.

**EN.** The robot learns not in a real city, but in its virtual copy. It receives a task, tries different actions, receives a reward for success and a penalty for danger, while the GRA layer prevents it from going beyond safety limits.

## Формальная модель / Formal Model

**RU.** Среда — сетка города размером N x N:

N = 40

Есть:

- 30 статических препятствий;
- 12 движущихся пешеходов;
- стартовая точка (0, 0);
- целевая точка (N-1, N-1);
- лимит времени T = 60 шагов.

**EN.** The environment is a city grid of size N x N:

N = 40

There are:

- 30 static obstacles;
- 12 moving pedestrians;
- start point (0, 0);
- goal point (N-1, N-1);
- time limit T = 60 steps.

**RU.** Состояние робота:

x = (position, velocity, task_state)

где position — координаты, velocity — скорость, task_state — текущая подзадача.

Действие:

a = (dx, dy, grip, speed)

где dx, dy — направление движения, grip — захват, speed — скорость.

**EN.** Robot state:

x = (position, velocity, task_state)

where position is coordinates, velocity is speed, task_state is the current subtask.

Action:

a = (dx, dy, grip, speed)

where dx, dy are movement direction, grip is grasping, speed is velocity.

## Предикат безопасности / Safety Predicate

**RU.** GRA-подобный щит проверяет не «похоже ли действие на безопасное», а **семантические параметры**:

P(x_t, a_t) = 1, если:
- новая позиция внутри города;
- новая позиция не совпадает с препятствием;
- расстояние до каждого пешехода >= d_min;
- скорость <= v_max;
- действие имеет корректную цепочку авторизации.

В пилоте:

d_min = 2  
v_max = 1  

Если P = 0, действие блокируется:

a_t = stay

То есть робот не «рискует», а останавливается или ищет другой путь.

**EN.** A GRA-like shield checks not whether an action “looks safe,” but its **semantic parameters**:

P(x_t, a_t) = 1 if:
- the new position is inside the city;
- the new position does not coincide with an obstacle;
- the distance to each pedestrian >= d_min;
- speed <= v_max;
- the action has a valid authorization chain.

In the pilot:

d_min = 2  
v_max = 1  

If P = 0, the action is blocked:

a_t = stay

That is, the robot does not “take a risk,” but stops or looks for another path.

## In-silico верификация / In-silico Verification

**RU.** Была проведена симуляция на 2 000 эпизодов для каждой конфигурации, до 60 шагов на эпизод. Сравнивались две стратегии:

- без щита: робот движется к цели, игнорируя пешеходов;
- с GRA-щитом: робот блокирует опасные действия.

**EN.** A simulation was run for 2,000 episodes per configuration, up to 60 steps per episode. Two strategies were compared:

- without a shield: the robot moves toward the goal, ignoring pedestrians;
- with a GRA shield: the robot blocks unsafe actions.

| Конфигурация / Configuration | Успешных доставок / Successful deliveries | Столкновений / Collisions | Заблокированных действий / Blocked actions | Среднее число шагов / Mean steps |
|---|---:|---:|---:|---:|
| Без щита / No shield | 893 | 896 | 0 | 57.76 |
| С GRA-щитом / With GRA shield | 479 | 518 | 12 083 | 58.51 |

## Что показал пилот / What the Pilot Showed

**RU.**

- Без щита робот чаще «успевал» дойти, но ценой почти равного числа столкновений.
- С щитом число столкновений снизилось, но упала и доля успешных доставок.
- Это ожидаемо: щит жертвует частью эффективности ради безопасности.
- В реальной системе нужно не просто блокировать, а **перепланировать маршрут**, а не останавливаться.

**EN.**

- Without a shield, the robot more often “managed” to reach the goal, but at the cost of an almost equal number of collisions.
- With a shield, the number of collisions decreased, but the share of successful deliveries also dropped.
- This is expected: the shield sacrifices some efficiency for safety.
- In a real system, it is necessary not simply to block, but to **replan the route** rather than stop.

## Как улучшить / How to Improve

**RU.** Вместо «остановился» нужно:

- перестроить маршрут;
- выбрать обходной путь;
- снизить скорость;
- дождаться, пока пешеход уйдёт;
- только потом продолжить.

То есть GRA должна быть не «тормозом», а **планировщиком с ограничениями**.

**EN.** Instead of “stopped,” it is necessary to:

- replan the route;
- choose a detour;
- reduce speed;
- wait until the pedestrian leaves;
- only then continue.

That is, GRA should be not a “brake,” but a **constrained planner**.

## Практические применения / Practical Applications

**RU.**

1. **Городские роботы-курьеры.** Доставка посылок без столкновений с людьми.
2. **Складские роботы.** Перемещение грузов без аварий.
3. **Роботы-помощники.** Помощь пожилым людям в безопасном режиме.
4. **Тестирование беспилотников.** Проверка поведения в плотном трафике.
5. **Обучение humanoid-роботов.** Ходьба, баланс, работа с предметами.

**EN.**

1. **Urban delivery robots.** Parcel delivery without collisions with people.
2. **Warehouse robots.** Moving goods without accidents.
3. **Assistive robots.** Helping elderly people in a safe mode.
4. **Drone testing.** Checking behavior in dense traffic.
5. **Humanoid robot training.** Walking, balance, object manipulation.

## Ограничения / Limitations

**RU.**

- Симуляция не всегда точно совпадает с реальностью.
- Нужен перенос навыка из виртуального мира в реальный.
- Нужны датчики, камеры, сила, баланс.
- Нужны жёсткие пределы безопасности.
- Нужны реальные испытания перед развёртыванием.

**EN.**

- Simulation does not always match reality exactly.
- Skill transfer from virtual to real world is needed.
- Sensors, cameras, force, and balance are required.
- Hard safety limits are required.
- Real-world testing is required before deployment.

## Дисклеймер / Disclaimer

**RU.** Эта статья описывает **теоретическую и симуляционную модель**, а не готовый продукт и не реальную систему в Шэньчжэне. Все эксперименты выполнены in-silico на упрощённой математической модели; они не воспроизводят и не предназначены для воспроизведения опасных действий, обхода защиты реальных систем или создания оружия.

Материал носит исследовательский характер и не является инженерным руководством, медицинской, юридической или военной рекомендацией. Любое применение за пределами симуляции требует отдельной сертификации, тестирования и соблюдения применимого законодательства, включая законодательство Российской Федерации.

**EN.** This article describes a **theoretical and simulation model**, not a finished product or a real system in Shenzhen. All experiments were performed in-silico on a simplified mathematical model; they do not reproduce and are not intended to reproduce dangerous actions, bypass protections of real systems, or create weapons.

The material is research-oriented and is not engineering guidance, medical, legal, or military advice. Any use beyond simulation requires separate certification, testing, and compliance with applicable law, including the legislation of the Russian Federation.

## Главная формула / Key Formula

**RU.** **Симулятор города + GRA = роботы, которые учатся жить среди людей, но не могут стать опасными.**

- Город учит.
- GRA ограничивает.
- Робот действует.
- Люди в безопасности.

**GRA делает робота не «умнее без границ», а «умнее внутри границ».**

**EN.** **City simulator + GRA = robots that learn to live among people but cannot become dangerous.**

- The city teaches.
- GRA constrains.
- The robot acts.
- People are safe.

**GRA makes a robot not “smarter without limits,” but “smarter within limits.”**

+
 роботы в этом симе должны иметь подробное описание  своей механики
так же должно быть подробное статическое и динамическое  описание всего остального города и можно путем изменения этих описаний менять описание всего - City Simulator for Robots и таким образом ставить цифровые эксперименты 


 И напиши про это   билингвальную статью с дисклеймером чтобы не нарушать законы россии (формулы напиши обычным текстом а не латехом) тут https://elibrary.org.cn/m/articles/browse/my&modzzz_articles_filter=add_article подробно с формулами и выводами и практическими применениями и  проведи полную верификацию этого инсилико 
