# Перепроверка замечаний по слайдам

Дата проверки: 31 декабря 2026 года.

## Как читать отчёт

Вердикт относится к утверждению ревьюера; если рядом есть утверждение слайда, о нём сказано отдельно.

Пометки у источников:

- **[текст]**: открыл и прочитал нужные места самого источника;
- **[аннотация]**: видел только аннотацию или метаданные;
- **[пересказ]**: видел только чужое изложение или поисковую выдачу.

Цитаты из PDF приведены без переносов строк.

## Сводная таблица

| Пункт | Вердикт по замечанию ревьюера | Как правильно сформулировать факт |
| --- | --- | --- |
| A. Калькулятор | Подтверждено частично: «10 лет» занижено, «более 20 лет» не доказано | Остаток при √4 − 2 отрицателен и воспроизводился как минимум в XP, Vista, 7, 8 и 10; точные квадраты стали вычисляться точно в Windows 10 в 2018 году |
| B. Non-Revocable Parole | Подтверждено, причина названа неполно | Уже освобождаемых ошибочно переводили на УДО без надзора; «более 450» с высоким риском насилия — оценка по выборке из 200 дел |
| C. Horizon, Далмеллингтон | Подтверждено частично: повторные нажатия Enter и Forced Log Out есть, тайм-аута в источниках нет | После принудительного выхода экран приёма наличных оставался с активным Enter, каждое нажатие записывало перевод ещё раз |
| D. Therac-25 | Подтверждено | Переполнение `Class3` объясняет аварию в Якиме 1987 года, аварии в Тайлере вызваны другой гонкой; от передозировки умерли трое |
| E. Mars Climate Orbiter | Факт подтверждён, вывод спорен | Интерфейсная документация требовала метрические единицы, наземная программа это требование нарушила |
| F. NIST | Подтверждено | Распределение показывает, сколько факторов нужно для воспроизведения уже известных отказов; долю дефектов, найденных t-wise набором, оно не измеряет |
| G. JupiterResearch | Подтверждено по вторичной цитате отчёта | 28 % покупателей не станут ждать страницу дольше 4 секунд (33 % с широкополосным доступом) |
| H. Пирамида | Подтверждено | Пирамида Майка Кона; Фаулер описал её в своём блоге и сам называет автором Кона |
| I. Таймауты | Числа на слайде верны | Selenide и Cypress — 4 с; Playwright `expect` и WebdriverIO `waitforTimeout` — 5 с; тест Playwright — 30 с; Awaitility — 10 с |
| J. Покрывающий массив | Подтверждено (по диссертации соавтора обзора) | Для равномерной силы без ограничений сложность неизвестна; NP-трудность доказана для переменной силы и для массивов с запрещёнными сочетаниями |
| K. Capture-recapture | Подтверждено частично | Модели в исследовании обычно занижали число дефектов, особенно при числе инспекторов меньше четырёх; отдельно о Линкольне — Петерсене вывод не найден |
| L. Ссылки | 14 из 14 работ существуют; у трёх есть оговорки | См. таблицу в разделе L |

## A. Калькулятор Windows, √4 − 2

**Вердикт: подтверждено частично.**

Raymond Chen, 2016 [текст], <https://devblogs.microsoft.com/oldnewthing/20160628-00/?p=93765>:

> Try this: Fire up the Windows calculator and ask it to compute √4 − 2. The answer is not zero. It’s
> −1.068281969439142e−19.

> it uses an arbitrary precision arithmetic library for rational operations: addition, subtraction, multiplication,
> division, and raising to a positive integer power. Other operations use an extended precision library that produces 32
> digits of precision.

Raymond Chen, 4 июля 2018 [текст], <https://devblogs.microsoft.com/oldnewthing/20180704-00/?p=99165>:

> Good news! Square roots of perfect squares are now exact!

Raymond Chen, 2004, о переходе на произвольную точность [текст],
<https://devblogs.microsoft.com/oldnewthing/20040525-00/?p=39193>:

> The standard IEEE floating point library was replaced with an arbitrary-precision arithmetic library.

