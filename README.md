# Predviđanje prihoda od prodaje – Marketing & Sales

Seminarski rad iz mašinskog učenja u programskom jeziku **R**. Cilj projekta je analiza faktora koji utiču na ostvareni prihod od prodaje (`sales_revenue_usd`) i razvoj regresionih modela koji predviđaju prihod na osnovu marketinških ulaganja, kanala prodaje i ponašanja kupaca.

**Autori:** Danilo Novaković (101/2018), Luka Jevtić (64/2017)

**Fakultet:** Prirodno-matematički fakultet, Univerzitet u Kragujevcu

## Sadržaj

1. [Motivacija](#motivacija)
2. [Podaci](#podaci)
3. [Tok analize](#tok-analize)
4. [Rezultati modelovanja](#rezultati-modelovanja)
5. [Zaključak](#zaključak)
6. [Ograničenja](#ograničenja)
7. [Pokretanje projekta](#pokretanje-projekta)
8. [Struktura repozitorijuma](#struktura-repozitorijuma)

## Motivacija

Analiza i predviđanje prihoda od prodaje važni su za uspešno poslovanje jer omogućavaju kompanijama da efikasnije rasporede marketinške budžete, optimizuju prodajne kanale i donose bolje poslovne odluke. Umesto oslanjanja isključivo na subjektivne procene, koriste se podaci i algoritmi mašinskog učenja.

Iz ugla nauke o podacima, ovo je problem **regresije**, jer je ciljna promenljiva kontinuirana vrednost prihoda. Zbog izražene desne asimetrije ciljne promenljive (skewness ≈ 6.63), primenjena je logaritamska transformacija:

```r
log_revenue = log(sales_revenue_usd)
```

Transformacija smanjuje asimetriju raspodele, ublažava uticaj ekstremnih vrednosti i omogućava pogodnije regresiono modelovanje.

## Podaci

Korišćen je skup podataka **Marketing & Sales** sa platforme Kaggle:

[Marketing & Sales Dataset – Kaggle](https://www.kaggle.com/datasets/abdelfattahibrahim/marketing-sales-dataset)

Osnovne karakteristike skupa:

- **60.000 instanci** i **23 originalne promenljive**.
- Podaci obuhvataju poslovanje na MENA tržištu (Alexandria, Amman, Cairo, Casablanca, Dubai, Kuwait i Riyadh).
- Vremenski period: **2020–2023**, sa približno 15.000 transakcija godišnje.
- **Ciljna promenljiva:** `sales_revenue_usd` – ostvareni prihod od prodaje izražen u američkim dolarima.
- Prosečan prihod iznosi približno 5.911 USD, medijana oko 4.340 USD, dok maksimalna vrednost dostiže približno 190.377 USD.
- U skupu nema potpuno dupliranih redova, a opsezi vrednosti posmatranih promenljivih su logički prihvatljivi.

Skup podataka deluje **sintetički**, što treba uzeti u obzir prilikom tumačenja rezultata i njihovog eventualnog prenošenja na realno poslovanje.

### Pregled originalnih promenljivih

| Naziv kolone | Opis promenljive |
| :--- | :--- |
| `id` | Jedinstveni identifikacioni broj transakcije. |
| `date` | Datum izvršene transakcije. |
| `region` | Geografski region u okviru MENA tržišta. |
| `sales_channel` | Kanal prodaje (Online, Retail Store, Direct Sales, Social Media, Wholesale). |
| `product_category` | Kategorija proizvoda. |
| `customer_segment` | Segment kupca (Regular, New, Corporate, VIP). |
| `season` | Sezona, odnosno kvartal u godini (Q1, Q2, Q3, Q4). |
| `marketing_budget_usd` | Ukupan opredeljeni marketinški budžet u dolarima. |
| `ad_spend_online_usd` | Sredstva uložena u online oglašavanje. |
| `ad_spend_offline_usd` | Sredstva uložena u offline marketinške kampanje. |
| `num_promotions` | Broj aktivnih promotivnih ponuda. |
| `discount_percentage` | Procenat odobrenog popusta. |
| `num_sales_representatives` | Broj angažovanih prodajnih predstavnika. |
| `customer_age` | Starost kupca u godinama. |
| `customer_satisfaction_score` | Ocena zadovoljstva kupca. |
| `competitor_price_index` | Indeks cene konkurencije u odnosu na naš proizvod. |
| `website_traffic` | Saobraćaj na veb-sajtu. |
| `conversion_rate` | Stopa konverzije posetilaca u kupce. |
| `email_open_rate` | Procenat otvaranja promotivnih mejlova. |
| `social_media_followers` | Broj pratilaca brenda na društvenim mrežama. |
| `days_since_last_purchase` | Broj dana od poslednje kupovine kupca. |
| `num_previous_purchases` | Ukupan broj prethodnih kupovina kupca. |
| `sales_revenue_usd` | Ostvareni prihod od prodaje u dolarima (**ciljna promenljiva**). |

## Tok analize

### 1. Nedostajuće vrednosti i imputacija

- Nedostajuće vrednosti identifikovane su u četiri promenljive: `email_open_rate`, `discount_percentage`, `customer_satisfaction_score` i `days_since_last_purchase`.
- Mehanizam nedostajanja analiziran je pomoću obrazaca nedostajućih vrednosti, indikatora nedostajanja, χ² testova i MCAR testa.
- Anderson-Darling rank test nije pokazao statistički značajnu povezanost nedostajanja sa posmatranim promenljivama (p = 0.681), pa je MCAR prihvaćen kao razumna radna pretpostavka.
- Za obradu nedostajućih vrednosti korišćen je **MICE algoritam sa PMM (Predictive Mean Matching) metodom**, uz parametre `m = 5`, `maxit = 5` i `seed = 123`.
- Imputacija je sprovedena isključivo nad trening skupom, bez uključivanja ciljne promenljive, kako bi se izbeglo curenje podataka (*data leakage*).
- Za dalju analizu korišćen je prvi imputirani skup.

### 2. Feature Engineering

Kreirana su dodatna obeležja radi boljeg predstavljanja poslovnih i marketinških faktora.

Izvedene promenljive obuhvataju:

- **Finansijska i marketinška obeležja:** `total_ad_spend`, `online_share`, `budget_utilization`, `unspent_budget`, `spend_per_rep`, `spend_per_promotion`, `budget_per_traffic`.
- **Logaritamske transformacije:** `log_budget`, `log_traffic`, `log_followers`.
- **Vremenska obeležja:** `month`, `quarter`, `day_of_week`, `is_weekend`, `is_year_end`, `days_since_start`.
- **Obeležja ponašanja kupaca:** `purchase_frequency`, `is_returning`, `customer_age_group`.
- **Tržišna i digitalna obeležja:** `price_advantage`, `effective_discount`, `estimated_conversions`, `traffic_per_follower`.
- **Interakcije:** `segment_product`, `season_product`, `channel_segment`.

### 3. Eksplorativna analiza podataka (EDA) i outlier-i

- Ciljna promenljiva `sales_revenue_usd` pokazuje izraženu desnu asimetriju (skewness ≈ 6.63), zbog čega je transformisana u `log_revenue`.
- Outlier-i su analizirani IQR metodom. Identifikovano je 3.816 opservacija (oko 6.36%) u gornjem repu raspodele.
- Ekstremne vrednosti su zadržane jer nisu delovale kao greške u merenju.
- Sprovedene su univarijatna, korelaciona (Spearman) i kategorijska analiza.
- Analiza je pokazala da su prihodi najviše povezani sa marketinškim i budžetskim promenljivama.
- U vremenskoj analizi uočen je izražen sezonski efekat, naročito tokom četvrtog kvartala.

### 4. Selekcija obeležja i redukcija dimenzionalnosti

Selekcija prediktora sprovedena je kombinovanjem statističkih i modelskih metoda:

1. **Multikolinearnost:** korišćen je GVIF radi identifikovanja redundantnih promenljivih.
2. **Statističko rangiranje:** primenjena je Spearman-ova korelacija za numerička i eta-kvadrat (η²) za kategorijska obeležja.
3. **Model-based selekcija:** korišćeni su Random Forest importance i Lasso regularizacija.
4. `id`, `date` i originalna ciljna promenljiva `sales_revenue_usd` nisu korišćeni kao prediktori.

Poređenje punog modela sa 46 prediktora i redukovanog modela sa 13 prediktora pokazalo je da redukcija složenosti ima minimalan uticaj na performanse:

- Full Model: prilagođeni R² = 0.9438.
- Selected Model: prilagođeni R² = 0.9361.

Konačni skup sadrži **13 prediktora (9 numeričkih i 4 kategorijska)**:

```text
log_budget
total_ad_spend
spend_per_rep
spend_per_promotion
num_promotions
customer_satisfaction_score
conversion_rate
num_previous_purchases
purchase_frequency
product_category
quarter
customer_segment
sales_channel
```

## Rezultati modelovanja

Za treniranje i evaluaciju modela skup podataka podeljen je na:

- **Trening skup:** 80% podataka (48.000 instanci).
- **Test skup:** 20% podataka (12.000 instanci).

Korišćena je **5-fold unakrsna validacija** nad trening skupom. Skaliranje numeričkih promenljivih i obrada kategorijskih nivoa zasnovani su na trening podacima. Modeli predviđaju `log_revenue`, pa su prikazane evaluacione metrike izražene na logaritamskoj skali.

### Poređenje modela

Rezultati evaluacije na izdvojenom test skupu:

| Model | R² | MAE | RMSE |
| :--- | :---: | :---: | :---: |
| **Gradient Boosting (GBM)** | **0.9654** | **0.1018** | **0.1293** |
| Random Forest | 0.9374 | 0.1363 | 0.1738 |
| Linear Regression | 0.9365 | 0.1341 | 0.1750 |
| Lasso Regression | 0.9364 | 0.1342 | 0.1751 |
| Ridge Regression | 0.9278 | 0.1444 | 0.1866 |
| Decision Tree | 0.9091 | 0.1664 | 0.2095 |
| Linear Regression (customer_segment × log_budget) | 0.6678 | 0.3229 | 0.4003 |
| Baseline (srednja vrednost) | -0.0002 | 0.5540 | 0.6946 |

### Ključni uvidi

1. **Najbolji model – Gradient Boosting:** ostvario je R² = 0.9654, MAE = 0.1018 i RMSE = 0.1293, čime je nadmašio sve ostale testirane modele.
2. **Poređenje sa linearnom regresijom:** GBM je smanjio RMSE sa 0.1750 na 0.1293, što predstavlja poboljšanje od preko 26%.
3. **Snažne performanse linearnih modela:** osnovna linearna regresija i Lasso ostvarili su R² vrednosti od približno 0.936.
4. **Značaj nelinearnih odnosa:** dodatno poboljšanje koje ostvaruje GBM ukazuje na postojanje nelinearnih efekata i interakcija.
5. **Najvažniji prediktori:** analiza važnosti promenljivih ukazuje da najveći značaj imaju `customer_segment`, `product_category`, `log_budget` i `total_ad_spend`.
6. **Interpretacija greške:** RMSE od 0.1293 na logaritamskoj skali odgovara približnoj relativnoj grešci predikcije prihoda od oko 13.8% u originalnim jedinicama.

### Podešavanje Gradient Boosting modela

Za konačni GBM model korišćeni su sledeći parametri:

| Parametar | Vrednost |
| :--- | :--- |
| `interaction.depth` | 5 |
| `n.trees` | 150 |
| `shrinkage` | 0.1 |
| `n.minobsinnode` | 10 |

Optimalna konfiguracija izabrana je na osnovu rezultata 5-fold unakrsne validacije.

## Zaključak

Analiza je pokazala da su prihod od prodaje najviše povezani sa segmentom kupaca, kategorijom proizvoda, obimom marketinških ulaganja i sezonalnošću.

Primenom postupaka za obradu nedostajućih vrednosti, inženjeringa obeležja, selekcije prediktora i poređenja različitih regresionih algoritama razvijen je model koji ostvaruje veoma dobre rezultate na posmatranom skupu podataka.

Najbolje performanse ostvario je **Gradient Boosting (GBM)** sa R² = 0.9654, MAE = 0.1018 i RMSE = 0.1293. Rezultati pokazuju da ovaj model uspešno obuhvata složenije odnose između marketinških ulaganja, karakteristika kupaca i prihoda.

Linearna regresija i Lasso takođe su ostvarili dobre rezultate, pa predstavljaju odgovarajuće alternative kada su jednostavnost i interpretabilnost važniji od maksimalne prediktivne preciznosti.

## Ograničenja

- Korišćeni skup podataka deluje sintetički, pa se dobijeni rezultati ne mogu bez dodatne provere direktno generalizovati na realno poslovno okruženje.
- Modeli predviđaju logaritamski transformisanu ciljnu promenljivu, zbog čega metrike treba tumačiti na odgovarajućoj skali.
- Utvrđene povezanosti između prediktora i prihoda ne predstavljaju dokaz uzročno-posledičnih odnosa.
- Za dodatnu potvrdu generalizacije modela bilo bi korisno sprovesti evaluaciju na nezavisnom skupu podataka iz realnog poslovanja.

## Pokretanje projekta

### Potrebni paketi

Za pokretanje analize potrebno je instalirati sledeće R pakete:

```r
install.packages(c(
  "mice", "tidyverse", "knitr", "car", "randomForest",
  "glmnet", "caret", "rpart", "rpart.plot", "vip", "gbm", "scales"
))
```

> Za MCAR test koristi se funkcija `mice::mcar`, pa je potrebna novija verzija paketa `mice`.

### Pokretanje ažurirane verzije projekta

U repozitorijumu se nalaze dve verzije projekta:

- `project/` – prvobitna verzija projekta.
- `project_with_update/` – ažurirana verzija projekta, sa izmenama i dopunama analize.

Za pokretanje ažurirane verzije preporučuje se sledeći postupak:

1. Klonirajte repozitorijum:

```bash
git clone https://github.com/lukaJevtic1/marketing-sales-machine-learning.git
```

2. Otvorite `project_with_update/project.Rproj` u RStudiju.

3. Otvorite `project.Rmd` iz foldera `project_with_update`.

4. Pokrenite kompletnu analizu pomoću opcije **Knit**, ili izvršavajte blokove koda redom.

5. Skup podataka `marketing_sales_dataset.csv` učitava se iz odgovarajućeg foldera projekta.

Ako želite da pokrenete prvobitnu verziju, otvorite `project/project.Rproj` i pratite iste korake.

## Struktura repozitorijuma

```text
marketing-sales-machine-learning/
├── project/
│   ├── project.Rmd
│   ├── project.Rproj
│   ├── project.nb.html
│   ├── project.nb.pdf
│   └── marketing_sales_dataset.csv
│
├── project_with_update/
│   ├── project.Rmd
│   ├── project.Rproj
│   ├── project.nb.html
│   ├── project.nb.pdf
│   └── marketing_sales_dataset.csv
│
├── .gitignore
└── README.md
```
