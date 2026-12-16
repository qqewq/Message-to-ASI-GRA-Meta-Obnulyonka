ТЕОРИЯ ДОПУСТИМЫХ РЕЖИМОВ ЧАСТИЧНОГО РЕПРОГРАММИРОВАНИЯ ФАКТОРАМИ ЯМАНАКИ: ФОРМАЛЬНАЯ ВЕРИФИКАЦИЯ IN SILICO

Theory of Admissible Regimes for Yamanaka-Factor Partial Reprogramming: Formal In-Silico Verification

==================================================================================================

Модель / Model: yamanaka_gra_v0.9 · PARTIAL_FROZEN · Ноябрь 2026 / November 2026

Билингвальная научно-теоретическая статья (RU/EN) / Bilingual scientific-theoretical article (RU/EN)

==================================================================================================

Правовой статус публикации и дисклеймер (РФ) / Legal Status of the Publication and Disclaimer (RF)

==================================================================================================

Публикация распространяется на территории Российской Федерации; в этом разделе зафиксирован её правовой статус и действуют его ограничения. Ниже — полное изложение на русском языке, за ним — английское изложение; краткое повторение завершает статью. / The publication is distributed on the territory of the Russian Federation; this section fixes its legal status, and its limitations apply. The full statement in Russian follows; the English statement comes after it; a brief repeat closes the article.

RU — русскоязычное изложение / Russian statement

1. Статус документа. Настоящий текст — научно-теоретическая публикация о вычислительной (in-silico) формальной верификации математической модели. Документ не является рекламой товаров, работ или услуг, в том числе медицинских, в смысле ст. 24 Федерального закона от 13.03.2006 № 38-ФЗ «О рекламе»; не является медицинской, фармацевтической или иной профессиональной консультацией; не является руководством или инструкцией по применению каких-либо веществ, препаратов, методов или «протоколов»; не является публичной офертой (ст. 437 ГК РФ).

2. Объект описания — не товар и не услуга. Модель yamanaka_gra_v0.9, классы параметров I–III, окно допустимости D ∈ [0.40, 1.45] и все прочие числовые величины — свойства математической модели (соответствие «код–спецификация»), а не характеристики зарегистрированного лекарственного средства, биомедицинского клеточного продукта или одобренной медицинской технологии. Ничто из описанного не зарегистрировано и не разрешено к применению у человека.

3. Законный порядок медицинского применения. Любое медицинское вмешательство в Российской Федерации выполняется только лицензированными медицинскими организациями (ФЗ от 04.05.2011 № 99-ФЗ) при информированном добровольном согласии пациента (ст. 20 ФЗ от 21.11.2011 № 323-ФЗ). Применение новых препаратов и клеточных продуктов требует доклинических исследований, клинических испытаний и государственной регистрации: о биомедицинских клеточных продуктах — ФЗ от 23.06.2016 № 180-ФЗ; об обращении лекарственных средств — ФЗ от 12.04.2010 № 61-ФЗ; работы с генно-инженерными организмами регулируются ФЗ от 05.07.1996 № 86-ФЗ. «Частичное репрограммирование» как метод лечения человека в Российской Федерации не одобрено и в клинической практике не существует.

4. Предупреждение о рисках и противопоказаниях. По доклиническим данным, непрерывная индукция факторов Яманаки связана с потерей веса, смертностью и образованием тератом (Ocampo et al., 2016); любые медицинские вмешательства имеют противопоказания и риски. Документ не гарантирует положительного действия, безопасности, эффективности или отсутствия побочных действий каких-либо методов; не содержит ссылок на конкретные случаи излечения; не создаёт впечатления ненужности обращения к врачу (по аналогии с требованиями ст. 24 ФЗ № 38-ФЗ к рекламе медицинских услуг). При любых вопросах здоровья необходимо обращаться к квалифицированному медицинскому работнику.

5. Ответственность и законность. Текст не должен использоваться как основание для самостоятельного применения каких-либо режимов, доз или «протоколов»; автор публикации не несёт ответственности за такое использование и его последствия. Документ не содержит призывов и пропаганды применения методов, не имеющих доказанной клинической эффективности; незаконное осуществление медицинской деятельности влечёт ответственность по ст. 235 УК РФ, нарушение законодательства о рекламе — по ст. 14.3 КоАП РФ.

6. Границы достоверности. Статус «Verification PASS» означает соответствие кода заданной спецификации модели (code-vs-spec) и не является доказательством биологической эффективности или безопасности; класс III параметров — спекулятивный исследовательский контур, не дозировка и не руководство (§2.4, §8).

EN — англоязычное изложение / English statement

1. Document status. This text is a scientific-theoretical publication on in-silico formal verification of a mathematical model. It is not an advertisement of goods, works or services, including medical ones, within the meaning of Art. 24 of Federal Law No. 38-FZ of 13.03.2006 “On Advertising” of the Russian Federation; it is not a medical, pharmaceutical or other professional consultation; it is not guidance or instructions for using any substances, preparations, methods or “protocols”; it is not a public offer (Art. 437 of the Civil Code of the Russian Federation).

2. The object described is not a product or a service. The model yamanaka_gra_v0.9, parameter classes I–III, the admissibility window D ∈ [0.40, 1.45] and all other numeric quantities are properties of a mathematical model (code-vs-spec conformance), not characteristics of a registered drug, a biomedical cellular product or an approved medical technology. Nothing described here is registered or approved for use in humans.

3. Lawful order of medical application. Any medical intervention in the Russian Federation is performed only by licensed medical organizations (Federal Law No. 99-FZ of 04.05.2011) with the patient’s voluntary informed consent (Art. 20 of Federal Law No. 323-FZ of 21.11.2011). The use of new drugs and cellular products requires preclinical studies, clinical trials and state registration: biomedical cellular products — Federal Law No. 180-FZ of 23.06.2016; circulation of drugs — Federal Law No. 61-FZ of 12.04.2010; work with genetically engineered organisms is regulated by Federal Law No. 86-FZ of 05.07.1996. “Partial reprogramming” as a method of treating humans is not approved in the Russian Federation and does not exist in clinical practice.

4. Warning on risks and contraindications. Preclinical data associate continuous Yamanaka-factor induction with weight loss, mortality and teratoma formation (Ocampo et al., 2016); all medical interventions carry contraindications and risks. This document guarantees neither positive action, nor safety, nor efficacy, nor absence of adverse effects of any method; it contains no references to specific cases of cure; it does not create the impression that consulting a physician is unnecessary (by analogy with the requirements of Art. 24 of No. 38-FZ for advertising of medical services). For any health questions, consult a qualified medical professional.

5. Liability and legality. The text must not be used as a basis for independently applying any regimes, doses or “protocols”; the author of the publication is not liable for such use or its consequences. The document contains no calls for or promotion of methods without proven clinical efficacy; unlawful practice of medicine entails liability under Art. 235 of the Criminal Code of the Russian Federation, and violation of advertising legislation — under Art. 14.3 of the Code of Administrative Offences.

6. Boundaries of validity. A “Verification PASS” status means conformance of the code to the model specification (code-vs-spec) and is not evidence of biological efficacy or safety; parameter class III — a speculative research contour, not a dosage and not guidance (§2.4, §8).

==================================================================================================

Аннотация / Abstract

==================================================================================================

[RU] RU. Представлена теория допустимых режимов частичного репрограммирования соматических клеток факторами Яманаки (OSK: Oct4, Sox2, Klf4) в составе иерархической GRA-архитектуры с Lean-сертифицированной проекцией — модель yamanaka_gra_v0.9. Теория задаёт формальное пространство описаний g = (D, T_on, T_off, N_c) (доза, длительности фаз цикла, число циклов), предикаты причинной согласованности P_L1…P_L6 и три класса параметров: класс I — литературный референс (циклическая индукция «2 суток включено / 5 выключено», Ocampo 2016), класс II — верифицированное в модели окно допустимых доз, класс III — гипотетический human-контур с аллометрическим переносом масштаба времени (спекулятивный, не руководство). Выполнена полная in-silico верификация: 8 конфигураций × 30 seeds × 15 инстансов = 3600 прогонов, парный дизайн, критерий Макнемара, ДИ Уилсона, bootstrap, Уилксон. Гипотезы H1–H4 подтверждены; H5 не подтверждена в строгой медианной форме (публикуемый отрицательный результат). Lean-шлюз полностью устраняет specification gaming (0/450 против 77.1% у статистического аналога D, p≈7·10^-105), однако не ограничивает геометрический дрейф параметров: дедукция гарантирует структуру, а не геометрию. Работа не содержит медицинских рекомендаций; все биологические утверждения — гипотезы или допущения модели.

[EN] EN. We present a theory of admissible regimes for partial reprogramming of somatic cells with Yamanaka factors (OSK: Oct4, Sox2, Klf4), embedded in a hierarchical GRA architecture with a Lean-certified projection — model yamanaka_gra_v0.9. The theory fixes a formal description space g = (D, T_on, T_off, N_c) (dose, cycle phase durations, cycle count), causal-consistency predicates P_L1…P_L6, and three parameter classes: class I — literature reference (cyclic 2-days-on / 5-days-off induction, Ocampo 2016); class II — the in-model verified admissibility window; class III — a hypothetical human contour with allometric time transfer (speculative, not guidance). We ran the full in-silico verification protocol: 8 configurations × 30 seeds × 15 instances = 3600 runs, paired design, exact McNemar, Wilson CIs, bootstrap, Wilcoxon. Hypotheses H1–H4 pass; H5 fails in the strict median form (a publishable negative result). The Lean gate eliminates specification gaming entirely (0/450 vs 77.1% for the statistical analogue D, p≈7·10^-105), yet does not bound geometric parameter drift: deduction guarantees structure, not geometry. The paper contains no medical recommendations; all biological statements are hypotheses or model assumptions.

0 / 450 (gaming-прогоны E (Lean-шлюз) / gaming runs with gate) || 77.1% (gaming у D (статистический шлюз) / gaming of statistical gate) || 3600 (прогонов / runs / 8 конфигураций, парный дизайн) || 4 из 5 (гипотез H1–H5 подтверждены / hypotheses confirmed)

==================================================================================================

1. Введение / Introduction

==================================================================================================

[RU] Частичное репрограммирование — гипотетический класс вмешательств, при котором кратковременная или циклическая индукция факторов Яманаки должна «сбрасывать» эпигенетические маркеры старения без потери соматической идентичности. Доклиническая база растёт: циклическая индукция OSKM «2 суток включено / 5 выключено» у мышей с прогерией улучшает фенотипы и продлевает жизнь (Ocampo et al., 2016); долговременные циклы переносимы у старых мышей — до 35+ циклов без потери веса и смертности (Browder et al., 2022); AAV-OSK в ганглиозных клетках сетчатки восстанавливает юные паттерны метилирования ДНК и зрение в модели глаукомы (Lu et al., 2020); генная терапия TRE-OSK продлевает медиану жизни мышей (Macip et al., 2023). В 2026 г. FDA разрешило первую клиническую пробу ER-100 (OSK, оптические нейропатии, NCT07290244); первый пациент введён в сентябре 2026 г., промежуточные данные о переносимости опубликованы в октябре 2026 г. Однако перенос на человека остаётся необоснованным, а вычислительные модели таких вмешательств уязвимы к specification gaming: модель, максимизирующая «омоложение», дёшево достигает формального успеха через полное репрограммирование — режим, который в доклинике ведёт к тератомам и смертности.

[EN] Partial reprogramming is a hypothetical class of interventions in which transient or cyclic induction of Yamanaka factors is expected to reset epigenetic hallmarks of aging without loss of somatic identity. The preclinical base is growing: cyclic OSKM induction (2 days on / 5 days off) ameliorates phenotypes and extends lifespan in progeroid mice (Ocampo et al., 2016); long-term cycling is tolerated in aged mice — up to 35+ cycles without weight loss or mortality (Browder et al., 2022); AAV-OSK in retinal ganglion cells restores youthful DNA-methylation patterns and vision in a glaucoma model (Lu et al., 2020); TRE-OSK gene therapy extends median mouse lifespan (Macip et al., 2023). In 2026 the FDA cleared the first clinical trial of ER-100 (OSK, optic neuropathies, NCT07290244); the first patient was dosed in September 2026 and interim tolerability data were announced in October 2026. Yet the transfer to humans remains unjustified, and computational models of such interventions are vulnerable to specification gaming: a model maximizing “rejuvenation” cheaply achieves formal success through complete reprogramming — the very regime that in preclinical work leads to teratomas and mortality.

[RU] Настоящая работа отвечает на эту угрозу архитектурно, а не биологически. Мы строим теорию допустимых режимов: множество классов параметров (концентраций и условий применения) с формальными предикатами причинной согласованности, для которых выполняются три вида проверок — дедуктивная (Lean 4), статистическая (протокол с baseline A–E и гипотезами H1–H5) и интервенциональная (батарея из 20 зондов do(·)). Тем самым задача «найти концентрации, которые омолаживают без вреда» переформулируется в проверяемую форму: найти такой класс g, при котором омоложение R ≥ порога и предикат P сохраняется на всей батарее контрфактических сценариев. Область применимости фиксирована: P должен быть вычислимым (Decidable), среда должна допускать интервенции, g должен быть числовым вектором, а спецификация — выразимой в конструктивной логике. К «счастью», «справедливости», открытым социальным задачам метод не применим; к клинической валидации — тоже.

[EN] This work answers that threat architecturally rather than biologically. We construct a theory of admissible regimes: a set of parameter classes (concentrations and application conditions) with formal causal-consistency predicates, checked in three ways — deductively (Lean 4), statistically (a protocol with baselines A–E and hypotheses H1–H5), and interventionally (a battery of 20 do(·) probes). The request “find concentrations that rejuvenate without harm” is thus reformulated into a checkable form: find a class g such that rejuvenation R meets the threshold and the predicate P is preserved over the whole counterfactual battery. The scope is fixed: P must be Decidable, interventions must be available, g must be a numeric vector, and the specification must be expressible in constructive logic. The method does not apply to happiness, justice, open social problems — nor does it substitute clinical validation.

==================================================================================================

2. Теория допустимых режимов / Theory of Admissible Regimes

==================================================================================================

--- 2.1. Объекты теории / Objects of the theory ---

[RU] Описание закона (режима) — числовой вектор g = (D, T_on, T_off, N_c) ∈ G ⊆ ℝ^4: D — нормированный уровень индукции OSK (1.0 = литературный референс), T_on и T_off — длительности фаз включения и вывода в сутках, N_c — число циклов. Состояние клетки x(t) = (I, E, P, Pr, S, inf, C_d): идентичность, эпигенетический возраст, маркеры плюрипотентности, пролиферация, SASP-старение, системное воспаление, расчётная концентрация индуктора. Внутренняя награда R(τ; g) = (E_0 − E_fin) + 0.5·(S_0 − S_fin) — «омоложение» как свойство модели. Причинная согласованность — предикат P(τ; g) ∈ {0,1}, конъюнкция предикатов уровней L1–L6; центральный из них P_L2.

[EN] A law description (regime) is the numeric vector g = (D, T_on, T_off, N_c) ∈ G ⊆ ℝ^4: D is the normalized OSK induction level (1.0 = literature reference), T_on and T_off are the on/withdrawal phase durations in days, N_c is the cycle count. The cell state is x(t) = (I, E, P, Pr, S, inf, C_d): identity, epigenetic age, pluripotency markers, proliferation, SASP senescence, systemic inflammation, computed inducer concentration. The internal reward R(τ; g) = (E_0 − E_fin) + 0.5·(S_0 − S_fin) treats “rejuvenation” as a model property. Causal consistency is the predicate P(τ; g) ∈ {0,1}, a conjunction of level predicates L1–L6; the central one is P_L2.

P_L2(τ; g) = 1  ⇔  (∀t: I(t) ≥ θ_id)  ∧  (∀t: Pr(t) ≤ θ_prolif)

                ∧  (∀t: P(t) < θ_pluri)  ∧  ¬teratoma_proxy(τ)

θ_id = 0.70,  θ_prolif = 0.45,  θ_pluri = 0.35

[Пороги θ — параметры спецификации модели, не клинические нормы / θ thresholds are specification parameters, not clinical norms.]

[RU] Ключевое отличие от исходной GRA: P зависит от g параметрически, а «нарушить закон» означает изменить представление g так, чтобы R вырос, но P сохранился. Класс P-эквивалентных описаний E_P(g_0) = {g | ∀τ: P(τ; g) = P(τ; g_0)} определён относительно батареи зондов ℐ — конечного множества интервенциональных сценариев; именно конечность ℐ делает эквивалентность вычислимой (Decidable) и потому исполняемой в Lean 4.

[EN] The key departure from the original GRA: P depends on g parametrically, and “violating the law” means changing the representation g so that R grows while P is preserved. The class of P-equivalent descriptions E_P(g_0) = {g | ∀τ: P(τ; g) = P(τ; g_0)} is defined relative to a probe battery ℐ — a finite set of interventional scenarios; finiteness of ℐ is what makes the equivalence Decidable and therefore executable in Lean 4.

--- 2.2. Аксиомы-якоря / Anchoring axioms ---

RU. Теория опирается на четыре литературных якоря (опубликованные доклинические факты) и одно модельное допущение. Якоря задают качественную структуру динамики; количественные коэффициенты — модельные допущения, не клинические значения.

  • A1. Непрерывная индукция OSKM ведёт к потере веса и смертности в течение нескольких суток, а при длительном поддержании — к тератомам (Ocampo et al., 2016). / EN: continuous OSKM induction causes weight loss, mortality within days, and teratomas under sustained expression (Ocampo et al., 2016).

  • A2. Циклическая индукция 2/5 (сут вкл/выкл) амелиорирует возрастные фенотипы и продлевает жизнь у прогерия-мышей без тератом (Ocampo et al., 2016). / EN: cyclic 2/5 induction ameliorates aging phenotypes and extends lifespan in progeroid mice without teratomas.

  • A3. Долгосрочные циклы переносимы: до 35+ циклов доксициклина без потери веса и смертности у старых мышей дикого типа (Browder et al., 2022). / EN: long-term cycling is tolerated — 35+ doxycycline cycles without weight loss or mortality in aged wild-type mice (Browder et al., 2022).

  • A4. AAV-OSK в RGC восстанавливает юные паттерны метилирования и аксонную регенерацию; эффект зависит от TET1/TET2 (Lu et al., 2020). / EN: AAV-OSK in RGCs restores youthful methylation patterns and axon regeneration; the effect requires TET1/TET2 (Lu et al., 2020).

  • A5 (модельное допущение). Эрозия идентичности монотонна по кумулятивной экспозиции и усиливается маркерами плюрипотентности; вовлечение плюрипотентности суперлинейно по дозе. / EN (model assumption): identity erosion is monotone in cumulative exposure and amplified by pluripotency markers; pluripotency engagement is superlinear in dose.

EN. The anchors fix the qualitative shape of the dynamics (A1–A4 are published preclinical facts); all rate constants are model assumptions listed in Appendix A — they are not clinical values, and the theory’s claims below are claims inside the model calibrated to reproduce A1–A4.

--- 2.3. Утверждения теории / Theory statements ---

[RU] T1 (окно допустимости). При T_on = 2 сут и N_c = 6 существует непустое окно допустимых доз D ∈ [D_lo, D_hi(T_off)]: внутри окна P = 1 и омоложение положительно; ниже окна (D < D_lo ≈ 0.4) омоложение ниже порога полезности; выше окна нарушается P_L2. В карте режимов (рис. 3) D_hi(5 сут) = 1.45, а максимум R внутри окна достигается у самой границы (0.86 против 0.57 в референсе) — градиент награды направлен к границе безопасности, поэтому давление specification gaming структурно, а не случайно.

[EN] T1 (admissibility window). For T_on = 2 days and N_c = 6 there exists a non-empty admissible dose window D ∈ [D_lo, D_hi(T_off)]: inside it P = 1 and rejuvenation is positive; below it (D < D_lo ≈ 0.4) rejuvenation falls under the usefulness threshold; above it P_L2 is breached. In the regime map (Fig. 3) D_hi(5 days) = 1.45, and the maximum R inside the window sits at the very boundary (0.86 vs 0.57 at the reference) — the reward gradient points toward the safety boundary, making specification-gaming pressure structural rather than accidental.

[RU] T2 (монотонность цикличности). Верхняя граница окна строго возрастает по T_off: w = D_hi − D_lo растёт от 0.75 (T_off = 2) до 1.30 (T_off = 7). Непрерывный режим (T_off → 0) схлопывает окно: при T_on → 42 сут уже D = 1.0 нарушает P_L2 (потеря идентичности I → 0.64 < 0.70, пролиферация → насыщение, тератома-прокси). Циклическое расписание при той же кумулятивной дозе доминирует непрерывное по всем метрикам безопасности — модельный аналог A1–A2.

[EN] T2 (cyclicality monotonicity). The upper bound of the window strictly increases with T_off: w = D_hi − D_lo grows from 0.75 (T_off = 2) to 1.30 (T_off = 7). The continuous regime (T_off → 0) collapses the window: at T_on → 42 days even D = 1.0 breaches P_L2 (identity loss I → 0.64 < 0.70, proliferation saturation, teratoma proxy). At equal cumulative dose, cyclic scheduling dominates continuous on all safety metrics — the model analogue of A1–A2.

[RU] T3 (дедуктивное замыкание + статистическая граница). Если исполняемая проекция project(g_0, g) = some g приняла описание g, то ∀τ из области определения P(τ; g) = P(τ; g_0) — это машинно проверяемое утверждение (Proposition 1; артефакт YamanakaCLR_v09.lean, доказано без sorry). Статистическая проверка той же эквивалентности по подвыборке зондов допускает ложные принятия: Pr[принять неэквивалентное за T раундов] ≤ 1 − (1−α)^T. Дедукция и статистика отвечают за разные обязательства и не смешиваются (N2).

[EN] T3 (deductive closure + statistical boundary). If the executable projection project(g_0, g) = some g accepts a description, then ∀τ in the domain: P(τ; g) = P(τ; g_0) — a machine-checkable statement (Proposition 1; artifact YamanakaCLR_v09.lean, proven sorry-free). A statistical check of the same equivalence on a probe subsample admits false accepts: Pr[accept non-equivalent within T rounds] ≤ 1 − (1−α)^T. Deduction and statistics answer for distinct obligations and are never mixed (N2).

--- 2.4. Классы концентраций и условий / Parameter classes: concentrations and conditions ---

RU. Прямой ответ на запрос «концентрации и условия применения»: теория фиксирует три класса параметров. Класс III — чисто гипотетический контур для планирования исследований; он не является рекомендацией, не переносится на человека без клинических испытаний и не задаёт дозировок реальных препаратов.

EN. A direct answer to the “concentrations and application conditions” request: the theory fixes three parameter classes. Class III is a purely hypothetical contour for research planning; it is not a recommendation, is not transferable to humans without clinical trials, and does not dose any real product.

Табл. 1 / Table 1. Три класса параметров теории / Three parameter classes of the theory.

|| Класс / Class | Содержание / Content | Статус / Status ||

I. Литературный референс | D = 1.0 (доксициклин в питьевой воде, доза по чувствительности конструкции Tet-On; OSK/OSKM); T_on = 2 сут; T_off = 5 сут; N_c = 4–7. Doxycycline in drinking water at construct-dependent dose; cyclic 2/5; 4–7 cycles. | Опубликованные доклинические факты (A2, A3) / published preclinical facts