Версию Windows Chen в прочитанном тексте поста не называет. Википедия [текст, вторичный источник] ссылается на этот пост
и пишет «In Windows 98 and later, it uses an arbitrary-precision arithmetic library»:
<https://en.wikipedia.org/wiki/Windows_Calculator>. Первичного подтверждения именно Windows 98 я не нашёл.

Заголовки Ratpak [текст], <https://github.com/microsoft/calculator/tree/main/src/CalcManager/Ratpack>:
`Copyright (C) 1995-99 Microsoft`, `Date 01-16-95`. Это дата файлов библиотеки. Из неё не следует, что в 1995 году
библиотека уже вышла в составе калькулятора и давала такой остаток.

Release notes Windows Insider [текст], <https://learn.microsoft.com/en-us/windows-insider/archive/new-in-rs5>:

> Previously, when you would calculate the square root of 4, the result would be 1.99999999999999999989317180305609
> which would be rounded to 2 when displayed [...] After this update, the square root calculation now recognizes perfect
> squares and correctly returns exactly 2 for the square root of 4.

Знак: остаток отрицателен. В обычном режиме это −1.068281969439142e−19. В инженерном режиме приводят
−8.1648465955514287168521180122928e−39: <https://www.askvg.com/microsoft-windows-calculator-bug/> [текст, статья и
комментарии 2012 года]. Там же: «This bug exists in almost all Windows versions including Windows XP, Vista, 7 and
Windows 8».

Что не установлено:

- с какой версии воспроизводился именно этот остаток. Сообщений о Windows 98 и 2000 я не нашёл. Один комментатор на
  askvg пишет, что в XP SP2 значение было другим;
- статья Softpedia, на которую ссылается слайд, не прочитана: сайт ответил 403, а запрос копии из веб-архива не разрешил
  auto mode;
