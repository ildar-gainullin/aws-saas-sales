# 📊 AWS SaaS Sales — The Discount Paradox

> **Analýza prodejních dat B2B SaaS společnosti (2020–2023): Jak agresivní slevová politika ničí ziskovost při rostoucích tržbách.**

![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Pivot Tables](https://img.shields.io/badge/Pivot_Tables-darkgreen?style=for-the-badge)
![Dashboard](https://img.shields.io/badge/Interactive_Dashboard-orange?style=for-the-badge)

---

## 🗂️ O projektu

Projekt analyzuje reálný dataset **Amazon AWS SaaS Sales** (Kaggle) obsahující 9 994 transakcí B2B SaaS společnosti, která prodává 14 softwarových produktů ve 3 globálních regionech (AMER, EMEA, APJ) 99 korporátním klientům z 10 odvětví.

**Hlavní obchodní otázka:** Firma roste v tržbách — ale roste i ziskově, nebo jen „kupuje" tržby skrze slevy?


## 📊 Dashboard

![Dashboard](images/dashboard_screenshot.png)

### Interaktivní ukázka (GIF)

![Dashboard Demo](images/dashboard_demo.gif)

---

### Datový rozsah

| Parametr | Hodnota |
|----------|---------|
| Období | leden 2020 – prosinec 2023 |
| Transakcí | 9 994 |
| Produktů | 14 |
| Zákazníků | 99 |
| Regionů | 3 (AMER, EMEA, APJ) |
| Odvětví | 10 |
| Segmentů | 3 (SMB, Strategic, Enterprise) |

---

## 🎯 Klíčové závěry

### 1. Tržby rostou, ale marže stagnuje
Tržby vzrostly o 52 % mezi lety 2020 a 2023 (z $484K na $734K). Zisková marže se přitom pohybovala v rozmezí 10,2–13,4 % bez jasného zlepšení. Růst tržeb se tedy nepromítá do vyšší ziskovosti.

### 2. Bod zlomu slevové politiky = 20 %
Analýza 6 slevových pásem odhalila jasný vzorec:

| Slevové pásmo | Transakcí | Marže |
|---------------|-----------|-------|
| Bez slevy | 4 798 | 29,5 % |
| 1–10 % | 94 | 16,6 % |
| 11–20 % | 3 709 | 11,6 % |
| 21–30 % | 227 | **−10,0 %** |
| 31–50 % | 310 | **−24,8 %** |
| 51–80 % | 856 | **−119,2 %** |

Každá sleva nad 20 % generuje zápornou marži. Tyto tři slevová pásma (1 393 transakcí) vygenerovaly čistou ztrátu **−$135K**.

### 3. Každá pátá transakce je ztrátová
Celkem je 1 871 transakcí (18,7 %) se záporným ziskem — nejen ty s vysokou slevou, ale i část transakcí s nižší slevou nebo bez ní. Souhrnná ztráta ze všech ztrátových transakcí činí **−$156K**, což odpovídá 54,5 % celkového zisku firmy.

### 4. Produktový mix má slabá místa
- **Marketing Suite** — jediný produkt se zápornou marží (−3,0 %). Při tržbách $115K generuje ztrátu.
- **SaaS Connector Pack – Gold** (42,3 %) a **Alchemy** (37,2 %) — nejvyšší marže v portfoliu, ale relativně nízký objem prodejů.
- **ContactMatcher** — lídr tržeb ($410K), ale marže pouhých 3,0 %. Velký objem, minimální zisk.

### 5. Region APJ výrazně zaostává
AMER (15,2 %) a EMEA (14,1 %) dosahují srovnatelné marže. APJ má marži 2,8 % — téměř 5× nižší, což naznačuje výrazně odlišnou cenovou nebo slevovou strategii v tomto regionu.

### 6. Zákaznická základna — nízká koncentrace
63 z 99 zákazníků (64 %) generuje 80 % tržeb. Ve srovnání s klasickým Paretovým pravidlem (20/80) je distribuce tržeb relativně rovnoměrná — firma není závislá na úzké skupině klientů.

---

## 🛠️ Použité nástroje a techniky

### Excel funkce
- `SUMIFS`, `COUNTIFS`, `AVERAGEIFS` — agregace dle více kritérií (tržby, zisk, počty, průměrné slevy)
- `INDEX/MATCH` — vyhledávání odvětví a segmentu zákazníka napříč listy
- `UNIQUE`, `FILTER`, `COUNTA` — dynamické pole pro počet unikátních objednávek
- `IF`, vnořené `IF`, `AND`, `IFERROR` — klasifikace (Discount Band, Profitable, ABC kategorie, RFM segmenty)
- `MAXIFS` — výpočet recency (datum posledního nákupu zákazníka)
- `PERCENTILE.INC` — percentilové hranice pro RFM skórování
- `MEDIAN` — referenční osy v produktové matici
- `SUM`, `COUNTIF`, `SUMIF` — základní agregace a kumulativní součty
- `DATE`, `INT` — transformace datových sloupců (Order Date, Quarter)
- `GETPIVOTDATA` — napojení KPI karet na kontingenční tabulky
- Strukturované reference tabulek 

### Analytické metody
- **ABC analýza** produktového portfolia
- **Paretova analýza** zákaznické základny
- **RFM segmentace** zákazníků (Recency, Frequency, Monetary)
- **Analýza slevových pásem** s identifikací bodu zlomu ziskovosti
- **YoY a kvartální srovnání** tržeb a marží

### Vizualizace
- Interaktivní dashboard s **5 slicery** (Year, Region, Segment, Industry, Discount)
- KPI karty s dynamickým filtrováním (filtrovaný řádek) a statickými totály
- 5 grafů: Revenue & Profit Trend, Margin by Products, YoY Revenue + Margin, Margin by Discount Band, Revenue by Region
- Podmíněné formátování (barevné škály, datové pruhy, ikony)

---

## 📁 Struktura projektu

```
aws-saas-sales-analysis/
│
├── data/
│   └── SaaS-Sales.csv                # Zdrojový dataset (Kaggle)
│
├── aws_saas_sales.xlsx                # Kompletní Excel analýza (10 listů)
│
├── images/
│   ├── dashboard_screenshot.png       # Screenshot dashboardu
│   └── dashboard_demo.gif             # GIF s ukázkou interaktivity (slicery)
│
└── README.md
```

---

## 📋 Struktura Excel souboru

| # | List | Obsah |
|---|------|-------|
| 1 | Dashboard | Interaktivní KPI dashboard se slicery |
| 2 | Raw Data | Původní dataset (9 994 řádků, 19 sloupců) |
| 3 | Cleaned Data | Přidané výpočetní sloupce (Year, Quarter, Profit Margin, Discount Band aj.) |
| 4 | Revenue Analysis | Roční, kvartální a měsíční analýza tržeb a zisku |
| 5 | Profitability Deep Dive | Přehled ztrátovosti dle produktů a celkové metriky |
| 6 | Product Performance | ABC analýza, marže, průměrná sleva dle produktu |
| 7 | Discount Impact | Slevová pásma, bod zlomu, distribuce slev |
| 8 | Region and Segment | Regiony, subregiony, země, segmenty, odvětví |
| 9 | Customer Analysis | Top/Bottom zákazníci, Pareto, RFM segmentace |
| 10 | Data for Dashboard | Zdrojová data pro kontingenční grafy na dashboardu |

---


## 🔗 Zdroj dat

- **Dataset:** [Amazon AWS SaaS Sales Dataset](https://www.kaggle.com/datasets/nnthanh101/aws-saas-sales) (Kaggle)
- **Licence:** Veřejně dostupný dataset
- **Typ dat:** 9 994 B2B transakcí SaaS společnosti (prodej softwaru, 2020–2023)

---

## 📝 Autor

**Ildar Gainullin** 