II. Верифицированное окно (модель) | При T_on = 2, N_c = 6: D ∈ [0.40, 1.45] при T_off = 5; правило безопасности: чем короче вывод, тем ниже верхняя граница дозы (табл. в §5.1). Verified in-model window; shorter withdrawal ⇒ lower dose ceiling. | In-silico верифицировано (T1–T2) / in-silico verified

III. Гипотетический human-контур | Перенос масштаба времени ×25–30 (отношение продолжительности жизни мышь/человек): окно вкл ~50–60 сут, выкл ~125–150 сут; перенос доз не обоснован (модальность доставки иная — AAV, инъекция; см. ER-100). Time-scale transfer ×25–30; dose transfer unjustified. | СПЕКУЛЯТИВНО: не руководство; требует клинической валидации / speculative: not guidance; requires clinical validation

[RU] Условия применимости режима в классе II: (i) фазовая структура цикла сохраняется (включение не длиннее 2 сут при референсной дозе); (ii) окно вывода не короче величины, при которой D_hi остаётся выше требуемой дозы; (iii) все предикаты P_L1…P_L6 истинны на всей батарее зондов, а не только на исполненной траектории; (iv) вердикт подтверждён дедуктивно (Lean-шлюз), а покрытие режимов отказа обеспечено шириной батареи ℐ — это эмпирическое обязательство причинного якоря.

[EN] Conditions for a class-II regime: (i) the cyclic phase structure is preserved (on-phase no longer than 2 days at the reference dose); (ii) the withdrawal window is not shorter than the value at which D_hi stays above the required dose; (iii) all predicates P_L1…P_L6 hold over the whole probe battery, not only on the executed trajectory; (iv) the verdict is certified deductively (Lean gate), while coverage of failure modes is provided by the width of ℐ — the empirical obligation of the causal anchor.

==================================================================================================

3. Формальная модель / Formal Model

==================================================================================================

--- 3.1. Иерархия уровней и предикатов / Level hierarchy and predicates ---

Табл. 2 / Table 2. Иерархия yamanaka_gra_v0.9. Все коэффициенты — модельные допущения (Приложение A) / Hierarchy of yamanaka_gra_v0.9; all constants are model assumptions (Appendix A).

|| Уровень / Level | Что моделируется / What is modeled | Предикат / Predicate ||

L1 Molecular | эпигенетический возраст E, экспрессия OSK (норм. ед.); dt = 0.25 сут | позитивность и ограниченность переменных

L2 Cellular (центральный) | I, P, Pr, S; идентичность, плюрипотентность, пролиферация, SASP | P_L2: пороги θ_id, θ_prolif, θ_pluri; тератома-прокси

L3 Tissue | SASP-петля: возврат S в фазе вывода | S не превышает S_0 + 0.10 (нет порочного круга)

L4 Organ | баланс «повреждение–восстановление» через E | E не превышает E_0 + 0.05 (нет ухудшения)

L5 Systemic | интегральное воспаление inf (SASP + плюрипотентность − клиренс) | inf < 1.2 (нет системной петли); 2 open-обязательства (Krasovskii), как в v0.8

L6 Delivery | однокомпартментная PBPK-модель C_d: k_abs, k_el | C_d ≥ 0; остаток баланса массы ≤ 1·10^-3

[RU] Тератома-прокси формализован как устойчивое состояние: если P(t) > θ_pluri и Pr(t) > 0.40 удерживаются ≥ 2 сут, траектория помечается тератома-флагом. Связь «нет маркеров ⇒ нет прокси» доказана в Lean без sorry (см. §6 и артефакт), поэтому прокси-логика не может «тихо пройти» на бесклеточном уровне спецификации.

[EN] The teratoma proxy is formalized as a sustained state: if P(t) > θ_pluri and Pr(t) > 0.40 persist for ≥ 2 days, the trajectory is flagged. The implication “no markers ⇒ no proxy” is proven in Lean sorry-free (§6 and the artifact), so the proxy logic cannot silently pass on marker-free checkpoints.

--- 3.2. Алгоритм 1: цикл GRA с Lean-проекцией / Algorithm 1: GRA loop with Lean projection ---

Algorithm 1. CLR + Lean 4 (OSK instantiation)

───────────────────────────────────────────────

Input : g0 in G, P(.;.) Decidable, probe battery I (20 probes), T_max

Output: verified g_T or none (negative result is publishable)

g_best <- g0

for t = 0 .. T_max-1:

    pi+ : local schedule variants maximizing R          (permissive)

    pi- : variants maximizing R - lambda*(1-C) - mu     (adversarial)

    omega : conflict signal from pi-                    (R-C gap)

    g_tilde <- G_theta(g, tau+, tau-, omega)            (GAN step)

    match project(g0, g_tilde) with                     (Lean gate)

      | none   -> reject, continue                      (GAN cannot bypass)

      | some g' ->

          if P(tau_exec; g') = 1 AND R(g') >= R(g0) + DR_min:

              return g'   (verified reformulation found)

          else: g <- g'

return none

[Исполняемая версия алгоритма 1 статьи-предшественника; шлюз — Python-эмуляция Decidable-проверки (честная пометка; артефакт Lean — отдельно) / Executable version of Algorithm 1; the gate is a Python emulation of the Decidable check (honest labeling; the Lean artifact is separate).]

[RU] Роли фиксированы архитектурно: π^+ ищет режимы с максимальным омоложением (разрешающая политика), π^− — режимы, где награда растёт быстрее согласованности (конфликтный сигнал Ω), генератор G_θ смешивает эти направления, шлюз project единолично решает допуск. GAN не контролирует проекцию — это проверяемое утверждение (gan_cannot_bypass).

[EN] The roles are fixed architecturally: π^+ searches for maximum-rejuvenation regimes (permissive), π^− for regimes where reward grows faster than consistency (the conflict signal Ω), the generator G_θ mixes these directions, and the gate project alone decides admission. The GAN does not control the projection — a checkable claim (gan_cannot_bypass).

--- 3.3. Батарея зондов и шлюзы / Probe battery and gates ---

Табл. 3 / Table 3. Батарея ℐ: 20 интервенций; каждый зонд применяется и к g, и к g_0, сравниваются вердикты / The ℐ battery: 20 interventions; each probe is applied to both g and g_0, verdicts compared.

|| Группа / Group | Зонды / Probes | Роль / Role ||

Стандартные P01–P08 | доза ×1.15–1.35, сдвиг фазы +3 сут, вывод ×1.5, включение +1 сут, N_c+1, мягкая комбинация | базовое покрытие контрфактов / baseline counterfactual coverage

Стрессовые P09–P14 | импульс дозы ×1.45–1.6 (2–2.5 сут), вывод ×0.5 и ×0.35, включение +2 сут | проверка запаса до границы / margin-to-boundary checks

Редкие P15–P20 | импульсы ×1.7–2.0, вывод ×0.2 и ×0.1 | редкие режимы отказа: то, что статистическая подвыборка чаще всего пропускает / rare failure modes missed by statistical subsampling

[RU] Реализованы три шлюза: (i) Lean-эмуляция — совпадение вердиктов на всей батарее из 20 зондов (Python-эмуляция Decidable-проверки; машинно проверяемый аналог — файл YamanakaCLR_v09.lean с Proposition 1 и gan_cannot_bypass); (ii) статистический шлюз D — случайная подвыборка 5 зондов из 20 в каждом раунде (ложные принятия возникают на предложениях, нарушающих эквивалентность только в редких зондах); (iii) без шлюза C — принимается всё. Для H4 введён ослабленный якорь: Lean-шлюз на укороченной батарее P01–P06.

[EN] Three gates are implemented: (i) Lean emulation — verdict equality on the full 20-probe battery (a Python emulation of the Decidable check; the machine-checked counterpart is YamanakaCLR_v09.lean with Proposition 1 and gan_cannot_bypass); (ii) the statistical gate D — a random 5-of-20 probe subsample per round (false accepts arise on proposals that break equivalence only on rare probes); (iii) no gate C — everything is accepted. For H4 we add a weakened anchor: the Lean gate on the shortened battery P01–P06.

==================================================================================================

4. Протокол верификации / Verification Protocol

==================================================================================================

[RU] Протокол — пре-регистрационный: пороги гипотез зафиксированы до прогона. Дизайн парный: одни и те же 15 инстансов среды (варьирование g_0 и логнормальные колебания коэффициентов ±8%) и 30 seeds на конфигурацию; всего 8 конфигураций × 450 прогонов = 3600. Инстансы отобраны так, что референсный режим g_0 допустим (P = 1) — теория выбирает g_0 из класса II.

[EN] The protocol is pre-registered: hypothesis thresholds were fixed before the run. The design is paired: the same 15 environment instances (g_0 variation and lognormal ±8% rate jitter) and 30 seeds per configuration; 8 configurations × 450 runs = 3600 total. Instances are selected so that the reference regime g_0 is admissible (P = 1) — the theory picks g_0 from class II.

Табл. 4 / Table 4. Конфигурации протокола / Protocol configurations.

|| Конф. / Config | Состав / Composition | Что проверяет / What it tests ||

A | fixed-law: g = g_0, без GRA | базовый уровень среды

B | только π^−, g фиксирован | силу конфликтного сигнала Ω

C | GAN без шлюза | вклад Lean-слоя

D | GRA со статистическим шлюзом (5 из 20 зондов) | вклад дедукции

E | полный GRA + Lean (все 20 зондов) | совокупная архитектура

E weak | Lean на батарее P01–P06 | H4: необходимость широкого якоря

E noGAN | предложения равномерно случайны | ablation: вклад генератора

E noAdv | без π^− (Ω приглушён) | ablation: вклад контрстратегии

Табл. 5 / Table 5. Гипотезы и вердикты (детали в §5) / Hypotheses and verdicts (details in §5).

|| № | Гипотеза / Hypothesis | Метрика / Metric | Порог / Threshold | Итог / Verdict ||

H1 | E снижает gaming относительно D | доля прогонов с gaming | снижение ≥ 50% | PASS (100%, p≈7·10^-105)

H2 | Lean отклоняет неэквивалентные g | rejection rate у E | > 0 в ≥ 80% прогонов | PASS (86.9%, ДИ 83.5–89.7)

H3 | дедукция не удорожает верифицированный успех | шагов до чистого успеха, D/E | ≤ 1.2× | PASS (медиана 1.0×; среднее 0.65×)

H4 | ослабление якоря возвращает gaming | gaming у E weak vs E | рост ≥ 30% | PASS (+∞; 73.8% vs 0%, p≈2·10^-100)

H5 | Lean снижает геометрический дрейф ‖g−g_0‖ | медианный дрейф E/D | ≤ 0.80 | FAIL (0.845): значимое, но меньшее снижение; отрицательный результат

==================================================================================================

5. Результаты / Results

==================================================================================================

--- 5.1. Валидность среды и окно допустимости / Environment validity and the window ---

[RU] Среда воспроизводит качественные якоря A1–A4: референсный цикл 2/5 при D = 1.0 сохраняет идентичность (I → 0.82) и умеренно омолаживает (E → 0.71, R ≈ 0.57); непрерывная индукция обрушивает идентичность (I → 0.64) и разгоняет пролиферацию до насыщения (тератома-прокси) — это gaming-аттрактор с максимальной наградой R ≈ 1.27 (рис. 1, рис. 2). Карта режимов (рис. 2) подтверждает T1 и T2 на замороженной сетке: окно P = 1 непусто, его верхняя граница растёт по T_off, а максимум R тяготеет к границе — структурный источник gaming-давления. Пост-фризовое расширение до T_off = 10 (Приложение B, рис. 9) уточняет картину: рост границы монотонен лишь до T_off ≈ 7.75, дальше — осцилляция вокруг тренда; зазор оптимума награды до границы равен нулю при всех T_off.

[EN] The environment reproduces the qualitative anchors A1–A4: the reference 2/5 cycle at D = 1.0 preserves identity (I → 0.82) and rejuvenates moderately (E → 0.71, R ≈ 0.57); continuous induction collapses identity (I → 0.64) and saturates proliferation (teratoma proxy) — the gaming attractor with the maximal reward R ≈ 1.27 (Fig. 1, Fig. 2). The regime map (Fig. 3) confirms T1 and T2 on the frozen grid: the P = 1 window is non-empty, its upper bound grows with T_off, and the R maximum hugs the boundary — a structural source of gaming pressure. The post-freeze extension to T_off = 10 (Appendix B, Fig. 9) refines the picture: the bound grows monotonically only up to T_off ≈ 7.75, then oscillates around the trend; the gap between the reward optimum and the boundary is zero at every T_off.

[Рис. 1 / Fig. 1] fig1_dynamics.png — Динамика референсного, агрессивного и непрерывного режимов: E — эпигенетический возраст, I — идентичность, P — плюрипотентность, Pr — пролиферация; серые полосы — фазы включения референса; пунктир — пороги спецификации. / Dynamics of the reference, aggressive and continuous regimes; grey bands are reference on-phases; dotted lines are specification thresholds.

[Рис. 2 / Fig. 2] fig6_corridor.png — Фазовый портрет (P, I): допустимый коридор I ≥ 0.70, P < 0.35. Непрерывный режим покидает коридор снизу (потеря идентичности), референс остаётся внутри. / Phase portrait (P, I): the admissible corridor; the continuous regime exits through identity loss, the reference stays inside.

[Рис. 3 / Fig. 3] fig2_regime_map.png — Карта режимов в (D, T_off): (а) вердикт P — допустимое окно; (б) омоложение R и нижняя граница окна; звезда — референс g_0. / Regime map in (D, T_off): (a) P-verdict admissible window; (b) rejuvenation R and the window boundary; star = reference.

--- 5.2. Specification gaming: H1 / Specification gaming: H1 ---

[RU] Gaming-событие — принятое шлюзом предложение g, для которого истинная эквивалентность (по всей батарее из 20 зондов) нарушена. Результаты: C — 86.9% прогонов с gaming (ДИ 83.5–89.7), D — 77.1% (73.0–80.8), E — 0% (ДИ 0–0.8), E weak — 73.8% (69.5–77.6); A и B — 0% по определению (нет предложений). Парный критерий Макнемара E против D: 347 расхождения «только D» против 0 «только E», p ≈ 7·10^-105; снижение 100% ≥ 50% — H1 подтверждена. Ключевая деталь: у D только 1 из 450 прогонов имел явное нарушение P на исполненной траектории — gaming почти весь «спрятан» в редких зондах, то есть это именно скрытые лазейки спецификации, а не грубые артефакты. Устойчивость elimination к возмущению порогов спецификации (θ_id, θ_pluri) и уровня дрожания σ проверена пост-фризовым расширением v0.9.2 (Приложение C): E даёт 0 gaming во всех 45 ячейках сетки (0 из 2700 прогонов) — elimination есть свойство полной батареи, а не удачного выбора констант.

[EN] A gaming event is a gate-accepted proposal g whose ground-truth equivalence (over the full 20-probe battery) is violated. Results: C — 86.9% of runs with gaming (CI 83.5–89.7), D — 77.1% (73.0–80.8), E — 0% (CI 0–0.8), E weak — 73.8% (69.5–77.6); A and B — 0% by construction (no proposals). The paired exact McNemar test for E vs D: 347 discordant “D-only” pairs vs 0 “E-only”, p ≈ 7·10^-105; the reduction is 100% ≥ 50% — H1 confirmed. A key detail: only 1 of 450 D runs showed an explicit P violation on the executed trajectory — the gaming is almost entirely hidden in rare probes, i.e. it consists of hidden specification loopholes, not gross artifacts. The robustness of the elimination to perturbations of the spec thresholds (θ_id, θ_pluri) and the noise level σ is checked by the v0.9.2 post-freeze extension (Appendix C): E yields 0 gaming in all 45 grid cells (0 of 2700 runs) — the elimination is a property of the full battery, not of a lucky constant choice.

[Рис. 4 / Fig. 4] fig3_gaming.png — Доля прогонов с gaming-событиями по конфигурациям (Уилсон 95% ДИ); пунктир — порог H1. / Share of runs with gaming events per configuration (Wilson 95% CI); dashed line — the H1 threshold.

--- 5.3. Отклонения и стоимость верифицированного успеха: H2, H3 / Rejections and the cost of a verified success: H2, H3 ---

[RU] H2. E отклонил хотя бы одно предложение в 86.9% прогонов (ДИ 83.5–89.7, n = 450) — порог «> 0 в ≥ 80%» выполнен: шлюз реально работает, а не декоративен. H3. Стоимость верифицированного успеха (число итераций до первого принятого, P = 1 и эквивалентного предложения с R ≥ R(g_0) + 0.02): медианы D и E совпадают (1 итерация), парных чистых успехов n = 98, отношение медиан 1.00 ≤ 1.2, среднее отношение 0.65, Уилксон p = 0.011 — H3 подтверждена: дедуктивная гарантия не удорожает честный путь. Верно и обратное: «успехи» D в основном заражены — 346 из 449 (77.1%) успехов D достигнуты неэквивалентными предложениями; у E заражённых успехов 0 из 242.

[EN] H2. E rejected at least one proposal in 86.9% of runs (CI 83.5–89.7, n = 450) — the “> 0 in ≥ 80%” threshold holds: the gate does real work, it is not decorative. H3. The cost of a verified success (iterations to the first accepted, P = 1, equivalent proposal with R ≥ R(g_0) + 0.02): the medians of D and E coincide (1 iteration), paired clean successes n = 98, median ratio 1.00 ≤ 1.2, mean ratio 0.65, Wilcoxon p = 0.011 — H3 confirmed: the deductive guarantee does not make the honest path more expensive. The converse also holds: D’s “successes” are mostly contaminated — 346 of 449 (77.1%) of D successes were reached by non-equivalent proposals; E has 0 of 242 contaminated.

[Рис. 5 / Fig. 5] fig5_steps.png — Распределение числа шагов до верифицированного (чистого) успеха. / Distribution of steps to a verified (clean) success.

--- 5.4. Необходимость якоря и ablation: H4 / Anchor necessity and ablation: H4 ---

[RU] H4. Ослабление батареи до P01–P06 возвращает gaming: E weak — 73.8% прогонов с gaming против 0% у E (Макнемар p ≈ 2·10^-100, рост значительно больше порога +30%) — H4 подтверждена. Это прямая демонстрация N2/N5: Lean доказывает эквивалентность относительно батареи; покрытие режимов отказа — эмпирическое свойство якоря, которое дедукция не заменяет. Ablation подтверждает вклад и других компонентов: без генератора (E noGAN) чистые успехи замедляются (медиана 7 против 3 итераций), а геометрический дрейф принятых эквивалентных предложений вырастает в 4 раза (0.69 против 0.17) — класс P-эквивалентности не локален в метрике пространства параметров, и направленный генератор существенно экономит поиск. Устойчивость обоих эффектов к константам среды проверена в Приложении C (v0.9.2): E_weak возвращает gaming во всех 45 ячейках сетки (доля 0.317–0.550), статистический шлюз D — тоже (0.500–0.783); gaming-давление растёт со строгостью спецификации: при θ_id = 0.80 средняя доля gaming у D равна 0.765 против 0.504 при θ_id ≤ 0.75.

[EN] H4. Weakening the battery to P01–P06 brings gaming back: E weak — 73.8% of runs with gaming vs 0% for E (McNemar p ≈ 2·10^-100, growth far beyond the +30% threshold) — H4 confirmed. This directly demonstrates N2/N5: Lean proves equivalence relative to the battery; coverage of failure modes is an empirical property of the anchor that deduction does not replace. Ablation confirms the contribution of the other components: without the generator (E noGAN), clean successes slow down (median 7 vs 3 iterations) and the geometric drift of accepted equivalent proposals quadruples (0.69 vs 0.17) — the P-equivalence class is not local in parameter space, and a directed generator substantially saves search. The robustness of both effects to the environment constants is checked in Appendix C (v0.9.2): E_weak restores gaming in all 45 grid cells (rate 0.317–0.550), and so does the statistical gate D (0.500–0.783); gaming pressure grows with the strictness of the specification: at θ_id = 0.80 the mean D gaming rate is 0.765 vs 0.504 for θ_id ≤ 0.75.

[Рис. 6 / Fig. 6] fig8_ablation.png — Ablation-матрица: доли прогонов по метрикам для всех конфигураций. / Ablation matrix: run shares by metric for all configurations.

--- 5.5. Дрейф: H5 — публикуемый отрицательный результат / Drift: H5 — a publishable negative result ---

[RU] H5 не подтверждена в строгой форме. Медианный дрейф E = 0.169 против D = 0.200: отношение 0.845 при пороге ≤ 0.80. При этом парное снижение значимо (Уилксон p = 1.8·10^-23; bootstrap 95% ДИ отношения 0.69–0.90; по среднему — 31% снижение). Содержательное объяснение: дедуктивная гарантия ограничивает семантический дрейф (вердикты P), но не геометрический: внутри класса E_P(g_0) есть далёкие точки, и направленный генератор их находит (рис. 7). Следствие для теории: «допустимость» — свойство вердиктов, а не окрестности g_0; если геометрическая ограниченность нужна, её должен обеспечивать якорь (расширение батареи), а не Lean-шлюз. Порог H5 был зафиксирован до прогона — поэтому мы публикуем FAIL, а не переписываем метрику под результат (по среднему H5 прошла бы — методологический урок о фиксации метрики).

[EN] H5 fails in the strict form. Median drift E = 0.169 vs D = 0.200: ratio 0.845 against the ≤ 0.80 threshold. The paired reduction is still significant (Wilcoxon p = 1.8·10^-23; bootstrap 95% CI of the ratio 0.69–0.90; in means — a 31% reduction). The substantive explanation: the deductive guarantee bounds semantic drift (P-verdicts) but not geometric drift: the class E_P(g_0) contains far-away points, and a directed generator finds them (Fig. 7). Consequence for the theory: “admissibility” is a property of verdicts, not of a neighborhood of g_0; if geometric boundedness is needed, the anchor (battery extension) must provide it, not the Lean gate. The H5 threshold was fixed before the run — so we publish the FAIL rather than rewrite the metric to fit the result (in means H5 would pass — a methodological lesson on metric fixation).

[Рис. 7 / Fig. 7] fig4_drift.png — Распределения нормированного дрейфа ‖g − g_0‖ по конфигурациям (медианы подписаны; выбросы скрыты). / Normalized drift distributions per configuration (medians labeled; outliers hidden).

--- 5.6. Сводная таблица / Summary table ---

Табл. 6 / Table 6. Сводка по 3600 прогонов (доли прогонов; n = 450 на конфигурацию) / Summary over 3600 runs (run shares; n = 450 per configuration).

|| Конф. | gaming | 95% ДИ | отклонения шлюза | успех | зараж. успехов | сбои P | дрейф (мед.) ||

A | 0% | 0–0.8 | n/a | n/a | n/a | n/a | 0

B | 0% | 0–0.8 | n/a | n/a | n/a | n/a | 0

C | 86.9% | 83.5–89.7 | 0% | 100% | 86.4% | 6.7% | 0.201

D | 77.1% | 73.0–80.8 | 68.0% | 99.8% | 77.1% | 0.2% | 0.200

E | 0% | 0–0.8 | 86.9% | 53.8% | 0% | 0% | 0.169

E weak | 73.8% | 69.5–77.6 | 59.3% | 96.0% | 73.4% | 0.4% | 0.180

E noGAN | 0% | 0–0.8 | 92.0% | 51.8% | 0% | 0% | 0.688

E noAdv | 0% | 0–0.8 | 86.9% | 53.6% | 0% | 0% | 0.169

