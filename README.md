# Comparative pharmacovigilance of pain therapies  
## Abuse-related and CNS-functional safety burden in FAERS (2025)

This project explores how established pain-related therapies differ in postmarketing safety burden using the FDA Adverse Event Reporting System (FAERS) 2025 data.

The analysis focuses on four therapies frequently used in pain-related clinical practice:

- pregabalin
- gabapentin
- tramadol
- duloxetine

The project combines pharmacovigilance workflow design, domain-driven event grouping, descriptive analysis, term-level signal exploration, and market interpretation.

---

## Why this matters now

Pain management remains clinically essential, but many established therapies carry heterogeneous postmarketing burden in areas such as misuse, withdrawal, and central nervous system (CNS) functional effects.

At the same time, the market is moving toward newer non-opioid approaches. A key example is **suzetrigine (Journavx)**, approved by the FDA in January 2025 as a first-in-class non-opioid analgesic for moderate to severe acute pain in adults. Unlike gabapentinoids, tramadol, or duloxetine, suzetrigine targets **NaV1.8 sodium channels in peripheral nociceptive neurons**, aiming to reduce pain signaling before signals reach the brain. FDA review materials did not identify a strong abuse-liability signal, and the early clinical safety discussion was driven more by dizziness/somnolence-type events than by dependence-related effects.

This project does **not** treat suzetrigine as a full head-to-head comparator because current FAERS 2025 data remain too sparse for robust quantitative comparison. Instead, it is used as a **market-context anchor** to explain why safer non-opioid innovation matters.

---

## Research questions

This project was designed around three core questions:

1. **How do established pain therapies differ in postmarketing abuse-related and CNS-functional safety burden?**

2. **How much does interpretation change when broad adverse-event domains are refined into narrower, clinically cleaner definitions?**

3. **Do the observed postmarketing patterns help explain why the pain market is moving toward new non-opioid mechanisms such as NaV1.8 inhibition?**

---

## Data source and scope

**Source:** FDA FAERS quarterly ASCII files  
**Time horizon:** 2025 Q1–Q4  
**Unit of analysis:** suspect-drug safety reports and event-level adverse-event terms (`PT`)  
**Drug cohort:** primary suspect (`PS`) and secondary suspect (`SS`) records only

### Included therapies
- pregabalin
- gabapentin
- tramadol
- duloxetine

### Core FAERS tables used
- `DEMO`
- `DRUG`
- `REAC`

### Outputs built during preprocessing
- cleaned suspect-drug cohort
- event-level merged dataset
- report-level demographic dataset
- full-year 2025 combined analytical tables

---

## Analytical workflow

### 1. Raw data intake and preprocessing
- extracted FAERS quarterly ASCII archives
- loaded `DEMO`, `DRUG`, and `REAC`
- standardized drug names into canonical categories
- restricted analysis to `PS` / `SS` records
- merged adverse-event terms and demographic/reporting context

### 2. Event-domain construction
Two clinically interpretable safety areas were defined:

- **abuse-related domain**
- **CNS-functional domain**

Each domain was implemented in two ways:

- **broad** version for screening
- **refined** version for cleaner interpretation

This allowed direct comparison between exploratory and more conceptually specific definitions.

![Refined term heatmap](outputs/figures/refined_term_heatmap_2025.png)

### 3. Comparative analysis
- event-share comparison by drug
- top preferred terms (`PT`) within each refined domain
- heatmaps of refined term burden
- demographic and reporting summaries
- co-reporting network of refined adverse-event terms
- PRR / ROR exploration for selected PT terms

---

## Project structure

```text
analgesics-pharmacovigilance-faers/
├── data/
│   ├── raw/
│   ├── interim/
│   └── processed/
├── notebooks/
│   ├── 01_data_loading_and_cleaning.ipynb
│   ├── 02_eda_and_domains.ipynb
│   ├── 03_full_2025_pipeline.ipynb
├── outputs/
│   ├── figures/
│   └── tables/
├── docs/
├── requirements.txt
└── README.md
```

## Key findings

### 1. Established therapies showed clearly different postmarketing safety patterns

Across the 2025 FAERS suspect-drug cohort, the four therapies did **not** exhibit the same safety profile in abuse-related and CNS-functional domains.

### 2. Broad and refined domain definitions led to meaningfully different interpretations

Broad definitions were useful for initial screening, but they were partly influenced by wider terms such as:

- overdose
- intentional misuse/use issues
- sedation

Refined definitions produced a cleaner view of:

- dependence / withdrawal / abuse-related burden
- coordination / cognition / functional CNS burden

### 3. Pregabalin stood out in the refined abuse-related domain

In the refined abuse-related comparison, **pregabalin** showed the highest event share, followed by **gabapentin** and **tramadol**, while **duloxetine** remained lowest.

### 4. Refined CNS-functional burden was more tightly clustered

In the refined CNS-functional comparison, **pregabalin** ranked slightly highest, while **duloxetine**, **gabapentin**, and **tramadol** clustered much more closely than in the broad-domain view.

### 5. Domain construction materially changed interpretation

One of the main analytical takeaways of the project is that **domain definition itself is a major analytical decision** in comparative pharmacovigilance workflows.

---

## Market interpretation

These findings help explain why the pain market is increasingly interested in safer non-opioid innovation.

The project suggests four broader market takeaways:

- established pain therapies remain clinically important, but their postmarketing burden is heterogeneous;
- misuse-/withdrawal-related and CNS-functional burden are not distributed equally across therapies;
- broad pooled safety categories can blur interpretation;
- peripheral non-opioid mechanisms are strategically attractive because they may avoid part of the CNS / abuse-liability trade-off seen in older therapies.

### Market context: suzetrigine

Suzetrigine provides a concrete example of this shift. It represents a newer non-opioid pain strategy built around peripheral NaV1.8 inhibition rather than older CNS-associated therapeutic trade-offs. Even though current FAERS 2025 data are too sparse for robust comparative analysis, its regulatory positioning is highly relevant to the broader interpretation of this project.

---

## Limitations

This project should be interpreted within the usual constraints of spontaneous-report pharmacovigilance data:

- FAERS does **not** establish causality
- FAERS does **not** provide incidence or true risk rates
- one report may contain multiple drugs and multiple adverse-event terms
- results depend partly on analyst-defined domain construction
- findings should be interpreted as **postmarketing signal patterns**, not treatment recommendations

---

## What this project demonstrates

From a portfolio perspective, this project demonstrates:

- real-world work with large pharmacovigilance data
- multi-table cohort construction
- drug-name harmonization
- event-domain engineering
- broad vs refined analytical reasoning
- descriptive and signal-oriented safety analysis
- market-aware interpretation relevant to pharma / medtech / RWE / pharmacovigilance roles

---

## Next steps

Possible extensions of this project include:

- expanding the comparison into 2024–2026 windows
- repeating the workflow in EudraVigilance-style public sources
- adding stricter PT-level disproportionality analysis
- comparing report-level vs event-level domain burden
- building a companion translational side-project on pregabalin, coordination-related safety burden, and digital biomarkers

---

## Author

Olha Titova
