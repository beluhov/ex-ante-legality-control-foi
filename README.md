[English](#english) | [Български](#bulgarian)

<a id="english"></a>

# Ex-Ante Control According to the Documents Obtained under the Access to Public Information Act: Procedure BG-RRP-1.015 "School STEM Environment"

## 1. Installation

Python is not needed to read the publication — the PDF and the no-code notebook in Section 2 open directly. The installation below is needed only to re-run the computations.

The executable notebook runs offline in **Python 3.13** using the dependency version ranges in `requirements.txt` (`pandas`, `numpy`, `scipy`, `matplotlib`, `statsmodels`, `networkx`, `scikit-learn`, `jupyter`, `nbconvert`, `nbformat`, `ipykernel`, `openpyxl`).

```bash
# Windows:
py -3.13 -m venv .venv
# Linux / macOS:
python3.13 -m venv .venv
# Windows (PowerShell):
.venv\Scripts\Activate.ps1
# Linux / macOS:
source .venv/bin/activate

pip install -r requirements.txt
jupyter lab FOI_ExAnte_Legality_Control_print_EN.ipynb
```

## 2. Files

- **`FOI_ExAnte_Legality_Control_print_EN.ipynb`** — Full executable analysis notebook with Python code, consistency tests, bootstrap intervals, and figure generation reading strictly from the local `data/` directory.
- **`FOI_ExAnte_Legality_Control_print_EN_nocode.ipynb`** — Clean Markdown publication notebook without code cells, prepared for direct reading in GitHub or JupyterLab.
- **`FOI_ExAnte_Legality_Control_EN.pdf`** — Print-ready PDF version of the publication.

## 3. Data and Methodology

This study evaluates documented ex-ante legality control in public procurement under procedure BG-RRP-1.015 "School STEM Environment" using a pseudonymised corpus of Access to Public Information Act (APIA) files provided by 322 schools (278 with contracts; 1,395 contracts; 2,492 control actions; 7,629 payment records; EUR 28,062,137.01 excl. VAT across 1,233 priced contracts).

**Input data (`data/`).** All computations read strictly from the local pseudonymised CSV tables and metadata in `data/`:
- APIA documentary corpus tables: `data/schools.csv`, `data/contracts.csv`, `data/control_actions.csv`, `data/execution_payments.csv`, `data/classifier_checks.csv`, `data/project_budgets.csv`, `data/practice_codebook.csv`, `data/00_ЗДОИ_stats_oblasti.csv`, `data/00_ЗДОИ_stats_uchilishta.csv`, and `data/source_manifest_07.json`;
- Reference tables for cross-checks: `data/adfi_classification.csv`, `data/adfi_reports_meta.csv`, `data/classifier_classes.csv`, and `data/e2_conclusions_summary.csv`;
- Derived verification tables in `data/derived/` and integrity register `data/MANIFEST.csv`.

**Methodological approach.** For each contract, the analysis checks whether the school file documents an ex-ante legality checklist at three moments: before commitment (`преди_поемане`, Indicator 1, class `10.01`), under Art. 237b PPA for procurements weighing heavily on the school's budget (`чл_237б_ЗОП`, Indicator 2, class `10.04`), and before expenditure (`преди_разход`, Indicator 3). Using the last checklist of each type, timeliness is measured as the difference in days between the checklist date and the contract date: 0 or less means the checklist was drawn up no later than the contract, i.e. on time ($\Delta t = \text{checklist date} - \text{contract date} \le 0$). The study also evaluates checklist formality, segregation of duties, documented internal rules (class `10.03`), direct-award splitting (classes `1.01` and `1.02`), and recorded control results by risk practice. Statistical inference uses pre-specified decision rules, Wilson 95% confidence intervals, school-cluster bootstrap intervals (10,000 replications), and 24 variants of the check (specifications) with different assumptions — for example, treating a missing checklist as timely or using only dated checklists — and for different groups of contracts.

## 4. Economic Findings for Financial Control

**An indicator is not a proven violation.** An indicator in the APIA documentary corpus identifies a documented control gap or risk signal, not a proven legal violation.

**Economic meaning of the hypothesis.** Ex-ante control of legality makes economic sense only if it is performed before the school takes the commitment, that is, before it signs the contract. After the signature the commitment has already been taken, and a check can only establish a violation, but cannot prevent the expenditure. The evidence of such control in the file is the checklist of the financial controller. The checklist is timely if it is dated not later than the contract.

Hypothesis `H3` tests whether the contracts without a timely documented checklist are more than 5%, that is, more than one in every twenty contracts. So that the problem is not overstated, the threshold is compared with the more cautious estimate: the lower bound of the 95% confidence interval. This is the share below which the true value almost certainly does not fall. If the hypothesis is confirmed, the omission is not a single error but a weakness of the control system: public funds are committed without a check of legality, and the second line of defense does not perform its preventive function. In that case control has to be strengthened in the school itself before the contract is signed, instead of relying on the checklist before payment or on the later inspection.

**What is measured.** Across the 322 schools providing documents under the APIA, 278 schools have 1,395 contracts in total; 1,233 contracts state an amount and are worth EUR 28,062,137.01 excl. VAT (value percentages below are shares of this contracted amount; amounts are contracted, not paid).

**Timeliness of the checklist before commitment: `H3` is confirmed.** 1,213 of the 1,395 contracts (86.95% of the 1,395 contracts) were signed without a timely documented checklist. They are worth EUR 24,831,164.29, or 88.49% of the contracted value—almost nine of every ten euros are contracted before legality is checked. 1,104 of these contracts (EUR 22,163,310.10) have no linked checklist at all. The lower bounds of the 95% confidence intervals are 85.08% (Wilson method, on individual contracts) and 83.77% (bootstrap by school, which accounts for the contracts of one school not being independent), far above the 5% threshold. `H3` is confirmed in all 24 variants of the check as well.

![Contracts without a timely pre-commitment checklist](fig_pdf/F2_h3_pre_commitment_control_en.png)

*Figure: Contracts without a timely pre-commitment checklist: main rule and sensitivity specifications with 95% school-cluster bootstrap CIs (`N = 1,395`). Source: Local APIA corpus (`data/contracts.csv`, `data/control_actions.csv`).*

**Special ex-ante control under Art. 237b PPA.** Art. 237b requires a separate ex-ante control when a procurement is at least BGN 5,000,000 or at least 10% of the school's last approved budget. In the corpus, 233 contracts worth EUR 11,081,028.52 meet the 10% criterion, yet control is documented for only 1 of them. The remaining 232 contracts (99.57% of the 233 applicable contracts) are worth EUR 11,033,935.84, or 39.32% of the contracted value.

![Applicability and documented performance of ex-ante control under Art. 237b PPA](fig_pdf/F5_art237b_ex_ante_control_en.png)

*Figure: Applicability and documented performance of ex-ante control under Art. 237b PPA by budget source and contracted value (`N = 233` applicable contracts). Source: Local APIA corpus (`data/contracts.csv`, `data/project_budgets.csv`).*

**Formality instead of a barrier, and pre-payment asymmetry.** A checklist is considered formal if it is issued for several contracts at once, is signed by the contracting authority itself, or approves despite a risk practice. The last checklist is formal for 135 of 291 contracts (46.39%) before commitment and for 206 of 274 contracts (75.18%) before expenditure. A refusal occurs in only 12 of the 2,492 control actions (0.48%). A timely and non-formal checklist—a real barrier before signature—exists for only 136 contracts worth EUR 2,087,933.76. Moreover, the checklist before payment does not replace control before commitment: of the 264 contracts with a checklist before expenditure, 212 (80.30%, worth EUR 4,757,917.71) have no timely control before commitment. The chronological chain "protocol, invoice, checklist, payment order" is confirmed for only 11 of the 1,530 linked payment records (0.72%); in 181 records (11.83%) the order is reversed, and in 1,338 (87.45%) it cannot be verified because dates are missing.

![Ex-ante control asymmetry along the expenditure cycle](fig_pdf/F7_pre_payment_asymmetry_en.png)

*Figure: Ex-ante control asymmetry along the expenditure cycle for contracts with a linked pre-expenditure action (`N = 274`). Source: Local APIA corpus (`data/contracts.csv`, `data/control_actions.csv`).*

**Control environment, caught vs. missed practices, and scope limits.** 72 of the 271 schools with control actions (26.57%) have no documented internal rules for ex-ante control; they manage 329 contracts worth EUR 6,748,858.98, or 24.05% of the contracted value. Under the strict rule (a risk practice is caught only when the timely pre-commitment checklist is a refusal), control caught none of the 73 contracts with a mark of procurement splitting and none of the 9 contracts awarded directly at or above the threshold. The corpus covers 12.51% of the 2,222 schools with a contract in the country (with 92 of the 322 schools in Varna region); results describe documented control in this observed group and are not a national estimate. Economically, restoring preventive control requires: (1) risk-based internal rules with segregated functions and individualised checklists; (2) a real pre-commitment and Art. 237b PPA filter checking documentation and thresholds; and (3) a chronological payment chain with a substantive opinion of the controller before each payment.

![Recorded ex-ante control outcomes by risk practice](fig_pdf/F8_caught_missed_practices_en.png)

*Figure: Recorded ex-ante control outcomes by risk practice and public-data signal before commitment and before expenditure. Source: Local APIA corpus (`data/contracts.csv`, `data/control_actions.csv`, `data/classifier_checks.csv`).*

---

<a id="bulgarian"></a>

# Предварителен контрол по документите, получени по ЗДОИ: процедура BG-RRP-1.015 „Училищна STEM среда“

## 1. Инсталация

Python не е нужен, ако искате само да прочетете публикацията — PDF файлът и публикацията без код от раздел 2 се отварят директно. Инсталацията по-долу е нужна само за повторно изпълнение на изчисленията.

Изпълнимата тетрадка работи офлайн в **Python 3.13** с диапазоните от версии на библиотеките в `requirements.txt` (`pandas`, `numpy`, `scipy`, `matplotlib`, `statsmodels`, `networkx`, `scikit-learn`, `jupyter`, `nbconvert`, `nbformat`, `ipykernel`, `openpyxl`).

```bash
# Windows:
py -3.13 -m venv .venv
# Linux / macOS:
python3.13 -m venv .venv
# Windows (PowerShell):
.venv\Scripts\Activate.ps1
# Linux / macOS:
source .venv/bin/activate

pip install -r requirements.txt
jupyter lab FOI_ExAnte_Legality_Control_print_BG.ipynb
```

## 2. Файлове на разработката

- **`FOI_ExAnte_Legality_Control_print_BG.ipynb`** — Пълна изпълнима разработка с Python код, тестове за съгласуваност, клъстерни bootstrap интервали и генериране на графиките, работеща единствено върху локалната папка `data/`.
- **`FOI_ExAnte_Legality_Control_print_BG_nocode.ipynb`** — Чиста Markdown публикация без кодови клетки, подготвена за директно четене в GitHub или JupyterLab.
- **`FOI_ExAnte_Legality_Control_BG.pdf`** — Готов за печат PDF файл на публикацията.

## 3. Изходни данни и методически подход

Настоящото изследване оценява документирания предварителен контрол за законосъобразност при обществените поръчки по процедура BG-RRP-1.015 „Училищна STEM среда“ върху псевдонимизирана съвкупност от документи по Закона за достъп до обществена информация (ЗДОИ), предоставени от 322 училища (278 с договори; 1 395 договора; 2 492 контролни действия; 7 629 платежни записа; 28 062 137,01 € без ДДС по 1 233 остойностени договора).

**Изходни данни (`data/`).** Всички изчисления четат единствено от локалните псевдонимизирани CSV таблици и метаданни в `data/`:
- таблици от документалния корпус по ЗДОИ: `data/schools.csv`, `data/contracts.csv`, `data/control_actions.csv`, `data/execution_payments.csv`, `data/classifier_checks.csv`, `data/project_budgets.csv`, `data/practice_codebook.csv`, `data/00_ЗДОИ_stats_oblasti.csv`, `data/00_ЗДОИ_stats_uchilishta.csv` и `data/source_manifest_07.json`;
- референтни таблици за съпоставки: `data/adfi_classification.csv`, `data/adfi_reports_meta.csv`, `data/classifier_classes.csv` и `data/e2_conclusions_summary.csv`;
- производни таблици в `data/derived/` и регистър за целостта `data/MANIFEST.csv`.

**Методически подход.** За всеки договор се проверява дали в досието има документиран контролен лист на финансовия контрольор в три момента: преди поемане на задължение (`преди_поемане`, Индикатор 1, клас `10.01`), по чл. 237б от ЗОП при поръчки с висока тежест за бюджета (`чл_237б_ЗОП`, Индикатор 2, клас `10.04`) и преди разход (`преди_разход`, Индикатор 3). Ползва се последният контролен лист от всеки вид, като своевременността се измерва като разликата в дни между датата на контролния лист и датата на договора: 0 или по-малко означава, че листът е съставен не по-късно от договора, тоест своевременно ($\Delta t = \text{дата на листа} - \text{дата на договора} \le 0$). Оценяват се още формалността на листовете, разделението на функциите, вътрешните правила (клас `10.03`), разделянето при директни възлагания (класове `1.01` и `1.02`) и регистрираните резултати по рискови практики. Статистическата проверка прилага предварително зададени правила за решение, 95% доверителни интервали на Уилсън, клъстерен bootstrap по училища (10 000 повторения) и 24 варианта на проверката (спецификации) с различни допускания — например липсващият лист да се приеме за своевременен или да се вземат само датираните листове — и за различни групи договори.

## 4. Икономически изводи за финансовия контрол

**Индикаторът не е доказано нарушение.** Индикаторът в документалния корпус по ЗДОИ установява документиран контролен пропуск или сигнал за риск, а не доказано правно нарушение.

**Икономическо значение на хипотезата.** Предварителният контрол за законосъобразност има икономически смисъл само ако е извършен, преди училището да поеме задължението, тоест преди да подпише договора. След подписа задължението вече е поето и проверката може само да установи нарушение, но не и да предотврати разхода. Доказателство за такъв контрол в досието е контролният лист на финансовия контрольор. Листът е своевременен, ако е датиран не по-късно от договора.

Хипотеза `H3` проверява дали договорите без своевременен документиран контролен лист са повече от 5%, тоест повече от един на всеки двадесет договора. За да не се надцени проблемът, с прага се сравнява по-предпазливата оценка: долната граница на 95% доверителен интервал. Това е делът, под който действителната стойност почти сигурно не пада. Ако хипотезата се потвърди, пропускът не е единична грешка, а слабост на контролната система: публични средства се поемат без проверка за законосъобразност и втората линия на защита не изпълнява превантивната си функция. Тогава контролът трябва да се укрепи в самото училище преди подписването на договора, вместо да се разчита на листа преди плащане или на последващата инспекция.

**Какво се измерва.** От 322-те училища, предоставили документи по ЗДОИ, 278 имат общо 1 395 договора; 1 233 от тях имат посочена сума и струват общо 28 062 137,01 € без ДДС (процентите от стойността по-долу са от тази договорена сума; сумите са договорени, а не платени).

**Своевременност на контролния лист преди поемане на задължение: `H3` се потвърждава.** 1 213 от 1 395-те договора (86,95% от 1 395-те договора) са сключени без своевременен документиран контролен лист. Те струват 24 831 164,29 €, или 88,49% от договорената стойност — почти девет от всеки десет евро са договорени без своевременна проверка за законосъобразност. 1 104 от тези договора (22 163 310,10 €) нямат никакъв свързан лист. Долните граници на 95% доверителните интервали са 85,08% (по метода на Уилсън, върху отделните договори) и 83,77% (bootstrap по училища, който отчита, че договорите на едно училище не са независими), много над прага от 5%. `H3` се потвърждава и в 24-те варианта на проверката.

![Договори без своевременен контролен лист преди задължение](fig_pdf/F2_h3_pre_commitment_control_bg.png)

*Фигура: Договори без своевременен контролен лист преди задължение: основно правило и проверки за чувствителност с 95% клъстерни bootstrap ДИ (`N = 1 395`). Източник: Локален ЗДОИ масив (`data/contracts.csv`, `data/control_actions.csv`).*

**Специален предварителен контрол по чл. 237б от ЗОП.** Чл. 237б изисква отделен предварителен контрол, когато поръчката е поне 5 000 000 лв. или поне 10% от последния одобрен бюджет на училището. В корпуса това са 233 договора на стойност 11 081 028,52 €, всички по критерия 10%, като контролът е документиран само за 1 от тях. Останалите 232 договора (99,57% от 233-те приложими) струват 11 033 935,84 €, или 39,32% от договорената стойност.

![Приложимост и документиране на контрола по чл. 237б от ЗОП](fig_pdf/F5_art237b_ex_ante_control_bg.png)

*Фигура: Приложимост и документиране на контрола по чл. 237б от ЗОП по източник на бюджет и договорена стойност (`N = 233` приложими договора). Източник: Локален ЗДОИ масив (`data/contracts.csv`, `data/project_budgets.csv`).*

**Формалност вместо бариера и контролна асиметрия преди плащане.** Лист, издаден за няколко договора наведнъж, подписан от самия възложител или одобряващ въпреки рискова практика, се смята за формален. Последният лист е формален при 135 от 291 договора (46,39%) преди задължението и при 206 от 274 договора (75,18%) преди разхода. Отказ има само в 12 от 2 492-те контролни действия (0,48%). Своевременен и неформален лист — реална бариера преди подписа — има само при 136 договора на стойност 2 087 933,76 €. Освен това листът преди плащане не замества контрола преди задължението: от 264-те договора с лист преди разход 212 (80,30%, на стойност 4 757 917,71 €) нямат своевременен контрол преди задължението. Хронологичният ред „протокол, фактура, лист, платежно нареждане“ е потвърден само при 11 от 1 530-те свързани платежни записа (0,72%); при 181 записа (11,83%) редът е обърнат, а при 1 338 (87,45%) не може да се провери поради липсващи дати.

![Контролна асиметрия по хода на разхода](fig_pdf/F7_pre_payment_asymmetry_bg.png)

*Фигура: Контролна асиметрия по хода на разхода при договорите със свързано действие преди разход (`N = 274`). Източник: Локален ЗДОИ масив (`data/contracts.csv`, `data/control_actions.csv`).*

**Контролна среда, уловени спрямо пропуснати практики и граници на извода.** 72 от 271-те училища с контролни действия (26,57%) нямат документирани вътрешни правила за предварителен контрол; те управляват 329 договора на стойност 6 748 858,98 €, или 24,05% от договорената стойност. По строгото правило (уловен е само случай, при който своевременният лист преди задължението е отказ) контролът не е уловил нито един от 73-те договора с белег за разделяне на поръчка и нито един от 9-те договора, възложени директно на или над прага. Корпусът покрива 12,51% от 2 222-те училища с договор в страната (като 92 от 322-те училища са в област Варна); резултатите описват документирания контрол в тази наблюдавана група и не са национална оценка. Икономически възстановяването на превантивната функция изисква: (1) вътрешни правила, основани на риска, с разделени функции и индивидуализирани контролни листове; (2) реален филтър преди поемането на задължението и по чл. 237б от ЗОП, проверяващ документацията и праговете; и (3) хронологична платежна верига със съдържателно мнение на контрольора преди всяко плащане.

![Регистрирани резултати от предварителния контрол по рискови практики](fig_pdf/F8_caught_missed_practices_bg.png)

*Фигура: Регистрирани резултати от предварителния контрол по рискови практики и ИСУН сигнали преди задължение и преди разход. Източник: Локален ЗДОИ масив (`data/contracts.csv`, `data/control_actions.csv`, `data/classifier_checks.csv`).*