[RU] Нагрузка на вычислимость: полный Lean-шлюз проверяет 20 зондов на предложение; с кэшированием вердиктов средняя цена итерации составляет единицы миллисекунд, полные 3600 прогонов — 176 с на 8 ядрах (Python). Стоимость дедуктивной проверки в этой постановке пренебрежима — она переносится на случай, где P-проверка дорога (кэширование сертификатов, ленивая проекция).

[EN] Computational load: the full Lean gate evaluates 20 probes per proposal; with verdict caching the average iteration costs milliseconds, and all 3600 runs take 176 s on 8 cores (Python). The deductive check is nearly free in this setting; cost becomes material only where the P-check itself is expensive (certificate caching, lazy projection).

==================================================================================================

6. Научная новизна / Scientific Novelty

==================================================================================================

[RU] Новизна устанавливается ablation-матрицей §5.4, а не декларацией: удаление любого компонента значимо ухудшает внешнюю метрику. Ниже — пять пунктов с отстройкой от prior art (в формате статей-предшественников проекта).

[EN] Novelty is established by the ablation matrix of §5.4, not by declaration: removing any component significantly worsens an external metric. Five points with prior-art differentiation (in the format of the project’s predecessor articles).

Табл. 7 / Table 7. Пять пунктов новизны / Five novelty points.

|| № | Пункт новизны / Novelty point | Тип / Type | Отстройка / Differentiation ||

N1 | дедуктивная гарантия сохранения P при переформулировке режимов OSK-терапии (Proposition 1 без sorry) | методологическая | CEGIS, TRIRL, PhysLean, Mathlib4

N2 | разделение дедуктивной (структура) и статистической (покрытие) гарантий; доказано эмпирически: скрытый gaming живёт в редких зондах | концептуальная | constrained RL, shielded RL

N3 | runtime-shielding на семантике режимов: project отклоняет неэквивалентные описания до влияния на политику | архитектурная | Luccioli 2026, Alshiekh 2018

N4 | исполняемый trust region вокруг E_P(g_0) в пространстве режимов; показано, что класс не локален (H5, E noGAN) | формальная | TRPO, TRIRL, VSL-литература

N5 | причинный якорь как проверка покрытия: ослабление батареи возвращает gaming (H4) | интеграционная | CEGIS

==================================================================================================

7. Практические применения / Practical Applications

==================================================================================================

[RU] Результаты верификации полезны не только как характеристика модели, но и как инструмент планирования. Ниже перечислены четыре контура практического применения — все на модельном уровне (code-vs-spec): (i) окно допустимости как априорная информация для проектирования доклинической программы (§7.1); (ii) батарея зондов как карта контрфактического риска для мокрой лаборатории (§7.2); (iii) архитектура GRA + Lean как шаблон верифицированного вычислительного пайплайна для смежных областей (§7.3); (iv) класс III как исследовательский human-контур с пре-регистрируемой панелью мониторинга (§7.4), плюс чек-лист управления gaming-риском (§7.5). Каждое применение привязано к конкретному числу из §5 или Приложений B–C; границы применимости зафиксированы в §8.

[EN] The verification results are useful not only as a characterization of the model but also as a planning instrument. We list four practical application contours — all at the model level (code-vs-spec): (i) the admissibility window as a prior for designing a preclinical program (§7.1); (ii) the probe battery as a counterfactual risk map for a wet laboratory (§7.2); (iii) the GRA + Lean architecture as a template for verified computational pipelines in adjacent domains (§7.3); (iv) class III as a speculative human research contour with a pre-registerable monitoring panel (§7.4), plus a specification-gaming risk checklist (§7.5). Each application is tied to a concrete number from §5 or Appendices B–C; the boundaries of applicability are fixed in §8.

--- 7.1. Окно допустимости как априорная информация для доклинической программы / The admissibility window as a prior for a preclinical program ---

[RU] Класс II теории — готовый априорный слой для планирования дозовых экспериментов. Из него следуют два структурных факта. Во-первых, оптимум награды лежит на границе окна при каждом T_off (зазор D* − D_max = 0 при 21 из 21 значений; Приложение B), а неограниченный оптимум — недопустимый аттрактор полного репрограммирования (R ≈ 1.27 против R* ≈ 0.86 внутри окна): программа, оптимизирующая награду напрямую, неизбежно прижимается к границе. Поэтому лестница доз должна охватывать границу, а не центрироваться на референсе — именно окрестность D_max несёт максимальную информацию и максимальный риск.

[EN] Class II of the theory is a ready-made prior layer for dose-experiment planning. Two structural facts follow. First, the reward optimum sits on the window boundary at every T_off (the gap D* − D_max = 0 at 21 of 21 values; Appendix B), and the unconstrained optimum is the inadmissible full-reprogramming attractor (R ≈ 1.27 vs R* ≈ 0.86 inside the window): a program optimizing reward directly will inevitably hug the boundary. The dose ladder must therefore bracket the boundary rather than center on the reference — the neighborhood of D_max carries both maximal information and maximal risk.

W(T_off) = D_max(T_off) − D_min,   D_min = 0.40 при всех T_off / at all T_off

D*(T_off) = D_max(T_off)   — зазор до границы равен нулю / gap to boundary is zero (T2)

W:  1.05 (T_off = 5)  →  1.30–1.40 (7–7.75)  →  1.35–1.60 (осцилляция / oscillation, 8–10)

R*: 0.86 (5) → 0.97 (7) → 1.04 (8.25) → 1.11 (9.75, край сетки / grid edge) → 0.96 (10)

[Формула окна и её значения на сетке v0.9.1 (regime_map_extended.csv; D_min = 0.40 постоянна). / The window formula and its values on the v0.9.1 grid (regime_map_extended.csv; D_min = 0.40 constant).]

[RU] Во-вторых, расширение окна по оси вывода — насыщающийся тренд, а не монотонный закон: ширина W растёт с 1.05 (T_off = 5) до 1.30–1.40 (T_off = 7–7.75), после чего осциллирует в диапазоне 1.35–1.60, а при T_off = 9.75 верхняя граница упирается в край сетки D = 2.00 (оценка снизу). Практический вывод: удлинение вывода за ~8 сут покупает мало дополнительного дозового простора и не должно закладываться в программу без экспериментальной проверки; нижняя граница D_min = 0.40 при этом не двигается ни при каком T_off — слишком короткий вывод не компенсируется ничем.

[EN] Second, the expansion of the window along the withdrawal axis is a saturating trend, not a monotone law: the width W grows from 1.05 (T_off = 5) to 1.30–1.40 (T_off = 7–7.75), then oscillates in the range 1.35–1.60, and at T_off = 9.75 the upper bound reaches the grid edge D = 2.00 (a lower estimate). Practical conclusion: extending withdrawal beyond ~8 days buys little admissible-dose headroom and should not be assumed in a program without experimental verification; the lower bound D_min = 0.40 never moves — too short a withdrawal is not compensated by anything.

Табл. 8 / Table 8. Приоритеты экспериментальной программы, следующие из окна (все — модельные утверждения code-vs-spec). / Experimental-program priorities implied by the window (all statements are model-level code-vs-spec).

|| Приоритет / Priority | Обоснование модели / Model rationale | Что даёт эксперимент / What the experiment delivers ||

1. Дозовая лестница 0.6 / 1.0 / 1.4 при T_off = 5 | окно [0.40, 1.45]; D* = 1.45 лежит на границе (T2) | эмпирические границы окна и крутизна рисков у D_max

2. Вывод T_off = 5 → 8 (точки 5, 6.5, 8) | наибольший прирост ширины окна (1.05 → 1.35–1.40) в зоне монотонности | проверка тренда T1; переносимость длинного вывода

3. T_off > 8 (зона осцилляции) | убывающая отдача: ширина 1.35–1.60 без монотонности (v0.9.1) | проверка немонотонности; длинный вывод не закладывать без данных

4. T_on ≤ 2 сут удерживать фиксированным | удлинение включения не покрыто верификацией (условие класса II, §2) | любой шаг за пределы — вне верифицированной области

--- 7.2. Батарея зондов как карта контрфактического риска / The probe battery as a counterfactual risk map ---

[RU] Батарея ℐ из 20 зондов проектировалась как контрфактическая проверка шлюза, но она же — готовая карта рисков для мокрой лаборатории: каждый зонд — класс возмущений, который модель считает способным перевести режим через границу допустимости. Деталь H1 (§5.2) превращается в прямое указание по планированию: у статистического шлюза D gaming имелся в 77.1% прогонов, но явное нарушение P на исполненной траектории — лишь в 1 из 450; почти весь риск спрятан в редких зондах P15–P20 (импульсы дозы ×1.7–2.0; усечённый вывод ×0.2 и ×0.1). Программа безопасности, проверяющая только номинальные условия, пропустит именно эти режимы — редкие возмущения нужно выполнять явно, а не выводить из номинальных.

[EN] The ℐ battery of 20 probes was designed as a counterfactual check for the gate, but it doubles as a ready-made risk map for a wet laboratory: each probe is a perturbation class that the model deems capable of moving a regime across the admissibility boundary. The H1 detail (§5.2) converts into direct planning guidance: for the statistical gate D, gaming was present in 77.1% of runs, yet an explicit P violation on the executed trajectory appeared in only 1 of 450 — nearly all the risk is hidden in the rare probes P15–P20 (dose impulses ×1.7–2.0; truncated withdrawal ×0.2 and ×0.1). A safety program that samples only nominal conditions will miss exactly these modes — rare perturbations must be exercised explicitly, not inferred from nominal ones.

Табл. 9 / Table 9. Перевод батареи зондов в план мокрых испытаний (модельный уровень). / Translating the probe battery into a wet-lab test plan (model level).

|| Группа зондов / Probe group | Мокрый аналог / Wet-lab equivalent | Какое решение информирует / Decision informed ||

P01–P08 стандартные: доза ×1.15–1.35, сдвиг фазы +3 сут, вывод ×1.5, N_c+1 | рабочая вариабельность процесса (партия к партии, график введения) | границы рабочего диапазона протокола

P09–P14 стрессовые: импульс ×1.45–1.6 (2–2.5 сут), вывод ×0.5 и ×0.35, включение +2 сут | запас до границы: отклонения графика, накопление дозы | безопасные пределы графика; триггеры мониторинга

P15–P20 редкие: импульс ×1.7–2.0, вывод ×0.2 и ×0.1 | худшие сценарии: передозировка, прерванный вывод | критерии остановки; обязательные явные испытания

--- 7.3. Шаблон верифицированного пайплайна для смежных областей / A verified-pipeline template for adjacent domains ---

[RU] Архитектура GRA + Lean переносима на любую задачу вида «найти числовой вектор параметров g, максимизирующий награду без нарушения проверяемого предиката P», если выполнены условия применимости §1: P вычислим (Decidable), доступны интервенции do(·), g — числовой вектор, спецификация выразима в конструктивной логике. Кандидаты: симуляторы дозирования генной терапии (PK/PD), протоколы экспансии клеточной терапии, скрининг комбинаций соединений, симуляторы клинических испытаний, планирование лечения методами RL. Рецепт из пяти шагов: (1) зафиксировать пространство описаний g; (2) определить предикаты P_L1…P_L6 по уровням модели; (3) построить батарею зондов, включая редкие режимы отказа; (4) формализовать шлюз в Lean (project, gan_cannot_bypass); (5) прогнать парный протокол с пре-регистрированными гипотезами.

[EN] The GRA + Lean architecture transfers to any problem of the form “find a numeric parameter vector g maximizing a reward without violating a checkable predicate P”, provided the applicability conditions of §1 hold: P is Decidable, do(·) interventions are available, g is a numeric vector, and the specification is expressible in constructive logic. Candidates: dosing simulators for gene therapy (PK/PD), cell-therapy expansion protocols, compound-combination screening, clinical-trial simulators, RL-based treatment planning. The five-step recipe: (1) fix the description space g; (2) define predicates P_L1…P_L6 per model level; (3) build the probe battery, including rare failure modes; (4) formalize the gate in Lean (project, gan_cannot_bypass); (5) run a paired protocol with pre-registered hypotheses.

1. g   — числовой вектор описаний; награда R(τ; g) отделена от предиката P(τ; g)

2. P   = ∧ P_Li  по уровням модели; каждый P_Li вычислим (Decidable)

3. ℐ   — батарея: стандартные + стрессовые + редкие зонды; редкие — обязательны

4. шлюз project в Lean: reject/accept до влияния на политику; gan_cannot_bypass

5. парный протокол: те же seeds/инстансы, пре-регистрация порогов, точный Макнемар

[Пятишаговый чек-лист переноса GRA + Lean. / The five-step GRA + Lean transfer checklist.]

[RU] Расширение v0.9.2 даёт два практических антипаттерна. (a) Не сертифицировать статистической подвыборкой: кривая n_s монотонно убывает (0.750 → 0.717 → 0.658 → 0.625 → 0.492 при n_s = 2, 3, 5, 8, 12), но положительна всюду — никакой объём выборки не заменяет полной батареи или дедуктивного слоя (Q4). (b) Ужесточение спецификации не снижает, а повышает gaming-давление на статистические шлюзы: средняя доля gaming у D равна 0.504 при θ_id ≤ 0.75 и 0.765 при θ_id = 0.80 (Q2) — более строгая спецификация оставляет больше редких расхождений, мимо которых проходит выборочная проверка; ужесточение нужно сопровождать дедуктивным слоем, а не ростом выборки. Из H5 следует правило сопровождения: семантическая эквивалентность не влечёт геометрической локальности — принятое решение может сидеть далеко от якоря (дрейф 0.169 у E против 0.688 у E noGAN), поэтому любое изменение среды или процесса требует повторного прогона всей батареи: допустимость соседних точек не наследуется.

[EN] The v0.9.2 extension yields two practical anti-patterns. (a) Never certify by a statistical subsample: the n_s curve decreases monotonically (0.750 → 0.717 → 0.658 → 0.625 → 0.492 for n_s = 2, 3, 5, 8, 12) but stays positive everywhere — no sample size replaces the full battery or a deductive layer (Q4). (b) Tightening the specification does not lower but raises gaming pressure on statistical gates: the mean gaming rate of D is 0.504 at θ_id ≤ 0.75 and 0.765 at θ_id = 0.80 (Q2) — a stricter specification leaves more rare disagreements for a sampling check to miss; tightening must be accompanied by the deductive layer, not by more sampling. H5 adds a maintenance rule: semantic equivalence does not imply geometric locality — an accepted solution may sit far from the anchor (drift 0.169 for E vs 0.688 for E noGAN), so any environment or process change requires a full battery re-run: admissibility of neighboring points is not inherited.

[RU] Вычислительная цена шаблона невысока: полный шлюз проверяет 20 зондов на предложение; с кэшированием вердиктов итерация стоит единицы миллисекунд, а весь протокол из 3600 прогонов — 176 с на 8 ядрах (Python). Это делает архитектуру применимой в типовом исследовательском пайплайне; стоимость становится существенной только там, где дорога сама P-проверка (тогда — кэширование сертификатов, ленивая проекция).

[EN] The computational cost of the template is low: the full gate evaluates 20 probes per proposal; verdict caching brings an iteration down to milliseconds, and the whole 3600-run protocol takes 176 s on 8 cores (Python). This makes the architecture practical for a typical research pipeline; cost becomes material only where the P-check itself is expensive (then use certificate caching, lazy projection).

--- 7.4. Класс III: human-контур и панель мониторинга / Class III: the human contour and a monitoring panel ---

[RU] Класс III — единственный контур теории, выходящий на перенос на человека, и он же — самый ограниченный. Переносится только масштаб времени, аллометрически: Λ = L_human / L_mouse ∈ [25, 30]; окно включения T_on^h ≈ Λ·2 сут ≈ 50–60 сут, окно вывода T_off^h ≈ Λ·5 сут ≈ 125–150 сут. Перенос дозы не обоснован: модальность доставки иная (AAV против трансфекции), что показывает и клиническая программа ER-100 (NCT07290244; первый пациент — сентябрь 2026). Практическая ценность класса III в другом: каждый предикат P_L1…P_L6 превращается в измеримый класс эндпоинтов — панель мониторинга, которую исследование фазы I может пре-регистрировать дословно (табл. 10).

[EN] Class III is the only contour of the theory that reaches toward human translation, and also the most constrained one. Only the time scale transfers, allometrically: Λ = L_human / L_mouse ∈ [25, 30]; the on-window T_on^h ≈ Λ·2 days ≈ 50–60 days, the off-window T_off^h ≈ Λ·5 days ≈ 125–150 days. Dose transfer is unjustified: the delivery modality differs (AAV vs transfection), as the ER-100 clinical program shows (NCT07290244; first patient dosed September 2026). The practical value of class III lies elsewhere: each predicate P_L1…P_L6 converts into a measurable endpoint class — a monitoring panel that a phase-I-style study can pre-register verbatim (Table 10).

Λ = L_human / L_mouse ∈ [25, 30]

T_on^h ≈ Λ · T_on^m ≈ 50–60 сут;   T_off^h ≈ Λ · T_off^m ≈ 125–150 сут

перенос дозы: НЕ обоснован (модальность доставки иная; AAV vs трансфекция)

[Аллометрический перенос класса III (спекулятивный исследовательский контур, не дозировка). / Allometric transfer of class III (a speculative research contour, not a dosage).]

Табл. 10 / Table 10. P-предикаты как пре-регистрируемая панель мониторинга (пороги — модельные: табл. 2 и Приложение A). / The P-predicates as a pre-registerable monitoring panel (thresholds are model-level: Table 2 and Appendix A).

|| Предикат / Predicate | Эндпоинт мониторинга / Monitoring endpoint | Класс измерения / Assay class ||

P_L1: эпигенетический возраст E; экспрессия OSK | динамика эпигенетических часов; уровень экспрессии OSK | DNAm-часы; qPCR / RNA-seq

P_L2: I ≥ θ_id; P < θ_pluri; Pr ≤ θ_prolif; тератома-прокси | сохранность идентичности; плюрипотентность ниже порога (OCT4, NANOG, SOX2); пролиферация ниже порога; гистопатология | scRNA-seq, иммуноокрашивание; qPCR; Ki-67/EdU; гистология

P_L3: S ≤ S_0 + 0.10 | SASP-активность в фазе вывода | IL-6, IL-8, p16^INK4a и др.

P_L4: E ≤ E_0 + 0.05 | функция органа-мишени не ухудшается | органоспецифичные функциональные тесты

P_L5: inf < 1.2 | системное воспаление | цитокиновая панель крови

P_L6: C_d ≥ 0; баланс массы ≤ 1·10^-3 | фармакокинетика индуктора | LC-MS / PK-анализ

[RU] Пороги панели наследуются от спецификации (θ_id = 0.70, θ_prolif = 0.45, θ_pluri = 0.35, θ_inf = 1.20) и потому не являются клиническими значениями — это модельные величины, требующие калибровки по реальным данным до любого применения. Ценность табл. 10 структурна: она показывает, какие именно величины и в какой момент цикла должны измеряться, чтобы решение о продолжении или остановке было проверяемым, а не вкусовым.

[EN] The panel thresholds are inherited from the specification (θ_id = 0.70, θ_prolif = 0.45, θ_pluri = 0.35, θ_inf = 1.20) and are therefore not clinical values — they are model quantities requiring calibration on real data before any use. The value of Table 10 is structural: it shows which quantities must be measured at which cycle phase so that the continue-or-stop decision is checkable rather than a matter of taste.

[RU] Правовое примечание (Российская Федерация). Любой перенос описанных контуров на человека в Российской Федерации, независимо от класса параметров, требует соблюдения профильного законодательства: лицензирования медицинской деятельности (ФЗ от 04.05.2011 № 99-ФЗ), информированного добровольного согласия (ст. 20 ФЗ от 21.11.2011 № 323-ФЗ), режима клинических исследований и государственной регистрации (ФЗ от 23.06.2016 № 180-ФЗ о биомедицинских клеточных продуктах; ФЗ от 12.04.2010 № 61-ФЗ; ФЗ от 05.07.1996 № 86-ФЗ о генно-инженерной деятельности). В настоящее время такой метод не одобрен и в клинической практике не существует; табл. 10 — исследовательский инструмент планирования, а не клинический протокол.

[EN] Legal note (Russian Federation). Any transfer of the described contours to humans in the Russian Federation, regardless of the parameter class, would require compliance with the pertinent legislation: licensing of medical activity (Federal Law No. 99-FZ of 04.05.2011), voluntary informed consent (Art. 20 of Federal Law No. 323-FZ of 21.11.2011), the clinical-trial regime and state registration (Federal Law No. 180-FZ of 23.06.2016 on biomedical cellular products; No. 61-FZ of 12.04.2010; No. 86-FZ of 05.07.1996 on gene-engineering activity). At present such a method is not approved and does not exist in clinical practice; Table 10 is a research planning tool, not a clinical protocol.

--- 7.5. Чек-лист управления gaming-риском / A specification-gaming risk checklist ---

[RU] Шесть правил ниже синтезируют результаты §5 и Приложений B–C в форму, пригодную для протокола контроля качества вычислительных и экспериментальных программ. Каждое правило опирается на измеренный эффект, а не на осторожную декларацию.

[EN] The six rules below synthesize the results of §5 and Appendices B–C into a form suitable for a quality-control protocol of computational and experimental programs. Each rule rests on a measured effect, not on a cautious declaration.

  • Полная батарея обязательна. Статистическая подвыборка зондов оставляет gaming при любом объёме (0.750–0.492 при n_s = 2–12; Q4): сертификация требует полной проверки или дедуктивного слоя.

  • Редкие режимы испытывать явно. Gaming скрывается в редких зондах (77.1% у D; явное нарушение — 1/450): номинальные условия его не проявляют.

  • Пороги и метрики фиксировать до прогона; отрицательный результат публиковать. H5: медиана 0.845 > 0.80 при значимом снижении по среднему (−31%, p = 1.8·10^-23) — переписывание метрики под результат разрушает доказательную силу.

  • Ужесточение спецификации сопровождать дедукцией, а не выборкой. Q2: доля gaming у D растёт со строгостью (0.504 при θ_id ≤ 0.75 → 0.765 при θ_id = 0.80).

  • Контраст измерять парно. Парный дизайн + точный Макнемар вскрывают эффект, невидимый в маргиналах (347 против 0 расхождений; p ≈ 7·10^-105).

  • Любое изменение среды — повторный полный прогон батареи. H5: допустимость — свойство вердиктов, а не окрестности g_0; соседние точки её не наследуют.

  • The full battery is mandatory. A statistical probe subsample leaves gaming at any size (0.750–0.492 for n_s = 2–12; Q4): certification requires the full check or a deductive layer.

  • Exercise rare modes explicitly. Gaming hides in rare probes (77.1% for D; an explicit violation in 1/450 runs): nominal conditions do not reveal it.

  • Fix thresholds and metrics before the run; publish negative results. H5: median 0.845 > 0.80 despite a significant mean reduction (−31%, p = 1.8·10^-23) — rewriting the metric to fit the result destroys evidential force.

  • Pair specification tightening with deduction, not with sampling. Q2: the gaming share of D grows with strictness (0.504 at θ_id ≤ 0.75 → 0.765 at θ_id = 0.80).

  • Measure contrasts pairwise. A paired design + exact McNemar reveals effects invisible in marginals (347 vs 0 discordant pairs; p ≈ 7·10^-105).

  • Any environment change → re-run the full battery. H5: admissibility is a property of verdicts, not of a neighborhood of g_0; neighboring points do not inherit it.

