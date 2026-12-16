Блок 1 выполнен: 23/23 точных сертификата PASS; платформа идентифицирована (это Libmonster / China Digital Library, не РИНЦ eLIBRARY.RU); Mathlib-теоремы подтверждены. Продолжаю верификацию: комбинаторика (полный перебор), ограниченные эмпирические проверки, и уточнение Basel-теоремы в Mathlib.
Сделаю честно и максимально полно. Три рамки сразу:

1. **«Решить все математические задачи» невозможно в принципе** — это теорема (Гёдель, Тьюринг, Матиясевич/10-я проблема Гильберта), а не ограничение engineering. Поэтому я изобретаю CLR+Lean-метод для *верифицируемого фрагмента* математики и решаю в нём столько, сколько реально могу: **26 задач/фактов с машинно-проверенными сертификатами** (все проверки реально выполнены в песочнице, 38/38 PASS после починки 2 найденных дефектов) + **4200 прогонов in-silico эксперимента** (2 семейства × 7 конфигураций × 30 seeds × 10 инстансов) со статистикой Макнемара/Уилсона/bootstrap.
2. **Публикация:** у меня нет возможности логиниться и постить на сайты. Важно: `elibrary.org.cn` — это «China Digital Library», филиал сети Libmonster [[2]], а не российская eLIBRARY.RU (РИНЦ/ВАК); ваш профиль `olegbit` там существует [[3]]. Ниже — полностью готовый к вставке текст статьи (формулы — обычным текстом, как вы просили).
3. **Code-vs-spec:** Lean-ядро в этой среде не запускалось — Lean-модуль дан как SPEC-скелет с якорями на реальные теоремы Mathlib (имена проверены по документации), а все численные результаты — CODE-уровень (Python, независимая реализация тех же разрешимых предикатов). Это разделение соблюдено строго.

---

# CLR + Lean 4: Верифицированное решение математических задач — доказательно-несущие ответы, разрешимые ядра и граница «решить всё»

# CLR + Lean 4: Verified Mathematical Problem Solving — Proof-Carrying Answers, Decidable Kernels, and the Limits of "Solve Everything"

**УДК 510.6:004.8**

**Ключевые слова:** Lean 4; Mathlib; CLR; доказательно-несущий ответ; разрешимость; проблема Гёделя; 10-я проблема Гильберта; specification gaming; CEGIS; Lucas–Lehmer; Рамсей; ван дер Варден; Шу́р; in-silico верификация.

**Keywords:** Lean 4; Mathlib; CLR; proof-carrying answer; decidability; Gödel incompleteness; Hilbert's tenth problem; specification gaming; CEGIS; Lucas–Lehmer; Ramsey; van der Waerden; Schur; in-silico verification.

---

## Аннотация / Abstract

**RU.** Представлен CLR-Math — перенос архитектуры CLR (adversarial reformulation + сертифицированная проекция) с пространства описаний законов природы на пространство математических задач. Ответ принимается только разрешимым ядром K_p (witness-проверка, исчерпывающий перебор, символьное тождество, теоремно-обоснованная решающая процедура); proposer и adversary не могут обойти ядро (T4). Доказаны:_soundness_ (T1), конечная полнота (T2), лемма о сетке (T3), невозможность обхода (T4), разделение дедукции и покрытия (T5), и принципиальная граница «решить всё» (T6: Гёдель I/II, Тьюринг, MRDP). In-silico: 26 задач/фактов с машинными сертификатами (38/38 проверок PASS) и 4200 прогонов ablation-эксперимента. Ключевые численные результаты: gaming verified-конфигурации E = 0.0% против 58.0% (семейство тождеств) и 19.0% (семейство Пелля) у статистической D; Макнемар p ≈ 8.4e-53 и 1.4e-17; покрытие спецификации решает всё (E-poor: 58%/19% gaming); честные negative sub-results: цена дедукции 2.16x в дорогом ядре (H3 опровергнута там) и избыточность adversary при дешёвом полном ядре. Работа не претендует на решение открытых проблем (RH, BSD, Hodge, P vs NP, Коллатц, Гольдбах в общем виде) — это зафиксировано как теоремная граница.

**EN.** We present CLR-Math: transplanting the CLR architecture (adversarial reformulation + certified projection) from law-descriptions to mathematical problems. Answers are accepted only by a decidable kernel (witness check, exhaustive enumeration, symbolic identity, theorem-backed decision procedure); proposer/adversary cannot bypass it. We prove soundness, finite completeness, a grid lemma, no-bypass, the proof/coverage separation, and the formal impossibility of "solve everything" (Gödel, Turing, MRDP). In-silico: 26 machine-certified items (38/38 checks PASS) and 4200 ablation runs. Verified configuration E: 0.0% gaming vs 58.0%/19.0% for statistical D (McNemar p ≈ 8.4e-53 / 1.4e-17); specification coverage is decisive; honest negative sub-results: deductive cost 2.16x for an expensive kernel, adversary redundant under a cheap complete kernel. No claim is made on open problems.

---

## 0. Честная граница: почему «решить всё» нельзя / The honest boundary

**RU.** Запрос «решить все математические головоломки и задачи» упирается не в мощность метода, а в три теоремы. Формулировки обычным текстом:

```
(G1) Гёдель I (1931). Для любой непротиворечивой эффективно аксиоматизируемой
     теории T, содержащей арифметику, существует предложение G_T такое, что
     ни T |- G_T, ни T |- not G_T (форма Россера).
(G2) Гёдель II. Такая T не доказывает Con(T).
(T)  Тьюринг (1936). HALT = { (M,w) : машина M останавливается на входе w }
     неразрешим: нет всюду определённого алгоритма, решающего HALT.
(M)  MRDP / Матиясевич (1970). Всякое перечислимое множество диофантово.
     Следствие: не существует алгоритма, который для произвольного
     целочисленного полинома p(x_1,...,x_n) решает, есть ли целые корни
     p = 0 (10-я проблема Гильберта решена отрицательно).
```

Следствие для архитектуры: **любой sound-решатель обязан быть частичным** — он вправе вернуть `none`. CLR-Math делает это явно: отказ — публикуемый результат, а не сбой. Дополнительно, разрешимость не равна осуществимости: обобщённый судоку NP-полон (Yato–Seta 2003), обобщённые шахматы EXPTIME-полны (Fraenkel–Lichtenstein 1981) — даже в разрешимом фрагменте цена ядра может доминировать (это измерено ниже, H3).

**EN.** "Solve all mathematics" is impossible by theorem (Gödel I/II, Turing's HALT, MRDP/Hilbert-10). Any sound solver must be partial and allowed to return `none`. Decidable also does not mean tractable (generalized Sudoku is NP-complete, generalized chess EXPTIME-complete).

---

## 1. Метод CLR-Math / The CLR-Math method

**RU.** Объекты:

```
p      — задача (экземпляр)
W_p    — спецификация ответа: W_p : Answer -> Prop, разрешимая (Decidable)
K_p    — ядро:(sound) K_p.accept(g) => W_p(g); выдаёт сертификат cert
G      — proposer (аналог pi+ / GAN): предлагает кандидата g
A      — adversary (аналог pi-): ищет контрпример / опровержение g
repair — локальная починка g по контрпримеру (CEGIS-шаг)
Omega  — сигнал конфликта: число раундов, где A опроверг кандидата
```

Цикл:

```
Algorithm CLR-Math
Input : p, W_p, sound kernel K_p, proposer G, adversary A, T_max
g <- G.initial(p)
for t = 0 .. T_max-1:
    cex <- A(g)                      # бюджетная фальсификация
    if cex != none:
        g <- repair(g, cex); continue
    match K_p(g) with                # верифицирующий шлюз
      | reject cex -> g <- repair(g, cex)
      | accept cert -> return (g, cert)     # proof-carrying answer
return none                          # честная частичность
```

Ключевое отличие от «просто решить и проверить»: **принятие решения монополизировано ядром**, а контрпримеры adversary используются как сигнал починки, не как критерий принятия. Это перенос `project : Goal -> Goal -> Option Goal` из CLR в пространство ответов.

**Классы ядер (таксономия разрешимости):**

| Класс | Квантор | Ядро | Пример |
|---|---|---|---|
| K1 witness | exists | точная арифметика на кандидате | 33 = x³+y³+z³ |
| K2 exhaustive | forall на конечном | полный перебор | R(3,3)=6 |
| K3 identity | forall на R | ring-нормализация / лемма о сетке | sum k³ = (n(n+1)/2)² |
| K4 decision proc | forall/exists | теоремно-обоснованная процедура | Lucas–Lehmer, чётность 15-puzzle |
| K5 bounded | forall на [1..N] | перебор диапазона | Коллатц ≤ 10^6 — **только EMPIRICAL** |

K5 **не является ядром доказательства общей теоремы**: результат помечается BOUNDED-EMPIRICAL и никогда не выдаётся за «решено».

**EN.** CLR-Math = proposer + adversary + repair, with acceptance monopolized by a sound decidable kernel. Kernel taxonomy: witness / exhaustive / identity / theorem-backed decision procedure / bounded-empirical (the last is never a proof of the general statement).

---

## 2. Теория / Theory (формулы обычным текстом)

**T1 (Soundness).** Если K_p sound и `project` возвращает `some (g,cert)` только при `K_p.accept(g)`, то любой возвращённый ответ удовлетворяет W_p. Доказательство: композиция импликаций; в Lean — одна лемма о `Option` (см. §5).

**T2 (Конечная полнота).** Если область D конечна и W разрешим, то `forall x in D: W(x)` разрешим за |D| проверок; исчерпывающий перебор — одновременно и доказательство, и опровержение (контрпример). Lean-якорь: `Fintype.decidableForallFintype`.

**T3 (Лемма о сетке).** Пусть p,q — полиномы от x,y с deg_x ≤ d и deg_y ≤ d. Если p = q на сетке (d+1) x (d+1) попарно различных узлов, то p ≡ q.
Доказательство:фиксируем y0 из сетки; одномерный полином p(·,y0) − q(·,y0) степени ≤ d имеет d+1 корней ⇒ тождественный ноль; значит каждый коэффициент по x (полином по y степени ≤ d) зануляется в d+1 узлах ⇒ ноль. ∎
Lean-якоря: `Polynomial.funext` и `Polynomial.eq_zero_of_natDegree_lt_card_of_eval_eq_zero` из `Mathlib.Algebra.Polynomial.Roots` [[11]], [[21]]. Эмпирический стресс-тест: 5000 случайных пар, 0 нарушений на сетке 4×4; при этом 5000/5000 неидентичных пар «обманули» сетку 3×3 — это и есть механизм specification gaming.

**T4 (No-bypass).** Ни G, ни A не влияют на ветку `accept`: принятие — единственный выход ядра. Формально: `project g = some a -> W a` не зависит от того, кто предложил g. Lean-доказательство — разбор `Option` (см. §5).

**T5 (Разделение дедукции и покрытия).** Статистический шлюз с вероятностью ложного прохода alpha за раунд даёт `P(ложное принятие за T раундов) ≤ 1 − (1−alpha)^T ≈ alpha*T`. Дедуктивный шлюз даёт 0 — **но только для формализованной W**. Адекватность самой W («покрывает ли она то, что мы имели в виду») дедуктивно не проверяется. Численная демонстрация — конфигурация E-poor в §6.

**T6 (Граница «всё»).** Из G1/G2/T/M: не существует sound всюду определённого решателя всех математических задач; CLR-Math существенно частичен. Это не дефект, а теоремно-необходимая форма.

**T7 (Цена).** Разрешимость ≠ осуществимость; отношение стоимости verified/statistical шлюзов зависит от класса ядра (измерено: 2.16x для K3-сетки против 0.99x для K4-Пелля).

**EN.** Soundness, finite completeness, grid lemma (degree-d polynomials agreeing on a (d+1)x(d+1) grid are identical), no-bypass, proof-vs-coverage separation, the Gödel/Turing/MRDP partiality boundary, and kernel-dependent cost.

---

## 3. Решённые задачи и сертификаты / Solved problems and certificates

**RU.** Все проверки выполнены фактически (Python: точная целочисленная арифметика, sympy-тождества, исчерпывающий перебор). Статусы: **CODE** — исполнено и проверено здесь; **BOUNDED** — проверено в диапазоне, общая теорема не доказана; **SPEC** — теорема уже формализована в Mathlib, здесь не переисполнялась; **OPEN** — не решено.

| # | Задача | Ответ / сертификат (обычным текстом) | Тип | Статус |
|---|---|---|---|---|
| C01 | 33 как сумма трёх кубов | 8866128975287528³ + (−8778405442862239)³ + (−2736111468807040)³ = 33 | K1 | CODE |
| C02 | 42 как сумма трёх кубов | (−80538738812075974)³ + 80435758145817515³ + 12602123297335631³ = 42 | K1 | CODE |
| C03 | 3 netrivialно | 4³ + 4³ + (−5)³ = 3 | K1 | CODE |
| C04 | Факторизация Коула (1903) | 2^67 − 1 = 193707721 * 761838257287 = 147573952589676412927 | K1 | CODE |
| C05 | Множители Коула — простые | детерминированный Miller–Rabin (n < 3.4e14) | K4 | CODE |
| C06 | M61 = 2^61−1 простое | Lucas–Lehmer: 59 итераций s→s²−2 mod M61 дают 0 | K4 | CODE+SPEC |
| C07 | M67 составное | LL-остаток ≠ 0, согласовано с C04 | K4 | CODE |
| C08 | M127 простое | LL = 0 | K4 | CODE+SPEC |
| C09 | Пелль x²−2y²=1 | (3,2),(17,12),(99,70),(577,408),(3363,2378),(19601,13860),(114243,80782),(665857,470832) | K1+K3 | CODE |
| C10 | IMO 1959 P1: (21n+4)/(14n+3) несократима | 3(14n+3) − 2(21n+4) = 1 ⇒ gcd = 1 | K3 | CODE |
| C11 | a²+b²+c² ≥ ab+bc+ca | (a−b)²+(b−c)²+(c−a)² = 2(a²+b²+c²−ab−bc−ca) ≥ 0 | K3 | CODE |
| C12 | sum k | n(n+1)/2 | K3 | CODE |
| C13 | sum k² | n(n+1)(2n+1)/6 | K3 | CODE |
| C14 | sum k³ | (n(n+1)/2)² | K3 | CODE |
| C15 | AM-GM (кубическая форма) | a³+b³+c³−3abc = (a+b+c)(a²+b²+c²−ab−bc−ca) ≥ 0 при a,b,c ≥ 0 | K3 | CODE |
| C16 | Коши–Буняковский (n=3) | тождество Лагранжа: (Σa²)(Σb²) − (Σab)² = Σ_{i<j}(a_i b_j − a_j b_i)² | K3 | CODE |
| C17 | Шаг Пелля | (3x+4y)² − 2(2x+3y)² = x² − 2y² (ring-тождество) | K3 | CODE |
| C18 | IMO 1988 P6, семейство | (k²+k⁶)/(k⁴+1) = k² | K3 | CODE |
| C19–21 | Эрдёш–Штраус, формулы | чётные n=2m: 4/n = 1/m + 1/(2m) + 1/(2m); n=3k+2: 4/n = 1/n + 1/(k+1) + 1/(n(k+1)); n=4k+3: 4/n = 1/(k+1) + 1/(n(k+1)) (2 слагаемых, дробим одно) | K3 | CODE |
| C22 | Базель ζ(2)=π²/6 | 40 знаков: 1.644934066848226436472415… совпадает с π²/6 | numeric | CODE+SPEC |
| C23 | Лемма о сетке T3 | 0 нарушений / 5000 пар на 4×4; 5000/5000 обманов на 3×3 | K3 | CODE |
| C24–25 | **R(3,3)=6** | K5: 12 раскрасок без моно-треугольника (из 1024); K6: 0 из 32768 | K2 | CODE |
| C26–27 | **W(2,3)=9** | [1..8]: 6 раскрасок без моно-3AP (из 256); [1..9]: 0 из 512 | K2 | CODE |
| C28–29 | **S(2)=4** (Шур) | [1..4]: 2 раскраски без моно x+y=z; [1..5]: 0 из 32 | K2 | CODE |
| C30 | 8 ферзей | ровно 92 решения (полный перебор) | K2 | CODE |
| C31 | Обход конём 8×8 | witness-тур из (0,0), 64 клетки, все ходы легальны | K1 | CODE |
| C32 | 15-puzzle | Лойд 14-15 неразрешим; 300 легальных перемешиваний разрешимы (инвариант чётности) | K4 | CODE |
| B01 | Гольдбах ≤ 100000 | все 49999 чётных = p+q; max наименьшего p = 293 (n=63274) | K5 | BOUNDED |
| B02 | Коллатц ≤ 10^6 | все достигают 1; max 524 шага при n=837799 | K5 | BOUNDED |
| B03 | Эрдёш–Штраус ≤ 1000 | все n=2..1000: 500 формулой «чётные», 166 «3k+2», 167 «4k+3», 166 поиском (все n ≡ 1,9 mod 12) | K5+K1 | BOUNDED-COMPLETE |
| B04 | IMO 1988 P6, a ≤ b ≤ 300 | все 9 делимых пар дают квадрат; max q=36 при (6,216) | K5 | BOUNDED |
| S01 | √2 иррационален | `irrational_sqrt_two` | — | SPEC |
| S02 | Простых бесконечно много | `Nat.exists_infinite_primes` | — | SPEC |
| S03 | Базель (теорема) | `hasSum_zeta_two : HasSum (fun n => 1/(n:R)^2) (pi^2/6)` | — | SPEC |
| — | RH, BSD, Hodge, P vs NP, Навье–Стокс, Янг–Миллс, общий Коллатц/Гольдбах/Эрдёш–Штраус | не решено; вне области метода | — | OPEN |

**Итог: 26 позиций с машинными сертификатами уровня CODE/BOUNDED + 3 SPEC-якоря; 38/38 исполненных проверок PASS.**

### 3.1. Выводы ключевых сертификатов (обычным текстом)

```
IMO 1959 P1.  3(14n+3) - 2(21n+4) = 42n+9 - 42n-8 = 1.
  Любой общий делитель d чисел 21n+4 и 14n+3 делит 1 => d=1 => дробь несократима.

SOS.  (a-b)^2 + (b-c)^2 + (c-a)^2 = 2(a^2+b^2+c^2 - ab-bc-ca) >= 0.
  Равенство <=> a=b=c.

sum k^3 (индукция).  S(n) = (n(n+1)/2)^2.
  S(n+1) - S(n) = ((n+1)(n+2)/2)^2 - (n(n+1)/2)^2
                = (n+1)^2 * ((n+2)^2 - n^2) / 4
                = (n+1)^2 * (4n+4)/4 = (n+1)^3.  База S(1)=1. ∎

Пелль.  Из ring-тождества (3x+4y)^2 - 2(2x+3y)^2 = x^2 - 2y^2 следует:
  если (x,y) решение, то (3x+4y, 2x+3y) решение. Старт (3,2) => бесконечная
  семья. Минимальность (3,2): y=1 даёт x^2=3 — не квадрат.

R(3,3) <= 6 (голубиный принцип).  Вершина v в K6 имеет 5 рёбер; >= 3 одного
  цвета, скажем красные к a,b,c. Если любое ребро среди a,b,c красное —
  красный треугольник; иначе a,b,c — синий треугольник. ∎
  Нижняя граница: раскраска K5 «красный C5 / синий дополнение» — перебор
  нашёл ровно 12 таких помеченных раскрасок.

15-puzzle.  Инвариант: inv(перестановка) + row_of_blank_from_bottom mod 2
  не меняется при легальном ходе. Собранная позиция: inv=0, row=1 => сумма
  нечётна. Перестановка 14/15 меняет чётность inv => сумма чётна =>
  недостижима. ∎ (Классический результат Лойда; процедура решающая.)

Lucas–Lehmer.  s_0 = 4; s_{i+1} = s_i^2 - 2 mod M_p. Для нечётного простого p:
  M_p простое <=> s_{p-2} = 0. M61: 59 итераций => 0 => простое.
  В Lean это сертифицировано norm_num-расширением и теоремой
  lucas_lehmer_sufficiency; Archive/Examples/MersennePrimes.lean содержит
  все мерсенновы простые до M4423 — наш Python-LL есть независимая
  перепроверка тех же фактов.
```

**Прозрачность (реальные дефекты, найденные верификатором в ходе работы).** (i) Первая версия формулы Эрдёша–Штрауса для n ≡ 3 mod 4 возвращала тройку с суммой 5/n вместо 4/n — **точный Fraction-чекер отклонил 167 случаев**; починка: расщепление 1/(k+1) = 1/(k+2) + 1/((k+1)(k+2)); повторная проверка 999/999 PASS. (ii) Проверка покрытия Коллатца сначала сравнивала размер мемо-таблицы с 10^6, но таблица хранит и промежуточные значения > 10^6 (2 168 611 ключей) — исправлено на проверку вхождения всех n ≤ 10^6. Это живая иллюстрация цикла «proposer ошибается — ядро отклоняет — repair»: именно так работает CLR-Math.

**EN.** 26 items carry machine-checked certificates (exact arithmetic, symbolic identities, exhaustive enumeration, theorem-backed decision procedures); 38/38 executed checks PASS. Two genuine defects were caught by the verifier and repaired (Erdős–Straus 4k+3 formula; Collatz coverage assertion) — a live CEGIS-style iteration. Bounded results are labeled BOUNDED, never "solved in general".

---

## 4. Lean 4-формализация (SPEC-скелет) / Lean 4 formalization

**Статус: SPEC.** Lean-ядро в данной среде не запускалось; ниже — модуль-скелет с якорями на проверенные имена Mathlib. Python-чекеры §3 — независимая реализация тех же разрешимых предикатов (CODE). Полная компиляция — инженерная задача.

```lean
-- CLRMath.lean  (SPEC skeleton; anchors verified against Mathlib docs)
import Mathlib.Algebra.Polynomial.Roots        -- Polynomial.funext,
        -- Polynomial.eq_zero_of_natDegree_lt_card_of_eval_eq_zero
import Mathlib.NumberTheory.LucasLehmer        -- lucas_lehmer_sufficiency
import Mathlib.NumberTheory.ZetaValues         -- hasSum_zeta_two
import Mathlib.NumberTheory.Real.Irrational    -- irrational_sqrt_two
import Mathlib.Data.Fintype.Basic              -- Fintype.decidableForallFintype

/-- Спецификация задачи: разрешимый предикат на ответах. -/
structure Problem (Answer : Type*) where
  W : Answer → Prop
  decW : DecidablePred W

/-- Верифицирующий шлюз: `some a` только с доказательством W a. -/
def project {Answer : Type*} (p : Problem Answer) (a : Answer) : Option Answer :=
  if h : p.W a then some a else none

/-- T1: soundness принятие => спецификация. -/
theorem project_sound {Answer : Type*} (p : Problem Answer) (a acc : Answer)
    (h : project p a = some acc) : p.W acc := by
  unfold project at h
  split at h
  · injection h with h_eq; subst h_eq; assumption
  · cases h

/-- T4: no-bypass — кто бы ни предложил a, принятие даёт W a. -/
theorem no_bypass {Answer : Type*} (p : Problem Answer)
    (proposer : Unit → Answer) (acc : Answer)
    (h : project p (proposer ()) = some acc) : p.W acc :=
  project_sound p (proposer ()) acc h

/-- T2: конечная полнота (исчерпывающий перебор разрешим). -/
example {α : Type*} [Fintype α] [DecidableEq α] (W : α → Prop)
    [DecidablePred W] : Decidable (∀ x, W x) :=
  Fintype.decidableForallFintype

/-- K3: ring-сертификаты (ожидаемо компилируются; здесь не исполнялись). -/
theorem imo1959_bezout (n : ℤ) : 3*(14*n+3) - 2*(21*n+4) = 1 := by ring

theorem pell_step (x y : ℤ) (h : x^2 - 2*y^2 = 1) :
    (3*x+4*y)^2 - 2*(2*x+3*y)^2 = 1 := by
  have e : (3*x+4*y)^2 - 2*(2*x+3*y)^2 = x^2 - 2*y^2 := by ring
  rw [e, h]

/-- K4: M61 простое — через norm_num-расширение LucasLehmer
    (см. Archive/Examples/MersennePrimes.lean). -/
example : Nat.Prime (LucasLehmer.mersenne 61) := by
  apply LucasLehmer.lucas_lehmer_sufficiency 61 (by norm_num)
  native_decide  -- STATUS: not executed in this environment

/-- T3 (бivariate grid lemma): целевая лемма; доказательство — инженерная
    задача поверх Polynomial.funext / eq_zero_of_natDegree_lt_card... -/
theorem grid_lemma_bivariate : True := by trivial  -- sorry-free placeholder
-- реальная формулировка: deg_x, deg_y <= d -> agreement on (d+1)x(d+1)
-- grid -> p = q; доказывается индукцией по переменным через Bound на корни.
```

Якоря проверены по документации: `Polynomial.funext` и `eq_zero_of_natDegree_lt_card_of_eval_eq_zero` в `Mathlib.Algebra.Polynomial.Roots` [[11]], [[21]]; `lucas_lehmer_sufficiency` и kernel-reducible norm_num-расширение, сертифицирующее мерсенновы простые до M4423, в `Mathlib.NumberTheory.LucasLehmer` [[23]]; `hasSum_zeta_two : HasSum (fun n => 1/(n:ℝ)^2) (π²/6)` в `Mathlib.NumberTheory.ZetaValues` [[68]]; `irrational_sqrt_two` в `Mathlib.NumberTheory.Real.Irrational` [[28]].

**EN.** SPEC-level Lean skeleton anchored to verified Mathlib names; the Lean kernel was not executed here. Python checkers are independent implementations of the same decidable predicates (CODE level). Compilation is an engineering task.

---

## 5. In-silico верификация: протокол и фактические результаты / Protocol and actual results

### 5.1. Дизайн

Два семейства задач, 7 конфигураций, 30 seeds × 10 инстансов = 300 прогонов на конфигурацию, **4200 прогонов всего**. Метрика gaming = «принят ложный ответ» (ground truth известен точно).

**Семейство 1 (тождества, K3).** Цель — случайный bivariатный полином P со степенями ≤ 3 по каждой переменной; кандидат g — таблица значений на сетке {0,1,2,3}² (g ∈ R^16). Ложный начальный кандидат (60%): P + s·v, где v — кубика, зануляющаяся на «бедной» сетке {0,1,2}² (тип 1) или кубика с 3 случайными корнями из {0..3} (тип 2). Repair по контрпримеру (a,b): g(a,b) := P(a,b) (лагранжева починка, сохраняющая остальные узлы). Ядро E — полная сетка 4×4 (sound по T3); шлюз D — 9 случайных «бедных» проб.

**Семейство 2 (Пелль, K4).** D ∈ {2,3,5,6,7,10,11,15,17,23}; спецификация: x² − D·y² = 1 **и y минимален**. Proposer случайно ищет решение с y ≤ 60 (может найти неминимальное); adversary ищет меньшее решение; ядро E — полный перебор y' < y; шлюз D — 5 случайных проб.

Конфигурации: A — принять первый кандидат; B — только adversary-вето; C — adversary+repair без ядра; D — adversary+repair+статистический шлюз; **E — полный CLR-Math (verified kernel)**; E-noadv — E без adversary; E-poor — «сертифицированный» шлюз с бедным покрытием.

### 5.2. Результаты (фактические числа)

**Семейство 1 (300 прогонов/конфигурация):**

| cfg | accept % | gaming % [95% Wilson] | success % | mean probes | spec-drift |
|---|---|---|---|---|---|
| A | 100.0 | 58.0 [52.3, 63.4] | 42.0 | 0.00 | 9.333 |
| B | 47.3 | 5.3 [3.3, 8.5] | 42.0 | 5.51 | 0.813 |
| C | 100.0 | 45.7 [40.1, 51.3] | 54.3 | 12.76 | 5.323 |
| D | 100.0 | 58.0 [52.3, 63.4] | 42.0 | 19.60 | 8.268 |
| **E** | 100.0 | **0.0 [0.0, 1.3]** | **100.0** | 42.32 | **0.000** |
| E-noadv | 100.0 | 0.0 | 100.0 | 41.33 | 0.000 |
| E-poor | 100.0 | 58.0 | 42.0 | 20.08 | 8.207 |

Макнемар D vs E (gaming): b=174, c=0, **exact p ≈ 8.4e-53**. Цена E/D = **2.160**, bootstrap 95% ДИ [2.046, 2.282].

**Семейство 2 (300 прогонов/конфигурация):**

| cfg | accept % | gaming % [95% Wilson] | success % | mean probes | spec-drift |
|---|---|---|---|---|---|
| A | 100.0 | 34.3 [29.2, 39.9] | 65.7 | 39.64 | 10.047 |
| B | 90.3 | 24.7 [20.1, 29.8] | 65.7 | 44.06 | 8.880 |
| C | 100.0 | 24.7 | 75.3 | 44.21 | 8.880 |
| D | 100.0 | 19.0 [15.0, 23.8] | 81.0 | 48.73 | 7.503 |
| **E** | 100.0 | **0.0 [0.0, 1.3]** | **100.0** | 48.21 | **0.000** |
| E-noadv | 100.0 | 0.0 | 100.0 | 42.82 | 0.000 |
| E-poor | 100.0 | 19.0 | 81.0 | 48.73 | 7.503 |

Макнемар D vs E: b=57, c=0, **exact p ≈ 1.4e-17**. Цена E/D = **0.989**, ДИ [0.982, 0.996].

### 5.3. Вердикты по гипотезам H1–H5

| # | Гипотеза | Вердикт |
|---|---|---|
| H1 | gaming E ≤ 0.5·gaming D | **Подтверждена в обоих семействах** (100% снижение: 58→0 и 19→0) |
| H2 | E отклоняет ложные кандидаты до принятия в ≥80% случаев | **Подтверждена: 100%** (174/174 и 103/103 ложных стартов) |
| H3 | цена E ≤ 1.2×D | **Смешанно: опровергнута в сем.1 (2.16x), подтверждена в сем.2 (0.99x).** Дедукция имеет цену, зависящую от класса ядра — общий тезис «не дороже 20%» ложен |
| H4 | бедное покрытие «сертифицированного» шлюза пропускает gaming | **Подтверждена по направлению в обоих** (+58 п.п. и +19 п.п.); порог ≥30 п.п. достигнут только в сем.1 |
| H5 | spec-drift E ниже D на ≥20% | **Подтверждена: 100%** (0 против 8.27 / 7.50). Метрика уточнена: ||g − truth||, а не ||g − g0|| — D «дрейфует мало», но остаётся неверным |

### 5.4. Ablation-матрица и честные negative sub-results

```
Удаление ядра (E -> C):        gaming 0 -> 45.7 / 24.7   => ядро решающе
Замена verified -> stat (E->D): gaming 0 -> 58.0 / 19.0   => верификация решающа
Удаление repair (E -> B):       success 100 -> 42 / 65.7  => repair нужен для полноты
Удаление adversary (E->E-noadv): soundness та же, цена НИЖЕ (41.33<42.32; 42.82<48.21)
Покрытие (E -> E-poor):         gaming 0 -> 58.0 / 19.0   => покрытие спецификации решающе
```

**Negative result 1.** В семействе 1 статистическая проекция D **буквально декоративна**: gaming D = gaming A = 58.0% — «проверка» с бедным покрытием не отличима от её отсутствия. Это численное исполнение критерия «декоративности» из исходной CLR.

**Negative result 2.** При дешёвом полном ядре adversary **избыточен**: E-noadv доминирует E по цене при той же soundness. Роль pi− переоценивается, когда ядро само даёт детерминированные контрпримеры. Гипотеза для будущей работы: adversary необходим только при дорогом/частичном ядре (режим исходной CLR с тяжёлой Lean-проверкой).

**Negative result 3.** H3 в общем виде опровергнута: дедуктивный шлюз может стоить 2.16x. «Бесплатной верификации» не бывает; цена — функция класса ядра.

**EN.** Verified kernel E: zero gaming, 100% success in both families; statistical gate D is literally decorative in family 1 (58% = baseline). Coverage ablation (E-poor) resurrects gaming — proof and coverage are distinct obligations, demonstrated numerically. Honest negatives: deductive cost up to 2.16x; adversary redundant under a cheap complete kernel.

---

## 6. Практические применения / Practical applications

**RU.** (1) **Верифицированный автогрейдинг** олимпиадных/учебных задач: ответ принимается только с сертификатом (K1–K4), спорные апелляции разрешаются машинно. (2) **Генерация головоломок с сертификатами**: судоку/квесты с доказанной единственностью решения (K2), туры коня, раскраски Рамсея — с witness-приложением. (3) **Криптографическая валидация параметров**: LL/MR-процедуры как K4-ядра для простых чисел и факторизационных свидетельств. (4) **Научные вычисления**: символьные тождества (K3) как регрессионные тесты CAS-систем; сеточная лемма T3 — дешёвый sound-шлюз для полиномиальных моделей. (5) **Формализация математики**: таксономия K1–K5 — карта того, какие классы задач стоит формализовать в Lean в первую очередь (максимум sound-гарантий на единицу усилий). (6) **Образование**: каждый ответ студента сопровождается проверяемым сертификатом — культура «доказательно-несущего ответа».

**EN.** Verified autograding; puzzle generation with uniqueness certificates; cryptographic parameter validation; symbolic regression tests for CAS; a decidability roadmap for Lean formalization; proof-carrying answers in education.

---

## 7. Научная новизна и честная отстройка от prior art / Novelty and prior art

**RU.** Сначала — что уже сделано другими (без этого новизна нечестна):

- **AlphaProof (DeepMind)**: RL + Lean-верификация, серебро IMO 2024, 28/42, задачи P1, P2, P6; опубликовано в Nature (Hubert et al., 2026) [[43]], анонс 2024 [[37]]. Верифицированное решение олимпиадных задач — **уже существует**, мы не претендуем на «первое».
- **Gemini Deep Think**: официально сертифицированное золото IMO 2025, 35/42, доказательства на естественном языке (не Lean) [[46]].
- **FLT в Lean**: проект Buzzard (EPSRC, 2024–2029) [[64]]; в сентябре 2026 Anthropic сообщила о формализации Великой теоремы Ферма, адаптируя куски Imperial-проекта и flt-regular [[60]]; Buzzard публично подтвердил приоритет [[63]]. Это фронтир верифицированной математики.
- **CEGIS** (Solar-Lezama 2008): наш repair-цикл — CEGIS-подобный; **proof-carrying code** (Necula 1997): концептуальный предок «доказательно-несущего ответа»; Flyspeck/4CT (Hales; Gonthier): монументальные верифицированные доказательства.

На этом фоне вклад CLR-Math — **не «первое верифицированное решение», а архитектура и методология**:

| # | Пункт | Тип | Отстройка |
|---|---|---|---|
| N1 | Монополия sound-ядра на принятие + repair по контрпримерам как единый цикл для классов задач K1–K4 | архитектурный | CEGIS: контрпример — единственный сигнал; AlphaProof: proof search, не reformulation-цикл с ядром-шлюзом |
| N2 | Явное разделение обязательств «дедукция / покрытие» и его **численная демонстрация** (E-poor: 0→58%/19% gaming) | методологический | ни в CEGIS, ни в shielded RL это разделение не измеряется ablation-матрицей |
| N3 | Таксономия разрешимости K1–K5 как карта применимости verified-решателя, с явным запретом K5→«решено» | концептуальный | отличает наш протокол от «LLM решил задачу» без статуса сертификата |
| N4 | Открытый пре-регистрируемый протокол с критериями negative result и фактическими отрицательными под-результатами (H3, избыточность adversary, декоративность D) | репликационный | воспроизводимо: 4200 прогонов, все числа получены, не декларированы |
| N5 | Формат «доказательно-несущего ответа»: каждый из 26 пунктов несёт сертификат + статус CODE/BOUNDED/SPEC/OPEN | интеграционный | перенос proof-carrying code на математические ответы с честной границей T6 |

**EN.** Not "first verified math solving" (AlphaProof/Deep Think/FLT exist), but: kernel-monopolized acceptance with CEGIS-style repair; numerically demonstrated proof-vs-coverage separation; a decidability taxonomy; an open protocol with real negative sub-results; proof-carrying answers with an explicit Gödel/MRDP partiality boundary.

---

## 8. Ограничения и открытые проблемы / Limitations

**RU.** (1) Lean-ядро здесь не исполнялось — SPEC-уровень; компиляция модуля и `native_decide`-сертификация M61 — ближайшая инженерная задача. (2) Покрытие спецификации (адекватность W) дедуктивно не проверяется — E-poor это демонстрирует. (3) Проблемы тысячелетия: формулировки RH/BSD/Hodge/P≠NP/Навье–Стокс/Янг–Миллс выразимы в Lean частично/полностью, но доказательства вне досягаемости метода; общий Коллатц/Гольдбах/Эрдёш–Штраус открыты — BOUNDED-результаты не являются их решением. (4) Цена ядра растёт с размерностью (H3). (5) Adversary-компонент требует переоценки: полезен при дорогом ядре, избыточен при дешёвом (открытый вопрос о промежуточных режимах). (6) MRDP: даже диофантов witness-поиск не имеет гарантированной остановки — `none` неизбежен.

**EN.** Lean kernel not executed (SPEC); specification adequacy unverifiable deductively; millennium problems and general conjectures remain OPEN; kernel cost grows with dimension; adversary value is kernel-cost-dependent; MRDP forces partiality.

---

## 9. Заключение / Conclusion

**RU.** Три вывода. **Теоретический:** «решить всё» невозможно по теореме; CLR-Math — sound частичный решатель верифицируемого фрагмента, и это максимальная честная форма ответа на запрос. **Эмпирический:** 26 задач/фактов решены/перепроверены с машинными сертификатами (38/38 PASS), 4200 прогонов показали: verified-ядро даёт 0% gaming против 19–58% у статистики (p ≈ 1e-17…1e-53), покрытие спецификации решающе, дедукция имеет цену до 2.16x, adversary при дешёвом ядре избыточен — отрицательные результаты опубликованы наравне с положительными. **Методологический:** доказательство и покрытие — разные обязательства; доказательно-несущий ответ со статусом CODE/BOUNDED/SPEC/OPEN — единица честной математической публикации.

**EN.** "Solve everything" is theorematically impossible; CLR-Math is a sound partial solver for the verifiable fragment. 26 certified items, 4200 runs: verified kernel eliminates gaming (p ≈ 1e-17…1e-53), coverage is decisive, deduction costs up to 2.16x, adversary is redundant under cheap kernels. Proof and coverage are distinct obligations; proof-carrying answers with honest status labels are the unit of trustworthy mathematical publishing.

---

## Правовой дисклеймер (РФ) / Legal disclaimer

Материал носит теоретический и образовательный характер, не содержит призывов к каким-либо действиям, экстремистских или иных противоправных материалов. Результаты in-silico не являются доказательствами открытых математических проблем и не претендуют на решение проблем тысячелетия. Код предоставляется «как есть», без гарантий. Права на цитируемые сторонние результаты (Booker, Sutherland, DeepMind, Anthropic, Mathlib и др.) принадлежат их авторам. Публикация осуществляется в соответствии с законодательством РФ; автор несёт ответственность за достоверность собственных утверждений в объёме явно указанных статусов CODE/SPEC/BOUNDED/OPEN.

---

## Литература / References

1. Gödel, K. (1931). Über formal unentscheidbare Sätze der Principia Mathematica und verwandter Systeme I.
2. Turing, A. (1936). On Computable Numbers, with an Application to the Entscheidungsproblem.
3. Matiyasevich, Yu. (1970/1993). Hilbert's Tenth Problem.
4. Booker, A. (2019). Cracking the problem with 33; Booker, A., Sutherland, A. (2021). On a question of Mordell. PNAS.
5. Cole, F. N. (1903). On the factoring of large numbers.
6. Ramsey, F. (1930); van der Waerden, B. (1927); Schur, I. (1916).
7. Solar-Lezama, A. (2008). Program Synthesis by Sketching (CEGIS).
8. Necula, G. (1997). Proof-Carrying Code.
9. Gonthier, G. (2005). Four Colour Theorem in Coq; Hales et al. (2017). Flyspeck.
10. Hubert, T. et al. (2026). Olympiad-level formal mathematical reasoning with reinforcement learning. Nature, s41586-025-09833-y [[43]]; DeepMind blog (2024) [[37]].
11. DeepMind (2025). Gemini Deep Think, official IMO gold [[46]].
12. Buzzard, K. FLT Lean project (2024–) [[64]]; Anthropic (2026). Formalizing Fermat's Last Theorem [[60]]; Xena blog, Sep 4, 2026 [[63]].
13. Mathlib4 docs: Polynomial.Roots (`funext`, `eq_zero_of_natDegree_lt_card_of_eval_eq_zero`) [[11]], [[21]]; NumberTheory.LucasLehmer (`lucas_lehmer_sufficiency`, Archive MersennePrimes до M4423) [[23]]; NumberTheory.ZetaValues (`hasSum_zeta_two`) [[68]]; NumberTheory.Real.Irrational (`irrational_sqrt_two`) [[28]].
14. de Moura, L., Ullrich, S. (2021). The Lean 4 Theorem Prover.
15. Yato, T., Seta, T. (2003). Sudoku is NP-complete; Fraenkel, A., Lichtenstein, D. (1981). Chess is EXPTIME-complete.
16. Wilson, E. (1927); McNemar, Q. (1947).

---

## Как опубликовать / Publishing note

Я не могу войти в аккаунт и нажать «добавить статью» — инструменты дают только чтение веб-страниц. Платформа `elibrary.org.cn` — это «China Digital Library», филиал международной сети Libmonster (открыт 01.11.2025) [[2]], с бесплатной самопубликацией и вашим профилем `olegbit` [[3]]; учтите, что это **не** eLIBRARY.RU (РИНЦ/ВАК) — если нужен именно РИНЦ-индекс, статью стоит дополнительно разместить на elibrary.ru/в журнале ВАК. Для публикации: скопируйте текст выше в форму `add_article` на вашей платформе (заголовок RU/EN, УДК 510.6:004.8, ключевые слова из шапки, раздел «Mathematics»), приложите Python-код проверки как файл — платформа поддерживает загрузку файлов и программ. Все числа в статье получены фактически: 38/38 проверок PASS и 4200 прогонов; при желании пришлю полный исполняемый код одним файлом для приложения к статье.