- апрель 2018 года относится к сборке Insider (build 17639, по
  [пересказу](https://www.windowslatest.com/2018/04/05/microsoft-fixes-a-long-standing-windows-calculator-bug-in-latest-windows-10-build-17639/amp/)).
  Широкий выпуск — версия 1809 (октябрь 2018), по Википедии.

Для слайда безопасно: «Баг жил больше десяти лет (воспроизводился ещё в Windows XP) и был исправлен в Windows 10 в 2018
году».

## B. California Non-Revocable Parole

**Вердикт: подтверждено. Причина у ревьюера названа неполно.**

Отчёт OIG, май 2011 [текст],
<https://www.oig.ca.gov/wp-content/uploads/2019/05/Special-Report-California-Department-of-Corrections-and-Rehabilitations-Implementation-of-the-Non-Revocable-Parole-Program.pdf>.

Что такое программа (с. 1):

> Before the law’s enactment, when these types of inmates were released from California prisons, they were typically
> subject to parole terms of one to three years and were under some level of supervision by CDCR. [...] Parolees on
> non-revocable parole are not supervised.

Откуда 450 (с. 2):

> approximately 15 percent of the more than 10,000 offenders placed on non-revocable parole were inappropriately placed
> on non-revocable parole during that same time period. Over 450 of these ineligible offenders carry a high risk for
> violence

Метод (с. 12): случайная выборка 200 дел из 10 134. В таблице проекции для «High Violent (5)» стоит 9 дел (4,5 %) → 456.

Причины (с. 13):

> of the 47 scoring errors found in the OIG sample of 200, CDCR has acknowledged that 31 of the errors were directly
> related to the CSRA tool’s mapping table.

Остальные 16 ошибок OIG относит так: 11 — нет доступа к данным о нарушениях надзора в системе самого CDCR (OBIS), 2 —
записи из других штатов, 2 — дела несовершеннолетних, 1 — неверный учёт события.

Отсутствие исходов дел отчёт называет отдельным недостатком данных (с. 2–3):

> Almost half of the 16.4 million arrests reported in the Department of Justice’s database between 2000 and 2009,
> however, lack documented outcomes, such as convictions or other dispositions.

LA Times, 26 мая 2011 [текст], <https://www.latimes.com/archives/la-xpm-2011-may-26-la-me-prisons-20110526-story.html>:

> Using the 15% error rate they found in their sample, investigators estimated that more than 450 violent inmates had
> been released during the first seven months of the program

Та же статья сообщает, что ведомство оспорило выводы.

Следствия для слайда:

- «лица с низким риском отпускаются из переполненных тюрем» и «ошибочно выпущены по УДО» неточны: ошибка касалась режима
  надзора после освобождения;
- главной причиной 47 ошибок в выборке отчёт называет таблицу сопоставления (31 из 47), а не отсутствие исходов дел;
- фразы «отсутствие данных интерпретировалось как отсутствие судимости» в отчёте я не нашёл. Отчёт говорит, что алгоритм
  учитывает только судимости (convictions), поэтому арест без исхода в оценку не попадает, но это уже вывод, а не
  цитата.

## C. Horizon, Далмеллингтон

**Вердикт по механизму: подтверждено частично.** Повторные нажатия Enter подтверждены. Тайм-аут (ни у ревьюера, ни на
слайде) прочитанными источниками не подтверждается.

Technical Appendix к Judgment No 6, п. 167 [текст],
<https://www.judiciary.uk/wp-content/uploads/2019/12/bates-v-post-office-appendix-1.pdf>:

> This problem involved issues relating to two different scripts, the Post Log On script and the Forced Log Out script.
> The latter did not close down the former correctly [...] If the SPM then logged back into the counter to perform a
> transfer of cash from their core branch to the outreach branch, the “pouch delivery” screen would still show, with
> “enter” being enabled. If the SPM were then to press “enter”, then the value of the transaction would repeat.

П. 168: «enter was pressed a further three times».

Письмо Fujitsu 2016 года [текст расшифровки], <https://postofficeinquiry.dracos.co.uk/projects/evidence/FUJ00085967/>:

> Each repeat press of the enter key causes a new remittance to be recorded

Решение, п. 447–448 [текст], <https://www.judiciary.uk/wp-content/uploads/2019/12/bates-v-post-office-judgment.pdf>:

> What happened at Dalmellington was the SPM scanned £8,000 from her core branch into her outreach branch. [...] The
> transfer replicated four times. She had Horizon receipts in her outreach branch of £32,000

> When investigating this Fujitsu found 112 occurrences affecting 88 different branches in the previous 5 years.

В Technical Appendix, п. 169, это «112 potential occurrences», из них 108 исправлены в своё время.

Ни в решении, ни в приложении, ни в письме Fujitsu не сказано, что принудительный выход вызывал тайм-аут неактивности.
По [пересказу](https://www.computerweekly.com/news/366582732/Post-Office-misjudged-campaigner-it-labelled-a-bluffer) из
поисковой выдачи, выходить приходилось из-за зависаний экрана (саму статью открыть не удалось, 403).

Про слайд: «нарушение идемпотентности в случае отмены операции по тайм-ауту» источниками не подтверждается. Точнее:
«после принудительного выхода из системы каждое нажатие Enter повторно записывало перевод». «Нарушение идемпотентности»
как авторская интерпретация уместно.

Остальные цифры слайда, отчёт Inquiry, том 1 [текст],
<https://www.postofficehorizoninquiry.org.uk/sites/default/files/2025-07/Post%20Office%20Horizon%20IT%20Inquiry%20Final%20Report%20Volume%201_0.pdf>:

- п. 3.24: «approximately 1,000 persons were prosecuted and convicted». «Более 900» согласуется;
- п. 3.8, 3.10: Post Office назвала 6 почтмейстеров и ещё 7 человек, чьи семьи связывают самоубийство со скандалом;
- п. 3.12: «whilst I cannot make a definitive finding that there is a causal connection between the deaths of all 13
  persons and Horizon, I do not rule it out as a real possibility». «13 самоубийств, потенциально связанных»
  сформулировано корректно.

Компенсации, GOV.UK, данные на 30 сентября 2026 года [текст],
<https://www.gov.uk/government/publications/post-office-horizon-financial-redress-and-legal-costs-data-for-2026/post-office-horizon-financial-redress-data-as-of-30-september-2026>:

> As of 30 September 2026, approximately £1,727 million has been paid to over 14,000 claimants.

«Более 1 миллиарда» верно; актуальнее — «около £1,7 млрд». Выплаты идут по схемам возмещения, а не «по результатам
расследований».

## D. Therac-25

**Вердикт: подтверждено.**

Leveson, Turner, перепечатка IEEE Computer 1993 [текст], части 1–5:
<https://web.mit.edu/6.033/2004/wwwdocs/papers/Therac_3.html>; полный скан:
<https://www.cs.columbia.edu/~junfeng/08fa-e6998/sched/readings/therac25.pdf>.

О переполнении:

> The software problem for the second Yakima accident is fairly well established and different from that implicated in
> the Tyler accidents. There is no way to determine what particular software design errors were related to the
> Kennestone, Hamilton, and first Yakima accidents.

> on every 256th pass through Set-Up Test, the upper collimator will not be checked and an upper collimator fault will
> not be detected.

О Тайлере:

> the Tyler error occurred when the operator made an entry indicating the mode/energy, went to the command line, then
> moved the cursor up to change the mode/energy, and returned to the command line all within 8 seconds.

Смерти, связанные с передозировкой:

- Тайлер, март 1986: «He died from complications of the overdose five months after the accident»;
- Тайлер, апрель 1986: «This patient died from the overdose on May 1, 1986»;
- Якима, январь 1987: «The patient died in April from complications related to the overdose» (у пациента был рак в
  терминальной стадии, иск урегулирован во внесудебном порядке).

Пациентка в Гамильтоне умерла от рака, не от передозировки. Итого три смерти — это подсчёт по отдельным случаям.

## E. Mars Climate Orbiter

**Вердикт: факт подтверждён, вывод ревьюера — суждение, а не факт.**

MCO Mishap Investigation Board, Phase I Report [текст], <https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf>:

> the root cause for the loss of the MCO spacecraft was the failure to use metric units in the coding of a ground
> software file, “Small Forces,” used in trajectory models. [...] The data in the AMD file was required to be in metric
> units per existing software interface documentation, and the trajectory modelers assumed the data was provided in
> metric units per the requirements.

Значит, один из компонентов не соответствовал спецификации интерфейса, и пример «обе системы корректны, а композиция
нет» здесь не подходит. Тот же отчёт перечисляет и системные причины, в том числе «Verification and validation process
did not adequately address ground software». Пример годится для тезиса «дефект на границе компонентов не поймали, потому
что проверка интерфейса была недостаточной».

## F. NIST: что измерено

**Вердикт: подтверждено.**

Kuhn, Kacker, Lei, COMPSAC 2016 [текст препринта], <https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=920432>:

> Table 1 and Fig. 1 show the cumulative percentage of failures at different interaction t values

> The fault distributions were derived from failure reports for fielded software products [...] An additional
> distribution is from initial testing of a large distributed database application

Таблица I, строка t = 3: 99, 95, 89, 98, 87, 75, 97, среднее 91,43.

Kuhn, Wallace, Gallo, 2004 [текст препринта],
<https://csrc.nist.gov/CSRC/media/Projects/automated-combinatorial-testing-for-software/documents/kuhn-wallace-gallo-tse-preprint.pdf>:

> We will refer to the number of conditions required to trigger a failure as the failure-triggering fault interaction
> (FTFI) number.

> only 109 of the 342 recalls of software-controlled devices contained enough information to determine the number of
> conditions required to replicate a given failure.

Основные данные статьи — 329 отчётов об ошибках из разработки и интеграционного тестирования системы NASA Goddard.
Название таблицы 1: «Cumulative Percent of Faults Triggered by n-way Conditions».

Можно ли вывести фразу слайда:

- «3-wise покрытие выявляет 9 отказов из 10» — это пересказ среднего по семи наборам (91 %). Разброс при t = 3 — от 75 %
  до 99 %. Набор тестов не строили и долю найденного им не измеряли. Переход «отказ требует не более трёх условий →
  3-wise набор его выявит» верен только если модель факторов и значений содержит нужные значения, оракул замечает отказ,
  а отказ не зависит от порядка событий;
- «больше шести факторов не понадобилось ни разу» — в изученных наборах верно: «no failure has been reported involving
  more than six variables interacting».

Корректная подпись: «В изученных отчётах об отказах в среднем 9 из 10 воспроизводились сочетанием не более трёх условий;
больше шести не требовалось».

Замечание о формулировке самого NIST: SP 800-142 называет то же распределение «detection rate», поэтому ошибка слайда
происходит из терминологии первоисточника.

## G. JupiterResearch / Akamai, 2006

**Вердикт: подтверждено, но оригинал отчёта не прочитан.**

Цитата отчёта по статье 2014 года [пересказ с дословной цитатой],
<http://mincingthoughts.blogspot.com/2014/07/web-performance-standards-finding-value.html>:

> Overall, 28 percent of online shoppers will not wait longer than four seconds for a Web site page to load before
> leaving. Broadband users are even less tolerance of slow rendering. A full one-third of online shoppers with a
> broadband connection are unwilling to wait more than four seconds (compared with 19 percent of online shoppers with a
> dial-up connection).

Пресс-релизная формулировка [текст перепечатки],
<https://www.govtech.com/archive/Research-Identifies-Four-Second-Threshold-of.html>:

> Four seconds is the maximum length of time an average online shopper will wait for a Web page to load before
> potentially abandoning a retail site.

Пробовал: Akamai (403), DocPlayer (не ответил). Выборка — 1058 покупателей, первая половина 2006 года. Слайд повторяет
пресс-релиз; данные опроса означают другое: большинство (72 %) не говорит, что уйдёт через 4 секунды.

## H. Пирамида тестирования

**Вердикт: подтверждено.**

Фаулер, раздел Etymology [текст], <https://martinfowler.com/bliki/TestPyramid.html>:

> Most people know about the the Test Pyramid due to Mike Cohn, when he described it in his 2009 book Succeeding with
> Agile. [...] He originally drew it in conversation with Lisa Crispin in 2003-4 and described it at a scrum gathering
> in 2004. Jason Huggins independently came up with the same idea around 2006.

## I. Таймауты по умолчанию

**Вердикт: значения на слайде верны.**

| Инструмент | Настройка | Значение | Источник [текст] и цитата |
| --- | --- | --- | --- |
| Selenide | `timeout` | 4 с | <https://selenide.org/javadoc/current/com/codeborne/selenide/Configuration.html>: «Default value: 4000 (milliseconds)» |
| Cypress | `defaultCommandTimeout` | 4 с | <https://docs.cypress.io/app/references/configuration>: «defaultCommandTimeout 4000» (таблица) |
| Playwright | `expect` | 5 с | <https://playwright.dev/docs/test-timeouts>: «Expect timeout 5_000 ms Timeout for each assertion» |
| Playwright | таймаут теста | 30 с | там же: «Playwright Test enforces a timeout for each test, 30 seconds by default» |
| WebdriverIO | `waitforTimeout` | 5 с | <https://webdriver.io/docs/configuration>: «Default 5000» |
| Awaitility | `awaitility.defaultTimeout` | 10 с | <https://github.com/awaitility/awaitility/blob/master/awaitility/src/main/java/org/awaitility/Awaitility.java>: `getDurationFromSystemProperty("awaitility.defaultTimeout", TEN_SECONDS)` |

Значения относятся к разным вещам (ожидание элемента, команды, проверки), это стоит иметь в виду при сравнении.

## J. Минимальный покрывающий массив

**Вердикт: подтверждено.**

SP 800-142, п. 7.3 [текст], <https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-142.pdf>:

> Generating covering arrays for combinatorial tests is complex; it has been shown to be an NP-hard problem.

Ссылки на доказательство в этом месте нет.

Обзор Kampel, Simos, Theoretical Computer Science 800 (2019), 107–124, DOI 10.1016/j.tcs.2019.10.019, сам не читал
[аннотация в выдаче]. Читал диссертацию Kampel (TU Wien, 2024), раздел 2.2 которой, по словам автора, основан на этой
публикации [текст]:
<https://repositum.tuwien.at/bitstream/20.500.12708/214325/1/Kampel%20Ludwig%20-%202024%20-%20Combinatorial%20design%20theory%20and%20applications%20for%20software...pdf>.

> While optimal CA generation appears to be a challenging task, we do not know about its actual computational
> complexity. However, in several publications the problem is termed as NP-hard, without any reference or referring to
> the hardness of a related, but not identical problem

> the result of Seroussi and Bshouty (see Theorem 2.2.32) is misinterpreted or miscited all too often

Что доказано:

- **переменная сила** (задан набор сочетаний параметров, которые надо покрыть), двоичный алфавит: задача о размере
  NP-полна, построение NP-трудно (Corollary 2.2.35, опирается на Seroussi, Bshouty 1988);
- **запрещённые сочетания** (CAFE, попарное покрытие): задачи существования и размера NP-полны при указанных в Theorem
  2.2.48 условиях (Maltais, Moura);
- **равномерная сила t без ограничений**: сложность неизвестна.

Для слайда: «Минимальный набор строить вычислительно трудно: с ограничениями и при переменной силе задача NP-трудна».

## K. Capture-recapture

**Вердикт: подтверждено частично.**

Саму статью IEEE TSE 26(6), 2000, DOI 10.1109/32.852741, прочитать не удалось: у Semantic Scholar статус CLOSED,
репозиторий University of Limerick ответил 403. Прочитал технический отчёт тех же четырёх авторов, предшествующую версию
работы [текст], <https://edocs.tib.eu/files/e001/254163734.pdf>:

> When the number of inspectors is below 4, no model is sufficiently accurate and underestimation may be substantial.

> the capture-recapture models and their estimators that we evaluated tend to underestimate the number of defects, with
> underestimation being largest when there are less than four inspectors.

Там же рекомендуют модель с разной вероятностью обнаружения дефектов и оценку Jackknife при четырёх и более инспекторах.

Формулировка: «на данных инспекций модели capture-recapture обычно занижали число дефектов, при двух-трёх инспекторах —
существенно». Пример на слайде (два корректора) попадает как раз в эту область. Что смещение вызвано именно разной
обнаружимостью и что вывод относится конкретно к оценке Линкольна — Петерсена, по прочитанным местам я не подтверждаю.

## L. Работы, на которые ссылаются ревьюеры

| № | Существует, авторы и год | Приписанный вывод | Что видел |
| --- | --- | --- | --- |
| 1 | Да: Kim, Garg, Peng, Garg, 2025 | Есть, с уточнением | текст |
| 2 | Да: Ron, Baudry, Monperrus, 2026 | Есть | аннотация |
| 3 | Да: Konstantinou, Degiovanni, Papadakis, 2024 | Есть; название сменилось | аннотация |
| 4 | Да: Zhao, Zhou, Cohen, 2026 | Есть | аннотация |
| 5 | Да: пост Anthropic | Есть | текст |
| 6 | Да: Alshahwan и соавт., 2024 | Есть, все четыре числа | аннотация |
| 7 | Да: Foster и соавт., 2025 | Работа соответствует | аннотация |
| 8 | Да: Liu, Xia, Wang, Zhang, 2023 | Работа соответствует | аннотация |
| 9 | Да: Yuan и соавт., 2014 | Есть, с уточнением о 98 % и 77 % | текст |
| 10 | Да: Knight, Leveson, 1986 | Есть | аннотация в копии статьи |
| 11 | Да: Butler, Finelli, 1993 | Есть | текст препринта |
| 12 | Да: Myers | Есть | пересказ главы |
| 13 | Да: Bacchelli, Bird, 2013 | Работа соответствует | текст (начало) |
| 14 | Да: Kuhn, Higdon, Lawrence, Kacker, Lei, 2012 | Работа соответствует | аннотация |

1. <https://arxiv.org/abs/2506.07962>: «on one leaderboard dataset, models agree 60% of the time when both models err».
   Уточнение: это доля случаев, когда обе модели дали **один и тот же неверный ответ**, при условии что обе ошиблись, на
   одном наборе (HELM). При случайном выборе неверного ответа было бы 1/3.
2. <https://arxiv.org/abs/2606.20158>: «across majority voting three-version units, the mean failure count drops from
   387.44 for single versions to 130.99 for triples». Та же аннотация сообщает о существенной доле общих отказов.
3. <https://arxiv.org/abs/2410.21136v1> называется «Do LLMs generate test oracles that capture the actual or the
   expected program behaviour?». Текущая версия называется «Can we find bugs using LLM-generated oracles?»:
   <https://arxiv.org/abs/2410.21136>. Вывод: «LLM-based test generation approaches mainly capture the actual program
   behavior making bug detection difficult».
4. <https://arxiv.org/abs/2607.22883>: ошибочный код в промпте «significantly increases "misguided tests" that assert
   incorrect behavior while simultaneously suppressing the generation of effective, bug-finding tests».
5. <https://www.anthropic.com/research/migrating-api-to-rust>: «when we audited the ported tests, we found more than 100
   weakened assertions».
6. <https://arxiv.org/abs/2402.09171>: «75% of TestGen-LLM's test cases built correctly, 57% passed reliably, and 25%
   increased coverage. [...] with 73% of its recommendations being accepted». 73 % — это доля принятых рекомендаций на
   test-a-thon, не доля от всех тестов.
7. <https://arxiv.org/abs/2501.12862>: ACH сгенерировал 571 тест, инженеры приняли 73 %, релевантными приватности сочли
   36 %.
8. <https://arxiv.org/abs/2305.01210>: тестов HumanEval стало в 80 раз больше (HumanEval+), pass@k упал на величину до
   19,3–28,9 %.
9. <https://www.usenix.org/system/files/conference/osdi14/osdi14-paper-yuan.pdf>: «almost all (92%) of the catastrophic
   system failures are the result of incorrect handling of non-fatal errors explicitly signaled in software»; «Almost
   all (98%) of the failures are guaranteed to manifest on no more than 3 nodes»; «A majority of the production failures
   (77%) can be reproduced by a unit test». Уточнение: 92 % относится к катастрофическим отказам, а 98 % и 77 % — ко
   всем изученным (198 отказов).
10. Аннотация в копии <https://dspace.mit.edu/server/api/core/bitstreams/1331578f-65c1-4665-a0be-1bc3cdc001d5/content>:
    «A total of twenty seven versions of a program were prepared independently [...] the number of tests in which more
    than one program failed was substantially more than expected».
11. <https://shemesh.larc.nasa.gov/fm/papers/Butler-nonq-paper.pdf>: «the quantification of life-critical software
    reliability is infeasible using statistical methods». Год и выходные данные (TSE 19(1), 3–12) — по метаданным
    Crossref.
12. <https://www.cs.purdue.edu/homes/bxd/307/MyersChap02.html>: «The probability of the existence of more errors in a
    section of a program is proportional to the number of errors already found in that section». Это конспект главы 2 на
    сайте курса, не сама книга.
13. <https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/ICSE202013-codereview.pdf>: «while finding
    defects remains the main motivation for review, reviews are less about defects than expected».
14. <https://csrc.nist.gov/pubs/conference/2012/04/21/combinatorial-methods-for-event-sequence-testing/final>: метод
    строит тестовые последовательности, в которых любые t событий встречаются во всех возможных порядках.

## Что осталось непроверенным

- A: статья Softpedia; версия Windows, начиная с которой воспроизводился остаток.
- C: что именно вызывало принудительный выход из Horizon.
- G: оригинал отчёта JupiterResearch.
- J: текст статьи Kampel, Simos в журнале.
- K: журнальная версия Briand и соавт. 2000 года.
- L12: текст книги Myers.