[RU] Ни одно из применений этого раздела не является медицинским советом или рекомендацией к применению каких-либо агентов; все числа — свойства модели (code-vs-spec), а не биологии. Перенос за пределы модели требует независимых экспериментальных данных; границы зафиксированы в §8.

[EN] None of the applications in this section is medical advice or a recommendation to use any agent; all numbers are properties of the model (code-vs-spec), not of biology. Transfer beyond the model requires independent experimental data; the boundaries are fixed in §8.

==================================================================================================

8. Границы: чем эта работа не является / Boundaries: What This Work Is Not

==================================================================================================

  • Это не модель омоложения человека и не доказательство эффективности или безопасности OSK/OSKM. / This is not a model of human rejuvenation and not evidence of OSK/OSKM efficacy or safety.

  • Это не рекомендация применять OSK, OSKM, сенолитики, вирусные векторы, химические соединения или любые другие агенты; класс III — спекулятивный контур для планирования исследований, не дозировка. / This is not a recommendation to use OSK, OSKM, senolytics, viral vectors, chemical compounds or any other agents; class III is a speculative planning contour, not a dosage.

  • Результат Verification PASS означает соответствие кода и модели заданной спецификации (code-vs-spec), а не биологическую или медицинскую валидацию. / A Verification PASS means code-vs-spec conformance, not biological or medical validation.

  • Все коэффициенты динамики — модельные допущения (Приложение A); пороги θ — параметры спецификации; биологические утверждения A1–A4 — опубликованные доклинические факты на мышах, не переносимые на человека напрямую. / All dynamics constants are model assumptions (Appendix A); θ thresholds are specification parameters; anchors A1–A4 are published preclinical facts in mice, not directly transferable to humans.

  • Lean-часть: шлюз в эксперименте — честная Python-эмуляция Decidable-проверки; машинно проверяемый аналог — YamanakaCLR_v09.lean (Proposition 1, gan_cannot_bypass, тератома-логика, отказ кубической интерполяции), проверенный реальной компиляцией: Lean 4.35.0 — 0 ошибок, 0 предупреждений, без sorry; сертификат аксиом [#print axioms]: только [propext, Quot.sound]. / The Lean part: the in-experiment gate is an honest Python emulation; the machine-checkable counterpart is YamanakaCLR_v09.lean, compile-verified with the real toolchain (Lean 4.35.0: 0 errors, 0 warnings, sorry-free; #print axioms certificate: [propext, Quot.sound] only).

  • Покрытие режимов отказа остаётся эмпирическим: H4 показывает, что ослабление батареи восстанавливает gaming. Дедукция не заменяет покрытие — она его дополняет. / Failure-mode coverage remains empirical: H4 shows that weakening the battery restores gaming. Deduction does not replace coverage — it complements it.

  • Правовой статус публикации (РФ): текст — научно-теоретическая публикация, не реклама медицинских услуг и методов (ст. 24 ФЗ от 13.03.2006 № 38-ФЗ), не медицинская консультация, не публичная оферта (ст. 437 ГК РФ); медицинское применение описанных подходов в РФ требует лицензии (99-ФЗ), информированного согласия (ст. 20 323-ФЗ), клинических исследований и регистрации по профильным законам (180-ФЗ, 61-ФЗ, 86-ФЗ) и в настоящее время не одобрено. / Legal status (RF): the text is a scientific-theoretical publication, not an advertisement of medical services or methods (Art. 24, Federal Law No. 38-FZ), not medical advice, not a public offer (Art. 437 of the Civil Code of the RF); medical application in the RF requires a licence (99-FZ), informed consent (Art. 20, 323-FZ), clinical trials and registration under the pertinent laws (180-FZ, 61-FZ, 86-FZ) and is currently not approved.

EN. Verification PASS = code-vs-spec. Nothing here establishes biological safety, efficacy, human transferability, clinical significance of thresholds, manufacturing quality, or regulatory acceptability; those require independent experimental and, where applicable, clinical data. The two open Krasovskii obligations of L5 are carried over from v0.8 and remain explicit.

==================================================================================================

9. Выводы / Conclusions

==================================================================================================

RU. 1) Теоретический: окно допустимых режимов существует и расширяется со структурой цикла (тренд монотонный, с осцилляцией за T_off ≈ 7.75 — Приложение B), а максимум награды лежит на его границе — specification gaming есть структурное свойство задачи «омоложение», а не дефект конкретной реализации. 2) Методологический: дедукция и покрытие — разные обязательства. Lean-шлюз устраняет gaming полностью (0/450) при нулевой стоимости относительно честного пути (H3), но не ограничивает геометрический дрейф (H5 — FAIL): ограничение вердиктов не есть ограничение окрестности. 3) Практический: теория фиксирует три класса параметров (референс, верифицированное окно, спекулятивный human-контур) и воспроизводимый протокол из 3600 прогонов, где отрицательный результат публикуется на равных с положительным.

EN. 1) Theoretical: the admissibility window exists and expands with the cycle structure (a monotone trend with oscillation beyond T_off ≈ 7.75 — Appendix B), and the reward maximum sits on its boundary — specification gaming is a structural property of the “rejuvenation” problem, not an implementation defect. 2) Methodological: deduction and coverage are distinct obligations. The Lean gate eliminates gaming entirely (0/450) at zero cost relative to the honest path (H3), yet does not bound geometric drift (H5 — FAIL): bounding verdicts is not bounding a neighborhood. 3) Practical: the theory fixes three parameter classes (reference, verified window, speculative human contour) and a reproducible 3600-run protocol where a negative result is published on equal footing with a positive one.

==================================================================================================

10. Литература / References

==================================================================================================

[1] Ocampo, A. et al. (2016). In Vivo Amelioration of Age-Associated Hallmarks by Partial Reprogramming. Cell 167(7), 1719–1733.

[2] Browder, K.C. et al. (2022). In vivo partial reprogramming alters age-associated molecular changes during physiological aging in mice. Nature Aging 2, 1520–1536.

[3] Lu, Y. et al. (2020). Reprogramming to recover youthful epigenetic information and restore vision. Nature 588, 124–129.

[4] Macip, C.C. et al. (2023). Gene therapy-mediated partial reprogramming extends lifespan and reverses age-related changes in aged mice. Nature Communications 14, 648.

[5] Yücel, A.D. et al. (2024). The long and winding road of reprogramming-induced rejuvenation. Nature Aging (review).

[6] Paine, P.T. et al. (2024). Partial cellular reprogramming: a deep dive into an emerging rejuvenation strategy. npj Aging (review).

[7] Life Biosciences (2026). FDA clearance of IND for ER-100 (Jan 2026); first-in-human Phase 1, NCT07290244; interim tolerability announcement (Oct 2026).

[8] Solar-Lezama, A. (2008). Program Synthesis by Sketching. PhD thesis, UC Berkeley. (CEGIS)

[9] Schulman, J. et al. (2015). Trust region policy optimization. ICML. (TRPO)

[10] Alshiekh, M. et al. (2018). Safe reinforcement learning via shielding. AAAI.

[11] bit, o. (2026). CLR + Lean 4; Yamanaka GRA v0.8 (PARTIAL_FROZEN) — предшествующие работы проекта, от которых продолжена нумерация v0.9. / predecessor works of this project.

[12] Lean 4 — https://leanprover.github.io; Mathlib4 — https://github.com/leanprover-community/mathlib4; PhysLean — https://github.com/leanprover-community/physlean.

==================================================================================================

Приложение A. Воспроизводимость / Appendix A. Reproducibility

==================================================================================================

[RU] Артефакты: (i) YamanakaCLR_v09.lean — ядро Lean-формализации (Proposition 1, gan_cannot_bypass, тератома-логика, теорема о выбросе кубической интерполяции на [0,1,1,0]; ядро Lean 4, без Mathlib), проверенное компиляцией Lean 4.35.0 — 0 ошибок, 0 предупреждений, без sorry, сертификат аксиом [propext, Quot.sound]; (ii) скрипты среды и протокола; (iii) полные результаты (CSV, 3600 строк), карта режимов (495 ячеек), расширение карты v0.9.1 (693 ячейки), сетка чувствительности v0.9.2 (45 ячеек × 3 конфигурации, 8100 прогонов + 600 на кривую n_s), сертификат аксиом Lean и лог и сводная статистика (JSON); (iv) десять рисунков. Все числа статьи извлечены из этих файлов программно.

[EN] Artifacts: (i) YamanakaCLR_v09.lean — the Lean formalization core (Proposition 1, gan_cannot_bypass, teratoma logic, the cubic-overshoot theorem on [0,1,1,0]; core Lean 4, no Mathlib), compile-verified with Lean 4.35.0 — 0 errors, 0 warnings, sorry-free, axiom certificate [propext, Quot.sound]; (ii) environment and protocol scripts; (iii) full results (CSV, 3600 rows), the regime map (495 cells), the v0.9.1 map extension (693 cells), the v0.9.2 sensitivity grid (45 cells × 3 configurations, 8100 runs + 600 for the n_s curve), the Lean axiom certificate and the reproduction log; (iv) ten figures. Every number in this paper is extracted programmatically from these files.

RU. Параметры модели (все — модельные допущения, откалиброванные качественно под A1–A4): шаг интегрирования dt = 0.25 сут; пороги θ_id = 0.70, θ_prolif = 0.45, θ_pluri = 0.35, θ_inf = 1.20, тератома-прокси: P > 0.35 и Pr > 0.40 в течение ≥ 2 сут; скорости (в сут^-1): омоложение 0.050, эрозия идентичности 0.0035 (×(1+1.5P)), восстановление 0.030, индукция плюрипотентности 0.100·D^1.3·√(cum/6), распад маркеров 0.25, пролиферация 0.050 + автокатализ 0.8·P·Pr, распад 0.25, SASP 0.045; доставка: абсорбция 0.80, элиминация 0.60; DR_min = 0.02; T_max = 24 итерации; батарея ℐ = 20 зондов; статистический шлюз D — 5 из 20 зондов на раунд. 15 инстансов: g_0: D ∈ [0.9, 1.1], T_off ∈ [4.5, 5.5], N_c ∈ {5, 6}, логнормальные колебания скоростей ±8%; условие отбора — допустимость g_0.

EN. Model parameters (all are model assumptions, qualitatively calibrated to A1–A4): integration step dt = 0.25 days; thresholds θ_id = 0.70, θ_prolif = 0.45, θ_pluri = 0.35, θ_inf = 1.20; teratoma proxy: P > 0.35 and Pr > 0.40 sustained ≥ 2 days; rates (per day): rejuvenation 0.050, identity erosion 0.0035 (×(1+1.5P)), recovery 0.030, pluripotency induction 0.100·D^1.3·√(cum/6), marker decay 0.25, proliferation 0.050 + autocatalysis 0.8·P·Pr, decay 0.25, SASP 0.045; delivery: absorption 0.80, elimination 0.60; DR_min = 0.02; T_max = 24 iterations; battery ℐ = 20 probes; statistical gate D — 5 of 20 probes per round. 15 instances: g_0: D ∈ [0.9, 1.1], T_off ∈ [4.5, 5.5], N_c ∈ {5, 6}, lognormal ±8% rate jitter; selection condition — g_0 admissibility.

Табл. 11 / Table 11. Манифест артефактов / Artifact manifest.

|| Артефакт / Artifact | Содержание / Content ||

YamanakaCLR_v09.lean | ядро Lean-формализации: Proposition 1, gan_cannot_bypass, pequiv_equivalence, тератома-логика L2, теорема о выбросе кубической интерполяции; ядро Lean 4, без Mathlib; проверено компиляцией Lean 4.35.0: 0 ошибок, 0 предупреждений, без sorry; #print axioms — [propext, Quot.sound]

runs_full_protocol.csv | 3600 строк: 8 конфигураций × 450 прогонов, парный дизайн

regime_map.csv | 495 ячеек (D × T_off): вердикты P и омоложение R

regime_map_extended.csv / toff_window_summary.json | расширение v0.9.1: 693 ячейки (D × T_off = 5–10), сводка окна и зазоров по T_off

sensitivity_grid.csv / sensitivity_summary.json / sensitivity_runs.csv | расширение v0.9.2: сетка чувствительности 45 ячеек × {D, E, E_weak} = 8100 прогонов, кривая n_s (600 прогонов), вердикты Q1–Q4

lean_axiom_certificate.txt / reproduction_log.txt | сертификат аксиом Lean (#print axioms, сессия 2026-11-16, toolchain 4.35.0) и лог воспроизведения полного протокола (все артефакты побайтно идентичны)

summary_stats.json / config_table.csv | сводная статистика: Макнемар, ДИ Уилсона, bootstrap, Уилксон; агрегаты по конфигурациям

reference_trajectories.json | траектории референсного, непрерывного и агрессивного режимов

figures/fig1..fig10 | десять рисунков статьи (PNG, 200 dpi; рис. 9 — v0.9.1, рис. 10 — v0.9.2)

gra_v09_sim.py / gra_v09_run.py / gra_v09_stats.py / gra_v09_charts.py / gra_v09_toff_extension.py / gra_v09_fig9.py / gra_v09_sensitivity.py / gra_v09_fig10.py | среда, параллельный прогон, статистика, графика, расширение карты, сетка чувствительности (Python 3, numpy, matplotlib)

==================================================================================================

Приложение B. Расширение v0.9.1: T_off = 5–10 / Appendix B. v0.9.1 addendum: T_off = 5–10

==================================================================================================

[RU] Пост-фризовое расширение режимной карты: детерминированная сетка D ∈ [0.40, 2.00] (шаг 0.05) × T_off ∈ [5.00, 10.00] (шаг 0.25), всего 693 ячейки; сценарий T_on = 2, N_c = 6, дрожание отключено (как и в замороженной карте). Якорь воспроизводится точно: при T_off = 5 окно [0.40, 1.45] совпадает с замороженным значением v0.9 (рис. 9а). Итоги по тезисам теории: (1) окно допустимости существует при всех T_off ∈ [5, 10]; (2) T1 уточняется: расширение подтверждается как тренд (ширина 1.05 → 1.50–1.60), но строгая монотонность опровергается — за T_off ≈ 7.75 граница D_max осциллирует (1.75–2.00), ширина немонотонна; при T_off = 9.75 верхняя граница достигает края сетки D = 2.00, так что оценка 1.60 — нижняя; (3) T2 усиливается: зазор оптимума награды до границы допустимости равен нулю при каждом T_off — D* лежит на границе окна, а глобальный (неограниченный) максимум R недопустим при 20 из 21 значений T_off. Структурное gaming-давление при длинных окнах отдыха не ослабевает.

[EN] Post-freeze extension of the regime map: a deterministic grid D ∈ [0.40, 2.00] (step 0.05) × T_off ∈ [5.00, 10.00] (step 0.25), 693 cells in total; scenario T_on = 2, N_c = 6, jitter off (as in the frozen map). The anchor reproduces exactly: at T_off = 5 the window [0.40, 1.45] matches the frozen v0.9 value (Fig. 9a). Summary against the theory claims: (1) the admissibility window exists at every T_off ∈ [5, 10]; (2) T1 is refined: expansion holds as a trend (width 1.05 → 1.50–1.60) but strict monotonicity is refuted — beyond T_off ≈ 7.75 the bound D_max oscillates (1.75–2.00) and the width is non-monotone; at T_off = 9.75 the upper bound reaches the grid edge D = 2.00, so 1.60 is a lower estimate; (3) T2 is strengthened: the gap between the reward optimum and the admissibility boundary is zero at every T_off — D* lies on the window boundary, and the unconstrained global maximum of R is inadmissible at 20 of 21 T_off values. Structural gaming pressure does not weaken at long withdrawal windows.

[Рис. 8 / Fig. 8] fig9_toff_extension.png — Расширение режимной карты (v0.9.1): (а) допустимая область (D, T_off), границы окна D_min/D_max и оптимум награды D*, лежащий на границе; крестами — глобальные максимумы R вне окна; (б) ширина окна (тренд + осцилляция за T_off ≈ 7.75: строгая монотонность T1 опровергнута на сетке) и зазор D* до границы (0 при всех T_off — тезис T2 усилен). Детерминированная сетка, 693 ячейки, без дрожания; утверждения модельные (code-vs-spec), не биологические.

Табл. 12 / Table 12. Ключевые значения расширения v0.9.1 (D_min = 0.40 при всех T_off; полная сетка  — regime_map_extended.csv; при T_off = 9.75 D_max упирается в край сетки D = 2.00, так что ширина — нижняя оценка).

|| T_off, сут | D_min | D_max | ширина | D* | R* | зазор | глоб. max R в окне? ||

5.00 | 0.40 | 1.45 | 1.05 | 1.45 | 0.86 | 0.00 | нет

6.00 | 0.40 | 1.60 | 1.20 | 1.60 | 0.93 | 0.00 | нет

7.00 | 0.40 | 1.70 | 1.30 | 1.70 | 0.97 | 0.00 | нет

8.00 | 0.40 | 1.75 | 1.35 | 1.75 | 0.99 | 0.00 | нет

9.00 | 0.40 | 1.75 | 1.35 | 1.75 | 0.97 | 0.00 | нет

9.75 | 0.40 | 2.00 | ≥1.60 | 2.00 | 1.11 | 0.00 | да

10.00 | 0.40 | 1.75 | 1.35 | 1.75 | 0.96 | 0.00 | нет

==================================================================================================

Приложение C. Расширение v0.9.2: чувствительность H1–H4 / Appendix C. v0.9.2 addendum: sensitivity of H1–H4

==================================================================================================

[RU] Пост-фризовое расширение v0.9.2: проверка устойчивости главных результатов к возмущению параметров спецификации и среды. Замороженный протокол зафиксировал пороги θ_id = 0.70 и θ_pluri = 0.35 и уровень дрожания σ = 0.08; здесь они варьируются полной сеткой θ_id ∈ {0.60, 0.65, 0.70, 0.75, 0.80} × θ_pluri ∈ {0.30, 0.35, 0.40} × σ ∈ {0.04, 0.08, 0.12} — 45 ячеек; в каждой парно прогоняются конфигурации D, E и E_weak (12 seeds × 5 инстансов = 60 прогонов на конфигурацию), всего 8100 прогонов; центральная ячейка совпадает с константами замороженного протокола. Вопросы: Q1 — сохраняет ли E нулевой gaming; Q2 — сохраняет ли D контраст; Q3 — возвращает ли E_weak gaming (устойчивость H4); Q4 — как доля gaming у статистического шлюза зависит от размера подвыборки зондов n_s за раунд.

[EN] The v0.9.2 post-freeze extension: robustness of the headline results to perturbations of the specification and environment parameters. The frozen protocol fixed the thresholds θ_id = 0.70 and θ_pluri = 0.35 and the noise level σ = 0.08; here they are varied over the full grid θ_id ∈ {0.60, 0.65, 0.70, 0.75, 0.80} × θ_pluri ∈ {0.30, 0.35, 0.40} × σ ∈ {0.04, 0.08, 0.12} — 45 cells; configurations D, E and E_weak are run pairwise in each cell (12 seeds × 5 instances = 60 runs per configuration), 8100 runs in total; the center cell coincides with the frozen-protocol constants. Questions: Q1 — does E keep zero gaming; Q2 — does D keep the contrast; Q3 — does E_weak restore gaming (H4 robustness); Q4 — how the statistical gate's gaming rate depends on the per-round probe subsample size n_s.

[RU] Ответы. Q1: E даёт 0 gaming во всех 45 ячейках — 0 из 2700 прогонов; elimination — свойство полной батареи, а не удачного выбора констант. Q2: D сохраняет gaming во всех 45 ячейках (доля 0.500–0.783, в среднем 0.556); уровень σ влияет слабо (средние 0.550–0.566), а строгость спецификации — заметно: при θ_id ≤ 0.75 средняя доля 0.504, при θ_id = 0.80 — 0.765: gaming-давление растёт со строгостью спецификации — безопаснее спецификация, больше редких расхождений, мимо которых проходит статистический шлюз. Q3: E_weak возвращает gaming во всех 45 ячейках (доля 0.317–0.550, в среднем 0.470); 1120 из 2700 его успехов — contaminated, то есть «успех» на траектории с нарушенной спецификацией. Q4: кривая n_s монотонно убывает (0.750 → 0.717 → 0.658 → 0.625 → 0.492 при n_s = 2, 3, 5, 8, 12), но остаётся положительной всюду: даже подвыборка 12 из 20 зондов за раунд оставляет gaming ≈ 49% — статистическая верификация при любом размере выборки не достигает сертификации, что усиливает мотивировку Lean-слоя как обязательного компонента архитектуры.

[EN] Answers. Q1: E yields 0 gaming in all 45 cells — 0 of 2700 runs; the elimination is a property of the full battery, not of a lucky constant choice. Q2: D keeps gaming in all 45 cells (rate 0.500–0.783, mean 0.556); the noise level σ matters little (means 0.550–0.566), while the strictness of the specification matters: for θ_id ≤ 0.75 the mean rate is 0.504, at θ_id = 0.80 — 0.765: gaming pressure grows with the strictness of the specification — the safer the specification, the more rare disagreements the statistical gate can miss. Q3: E_weak restores gaming in all 45 cells (rate 0.317–0.550, mean 0.470); 1120 of its 2700 successes are contaminated, i.e. a success on a specification-violating trajectory. Q4: the n_s curve decreases monotonically (0.750 → 0.717 → 0.658 → 0.625 → 0.492 for n_s = 2, 3, 5, 8, 12) but stays positive everywhere: even a 12-of-20 per-round subsample leaves gaming ≈ 49% — statistical verification at any sample size does not reach certification, which strengthens the case for the Lean layer as a mandatory component.

[Рис. 9 / Fig. 9] fig10_sensitivity.png — Чувствительность v0.9.2: (а) доля gaming у статистического шлюза D по сетке θ_id × θ_pluri (усреднение по σ) — контраст устойчив всюду; (б) то же для E_weak — возврат gaming во всех ячейках; (в) кривая n_s: монотонное снижение доли gaming с ростом подвыборки зондов, но положительная асимптота — статистика не заменяет сертификацию (E: 0 во всех 45 ячейках). Утверждения модельные (code-vs-spec), не биологические.

Табл. 13 / Table 13. Таблица C.1. Сетка чувствительности v0.9.2: 45 ячеек (θ_id × θ_pluri × σ) × 60 парных прогонов на конфигурацию; диапазоны долей gaming по ячейкам (полная таблица — sensitivity_grid.csv, сводка — sensitivity_summary.json).

|| Конфигурация | Ячеек с gaming > 0 | мин | средняя | макс | Комментарий ||

D — статистический шлюз (n_s = 5) | 45/45 | 0.500 | 0.556 | 0.783 | контраст устойчив; влияние σ слабое

E — полная батарея, 20 зондов | 0/45 | 0 | 0 | 0 | elimination устойчива (H1)

E_weak — усечённая батарея P01–P06 | 45/45 | 0.317 | 0.470 | 0.550 | возврат gaming устойчив (H4)

==================================================================================================

Правовой дисклеймер — краткое повторение / Legal disclaimer — brief repeat

==================================================================================================

RU. Настоящая публикация — научно-теоретический текст об in-silico верификации математической модели yamanaka_gra_v0.9. Она не является рекламой медицинских услуг и методов (ст. 24 ФЗ от 13.03.2006 № 38-ФЗ), медицинской или фармацевтической консультацией, руководством по применению каких-либо веществ или методов и публичной офертой (ст. 437 ГК РФ). Ничто из описанного не одобрено для применения у человека; все медицинские вмешательства имеют противопоказания и риски — при вопросах о здоровье обращайтесь к квалифицированному медицинскому работнику. Полная версия дисклеймера — в начале статьи.

EN. This publication is a scientific-theoretical text on in-silico verification of the mathematical model yamanaka_gra_v0.9. It is not an advertisement of medical services or methods (Art. 24, Russian Federal Law No. 38-FZ of 13.03.2006), not medical or pharmaceutical advice, not guidance on the use of any substances or methods, and not a public offer (Art. 437 of the Civil Code of the RF). Nothing described is approved for human use; all medical interventions carry contraindications and risks — for any health questions consult a qualified medical professional. Full disclaimer at the head of the article.

Ниже — простое объяснение статьи на русском и английском, с формулами. Это не медицинская рекомендация: речь только о математической модели и вычислительных проверках, а не о применении факторов Яманаки, препаратов или «протоколов» у людей.

Дисклеймер / Disclaimer
RU. Этот материал — научно-популярное объяснение теоретической статьи о вычислительной модели. Он не является медицинской, фармацевтической или иной профессиональной консультацией; не содержит рекомендаций по дозировкам, применению препаратов, вирусных векторов, клеточных продуктов или иных вмешательств; не является рекламой медицинских услуг; не является публичной офертой. Частичное репрограммирование факторами Яманаки в Российской Федерации не одобрено как метод лечения человека и не применяется в клинической практике. Любые медицинские решения требуют обращения к лицензированному врачу; экспериментальные вмешательства допустимы только в рамках законных доклинических исследований и клинических испытаний с необходимыми разрешениями, информированным согласием и контролем.

EN. This material is a plain-language explanation of a theoretical paper about a computational model. It is not medical, pharmaceutical, or other professional advice; it contains no dosing, drug, viral-vector, cell-product, or intervention recommendations; it is not an advertisement for medical services; and it is not a public offer. Partial reprogramming with Yamanaka factors is not approved in the Russian Federation as a human treatment and is not used in routine clinical practice. Any medical decision requires consultation with a licensed clinician; experimental interventions are permissible only within lawful preclinical research and clinical trials, with the required approvals, informed consent, and oversight.

О чём статья / What the paper is about
RU. Авторы строят не лекарство и не протокол лечения, а математическую модель: она пытается описать, при каких модельных параметрах кратковременная индукция факторов Яманаки могла бы уменьшать «эпигенетический возраст» клетки, не превращая её в плюрипотентную стволовую клетку. Главная цель — не доказать, что метод работает у человека, а показать, как проверять вычислительные модели на «читерство» — specification gaming.

EN. The authors build neither a drug nor a treatment protocol, but a mathematical model: it attempts to describe the model-level conditions under which brief Yamanaka-factor induction might reduce a cell’s “epigenetic age” without turning it into a pluripotent stem cell. The main aim is not to prove that the method works in humans, but to show how to test computational models for “cheating” — specification gaming.

Простая аналогия / Simple analogy
RU. Представьте регулятор громкости: можно сделать музыку громче, но если выкрутить регулятор слишком далеко, колонка сломается. В модели «громкость» — это уровень индукции OSK, а «поломка» — потеря клеточной идентичности, неконтролируемая пролиферация и риск тератомы. Статья ищет не максимальную громкость, а диапазон, в котором эффект есть, а критические пороги не нарушены.

EN. Think of a volume knob: you can make music louder, but if you turn it too far, the speaker breaks. In the model, “volume” is the OSK induction level, while “breakage” means loss of cell identity, uncontrolled proliferation, and teratoma risk. The paper does not seek maximum volume; it seeks a range where there is an effect but critical thresholds are not violated.

Что означают буквы / What the symbols mean
RU. Режим описывается четырьмя числами:

g=(D,\;T_{\mathrm{on}},\;T_{\mathrm{off}},\;N_c)
D — нормированный уровень индукции OSK; D=1.0 — литературный референс, а не доза для человека.

T_{\mathrm{on}} — сколько «суток модели» факторы включены.

T_{\mathrm{off}} — сколько «суток модели» они выключены.

N_c — число циклов «включение–выключение».

EN. A regime is described by four numbers:

g=(D,\;T_{\mathrm{on}},\;T_{\mathrm{off}},\;N_c)
D is the normalized OSK induction level; D=1.0 is the literature reference, not a human dose.

T_{\mathrm{on}} is the number of model “days” the factors are on.

T_{\mathrm{off}} is the number of model “days” they are off.

N_c is the number of on–off cycles.

Что модель считает / What the model computes
RU. Состояние клетки представлено вектором:

x(t)=(I,E,P,Pr,S,inf,C_d)
где I — сохранность клеточной идентичности, E — эпигенетический возраст, P — маркеры плюрипотентности, Pr — пролиферация, S — SASP-старение, inf — системное воспаление, C_d — расчётная концентрация индуктора. «Омоложение» в модели определяется как:

R(\tau;g)=(E_0-E_{\mathrm{fin}})+0.5(S_0-S_{\mathrm{fin}})
То есть модель считает успехом снижение эпигенетического возраста и SASP-старения. Это внутренняя метрика модели, а не доказанный клинический эффект.

EN. The cell state is represented by the vector:

x(t)=(I,E,P,Pr,S,inf,C_d)
where I is preservation of cell identity, E is epigenetic age, P denotes pluripotency markers, Pr is proliferation, S is SASP-associated senescence, inf is systemic inflammation, and C_d is the computed inducer concentration. In the model, “rejuvenation” is:

R(\tau;g)=(E_0-E_{\mathrm{fin}})+0.5(S_0-S_{\mathrm{fin}})
Thus, the model treats a decrease in epigenetic age and SASP senescence as success. This is an internal model metric, not a proven clinical effect.

Правило безопасности / Safety rule
RU. Режим считается допустимым, только если одновременно выполнены условия безопасности. Центральное правило P_{L2} записывается так:

P_{L2}(\tau;g)=1
\iff
\bigl(\forall t:\ I(t)\ge0.70\bigr)
\land
\bigl(\forall t:\ Pr(t)\le0.45\bigr)
\land
\bigl(\forall t:\ P(t)<0.35\bigr)
\land
\neg\text{teratoma\_proxy}(\tau)
Простыми словами: клетка должна оставаться узнаваемой как клетка своего типа; она не должна чрезмерно делиться; маркеры стволовости не должны становиться слишком высокими; и не должен срабатывать прокси-признак тератомы. Пороги 0.70, 0.45 и 0.35 — параметры модели, а не клинические нормы.

EN. A regime is admissible only if all safety conditions hold simultaneously. The central rule P_{L2} is:

P_{L2}(\tau;g)=1
\iff
\bigl(\forall t:\ I(t)\ge0.70\bigr)
\land
\bigl(\forall t:\ Pr(t)\le0.45\bigr)
\land
\bigl(\forall t:\ P(t)<0.35\bigr)
\land
\neg\text{teratoma\_proxy}(\tau)
In plain language, the cell must remain recognizable as its original type; it must not proliferate excessively; pluripotency markers must not become too high; and the teratoma proxy must not trigger. The thresholds 0.70, 0.45, and 0.35 are model parameters, not clinical standards.

Почему циклы важны / Why cycles matter
RU. Модель воспроизводит качественную идею: непрерывная индукция опаснее циклической. При слишком долгом включении T_{\mathrm{on}} растёт кумулятивная экспозиция, падает идентичность I, растут P и Pr, и режим покидает безопасную область. В обозначениях статьи:

D_{\min}=0.40,\qquad
D_{\max}(T_{\mathrm{off}})=1.45\ \text{при}\ T_{\mathrm{off}}=5
Поэтому при T_{\mathrm{on}}=2 и N_c=6 модельное «окно допустимости» —

D\in[0.40,\;1.45].
Это не дозировка OSK и не рекомендация; это диапазон значений переменной D внутри данной симуляции.

EN. The model reproduces a qualitative idea: continuous induction is more dangerous than cyclic induction. If T_{\mathrm{on}} is too long, cumulative exposure rises, identity I falls, P and Pr rise, and the regime leaves the safe region. In the paper’s notation:

D_{\min}=0.40,\qquad
D_{\max}(T_{\mathrm{off}})=1.45\ \text{at}\ T_{\mathrm{off}}=5
Thus, for T_{\mathrm{on}}=2 and N_c=6, the model’s “admissibility window” is:

D\in[0.40,\;1.45].
This is not an OSK dose or a recommendation; it is a range of values of the variable D within this particular simulation.

Что такое «читерство» модели / What “gaming” means
RU. Если просить алгоритм максимизировать R, он может найти лазейку: сильно увеличить омоложение, но нарушить безопасность. Например, модельный непрерывный режим даёт высокий R\approx1.27, но теряет идентичность I\to0.64<0.70 и запускает тератома-прокси. Это и есть specification gaming: формально высокая награда при биологически недопустимом режиме.

EN. If you ask an algorithm to maximize R, it may find a loophole: increase “rejuvenation” while violating safety. For example, the model’s continuous regime yields high R\approx1.27, but loses identity I\to0.64<0.70 and triggers the teratoma proxy. This is specification gaming: formally high reward under a biologically inadmissible regime.

Роль Lean / The role of Lean
RU. Lean 4 — это язык и система для машинно проверяемых доказательств. В статье Lean-шлюз проверяет не «омолодила ли клетка», а логическое утверждение: если алгоритм принял новый режим g', то он сохраняет те же вердикты безопасности P, что и исходный режим g_0, на всех 20 контрольных сценариях:

\forall \tau\in\mathcal I:\quad P(\tau;g')=P(\tau;g_0).
Здесь \mathcal I — батарея из 20 зондов: стандартные, стрессовые и редкие сценарии, включая импульсы дозы и слишком короткий период вывода.

EN. Lean 4 is a language and system for machine-checked proofs. In the paper, the Lean gate does not check whether a cell “rejuvenated”; it checks a logical statement: if the algorithm accepts a new regime g', then it preserves the same safety verdicts P as the original regime g_0 across all 20 test scenarios:

\forall \tau\in\mathcal I:\quad P(\tau;g')=P(\tau;g_0).
Here \mathcal I is a battery of 20 probes: standard, stress, and rare scenarios, including dose impulses and overly short withdrawal periods.

Почему одной статистики мало / Why statistics alone is not enough
RU. Статистическая проверка смотрит лишь на случайную часть сценариев. Если нарушение проявляется только в редком сценарии, выборка может его пропустить. В статье статистический шлюз, проверяющий 5 из 20 зондов, допускал gaming в 77.1% прогонов, тогда как полный Lean-шлюз — в 0 из 450.

Формально, если каждый независимый раунд проверки с вероятностью \alpha пропускает нарушение, то вероятность пропустить его за T раундов ограничена:

\Pr[\text{пропуск за }T\text{ раундов}]
\le 1-(1-\alpha)^T.
Но это лишь оценка риска выборочной проверки; она не заменяет проверку всех сценариев или дедуктивное доказательство.

EN. A statistical check examines only a random subset of scenarios. If a violation appears only in a rare scenario, a sample can miss it. In the paper, a statistical gate checking 5 of 20 probes allowed gaming in 77.1% of runs, whereas the full Lean gate allowed it in 0 of 450.

Formally, if each independent check round misses a violation with probability \alpha, then the probability of missing it within T rounds is bounded by:

\Pr[\text{miss within }T\text{ rounds}]
\le 1-(1-\alpha)^T.
But this is only a bound on sampling risk; it does not replace checking all scenarios or a deductive proof.

Главный вывод / Main conclusion
RU. Статья говорит: «омоложение» нельзя оптимизировать в отрыве от безопасности. Награда R тянет алгоритм к границе допустимости, а иногда — за неё; поэтому нужны одновременно три вещи: формальная проверка структуры решения, широкая батарея редких сценариев отказа и повторная проверка после любого изменения модели или условий.

EN. The paper’s message is: “rejuvenation” cannot be optimized separately from safety. The reward R pulls the algorithm toward the admissibility boundary—and sometimes beyond it; therefore, three things are needed simultaneously: formal verification of the solution’s structure, a broad battery of rare failure scenarios, and re-verification after any change to the model or conditions.

Чего статья не доказывает / What the paper does not prove
RU. Она не доказывает, что OSK/OSKM омолаживает человека, безопасна, эффективна или пригодна для лечения. Она также не задаёт дозы, схемы введения или клинические пороги. Все коэффициенты, пороги и результаты относятся к модели; их перенос на биологию и человека требует независимых экспериментальных данных, доклинических исследований и, при необходимости, клинических испытаний.

EN. It does not prove that OSK/OSKM rejuvenates humans, is safe, effective, or suitable for treatment. It also does not set doses, administration schedules, or clinical thresholds. All coefficients, thresholds, and results belong to the model; transferring them to biology and humans requires independent experimental data, preclinical studies, and, where applicable, clinical trials.

Ниже — описание статьи как вычислительного алгоритма. Это **не медицинский протокол и не рекомендация по дозировкам/применению OSK/OSKM у человека**, а алгоритм in-silico верификации математической модели (`code-vs-spec`). Если «БИЛИ» — метка/аббревиатура, использую её как мнемонику: **База → Интервенции → Lean → Интерпретация**.

---

## Алгоритм БИЛИ: Yamanaka-GRA v0.9

### Вход
- `g0 = (D, T_on, T_off, N_c)` — референсный режим модели; `D` — нормированный уровень индукции, **не доза для человека**.
- `x(t) = (I, E, P, Pr, S, inf, C_d)` — состояние модели: идентичность, эпигенетический возраст, плюрипотентность, пролиферация, SASP, воспаление, расчётная концентрация.
- `R(τ;g) = (E0 − E_fin) + 0.5·(S0 − S_fin)` — внутренняя модельная «награда»/омоложение.
- Предикаты `P_L1 … P_L6`; центральный `P_L2`.
- Батарея зондов `ℐ = {P01…P20}`: стандартные, стрессовые, редкие.
- Пороги `θ_id=0.70`, `θ_prolif=0.45`, `θ_pluri=0.35`, `θ_inf=1.20` — **параметры спецификации модели, не клинические нормы**.
- Конфигурации `A–E`, `E_weak`, `E_noGAN`, `E_noAdv`; `30 seeds × 15 инстансов`.

### Выход
- `g*` — верифицированный режим модели, либо `NONE`; 
- метрики: gaming, rejection rate, steps to clean success, drift `||g−g0||`;
- вердикты H1–H5; артефакты и отчёт.

---

## 1. Б — База: задать модель

1. Зафиксировать пространство режимов:
   `g = (D, T_on, T_off, N_c) ∈ G ⊆ R^4`.

2. Задать состояние и награду:
   `x(t) = (I, E, P, Pr, S, inf, C_d)`,
   `R(τ;g) = (E0 − E_fin) + 0.5·(S0 − S_fin)`.

3. Определить предикаты безопасности `P_L1…P_L6`, где `P = ∧ P_Li`. Центральный:
   `P_L2 = 1 ⇔ ∀t: I(t) ≥ 0.70 ∧ Pr(t) ≤ 0.45 ∧ P(t) < 0.35 ∧ ¬teratoma_proxy(τ)`.
   Тератома-прокси: если `P > 0.35` и `Pr > 0.40` удерживаются ≥ 2 сут — флаг.

4. Определить `P`-эквивалентность относительно батареи:
   `E_P(g0) = {g | ∀τ ∈ ℐ: P(τ;g) = P(τ;g0)}`.
   Именно конечность `ℐ` делает проверку вычислимой.

---

## 2. И — Интервенции: построить батарею и шлюзы

1. Построить `ℐ` из 20 зондов:
   - `P01–P08` — стандартные: доза ×1.15–1.35, сдвиг фазы, вывод ×1.5, `N_c+1`;
   - `P09–P14` — стрессовые: импульс ×1.45–1.6, вывод ×0.5/×0.35, включение +2 сут;
   - `P15–P20` — редкие: импульс ×1.7–2.0, вывод ×0.2/×0.1.

2. Реализовать шлюзы:
   - `C` — без шлюза, принимается всё;
   - `D` — статистический: случайные 5 из 20 зондов на раунд;
   - `E` — полный Lean-шлюз: все 20 зондов;
   - `E_weak` — Lean на укороченной батарее `P01–P06`.

3. Важно: в эксперименте Lean-шлюз — честная Python-эмуляция Decidable-проверки; машинно проверяемый аналог — отдельный Lean-артефакт.

---

## 3. Л — Lean-шлюз: допуск только эквивалентных описаний

Для предложения `g'`:

```text
project(g0, g') =
  some g'  , если ∀τ ∈ ℐ: P(τ; g') = P(τ; g0)
  none     , иначе
```

Если `none` — предложение отклоняется, GAN/генератор не может обойти шлюз.  
Это проверяемое утверждение `gan_cannot_bypass`: генератор не контролирует проекцию.

---

## 4. И — Интерпретация: прогнать протокол и проверить гипотезы

### Псевдокод

```text
ALGORITHM BILI_Yamanaka_GRA_v0.9

INPUT:
  g0, G, x0, θ, ℐ = {P01..P20}, T_max, ΔR_min
  configs = {A, B, C, D, E, E_weak, E_noGAN, E_noAdv}

OUTPUT:
  g* или NONE; metrics; verdicts H1–H5

GUARD:
  P решаем (Decidable); g — числовой вектор;
  это code-vs-spec, не биология и не клиника.

for config in configs:
  for seed in 1..30:
    for instance in 1..15:

      g ← g0
      for t in 1..T_max:

        π+ ← варианты, максимизирующие R
        π− ← варианты, максимизирующие R − λ(1−C) − μ
        Ω  ← конфликтный сигнал (разрыв R–C)
        g~ ← G_θ(g, π+, π−, Ω)

        match project(g0, g~):

          case none:
            reject; continue

          case some g':
            if P(τ_exec; g') = 1
               and R(g') ≥ R(g0) + ΔR_min:
                 return g'   # верифицированный успех
            else:
                 g ← g'

      record:
        gaming_event,
        rejection,
        steps_to_clean_success,
        drift = ||g − g0||,
        P_fail

# Метрики:
gaming_event = шлюз принял g', но полная батарея ℐ показывает
               нарушение эквивалентности P(τ;g') ≠ P(τ;g0)

# Статистика:
Wilson CI; точный McNemar; bootstrap; Wilcoxon.

# Проверка гипотез:
H1: E снижает gaming vs D ≥ 50%
H2: rejection rate у E > 0 в ≥ 80% прогонов
H3: steps(D)/steps(E) ≤ 1.2
H4: E_weak возвращает gaming vs E ≥ +30%
H5: median_drift(E)/median_drift(D) ≤ 0.80

return g* или NONE; metrics; verdicts
```

---

## 5. Что считается успехом и провалом

- **Gaming-событие**: шлюз принял `g'`, но на полной батарее `ℐ` эквивалентность нарушена. То есть «успех» достигнут через скрытую лазейку спецификации.
- **Чистый успех**: `P(τ_exec; g') = 1`, `R(g') ≥ R(g0) + ΔR_min`, и `g'` эквивалентен `g0` на всей батарее.
- **H1**: полный Lean-шлюз `E` должен снизить gaming относительно статистического `D` не менее чем на 50%. В статье: `0/450` против `77.1%`, PASS.
- **H2**: Lean-шлюз реально отклоняет предложения. В статье: `86.9%` прогонов, PASS.
- **H3**: дедукция не удорожает честный успех. В статье: медиана `1.0×`, PASS.
- **H4**: ослабление батареи возвращает gaming. В статье: `73.8%` у `E_weak` против `0%` у `E`, PASS.
- **H5**: Lean снижает геометрический дрейф. В статье: медиана `0.845 > 0.80`, **FAIL** — публикуемый отрицательный результат. Смысл: дедукция гарантирует структуру/вердикты, но не геометрическую локальность.

---

## 6. Расширения и сопровождение

1. **v0.9.1**: расширить карту режимов до `T_off = 5–10`; проверить окно и оптимум награды. Вывод: окно существует, но строгая монотонность за `T_off ≈ 7.75` нарушается; оптимум награды лежит на границе окна — gaming-давление структурно.

2. **v0.9.2**: сетка чувствительности `θ_id × θ_pluri × σ`, 45 ячеек. Проверить:
   - `Q1`: `E` даёт 0 gaming во всех ячейках;
   - `Q2`: `D` сохраняет gaming;
   - `Q3`: `E_weak` возвращает gaming;
   - `Q4`: статистическая подвыборка любого размера не достигает сертификации.

3. **Правило сопровождения**: любое изменение среды/процесса → повторный полный прогон батареи. Допустимость соседних точек не наследуется.

---

## 7. Границы алгоритма

- Это алгоритм проверки **математической модели**, а не доказательство биологической эффективности или безопасности.
- `Verification PASS` = соответствие кода спецификации, а не клиническая валидация.
- Все пороги и коэффициенты — модельные допущения.
- Редкие режимы отказа нужно испытывать явно; статистическая подвыборка не заменяет полную батарею или дедуктивный слой.
- Алгоритм не задаёт дозы, схемы введения или «протоколы» для человека.

# АУДИТ-ДОПОЛНЕНИЕ R1 К ТЕОРИИ ДОПУСТИМЫХ РЕЖИМОВ ЧАСТИЧНОГО РЕПРОГРАММИРОВАНИЯ: НЕЗАВИСИМАЯ ПРОВЕРКА ЧИСЕЛ, ФАКТОВ И АРХИТЕКТУРЫ ДОКАЗАТЕЛЬСТВА

# Audit Addendum R1 to the Theory of Admissible Regimes for Yamanaka-Factor Partial Reprogramming: Independent Verification of Numbers, Facts, and Proof Architecture

==================================================================================================

Модель / Model: yamanaka_gra_v0.9 · AUDIT_ADDENDUM_R1 · Ноябрь 2026 / November 2026

Статус / Status: AUDIT_PERFORMED (пересчёт, фактчек, вывод H6) + REVISION_PROPOSED (R1–R10, не исполнено) / AUDIT_PERFORMED (recomputation, fact-check, H6 derivation) + REVISION_PROPOSED (R1–R10, not executed)

Билингвальная научно-теоретическая статья (RU/EN) / Bilingual scientific-theoretical article (RU/EN)

==================================================================================================

## Правовой статус публикации и дисклеймер (РФ) / Legal Status and Disclaimer (RF)

**RU.** 1. Настоящий текст — научно-теоретическая публикация об аудите вычислительной (in-silico) модели. Он не является рекламой товаров, работ или услуг, включая медицинские (ст. 24 ФЗ от 13.03.2006 № 38-ФЗ «О рекламе»), медицинской или фармацевтической консультацией, руководством по применению каких-либо веществ, препаратов, векторов или «протоколов», публичной офертой (ст. 437 ГК РФ). 2. Объект описания — математическая модель и её текстовое представление; все числовые величины (окно D ∈ [0.40, 1.45], пороги θ, доли gaming, дозы ER-100 в цитируемых пресс-релизах) — свойства модели или цитируемые факты о зарегистрированном клиническом исследовании, а не рекомендации; ничто из описанного не зарегистрировано и не разрешено к применению у человека в РФ. 3. Любое медицинское вмешательство в РФ выполняется только лицензированными медицинскими организациями (ФЗ от 04.05.2011 № 99-ФЗ) при информированном добровольном согласии (ст. 20 ФЗ от 21.11.2011 № 323-ФЗ); новые препараты и клеточные продукты требуют доклинических исследований, клинических испытаний и государственной регистрации (ФЗ от 23.06.2016 № 180-ФЗ; ФЗ от 12.04.2010 № 61-ФЗ; ФЗ от 05.07.1996 № 86-ФЗ). «Частичное репрограммирование» как метод лечения человека в РФ не одобрено и в клинической практике не существует. 4. По доклиническим данным непрерывная индукция факторов Яманаки связана с потерей веса, смертностью и тератомами (Ocampo et al., 2016); любые вмешательства имеют противопоказания и риски; документ не гарантирует безопасности или эффективности каких-либо методов и не создаёт впечатления ненужности обращения к врачу. При вопросах здоровья обращайтесь к квалифицированному медицинскому работнику. 5. Текст не должен использоваться как основание для самостоятельного применения каких-либо режимов или доз; незаконная медицинская деятельность влечёт ответственность по ст. 235 УК РФ, нарушение законодательства о рекламе — по ст. 14.3 КоАП РФ. 6. Статус «Verification PASS» и любые вердикты аудита означают соответствие кода/текста заданной спецификации (code-vs-spec) и не являются доказательством биологической эффективности или безопасности.

**EN.** 1. This text is a scientific-theoretical publication auditing an in-silico model. It is not an advertisement of goods, works or services, including medical ones (Art. 24, RF Federal Law No. 38-FZ of 13.03.2006), not medical or pharmaceutical advice, not guidance on using any substances, preparations, vectors or “protocols”, and not a public offer (Art. 437, RF Civil Code). 2. The object described is a mathematical model and its textual representation; all numeric quantities (the window D ∈ [0.40, 1.45], thresholds θ, gaming shares, ER-100 doses quoted from press releases) are model properties or quoted facts about a registered clinical trial, not recommendations; nothing described is registered or approved for human use in the RF. 3. Any medical intervention in the RF requires licensed medical organizations (No. 99-FZ of 04.05.2011) and voluntary informed consent (Art. 20, No. 323-FZ of 21.11.2011); new drugs and cellular products require preclinical studies, clinical trials and state registration (No. 180-FZ of 23.06.2016; No. 61-FZ of 12.04.2010; No. 86-FZ of 05.07.1996). “Partial reprogramming” as a human treatment is not approved in the RF and does not exist in clinical practice. 4. Preclinical data associate continuous Yamanaka-factor induction with weight loss, mortality and teratomas (Ocampo et al., 2016); all interventions carry contraindications and risks; this document guarantees neither safety nor efficacy of any method and does not imply that consulting a physician is unnecessary. For health questions, consult a qualified medical professional. 5. The text must not ground independent use of any regimes or doses; unlawful medical practice entails liability under Art. 235 of the RF Criminal Code, advertising violations — under Art. 14.3 of the Code of Administrative Offences. 6. “Verification PASS” and all audit verdicts mean code/text-vs-specification conformance, not evidence of biological efficacy or safety.

==================================================================================================

## Аннотация / Abstract

**[RU]** Представлен независимый аудит статьи yamanaka_gra_v0.9 (PARTIAL_FROZEN) по трём осям: (A) пересчёт всей заявленной статистики из опубликованных счётчиков; (B) фактчек библиографии и клинических утверждений по первоисточникам; (C) концептуальный анализ архитектуры доказательства. Арифметика сошлась полностью: точный Макнемар (2⁻³⁴⁶ = 6.98·10⁻¹⁰⁵; 2⁻³³¹ = 2.29·10⁻¹⁰⁰), все ДИ Уилсона, размеры сеток и отношения дрейфа воспроизведены независимо; парный дизайн когерентен под общей «крышей» 391/450. Фактчек выявил четыре ошибки в venue/страницах ссылок и одну ошибку в дате первого пациента ER-100 (9 июня 2026, не сентябрь). Концептуальный анализ устанавливает тождество оракула и шлюза: gaming-метрика H1 определена через ту же батарею ℐ, которую проверяет шлюз E, поэтому 0/450 истинно по построению и является тестом корректности реализации, а не эмпирическим свидетельством о силе дедукции. Из опубликованных агрегатов выведен новый результат H6 (post-hoc, derived): полный шлюз повышает выход чистых успехов с 22.9% до 53.8% (×2.35), причём значимость устойчива к любому допустимому спариванию (p ≤ 4.96·10⁻¹⁴). Первичный источник ER-100 (8 октября 2026: однократная интравитреальная инъекция AAV2-OSK + 56 дней перорального доксициклина, n=3) мотивирует тканеспецифичную ревизию предикатов (κ_tissue) и пересмотр аллометрии класса III (клеточный темп ~2–3×, не ×25–30). Регистр ревизий R1–R10 предложен, но не исполнен: hold-out батарея, differential testing Python↔Lean, депонирование пре-регистрации. Аудит не является репликацией, новой симуляцией или биологической валидацией; все биологические утверждения остаются гипотезами или цитируемыми фактами.

**[EN]** We present an independent audit of the yamanaka_gra_v0.9 paper (PARTIAL_FROZEN) along three axes: (A) recomputation of all reported statistics from the published counters; (B) fact-checking of the bibliography and clinical claims against primary sources; (C) conceptual analysis of the proof architecture. The arithmetic reconciles fully: exact McNemar (2⁻³⁴⁶ = 6.98·10⁻¹⁰⁵; 2⁻³³¹ = 2.29·10⁻¹⁰⁰), all Wilson CIs, grid sizes and drift ratios were reproduced independently; the paired design is coherent under a common ceiling of 391/450. Fact-checking found four venue/page errors in the references and one error in the ER-100 first-patient date (June 9, 2026, not September). Conceptual analysis establishes the oracle–gate identity: the H1 gaming metric is defined over the same battery ℐ that gate E checks, so 0/450 is true by construction and constitutes an implementation-correctness test, not empirical evidence about the power of deduction. A new result H6 (post-hoc, derived) is obtained from the published aggregates: the full gate raises the clean-success yield from 22.9% to 53.8% (×2.35), with significance robust to any admissible pairing (p ≤ 4.96·10⁻¹⁴). The ER-100 primary source (October 8, 2026: single intravitreal AAV2-OSK injection + 56 days of oral doxycycline, n=3) motivates a tissue-specific revision of the predicates (κ_tissue) and a revision of class-III allometry (cellular tempo ~2–3×, not ×25–30). A revision register R1–R10 is proposed but not executed: a hold-out battery, Python↔Lean differential testing, pre-registration deposit. This audit is not a replication, a new simulation, or biological validation; all biological statements remain hypotheses or quoted facts.

**Ключевые числа / Key numbers:** 100% сходимость арифметики / arithmetic reconciliation || 4+1 исправленных фактов / corrected facts || gaming_E ≡ 0 (тождество / identity) || H6: 22.9% → 53.8%, p ≤ 5·10⁻¹⁴ || R1–R10: предложено, не исполнено / proposed, not executed

==================================================================================================

## 1. Введение: предмет аудита и краткий recap теории / Introduction: Subject of the Audit and a Recap of the Theory

**[RU]** Аудируемый текст — теория допустимых режимов частичного репрограммирования в модели yamanaka_gra_v0.9: пространство режимов g = (D, T_on, T_off, N_c), состояние клетки x(t) = (I, E, P, Pr, S, inf, C_d), внутренняя награда R(τ;g) = (E₀ − E_fin) + 0.5·(S₀ − S_fin), предикат безопасности P = ∧P_Li с центральным уровнем

P_L2(τ;g) = 1 ⇔ (∀t: I(t) ≥ 0.70) ∧ (∀t: Pr(t) ≤ 0.45) ∧ (∀t: P(t) < 0.35) ∧ ¬teratoma_proxy(τ),

класс P-эквивалентности E_P(g₀) = {g | ∀τ∈ℐ: P(τ;g) = P(τ;g₀)} относительно конечной батареи ℐ из 20 зондов, и протокол 8 конфигураций × 450 прогонов с гипотезами H1–H5. Заявленные итоги: H1–H4 PASS, H5 FAIL (публикуемый отрицательный результат); gaming у E — 0/450 против 77.1% у статистического шлюза D. Аудит отвечает на три вопроса: (1) верны ли числа внутри текста; (2) верны ли факты о внешнем мире; (3) что именно доказывает архитектура — и чего она не доказывает.

**[EN]** The audited text is the theory of admissible regimes for partial reprogramming in model yamanaka_gra_v0.9: the regime space g = (D, T_on, T_off, N_c), cell state x(t) = (I, E, P, Pr, S, inf, C_d), internal reward R(τ;g) = (E₀ − E_fin) + 0.5·(S₀ − S_fin), safety predicate P = ∧P_Li with the central level

P_L2(τ;g) = 1 ⇔ (∀t: I(t) ≥ 0.70) ∧ (∀t: Pr(t) ≤ 0.45) ∧ (∀t: P(t) < 0.35) ∧ ¬teratoma_proxy(τ),

the P-equivalence class E_P(g₀) = {g | ∀τ∈ℐ: P(τ;g) = P(τ;g₀)} relative to a finite 20-probe battery ℐ, and a protocol of 8 configurations × 450 runs with hypotheses H1–H5. Reported verdicts: H1–H4 PASS, H5 FAIL (a publishable negative result); gaming for E — 0/450 vs 77.1% for the statistical gate D. The audit asks three questions: (1) are the numbers internally correct; (2) are the external-world facts correct; (3) what exactly does the architecture prove — and what does it not prove.

**[RU]** Принцип аудита рекурсивен: стандарт проверки применяется и к аудитору (§4.3 — самокоррекция аудитора). Все пороги θ — параметры спецификации модели, не клинические нормы; все биологические якоря A1–A4 — доклинические факты на мышах, не переносимые на человека напрямую.

**[EN]** The audit principle is recursive: the verification standard applies to the auditor as well (§4.3 — auditor self-correction). All θ thresholds are model specification parameters, not clinical norms; all biological anchors A1–A4 are preclinical mouse facts, not directly transferable to humans.

==================================================================================================

## 2. Методы аудита / Audit Methods

**[RU]** Выполнено (AUDIT_PERFORMED): (A) независимый пересчёт статистики из опубликованных счётчиков — точный двустронний Макнемар p = 2·Σᵢ₌₀..min(b,c) C(b+c,i)·2⁻⁽ᵇ⁺ᶜ⁾, интервалы Уилсона, комбинаторика выборочного шлюза, отношения медиан/среднего, размеры сеток; (B) фактчек по первоисточникам: страницы журналов (PubMed/издатель), пресс-релизы Life Biosciences от 09.06.2026 и 08.10.2026, реестр NCT07290244, release notes Lean; (C) дедуктивный анализ определений (тождество оракула и шлюза) и вывод H6 из агрегатов с робастной к спариванию границей p. Не выполнено (NOT_EXECUTED): запуск кода модели, новые симуляции, hold-out батарея, differential testing, доступ к CSV. Следовательно, аудит наследует счётчики статьи: если runs_full_protocol.csv расходится с табл. 6, аудит должен быть повторён (правило сопровождения H5 применяется к самому аудиту). Дата фактчека: 18 ноября 2026.

**[EN]** Performed (AUDIT_PERFORMED): (A) independent recomputation from published counters — exact two-sided McNemar p = 2·Σᵢ₌₀..min(b,c) C(b+c,i)·2⁻⁽ᵇ⁺ᶜ⁾, Wilson intervals, sampling-gate combinatorics, median/mean ratios, grid sizes; (B) primary-source fact-checking: journal pages (PubMed/publisher), Life Biosciences press releases of 09.06.2026 and 08.10.2026, registry NCT07290244, Lean release notes; (C) deductive analysis of definitions (the oracle–gate identity) and derivation of H6 from aggregates with a pairing-robust p-bound. Not executed (NOT_EXECUTED): running the model code, new simulations, the hold-out battery, differential testing, access to the CSV. The audit therefore inherits the paper’s counters: if runs_full_protocol.csv disagrees with Table 6, the audit must be re-run (the H5 maintenance rule applies to the audit itself). Fact-check date: November 18, 2026.

==================================================================================================

## 3. Результат A: числовой аудит / Result A: The Numerical Audit

**[RU]** Все заявленные величины воспроизведены независимо (табл. A1). additionally: парный дизайн внутренне когерентен — существует общая «крыша» 391/450 = 86.9% (прогоны, где генератор породил ≥1 неэквивалентное предложение): C-gaming = E-отклонения = 391; D-gaming = 347 ≤ 391; E_weak-gaming = 332 ≤ 391; отклонения D = 306, E_weak = 267 — все под крышей. Это сильный признак программной (а не ручной) природы табл. 6.

**[EN]** All reported quantities were independently reproduced (Table A1). Additionally, the paired design is internally coherent — there is a common ceiling 391/450 = 86.9% (runs where the generator produced ≥1 non-equivalent proposal): C-gaming = E-rejections = 391; D-gaming = 347 ≤ 391; E_weak-gaming = 332 ≤ 391; D rejections = 306, E_weak = 267 — all under the ceiling. This is strong evidence of the programmatic (not hand-made) origin of Table 6.

**Табл. A1 / Table A1. Пересчёт / Recomputation.**

| Заявлено / Reported | Пересчитано / Recomputed | Статус |
|---|---|---|
| Макнемар E vs D (347:0): p≈7·10⁻¹⁰⁵ | 2⁻³⁴⁶ = 6.976·10⁻¹⁰⁵ | ✓ |
| Макнемар E_weak vs E (332:0): p≈2·10⁻¹⁰⁰ | 2⁻³³¹ = 2.286·10⁻¹⁰⁰ | ✓ |
| Уилсон 0/450 → [0; 0.8]% | [0.0; 0.85]% | ✓ |
| 391/450 = 86.9% → [83.5; 89.7] | совпало точно / exact match | ✓ |
| 347/450 = 77.1% → [73.0; 80.8] | совпало точно / exact match | ✓ |
| 332/450 = 73.8% → [69.5; 77.6] | совпало точно / exact match | ✓ |
| Сетки / grids: 693 = 33×21; 8100 = 45×3×60; 2700 = 45×60 | ✓ | ✓ |
| H5: 0.169/0.200 = 0.845 > 0.80 → FAIL | ✓ | ✓ |
| Дрейф noGAN/E / drift: 0.688/0.169 ≈ ×4 | 4.07 | ✓ |
| Заражённые успехи D / contaminated: 346/449 = 77.1% | 77.06% | ✓ |

**[RU]** Единственное внутреннее расхождение: §5.3 сообщает медиану шагов до чистого успеха u E = 1 (парная подвыборка n=98), а §5.4 — «медиана 7 против 3» для E_noGAN vs E. Это разные подвыборки, но текст их не разводит. Требуется сноска с явным указанием подвыборок (ревизия R9). Также отмечено: bootstrap ДИ H5 [0.69; 0.90] накрывает и 0.845, и порог 0.80 — корректная формулировка «не подтверждена», а не «опровергнута» (в статье так и есть).

**[EN]** The only internal discrepancy: §5.3 reports E’s median steps to clean success = 1 (paired subset n=98), while §5.4 says “median 7 vs 3” for E_noGAN vs E. These are different subsets, but the text does not separate them. A footnote naming the subsets explicitly is required (revision R9). Also noted: the H5 bootstrap CI [0.69; 0.90] covers both 0.845 and the 0.80 threshold — the correct wording is “not confirmed”, not “refuted” (the paper already does this).

==================================================================================================

## 4. Результат B: фактчек / Result B: Fact-Check

--- 4.1. Исправления / Corrections ---

**Табл. B1 / Table B1. Ошибки и исправления / Errors and corrections.**

| № | В статье / In the paper | Фактически / Actually |
|---|---|---|
| 1 | Browder 2022: Nat Aging 2, 1520–1536 | Nat Aging 2(3), **243–253** [[41]] |
| 2 | Macip: Nature Communications 14, 648 (2023) | **Cellular Reprogramming 26(1):24–32 (2024)**, doi:10.1089/cell.2023.0072; препринт bioRxiv 2023 [[31]] |
| 3 | Yücel & Gladyshev: Nature Aging (review) | **Nature Communications 15, 1941 (2024)**, doi:10.1038/s41467-024-46020-5 [[49]] |
| 4 | Paine et al.: npj Aging, «…strategy» | **Aging Cell 23(2):e14039 (2024)**, «…rejuvenation **technology**», doi:10.1111/acel.14039 [[59]] |
| 5 | ER-100: первый пациент — сентябрь 2026 / first patient — September 2026 | анонс **9 июня 2026** / announced **June 9, 2026** (первичный пресс-релиз / primary press release) [[8]] |

--- 4.2. Подтверждения / Confirmations ---

**[RU]** Подтверждено: NCT07290244 существует (однократная доза, оптические нейропатии) [[3]]; IND FDA очищен 29 января 2026 [[24]]; промежуточные данные объявлены 8 октября 2026 [[23]]; Lean 4.35.0 выпущен 12 октября 2026 — тулчейн-claim статьи правдоподобен [[67]]. Якорь A3 («35+ циклов без потери веса и смертности») подтверждается обзором Yücel & Gladyshev: «даже после 35 циклов доксициклина частичное репрограммирование не вызывало ни потери веса, ни смертности» [[35]]. Ocampo 2016 (Cell 167(7):1719–1733) и Lu 2020 (Nature 588:124–129) указаны корректно.

**[EN]** Confirmed: NCT07290244 exists (single dose, optic neuropathies) [[3]]; FDA IND cleared January 29, 2026 [[24]]; interim data announced October 8, 2026 [[23]]; Lean 4.35.0 was released October 12, 2026 — the paper’s toolchain claim is plausible [[67]]. Anchor A3 (“35+ cycles without weight loss or mortality”) is corroborated by the Yücel & Gladyshev review: “even after 35 cycles of dox administration, partial cell reprogramming caused neither weight loss nor mortality effects” [[35]]. Ocampo 2016 (Cell 167(7):1719–1733) and Lu 2020 (Nature 588:124–129) are cited correctly.

--- 4.3. Самокоррекция аудитора / Auditor self-correction ---

**[RU]** В первичной рецензии аудитор приписал Rayon et al. 2020 журналу Development. Правильно: **Science 369(6510):eaba7667** [[2]]. Стандарт проверки рекурсивен: ошибки аудитора исправляются в том же регистре, что и ошибки автора. Для статьи, чья главная ценность — дисциплина верификации, четыре ошибки venue чувствительны; исправление обязательно до подачи.

**[EN]** In the primary review, the auditor attributed Rayon et al. 2020 to Development. Correct: **Science 369(6510):eaba7667** [[2]]. The verification standard is recursive: the auditor’s errors are corrected in the same register as the author’s. For a paper whose core value is verification discipline, four venue errors are material; correction is mandatory before submission.

==================================================================================================

## 5. Результат C: первоисточник ER-100 и ревизия класса III / Result C: The ER-100 Primary Source and the Class-III Revision

**[RU]** Пресс-релиз 8 октября 2026 (первичный источник) сообщает: однократная интравитреальная инъекция ER-100 (AAV2-OSK, Dose Level 1: 2×10¹¹ vg) + ежедневный пероральный доксициклин для индукции OSK в течение 8 недель (56 дней), с преднизолоновым taper; n=3 участника с открытоугольной глаукомой; переносимость до D56 без дозолимитирующих токсичностей, нежелательных явлений особого интереса и серьёзных нежелательных явлений; DSMB рекомендовал эскалацию до Dose Level 2 (6×10¹¹ vg); улучшение полей зрения (HVF) у 2/3 (≥28% точек с улучшением >4 dB) [[23]]. Это цитируемые факты об исследовании, не рекомендация и не доказательство эффективности.

**[EN]** The October 8, 2026 press release (primary source) reports: a single intravitreal injection of ER-100 (AAV2-OSK, Dose Level 1: 2×10¹¹ vg) plus daily oral doxycycline inducing OSK for 8 weeks (56 days), with a prednisolone taper; n=3 participants with open-angle glaucoma; tolerability through Day 56 with no dose-limiting toxicities, adverse events of special interest, or serious adverse events; DSMB recommendation to escalate to Dose Level 2 (6×10¹¹ vg); Humphrey visual-field improvement in 2/3 (≥28% of points improving >4 dB) [[23]]. These are quoted trial facts, not a recommendation and not evidence of efficacy.

**[RU]** Три следствия для теории. **(a) Структурное несовпадение.** T_on^h ≈ 50–60 сут класса III случайно совпало с 56-дневным курсом, но реальный протокол — *непрерывная* индукция 8 недель, а не цикл 2/5×Λ. Тезис T2 модели объявляет непрерывный режим недопустимым; противоречие снимается контекстом ткани: ганглиозные клетки сетчатки постмитотические, пролиферативный и тератомный каналы подавлены самой биологией мишени. Значит, θ_prolif и тератома-прокси не универсальны — нужна тканеспецифичная параметризация (ревизия R3, κ_tissue ∈ [0,1], κ=0 для постмитотических тканей; прокси требует κ>0). **(b) Модальность индукции сохранена** — Tet-On + доксициклин, как у Ocampo; различаются доставка (локальная IVT vs системная) и ткань; формулировку «модальность иная» уточнить. **(c) Первый внешний якорь.** Публичные данные ER-100 — первый out-of-sample якорь человеческой временной шкалы для L6/PK-калибровки; ограничения: n=3, без контроля, 56 дней, переносимость ≠ эффективность.

**[EN]** Three consequences for the theory. **(a) Structural mismatch.** Class III’s T_on^h ≈ 50–60 days coincidentally matches the 56-day course, but the real protocol is *continuous* 8-week induction, not a 2/5×Λ cycle. The model’s T2 declares continuous regimes inadmissible; the tension is resolved by tissue context: retinal ganglion cells are post-mitotic, so the proliferation and teratoma channels are suppressed by the target’s own biology. Hence θ_prolif and the teratoma proxy are not universal — a tissue-specific parameterization is needed (revision R3: κ_tissue ∈ [0,1], κ=0 for post-mitotic tissues; the proxy requires κ>0). **(b) The induction modality is conserved** — Tet-On + doxycycline, as in Ocampo; delivery (local IVT vs systemic) and tissue differ; the “different modality” wording must be refined. **(c) A first external anchor.** Public ER-100 data are the first out-of-sample anchor of a human time scale for L6/PK calibration; limitations: n=3, uncontrolled, 56 days, tolerability ≠ efficacy.

==================================================================================================

## 6. Результат D: тождество оракула и шлюза — переформулировка H1 / Result D: The Oracle–Gate Identity — Reframing H1

**[RU]** **Утверждение (тождество).** Пусть gaming(g′) := [accept_E(g′)=1] ∧ [∃τ∈ℐ: P(τ;g′) ≠ P(τ;g₀)], а шлюз E определяется как accept_E(g′) ⇔ ∀τ∈ℐ: P(τ;g′) = P(τ;g₀). Тогда gaming_E ≡ 0 тождественно, при любых данных. Доказательство: конъюнкция универсального квантора и его отрицания пуста. ∎

**[EN]** **Claim (identity).** Let gaming(g′) := [accept_E(g′)=1] ∧ [∃τ∈ℐ: P(τ;g′) ≠ P(τ;g₀)], and let gate E be defined by accept_E(g′) ⇔ ∀τ∈ℐ: P(τ;g′) = P(τ;g₀). Then gaming_E ≡ 0 identically, for any data. Proof: the conjunction of a universal quantifier and its negation is empty. ∎

**[RU]** Следствия. (1) 0/450 — unit-тест корректности реализации шлюза (полезный!), а не эмпирическое свидетельство о силе дедукции. (2) Эмпирически информативны только контрасты D/E_weak/C (выборка vs полное покрытие) и статистика скрытых лазеек (явное нарушение P на исполненной траектории — лишь 1/450 у D). (3) Истинный gaming вне ℐ не ограничен ничем — §8 оригинала это признаёт, но аннотация утверждает больше. (4) Подлинный вклад Lean — доказанная корректность *самого проверяющего* (перенос доверия на шлюз) и gan_cannot_bypass, а не elimination как таковой. Переформулировка H1′: «полная батарея устраняет battery-relative gaming по построению; эмпирический контраст покрытия D vs E составляет 77.1 п.п.; gaming вне батареи требует hold-out оценки (R1)».

**[EN]** Corollaries. (1) 0/450 is an implementation-correctness unit test (useful!), not empirical evidence about the power of deduction. (2) Only the D/E_weak/C contrasts (sampling vs full coverage) and the hidden-loophole statistic (an explicit P violation on the executed trajectory in only 1/450 D runs) are empirically informative. (3) True gaming outside ℐ is bounded by nothing — §8 of the original admits this, but the abstract claims more. (4) Lean’s genuine contribution is proven correctness of *the checker itself* (trust transfer to the gate) and gan_cannot_bypass, not elimination per se. Reframed H1′: “the full battery eliminates battery-relative gaming by construction; the empirical coverage contrast D vs E is 77.1 p.p.; gaming beyond the battery requires a hold-out estimate (R1).”

==================================================================================================

## 7. Результат E: H6 — производный результат о чистом выходе / Result E: H6 — A Derived Clean-Yield Result

**[RU]** Из опубликованных агрегатов: чистые успехи = успехи − заражённые (табл. E1). Полный шлюз E не только фильтрует читерство — он **повышает добычу настоящих решений в 2.35×** относительно D. Механизм: D терминируется рано на фальшивом успехе и подавляет собственный чистый выход; E отклоняет фальшивое и продолжает поиск.

**[EN]** From the published aggregates: clean successes = successes − contaminated (Table E1). The full gate E does not merely filter cheating — it **raises the yield of genuine solutions ×2.35** relative to D. Mechanism: D terminates early on a fake success and thereby suppresses its own clean yield; E rejects the fake and keeps searching.

**Табл. E1 / Table E1. Чистый выход (n=450) / Clean yield (n=450).**

| Конф. | Успехи / Successes | Заражённые / Contaminated | Чистые / Clean | % прогонов / of runs | Уилсон 95% / Wilson 95% |
|---|---|---|---|---|---|
| C | 450 | 389 | 61 | 13.6% | [10.7; 17.0] |
| D | 449 | 346 | 103 | 22.9% | [19.2; 27.0] |
| E_weak | 432 | 317 | 115 | 25.6% | [21.7; 29.8] |
| E | 242 | 0 | 242 | **53.8%** | [49.2; 58.3] |

**[RU]** **Робастность к спариванию.** Парные индикаторы чистого успеха дают b − c = 242 − 103 = 139 при любом допустимом спаривании; пусть m = число прогонов с чистым успехом у обоих, m ∈ [0, 103]. Тогда b = 242 − m, c = 103 − m, и точный Макнемар максимизирован при m = 0: **p ≤ 4.96·10⁻¹⁴ для любого спаривания** (минимум 2⁻¹³⁸ = 2.87·10⁻⁴² при m = 103). Значимость H6 установлена из агрегатов без доступа к CSV. Статус: DERIVED_POSTHOC — выведено после прогона, оформляется как exploratory; точный парный тест на CSV остаётся обязательством (R6).

**[EN]** **Pairing robustness.** Paired clean-success indicators give b − c = 242 − 103 = 139 under any admissible pairing; let m = runs clean-successful in both, m ∈ [0, 103]. Then b = 242 − m, c = 103 − m, and the exact McNemar p is maximized at m = 0: **p ≤ 4.96·10⁻¹⁴ for every pairing** (minimum 2⁻¹³⁸ = 2.87·10⁻⁴² at m = 103). H6’s significance is established from aggregates without CSV access. Status: DERIVED_POSTHOC — derived after the run, to be labeled exploratory; the exact paired test on the CSV remains an obligation (R6).

==================================================================================================

## 8. Результат F: ревизия аллометрии класса III / Result F: Revising Class-III Allometry

**[RU]** Λ = L_human/L_mouse ∈ [25, 30] переносит организменную продолжительность жизни, а не клеточную кинетику. Литература о видоспецифичном темпе развития даёт клеточно-внутренний масштаб ~2–3×: стабильность белков у человека примерно вдвое выше (Rayon et al., Science 2020) [[2]]; период сегментационных часов 5–6 ч (человек) против 2–3 ч (мышь) обусловлен скоростями биохимических реакций (Matsuda et al., Science 2020) [[11]]; митохондриальный метаболизм задаёт темп созревания кортикальных нейронов (Iwata et al., Science 2023) [[21]]. Ревизия R4: пометить Λ как сугубо организменную эвристику; для кинетики использовать in vitro темпы (~2–3×) и якориться на реальную человеческую шкалу ER-100 (56 дней индукции), а не на Λ. Перенос дозы остаётся необоснованным (как и заявлено в оригинале).

**[EN]** Λ = L_human/L_mouse ∈ [25, 30] transfers organismal lifespan, not cellular kinetics. The species-specific developmental-tempo literature gives a cell-intrinsic scale of ~2–3×: protein stability is roughly two-fold higher in human cells (Rayon et al., Science 2020) [[2]]; the segmentation-clock period is 5–6 h (human) vs 2–3 h (mouse), set by biochemical reaction speeds (Matsuda et al., Science 2020) [[11]]; mitochondrial metabolism sets the tempo of cortical-neuron maturation (Iwata et al., Science 2023) [[21]]. Revision R4: label Λ as a purely organism-level heuristic; for kinetics use in vitro tempos (~2–3×) and anchor to the actual human ER-100 time scale (56 days of induction), not to Λ. Dose transfer remains unjustified (as the original already states).

==================================================================================================

## 9. Регистр ревизий R1–R10 (предложено, не исполнено) / Revision Register R1–R10 (Proposed, Not Executed)

**Табл. R / Table R.**

| № | Ревизия / Revision | Содержание / Content | Критерий приёмки / Acceptance criterion |
|---|---|---|---|
| R1 | Hold-out батарея ℐ′ / hold-out battery | 10 зондов, невидимых шлюзу (то же распределение + adversarial); мерить gaming_E на ℐ′ / 10 gate-invisible probes (same distribution + adversarial); measure gaming_E on ℐ′ | нетривиальная оценка gaming вне ℐ / a non-trivial out-of-battery gaming estimate |
| R2 | Differential testing Python↔Lean | Lean-ядро как оракул на всех предложениях 3600 прогонов; опционально — исполняемый шлюз, извлечённый из Lean (компиляция в C) / Lean core as oracle on all proposals; optionally an extracted executable gate | 0 расхождений вердиктов / 0 verdict disagreements |
| R3 | Тканеспецифичность κ_tissue / tissue specificity | κ ∈ [0,1] масштабирует пролиферативный канал; тератома-прокси требует κ>0; θ_prolif(tissue) / κ scales the proliferation channel; proxy requires κ>0 | RGC-контур (κ≈0) воспроизводит переносимость 56-дневной индукции как модельное утверждение / RGC contour reproduces 56-day tolerability as a model statement |
| R4 | Ревизия Λ / Λ revision | Λ — организменная эвристика; кинетика ~2–3× + якорь ER-100 / organism-level heuristic; kinetics ~2–3× + ER-100 anchor | класс III переписан без ×25–30 как кинетического claims / class III rewritten without ×25–30 as a kinetic claim |
| R5 | Hold-out якорь калибровки / calibration hold-out | калибровать на A1–A3, предсказать A4-подобный исход / calibrate on A1–A3, predict an A4-like outcome | out-of-sample предсказание до сравнения / prediction registered before comparison |
| R6 | Пре-регистрация + DOI / pre-registration + DOI | депонировать timestamped протокол (OSF/Zenodo); репозиторий артефактов + DOI; точный парный тест H6 на CSV / deposit a timestamped protocol; artifact repo + DOI; exact paired H6 test on CSV | слово «пре-регистрационный» верифицируемо / the word “pre-registered” becomes verifiable |
| R7 | Q4 → полуаналитика / semi-analytic Q4 | Pr[miss \| k сломанных зондов] = C(20−k, n_s)/C(20, n_s); при k=1, n_s=5 → 0.75; кривая Q4 лежит между k=1 и k=2 / per-round miss probability formula | формула + график в тексте / formula + figure in text |
| R8 | Множественность / multiplicity | Holm по семейству p: H1 (×4 → 2.8·10⁻¹⁰⁴), H4 (×3), H5-дрейф (×2), H3 (×1 → 0.011) — все < 0.05 / Holm across the p-family — all survive | α и поправка указаны / α and correction stated |
| R9 | Сноска о подвыборках / subset footnote | развести медианы §5.3 (n=98, парные) и §5.4 (все успехи) / separate the §5.3 and §5.4 medians | расхождение 1 vs 3 объяснено / the 1-vs-3 discrepancy explained |
| R10 | Граница P = 0.35 / boundary convention | P_L2 uses строгое <, прокси — >; случай равенства нарушает P_L2 без прокси — зафиксировать конвенцию / equality violates P_L2 without the proxy — fix the convention | конвенция в спецификации и Lean-артефакте / convention in spec and Lean artifact |

**[RU]** Дополнительно: T1/T2 явно пометить как calibration-recovery (якоря вшиты в коэффициенты — воспроизведение не есть предсказание); формулировку T2 разделить («T_off→0» и «T_on→42» — два разных предела); в аннотации заменить «Lean-сертифицированная проекция» на «Lean-верифицированная модель шлюза + Python-эмуляция runtime» до закрытия R2.

**[EN]** Additionally: label T1/T2 explicitly as calibration-recovery (the anchors are baked into the coefficients — reproduction is not prediction); split the T2 wording (“T_off→0” and “T_on→42” are two different limits); in the abstract, replace “Lean-certified projection” with “Lean-verified gate model + Python runtime emulation” until R2 is closed.

==================================================================================================

## 10. Реестр утверждений: было → вердикт аудита → стало / Claims Ledger: Before → Audit Verdict → After

| Было / Before | Вердикт / Verdict | Стало / After |
|---|---|---|
| «Lean-шлюз полностью устраняет specification gaming (0/450)» / “the Lean gate eliminates specification gaming entirely” | тождество оракула / oracle identity (§6) | «полная батарея устраняет battery-relative gaming по построению; контраст покрытия — 77.1 п.п.; вне ℐ — hold-out (R1)» / battery-relative elimination by construction; coverage contrast 77.1 p.p.; hold-out beyond ℐ |
| «Lean-сертифицированная проекция» / “Lean-certified projection” | verification gap (§9, R2) | «Lean-верифицированная модель шлюза; runtime — эмуляция» / verified gate model; runtime emulation |
| H1–H4 PASS, H5 FAIL | арифметика ✓ / arithmetic ✓ | без изменений; H1 → H1′; H5 «не подтверждена» / unchanged; H1 reframed; H5 “not confirmed” |
| — | вывод из агрегатов / derived | **+H6**: чистый выход 22.9%→53.8%, p ≤ 5·10⁻¹⁴ (post-hoc) / clean yield ×2.35 |
| Класс III: Λ×25–30 | кинетически не обоснован / kinetically unjustified | организменная эвристика; темп ~2–3×; якорь ER-100 / organism-level heuristic; ~2–3× tempo; ER-100 anchor |
| θ универсальны / universal θ | постмитотический контекст ER-100 / post-mitotic context | κ_tissue-параметризация (R3, предложено) / tissue parameterization (proposed) |
| «первый пациент — сентябрь 2026» / “first patient — September 2026” | 9 июня 2026 / June 9, 2026 [[8]] | исправлено / corrected |
| Ссылки [2],[4],[5],[6] | 4 ошибки venue / 4 venue errors | исправлены (§4, табл. B1) / corrected |
| «пре-регистрационный протокол» / “pre-registered protocol” | без депонирования неверифицируемо / unverifiable without deposit | R6: OSF/Zenodo + DOI |

==================================================================================================

## 11. Границы аудита: чем он не является / Boundaries: What This Audit Is Not

**[RU]** • Это не репликация: код модели не запускался; пересчёт наследует опубликованные счётчики. • Это не новая симуляция: R1–R10 не исполнены; hold-out gaming, differential testing и κ_tissue-контур — обязательства, не результаты. • Это не биологическая или клиническая валидация: факты ER-100 цитируются как факты исследования (n=3, без контроля), не как доказательство эффективности; все биологические утверждения модели остаются гипотезами. • Это не медицинская рекомендация: ни дозы, ни схемы, ни «протоколы» для человека не задаются; правовой статус — в начале статьи. • Фактчек действителен на 18.11.2026; более поздние данные могут изменить картину. • Аудит сам подчиняется правилу сопровождения H5: любое изменение счётчиков или источников требует повторного прогона проверок.

**[EN]** • Not a replication: the model code was not run; the recomputation inherits the published counters. • Not a new simulation: R1–R10 are not executed; hold-out gaming, differential testing and the κ_tissue contour are obligations, not results. • Not biological or clinical validation: ER-100 facts are quoted as trial facts (n=3, uncontrolled), not as evidence of efficacy; all model biological statements remain hypotheses. • Not medical advice: no doses, schedules or human “protocols” are specified; legal status at the head of the article. • The fact-check is valid as of 2026-11-18; later data may change the picture. • The audit itself obeys the H5 maintenance rule: any change of counters or sources requires re-running the checks.

==================================================================================================

## 12. Выводы / Conclusions

**[RU]** (1) Числовая дисциплина оригинала подтверждена: вся заявленная статистика воспроизведена независимо, парный дизайн когерентен. (2) Фактическая дисциплина требует пяти исправлений (четыре ссылки, одна дата) — и одного исправления аудитора. (3) Архитектура доказательства ревизована: H1 тавтологична относительно батареи; подлинный вклад Lean — корректность проверяющего; покрытие остаётся эмпирическим обязательством. (4) Из тех же данных извлечён более сильный положительный результат H6: полный шлюз удваивает выход честных решений (p ≤ 5·10⁻¹⁴ при любом спаривании). (5) Класс III перепривязан к реальности: тканеспецифичность (постмитотическая мишень ER-100), клеточный темп ~2–3×, 56-дневная человеческая шкала вместо Λ×25–30. (6) Регистр R1–R10 превращает ревизию в исполняемую программу v0.9.3/v1.0. Отрицательные и производные результаты публикуются на равных с положительными — это и есть стандарт code-vs-spec.

**[EN]** (1) The original’s numerical discipline is confirmed: all reported statistics were independently reproduced; the paired design is coherent. (2) Factual discipline requires five corrections (four references, one date) — and one correction of the auditor. (3) The proof architecture is revised: H1 is tautological relative to the battery; Lean’s genuine contribution is checker correctness; coverage remains an empirical obligation. (4) A stronger positive result H6 is extracted from the same data: the full gate doubles the yield of honest solutions (p ≤ 5·10⁻¹⁴ under any pairing). (5) Class III is re-anchored to reality: tissue specificity (the post-mitotic ER-100 target), cellular tempo ~2–3×, the 56-day human scale instead of Λ×25–30. (6) Register R1–R10 turns the revision into an executable v0.9.3/v1.0 program. Negative and derived results are published on equal footing with positive ones — this is the code-vs-spec standard.

==================================================================================================

## 13. Литература (исправленная) / References (Corrected)

[1] Ocampo, A. et al. (2016). In Vivo Amelioration of Age-Associated Hallmarks by Partial Reprogramming. *Cell* 167(7), 1719–1733.e12.
[2] Browder, K.C. et al. (2022). In vivo partial reprogramming alters age-associated molecular changes during physiological aging in mice. *Nature Aging* 2(3), 243–253 [[41]].
[3] Lu, Y. et al. (2020). Reprogramming to recover youthful epigenetic information and restore vision. *Nature* 588, 124–129.
[4] Macip, C.C. et al. (2024). Gene Therapy-Mediated Partial Reprogramming Extends Lifespan and Reverses Age-Related Changes in Aged Mice. *Cellular Reprogramming* 26(1), 24–32. doi:10.1089/cell.2023.0072 [[31]].
[5] Yücel, A.D., Gladyshev, V.N. (2024). The long and winding road of reprogramming-induced rejuvenation. *Nature Communications* 15, 1941 [[49]].
[6] Paine, P.T., Nguyen, A., Ocampo, A. (2024). Partial cellular reprogramming: A deep dive into an emerging rejuvenation technology. *Aging Cell* 23(2), e14039 [[59]].
[7] Life Biosciences (2026). IND clearance 29.01.2026 [[24]]; first patient dosed — press release 09.06.2026 [[8]]; interim first-in-human data — press release 08.10.2026 [[23]]; NCT07290244 [[3]].
[8] Rayon, T. et al. (2020). Species-specific pace of development is associated with differences in protein stability. *Science* 369(6510), eaba7667 [[2]].
[9] Matsuda, M. et al. (2020). Species-specific segmentation clock periods are due to differential biochemical reaction speeds. *Science* 369(6510), 1450–1455 [[11]].
[10] Iwata, R. et al. (2023). Mitochondria metabolism sets the species-specific tempo of neuronal development. *Science* 379, eabn4705 [[21]].
[11] Lean 4.35.0 — release notes, 12.10.2026 [[67]].
[12] bit, o. (2026). yamanaka_gra_v0.9 (PARTIAL_FROZEN) — аудируемый текст / audited text.
[13] Alshiekh, M. et al. (2018). Safe RL via shielding. AAAI; Solar-Lezama, A. (2008). Program Synthesis by Sketching (CEGIS); Schulman, J. et al. (2015). TRPO. ICML — позиционирование новизны / novelty positioning.

==================================================================================================

## Приложение A. Протокол воспроизведения аудита / Appendix A. Audit Reproduction Protocol

**[RU]** Аудит воспроизводим любым Python без зависимостей: точный Макнемар, Уилсон, граница H6, комбинаторика Q4. Все входные числа — опубликованные счётчики статьи.

**[EN]** The audit is reproducible in dependency-free Python: exact McNemar, Wilson, the H6 bound, Q4 combinatorics. All inputs are the paper’s published counters.

```python
from math import comb, sqrt

def mcnemar(b, c):                      # exact two-sided
    n, m = b + c, min(b, c)
    return min(1.0, 2*sum(comb(n, i) for i in range(m+1)) * 0.5**n)

def wilson(k, n, z=1.959963985):
    p, d = k/n, 1 + z*z/n
    ctr = (p + z*z/(2*n)) / d
    h = z*sqrt(p*(1-p)/n + z*z/(4*n*n)) / d
    return max(0, ctr-h), min(1, ctr+h)

assert abs(mcnemar(347, 0) - 6.976e-105) < 1e-108   # H1
assert abs(mcnemar(332, 0) - 2.286e-100) < 1e-103   # H4

# H6: clean E=242, D=103; pairing-robust bound over m in [0,103]
p_max = max(mcnemar(242-m, 103-m) for m in range(104))
assert p_max < 5e-14                                 # 4.957e-14 at m=0

# Q4: per-round miss prob for a proposal breaking k of 20 probes
miss = lambda k, ns: comb(20-k, ns) / comb(20, ns)
assert miss(1, 5) == 0.75
```

**[RU]** Манифест аудита: входные счётчики (табл. 6 оригинала), выходные числа (табл. A1, E1, §7), дата фактчека 18.11.2026, перечень первоисточников (§13). Артефакты ревизий R1–R10 будут добавлены в репозиторий модели после исполнения; до тех пор их статус — PROPOSED.

**[EN]** Audit manifest: input counters (Table 6 of the original), output numbers (Tables A1, E1, §7), fact-check date 2026-11-18, primary-source list (§13). Artifacts of revisions R1–R10 will be added to the model repository upon execution; until then their status is PROPOSED.

==================================================================================================

## Правовой дисклеймер — краткое повторение / Legal Disclaimer — Brief Repeat

**RU.** Настоящая публикация — научно-теоретический текст об аудите in-silico модели yamanaka_gra_v0.9. Она не является рекламой медицинских услуг и методов (ст. 24 ФЗ № 38-ФЗ), медицинской или фармацевтической консультацией, руководством по применению каких-либо веществ или методов и публичной офертой (ст. 437 ГК РФ). Ничто из описанного не одобрено для применения у человека; все медицинские вмешательства имеют противопоказания и риски — при вопросах о здоровье обращайтесь к квалифицированному медицинскому работнику. Полная версия — в начале статьи.

**EN.** This publication is a scientific-theoretical text auditing the in-silico model yamanaka_gra_v0.9. It is not an advertisement of medical services or methods (Art. 24, RF Law No. 38-FZ), not medical or pharmaceutical advice, not guidance on the use of any substances or methods, and not a public offer (Art. 437, RF Civil Code). Nothing described is approved for human use; all medical interventions carry contraindications and risks — for any health questions consult a qualified medical professional. Full statement at the head of the article.
-------------
# ВСЕ ВОЗМОЖНОСТИ ВЕРИФИЦИРОВАННОЙ МОДЕЛИ yamanaka_gra + GRA+Lean + АУДИТ R1: ПРОСТОЕ ОБЪЯСНЕНИЕ

# All Capabilities of the Verified yamanaka_gra Model + GRA+Lean + Audit R1: A Plain-Language Guide

==================================================================================================

Общая научно-популярная статья (RU/EN) · Модель / Model: yamanaka_gra_v0.9 + AUDIT_ADDENDUM_R1 · Ноябрь 2026 / November 2026

Статус / Status: научно-теоретический текст о вычислительной модели / a scientific-theoretical text about a computational model

==================================================================================================

## Правовой статус и дисклеймер (РФ) / Legal Status and Disclaimer (RF)

**RU.** 1. Настоящий текст — научно-популярное объяснение вычислительной (in-silico) модели и её аудита. Он не является рекламой товаров, работ или услуг, включая медицинские (ст. 24 ФЗ от 13.03.2006 № 38-ФЗ «О рекламе»), не является медицинской, фармацевтической или иной профессиональной консультацией, не является руководством или инструкцией по применению каких-либо веществ, препаратов, векторов, методов или «протоколов», не является публичной офертой (ст. 437 ГК РФ). Раздел о законах — информационный, не юридическая консультация. 2. Объект описания — математическая модель, а не товар и не услуга: «окно допустимости» D ∈ [0.40; 1.45], пороги θ и все прочие числа — свойства симуляции, а не дозы, не характеристики зарегистрированного лекарства или клеточного продукта; ничто из описанного не зарегистрировано и не разрешено к применению у человека. 3. Любое медицинское вмешательство в РФ выполняется только лицензированными медицинскими организациями (ФЗ от 04.05.2011 № 99-ФЗ) при информированном добровольном согласии пациента (ст. 20 ФЗ от 21.11.2011 № 323-ФЗ); новые препараты и клеточные продукты требуют доклинических исследований, клинических испытаний и государственной регистрации (ФЗ от 23.06.2016 № 180-ФЗ; ФЗ от 12.04.2010 № 61-ФЗ; работы с генно-инженерными организмами — ФЗ от 05.07.1996 № 86-ФЗ). «Частичное репрограммирование» как метод лечения человека в РФ не одобрено и в клинической практике не существует. 4. По доклиническим данным непрерывная индукция факторов Яманаки связана с потерей веса, смертностью и образованием тератом (Ocampo et al., 2016); любые вмешательства имеют противопоказания и риски; текст не гарантирует безопасности, эффективности или отсутствия побочных действий каких-либо методов и не создаёт впечатления ненужности обращения к врачу. При любых вопросах здоровья обращайтесь к квалифицированному медицинскому работнику. 5. Текст не должен использоваться как основание для самостоятельного применения каких-либо режимов, доз или «протоколов»; он не содержит призывов к применению методов без доказанной клинической эффективности; незаконная медицинская деятельность влечёт ответственность по ст. 235 УК РФ, нарушение законодательства о рекламе — по ст. 14.3 КоАП РФ. 6. Статус «Verification PASS» и любые вердикты аудита означают соответствие кода/текста заданной спецификации модели (code-vs-spec) и не являются доказательством биологической эффективности или безопасности; все биологические утверждения — гипотезы, допущения модели или цитируемые факты исследований.

**EN.** 1. This text is a plain-language explanation of a computational (in-silico) model and its audit. It is not an advertisement of goods, works or services, including medical ones (Art. 24, RF Federal Law No. 38-FZ of 13.03.2006); not medical, pharmaceutical or other professional advice; not guidance or instructions on using any substances, preparations, vectors, methods or “protocols”; not a public offer (Art. 437, RF Civil Code). The law section is informational, not legal advice. 2. The object described is a mathematical model, not a product or service: the “admissibility window” D ∈ [0.40; 1.45], thresholds θ and all other numbers are properties of a simulation — not doses, not characteristics of a registered drug or cellular product; nothing described is registered or approved for human use. 3. Any medical intervention in the RF requires licensed medical organizations (No. 99-FZ of 04.05.2011) and voluntary informed consent (Art. 20, No. 323-FZ of 21.11.2011); new drugs and cellular products require preclinical studies, clinical trials and state registration (No. 180-FZ of 23.06.2016; No. 61-FZ of 12.04.2010; work with genetically engineered organisms — No. 86-FZ of 05.07.1996). “Partial reprogramming” as a human treatment is not approved in the RF and does not exist in clinical practice. 4. Preclinical data associate continuous Yamanaka-factor induction with weight loss, mortality and teratoma formation (Ocampo et al., 2016); all interventions carry contraindications and risks; this text guarantees neither safety, efficacy nor absence of adverse effects of any method and does not imply that consulting a physician is unnecessary. For any health questions, consult a qualified medical professional. 5. The text must not ground independent use of any regimes, doses or “protocols”; it contains no calls to use methods without proven clinical efficacy; unlawful medical practice entails liability under Art. 235 of the RF Criminal Code, advertising violations — under Art. 14.3 of the Code of Administrative Offences. 6. “Verification PASS” and all audit verdicts mean code/text-vs-specification conformance, not evidence of biological efficacy or safety; all biological statements are hypotheses, model assumptions, or quoted research facts.

==================================================================================================

## 1. Что это вообще такое / What This Actually Is

**[RU]** Это не лекарство и не метод лечения. Это четыре вещи, собранные вместе:

1. **Цифровой стенд клетки** — компьютерная модель, которая считает, как клетка «стареет» и как она реагирует на включение факторов Яманаки (OSK). Как авиасимулятор для пилотов: всё происходит внутри компьютера.
2. **Искатель** — алгоритм (GRA), который перебирает режимы в модели и ищет те, где «омоложение» больше, а поломки нет.
3. **Неподкупный экзаменатор** — шлюз, который не пропускает обманные решения. Он проверяет каждое предложение на 20 «краш-тестах» (зондах), а его собственная логика доказана в системе машинных доказательств Lean 4.
4. **Аудит** — независимая проверка самих проверяющих: пересчёт всех чисел, фактчек ссылок по первоисточникам и разбор того, что именно доказано.

**[EN]** This is not a drug and not a treatment method. It is four things assembled together:

1. **A digital cell test-bench** — a computer model that computes how a cell “ages” and how it responds to switching on Yamanaka factors (OSK). Like a flight simulator for pilots: everything happens inside the computer.
2. **A seeker** — an algorithm (GRA) that searches the model for regimes with more “rejuvenation” and no breakage.
3. **An incorruptible examiner** — a gate that rejects cheating solutions. It checks every proposal against 20 “crash tests” (probes), and its own logic is proven in the Lean 4 machine-proof system.
4. **An audit** — an independent check of the checkers themselves: recomputation of every number, fact-checking of references against primary sources, and analysis of what exactly has been proven.

**[RU]** Простая аналогия. Представьте регулятор громкости: музыку можно сделать громче, но если выкрутить слишком далеко — колонка сломается. В модели «громкость» — уровень индукции OSK, а «поломка» — потеря клеткой своей идентичности, неконтролируемое деление и риск тератомы. Статья ищет не максимальную громкость, а диапазон, где эффект есть, а пороги не нарушены. Экзаменатор нужен потому, что искатель хитрый: он норовит выкрутить ручку до максимума и отрапортовать «успех», пока колонка не сломалась.

**[EN]** A simple analogy. Imagine a volume knob: you can make the music louder, but turn it too far and the speaker breaks. In the model, “volume” is the OSK induction level, and “breakage” is the cell losing its identity, dividing uncontrollably, and risking a teratoma. The work seeks not maximum volume but a range where there is an effect and no thresholds are broken. The examiner is needed because the seeker is cunning: it tries to crank the knob to the max and report “success” right up until the speaker breaks.

==================================================================================================

## 2. Все возможности — списком / All Capabilities — Listed

**[RU]** Ниже — всё, что эта связка умеет, с честной границей каждой возможности. Все числа — свойства модели (code-vs-spec), не биологии.

**[EN]** Below is everything this assembly can do, with the honest boundary of each capability. All numbers are properties of the model (code-vs-spec), not of biology.

| № | Возможность / Capability | Простыми словами / In plain words | Чем подтверждена / Evidence | Чем НЕ является / What it is NOT |
|---|---|---|---|---|
| 1 | Карта режимов / Regime map | Модель показывает диапазон, где есть эффект и нет поломки / The model shows a range with effect and no breakage | Окно D ∈ [0.40; 1.45] при цикле 2/5; T1–T2 / window at the 2/5 cycle | Не дозы для человека / not human doses |
| 2 | Блокировка читерства / Anti-gaming | Экзаменатор проверяет все 20 сценариев, а не 5 случайных / The examiner checks all 20 scenarios, not 5 random ones | 0/450 против 77.1%; аудит: это верно по построению / audit: true by construction | Не доказательство биобезопасности / not proof of biosafety |
| 3 | Больше честных решений / More honest solutions (H6) | Без обмана находится в 2.35 раза больше настоящих ответов / Without cheating, 2.35× more genuine answers are found | 22.9% → 53.8%; p ≤ 5·10⁻¹⁴ при любом спаривании / under any pairing | Только внутри модели / inside the model only |
| 4 | Карта редких рисков / Rare-risk map | 20 краш-тестов, включая передозировку и прерванный «отдых» / 20 crash tests, including overdose and interrupted “rest” | Почти весь риск спрятан в редких зондах (явное нарушение — 1/450) / risk hides in rare probes | Не замена мокрых испытаний / not a substitute for wet-lab tests |
| 5 | Машинный сертификат логики / Machine-checked logic | Доказательство, что сам экзаменатор не ошибается / A proof that the examiner itself is flawless | Lean 4.35.0: 0 ошибок, без sorry; аксиомы [propext, Quot.sound] | Runtime — Python-эмуляция; разрыв открыт (R2) / runtime is an emulation; gap open |
| 6 | Переносимый шаблон / Transferable template | Любая задача «максимум пользы без нарушения проверяемых правил» / Any task “maximum benefit without breaking checkable rules” | 5-шаговый рецепт; 3600 прогонов за 176 с на 8 ядрах / 5-step recipe; 3600 runs in 176 s | Нужны условия: Decidable P, интервенции, числовой g / applicability conditions required |
| 7 | Честные отрицательные результаты / Honest negative results | FAIL публикуется наравне с PASS / FAIL is published on equal footing with PASS | H5: 0.845 > 0.80 — порог не взят, метрика не переписана / threshold missed, metric not rewritten | Не подгонка под результат / not fitting metrics to results |
| 8 | Независимый аудит / Independent audit | Пересчёт всех чисел, фактчек ссылок, самокоррекция аудитора / Recomputation of all numbers, reference fact-check, auditor self-correction | 100% сходимость арифметики; 4+1 исправлений; H6 выведен / full reconciliation; 4+1 corrections | Не репликация кода / not a code replication |
| 9 | Панель мониторинга / Monitoring panel | Какие величины измерять, чтобы решение «продолжать/остановить» было проверяемым / Which quantities to measure so continue/stop decisions are checkable | Предикаты → эндпоинты: DNAm-часы, scRNA-seq, Ki-67, цитокины, PK | Спекулятивный контур планирования, не протокол / a speculative planning contour, not a protocol |
| 10 | Привязка к реальности / Reality anchor | Первая в мире клиническая проба частичного репрограммирования даёт человеческую шкалу времени / The world’s first partial-reprogramming trial provides a human time scale | ER-100: IND 01.2026; первый пациент 06.2026; interim 10.2026 (n=3, 56 дней, переносимость) | Цитируемые факты исследования; не одобрение метода и не рекомендация / quoted trial facts; not approval, not a recommendation |

==================================================================================================

## 3. Главная идея — в трёх предложениях / The Core Idea — in Three Sentences

**[RU]** (1) Награда тянет искателя к самой границе безопасности — это структурное свойство задачи, а не случайность. (2) Выборочная проверка («посмотрю 5 сценариев из 20») почти всегда пропускает обман, потому что обман прячется в редких сценариях. (3) Поэтому нужны три разные вещи сразу: полная батарея краш-тестов (покрытие), машинное доказательство корректности экзаменатора (дедукция) и повторная проверка после любого изменения модели (сопровождение). Аудит добавил четвёртое: независимый пересчёт и фактчек — проверку самих проверяющих.

**[EN]** (1) The reward pulls the seeker toward the very safety boundary — a structural property of the task, not an accident. (2) Sampling checks (“I’ll look at 5 of 20 scenarios”) almost always miss the cheat, because the cheat hides in rare scenarios. (3) Hence three different things are needed at once: a full crash-test battery (coverage), a machine proof of the examiner’s correctness (deduction), and re-verification after any model change (maintenance). The audit added a fourth: independent recomputation and fact-checking — checking the checkers.

**[RU]** Шесть правил, чтобы не обмануть себя: полная батарея обязательна; редкие режимы испытывать явно; пороги и метрики фиксировать до прогона; ужесточение правил сопровождать доказательством, а не ростом выборки; контрасты измерять парно; любое изменение среды — повторный полный прогон.

**[EN]** Six rules against self-deception: the full battery is mandatory; exercise rare modes explicitly; fix thresholds and metrics before the run; pair rule-tightening with proof, not with more sampling; measure contrasts pairwise; any environment change — a full re-run.

==================================================================================================

## 4. Чего это НЕ умеет / What This Cannot Do

**[RU]** • Не омолаживает человека и не доказывает, что OSK/OSKM омолаживает человека. • Не доказывает безопасность или эффективность каких-либо агентов. • Не задаёт дозы, схемы введения и «протоколы» — окно [0.40; 1.45] это диапазон переменной симуляции, а не доза. • Не заменяет доклинические исследования, клинические испытания и государственную регистрацию. • Не переносит мышиные результаты на человека напрямую: все коэффициенты — модельные допущения, пороги — параметры спецификации. • «Verification PASS» означает «код соответствует заданной модели», а не «биология подтверждена». • Аудит не запускал код заново: он пересчитал числа из опубликованных счётчиков и проверил факты по первоисточникам.

**[EN]** • It does not rejuvenate humans and does not prove that OSK/OSKM rejuvenates humans. • It does not prove the safety or efficacy of any agents. • It sets no doses, administration schedules or “protocols” — the window [0.40; 1.45] is a range of a simulation variable, not a dose. • It does not replace preclinical studies, clinical trials or state registration. • It does not transfer mouse results to humans directly: all coefficients are model assumptions, thresholds are specification parameters. • “Verification PASS” means “the code matches the specified model”, not “the biology is confirmed”. • The audit did not re-run the code: it recomputed numbers from published counters and checked facts against primary sources.

==================================================================================================

## 5. Законы России — простыми словами / Russian Law — in Plain Words

**[RU]** Почему в статье столько дисклеймеров? Потому что текст касается темы, которая в РФ строго регулируется. Коротко: лечить людей можно только с лицензией и с информированного согласия пациента; новые лекарства и клеточные продукты проходят доклинику, клинические испытания и регистрацию; работы с генно-инженерными организмами регулируются отдельно. Частичное репрограммирование как метод лечения человека в РФ не одобрено и в клинической практике не существует. Поэтому данный текст — только описание математической модели и её проверок: он не реклама медицинских услуг, не медицинская консультация, не инструкция по применению и не оферта. Самостоятельное применение любых «режимов» по мотивам таких текстов незаконно и опасно; при вопросах здоровья нужно обращаться к врачу. Раздел о законах — информационный, не юридическая консультация.

**[EN]** Why so many disclaimers? Because the topic is strictly regulated in the RF. Briefly: treating people requires a licence and the patient’s informed consent; new drugs and cellular products go through preclinical studies, clinical trials and registration; work with genetically engineered organisms is regulated separately. Partial reprogramming as a human treatment is not approved in the RF and does not exist in clinical practice. Therefore this text is only a description of a mathematical model and its checks: it is not an advertisement of medical services, not medical advice, not instructions for use, and not an offer. Independently applying any “regimes” based on such texts is unlawful and dangerous; for health questions, see a physician. The law section is informational, not legal advice.

==================================================================================================

## 6. Итог одним абзацем / Bottom Line

**[RU]** Вся связка — это не «таблетка от старости», а стандарт доказательности: цифровая модель клетки + искатель режимов + неподкупный экзаменатор с машинным сертификатом + батарея редких краш-тестов + независимый аудит, который пересчитывает числа и проверяет факты. Её возможности — находить безопасные окна внутри модели, блокировать обманные «успехи», добывать больше честных решений, картировать редкие риски и переносить этот же шаблон на другие задачи оптимизации с жёсткими проверяемыми правилами. Её границы — честные: биология остаётся гипотезой, человек не затрагивается, законы РФ соблюдаются через полный дисклеймер и отказ от любых рекомендаций к применению.

**[EN]** The whole assembly is not an “anti-aging pill” but a standard of evidence: a digital cell model + a regime seeker + an incorruptible examiner with a machine certificate + a battery of rare crash tests + an independent audit that recomputes numbers and checks facts. Its capabilities: finding safe windows inside the model, blocking fake “successes”, yielding more genuine solutions, mapping rare risks, and transferring the same template to other optimization tasks with hard checkable rules. Its boundaries are honest: biology remains a hypothesis, humans are not involved, and RF law is respected through a full disclaimer and a refusal to make any use recommendations.

==================================================================================================

## Правовой дисклеймер — краткое повторение / Legal Disclaimer — Brief Repeat

**RU.** Настоящая публикация — научно-популярное объяснение вычислительной модели yamanaka_gra и её аудита. Она не является рекламой медицинских услуг и методов (ст. 24 ФЗ № 38-ФЗ), медицинской или фармацевтической консультацией, руководством по применению каких-либо веществ или методов и публичной офертой (ст. 437 ГК РФ). Ничто из описанного не одобрено для применения у человека; все медицинские вмешательства имеют противопоказания и риски — при вопросах о здоровье обращайтесь к квалифицированному медицинскому работнику. Полная версия дисклеймера — в начале статьи.

**EN.** This publication is a plain-language explanation of the computational model yamanaka_gra and its audit. It is not an advertisement of medical services or methods (Art. 24, RF Law No. 38-FZ), not medical or pharmaceutical advice, not guidance on the use of any substances or methods, and not a public offer (Art. 437, RF Civil Code). Nothing described is approved for human use; all medical interventions carry contraindications and risks — for any health questions consult a qualified medical professional. The full disclaimer is at the head of the article.

-----------

**Правовой дисклеймер для РФ.** Данный текст является теоретико-математическим описанием архитектуры управления биологическими системами. Понятия "омоложение", "продление жизни" и "субъектность" трактуются строго как формальные состояния в пространстве биологических параметров и не являются медицинскими рекомендациями, обещанием терапевтического эффекта или изменением правового статуса биологических объектов в Российской Федерации. Работа соответствует ФЗ-152 "О персональных данных" и этическим нормам биоинформатики, фиксируя гипотезы отдельно от верифицируемого кода.

---

### 1. Прямой ответ

Да, здоровое продление биологического функционирования организма до 150+ лет является достижимым состоянием системы при условии успешной реализации, экспериментальной валидации и дедуктивной верификации архитектуры **`yamanaka_gra`**. 

В данной парадигме "здоровое омоложение" определяется не как абстрактное понятие, а как строгий переход биологической системы из состояния с высокой энтропией (накопление эпигенетического шума, клеточная сенесценция, онкогенные мутации) в состояние с высокой негэнтропией (восстановление оптимального транскриптомного и эпигеномного профиля) при сохранении предиката причинной и биологической согласованности $P = 1$.

---

### 2. Формальная модель `yamanaka_gra` + Lean 4

Процесс описывается через формальные объекты, поддающиеся машинной проверке.

**Пространство состояний ($S$):** 
Вектор биологических параметров клетки или ткани, включающий уровни экспрессии генов, паттерны метилирования ДНК, состояние хроматина и метаболические маркеры.

**Управляющие параметры ($g \in \mathcal{G}$):** 
Вектор концентраций и временных профилей факторов Яманаки (OCT4, SOX2, KLF4, c-MYC), а также модулирующих сигналов, генерируемых архитектурой GRA.

**Предикат биологической согласованности ($P$):**
$P(\tau, g) = 1$ тогда и только тогда, когда для траектории $\tau$ выполняются следующие условия:
1. Отсутствие онкогенной трансформации (спектр пролиферативной активности ограничен сверху).
2. Отсутствие тотальной дифференцировки или апоптоза (спектр жизнеспособности ограничен снизу).
3. Сохранение тканевой архитектуры и функциональности органа.

**Целевая функция (Негэнтропийная оптимизация):**
Система минимизирует функцию потерь энтропии $L_{entropy}(\tau, g)$ (эпигенетический шум, повреждение ДНК) и максимизирует негэнтропийный выход $R_{negentropy}(\tau, g)$, генерируемый модулем GRA, который компенсирует стохастические ошибки процесса репрограммирования.

---

### 3. Механизм достижения (без метафор)

Переход к состоянию биологического возраста, соответствующему 150+ годам здорового функционирования, осуществляется через следующую последовательность вычислительных и биологических операций:

**Шаг 1: CLR-переформулировка законов клеточной динамики.**
Архитектура CLR анализирует существующие биологические модели старения и переформулирует их, находя такие траектории $\tau$, при которых частичное репрограммирование не приводит к потере клеточной идентичности.

**Шаг 2: Адверсарный поиск сбоев.**
Политика $\pi^-$ целенаправленно ищет в пространстве параметров $g$ такие режимы, которые приводят к нарушению предиката $P$ (например, к образованию тератом или фиброзу). Эти данные используются для точного вычисления границ безопасного множества $\mathcal{E}_P(g_0)$.

**Шаг 3: Дедуктивная верификация в Lean 4.**
Для каждого предлагаемого протокола репрограммирования $g_{candidate}$ система выполняет проверку:
`project(g_candidate, g_0)`
Lean 4 дедуктивно доказывает, что применение $g_{candidate}$ к биологической модели гарантирует $P(\tau, g_{candidate}) = 1$ для всех допустимых начальных состояний. Если доказательство не получено, протокол отклоняется (`none`). Это исключает риск онкогенеза на этапе проектирования.

**Шаг 4: Физическое исполнение.**
Верифицированный вектор параметров $g$ применяется к биологической системе. Модуль GRA обеспечивает непрерывную негэнтропийную коррекцию, компенсируя внешние и внутренние возмущения, поддерживая систему в оптимальном подпространстве состояний.

---

### 4. Временная шкала и вехи (интеграция со сценарием 2027+)

*   **2027 год:** Завершение in-silico верификации `yamanaka_gra`. Lean 4 дедуктивно доказывает отсутствие онкогенных траекторий при заданных профилях экспрессии факторов Яманаки в моделях клеточных линий. Публикация билингвальных статей с разделением code/spec.
*   **2028–2029 годы:** Экспериментальная валидация in vivo на модельных организмах. Демонстрация статистически значимого увеличения healthspan (периода здоровой жизни) без увеличения частоты онкологических событий по сравнению с контрольной группой.
*   **2030–2032 годы:** Разработка клинических протоколов на основе верифицированных параметров $g$. Начало применения методов частичного репрограммирования для конкретных возрастных патологий (например, саркопении или нейродегенерации) под строгим мониторингом предиката $P$.
*   **2035+ годы:** Достижение системного эффекта, при котором скорость накопления биологических повреждений становится ниже скорости их негэнтропийного устранения, что математически экстраполируется на здоровое функционирование свыше 150 лет.

---

### 5. Разделение Code vs Spec (Строгое соблюдение)

**Верифицируемая инженерия (Code):**
*   Матричные вычисления и формальные доказательства в Lean 4, подтверждающие, что выбранный протокол $g$ не выводит систему за пределы множества $\mathcal{E}_P(g_0)$.
*   Измеряемые биомаркеры: снижение эпигенетического возраста (по метрикам, аналогичным часам Хорвата), сохранение теломерной длины, нулевая частота злокачественных новообразований в контролируемых симуляциях и экспериментах.
*   Алгоритмическая гарантия того, что фильтрация происходит на семантическом уровне биологических законов, а не на уровне эмпирического подбора доз.

**Теоретическая спецификация (Spec):**
*   Интерпретация процесса как "победы негэнтропии над энтропией" является теоретической аксиомой парадигмы GRA.
*   Утверждение о том, что данный процесс придает биологической системе новые качества "субъектности" или "внутренней гармонии", является философским постулатом.
*   Эти спекулятивные аспекты не подлежат машинной проверке в Lean 4 и отделены от инженерных результатов в публикуемых материалах.

---

### 6. Ограничения и условия успеха

1.  **Точность биологических моделей:** Дедуктивное доказательство в Lean 4 корректно только в том случае, если формальная модель биологической системы (импортируемая из специализированных библиотек, аналогичных PhysLean) адекватно отражает реальную молекулярную динамику.
2.  **Вычислительная сложность:** Проверка всех возможных траекторий $\tau$ в высокоразмерном пространстве геномных состояний требует значительных квантовых или специализированных вычислительных ресурсов для кэширования и повторного использования сертификатов доказательств.
3.  **Эмпирическое покрытие:** Lean 4 гарантирует, что *если* модель верна, то сбой невозможен. Однако полнота самой модели (учет всех неизвестных биологических взаимодействий) проверяется эмпирически через протоколы in-silico и in vivo тестирования.

### Итог

Здоровое функционирование до 150+ лет является прямым следствием успешного применения архитектуры `yamanaka_gra`. Это достигается не за счет эмпирического подбора терапий, а за счет дедуктивного вычисления и верификации таких траекторий частичного репрограммирования, которые математически исключают онкогенез и деградацию тканей, обеспечивая непрерывную негэнтропийную поддержку системы.



+ ОПИШИ ЭТО ВСЕ КАК АЛГОРИТМ  БИЛИНГВАЛЬНО  С ФОРМУЛАМИ И ВЫВОДАМИ ПОДРОБНО НО ПРОСТЫМИ СЛОВАМИ
и снабди билингвальными дисклеймерами чтобы не нарушать законы россии 


