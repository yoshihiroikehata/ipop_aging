# Weekly Biomedical Digest — 2026-07-10 (Fri)

A concise scan of the most worthwhile new items across the focus areas:
epigenetic clocks · aging · proteomics（プロテオミクス）· HRV · telomeres ·
RNA-seq/transcriptomics · fasting · ketogenic diet · ADPKD · prostate cancer
survivorship.

Format for each item: **What changed** → **Why it matters** → **Worth reading?**

> Curation note: 9 items below (3 PubMed papers, 3 preprints, 3 journal
> updates/news). Not every focus area appears every week — see "Also on the
> radar" at the end for areas with no standout new item this cycle.

---

## 1. PubMed-indexed papers

### 1.1 Plasma proteomic clocks resolve aging *by cell type* — and flag disease risk
*Nature Medicine* (2026), doi:10.1038/s41591-026-04446-y — Focus: proteomics · aging · epigenetic/aging clocks

- **What changed:** Using >7,000 plasma proteins in **60,542 individuals** (SomaScan, cross-checked on Olink), the authors built machine-learning clocks estimating the biological age of **40+ cell types** (neuronal, immune, glial, endocrine, epithelial, musculoskeletal). 20–25% of people showed accelerated aging in a *single* cell type; 1–3% in ≥10 cell types. Extreme **astrocyte** aging raised incident Alzheimer's risk specifically in *APOE4* carriers, while "young" nerve and immune signatures tracked better survival.
- **Why it matters:** Moves the proteomic-clock field from a single whole-body age number to **organ/cell-type-resolved** aging from one blood draw — directly relevant to multi-omics aging work like iPOP. The gene×environment interaction (astrocyte age × APOE4) is a concrete example of a clock stratifying *who* is at risk, not just *that* risk exists.
- **Worth reading?** **Yes — top pick this week.** The most directly on-theme paper for anyone building or interpreting molecular aging clocks. Read the methods on cross-platform (SomaScan↔Olink) validation.

### 1.2 First RCT of a ketogenic diet in psychotic disorders reports feasibility + metabolic gains
*Schizophrenia Bulletin* (2026), UCSF — Focus: ketogenic diet

- **What changed:** A first-of-its-kind randomized controlled trial (58 enrolled, **47 completers**) compared a **1-month ketogenic diet** vs. diet-as-usual in schizophrenia-spectrum and bipolar I disorder. High feasibility, sustained ketosis, minimal adverse events; the keto arm showed superior short-term **metabolic** improvement, and a 4-month extension reported maintained metabolic benefit plus reduced depressive/psychotic symptoms and improved cognition.
- **Why it matters:** Metabolic psychiatry moves from open-label pilots toward randomized evidence. For the ketogenic-diet focus area, this is a rare *controlled* human trial with both metabolic and CNS endpoints.
- **Worth reading?** **Yes, if keto/metabolic-intervention is a priority.** Caveats are real: small, short primary phase, psychiatric benefits mostly from the uncontrolled extension. Read as feasibility + metabolic signal, not efficacy proof.

### 1.3 Tolvaptan in rapidly-progressive ADPKD — prospective open-label real-world data
*Frontiers in Medicine* (2026) — Focus: ADPKD

- **What changed:** A 2-year prospective, single-center, open-label study assessed tolvaptan efficacy/safety specifically in **rapidly progressive** ADPKD, complementing 2026 propensity-weighted real-world cohort analyses on total kidney volume and eGFR slope.
- **Why it matters:** TEMPO 3:4 established tolvaptan a decade ago, but real-world effectiveness in the highest-risk (rapid progressors) group remains the practical question for clinics. This adds prospective, non-trial-population evidence.
- **Worth reading?** **Selective.** Read if ADPKD management is clinically relevant to you; skim if you already track the tolvaptan literature — it's confirmatory rather than practice-changing.

---

## 2. bioRxiv / medRxiv preprints

### 2.1 "The End of Aging Clocks": a longevity foundation model beats classic clocks
bioRxiv 2026.03.28.714980 — Focus: epigenetic clocks · proteomics

- **What changed:** A domain-specialized LLM ("Longevity-LLM") is trained to *reason* over aging/longevity tasks, including proteomic-profile generation. After reinforcement fine-tuning it reached **4.34-year MAE** for epigenetic age prediction, reportedly surpassing the Horvath multi-tissue clock, and outperformed frontier general LLMs on the benchmark.
- **Why it matters:** Signals a shift from hand-crafted CpG/protein regressions toward foundation-model approaches that fold in reasoning across modalities — potentially unifying epigenetic + proteomic clocks.
- **Worth reading?** **Yes, for methods-minded readers.** It's a preprint with the usual caveats (benchmark framing, no peer review), but it's the most provocative aging-clock methods idea this week.

### 2.2 Meal timing matters: network meta-analysis of early vs. midday vs. late TRE
medRxiv 2026.01.29.26345140 — Focus: fasting

- **What changed:** A systematic review + **network meta-analysis of RCTs** ranks time-restricted-eating windows (early / midday / late) for anthropometric and cardiometabolic outcomes, letting the timing variants be compared head-to-head rather than pooled.
- **Why it matters:** The field's open question is no longer "does TRE help" but "*which window*." A network meta-analysis is the right tool to rank timing strategies and inform circadian-aligned protocols.
- **Worth reading?** **Yes, if fasting protocols are of interest.** Go to the ranking/forest plots; note preprint status and heterogeneity across small RCTs.

### 2.3 Colon-specific epigenetic clocks from minimal features reveal disease-driven aging
bioRxiv 2025.12.15.694318 — Focus: epigenetic clocks · aging

- **What changed:** Tissue-specific DNA-methylation clocks for **colon** built from a minimal CpG feature set, showing disease states (e.g., neoplastic change) accelerate local epigenetic age — echoing December 2025 eBioMedicine work linking ageing-associated CpGs to colorectal-cancer risk.
- **Why it matters:** Reinforces the move to **organ-specific** epigenetic aging and its link to tissue-level disease, paralleling the cell-type proteomic clocks above from a methylation angle.
- **Worth reading?** **Selective.** Worth a skim if you work on tissue-resolved clocks or GI oncology; otherwise the abstract conveys the take-home.

---

## 3. Major journal updates / news

### 3.1 ASCO 2026: "Balancing Cure and Quality of Life" in localized prostate cancer
*ASCO Educational Book* (2026) — Focus: prostate cancer survivorship

- **What changed:** A synthesis on navigating **functional outcomes** (urinary, bowel, sexual, hormonal) in localized prostate cancer, arguing for routine distress screening, explicit values clarification, and **early integration of survivorship support** to reduce decisional regret. Long-term data continue to show hormone-therapy recipients report poorer global QoL than surgery/radiation-only patients.
- **Why it matters:** Directly on-theme for prostate-cancer survivorship — a practical, guideline-adjacent framework for aligning oncologic cure with patient-valued function over the survivorship arc.
- **Worth reading?** **Yes** if survivorship is a focus — it's a readable, clinically actionable overview rather than a single dataset.

### 3.2 Proteomic age clocks tied to lifestyle, incident disease and mortality in two European cohorts
*Nature Aging* (2026), s43587-026-01163-6 — Focus: proteomics · aging

- **What changed:** Independent replication of proteomic aging clocks against **lifestyle risk factors, incident chronic disease, and mortality** across two European cohorts, part of a 2026 wave (see also the organ-specific proteomic-aging analyses).
- **Why it matters:** External validation across cohorts is exactly what's needed before proteomic clocks reach clinical or trial use as surrogate endpoints — strengthens the case that plasma-protein age is more than a lab curiosity.
- **Worth reading?** **Skim** — good confirmatory context alongside item 1.1; read closely if you need cross-cohort validation evidence.

### 3.3 eBioMedicine perspective: getting epigenetic clocks to "meaningful clinical use"
*eBioMedicine* (The Lancet, 2026) — Focus: epigenetic clocks

- **What changed:** A state-of-the-field perspective on what still separates DNAm clocks (GrimAge, DunedinPACE, PhenoAge) from **clinical deployment** — standardization, actionability, and validation gaps — against a backdrop of new cohort data (Generation Scotland; Dec-2025 reports that smoking, BMI, glucose, and BP accelerate DunedinPACE).
- **Why it matters:** A grounded reality check on translation for the epigenetic-clock focus area — useful framing for anyone deciding whether to adopt a clock as an endpoint.
- **Worth reading?** **Yes for a 10-minute orientation** on where the clinical translation debate stands right now.

---

## Also on the radar (focus areas without a standout new item this week)

- **HRV:** No major new 2026 study surfaced; the durable finding remains that higher HRV (e.g., SDNN) predicts survival even in centenarians, and HRV is being explored as a marker of intrinsic capacity in older adults.
- **Telomeres:** Recent work leans toward *causal* framing (Mendelian randomization linking longer telomeres to lower dementia/CHD risk but higher cancer risk) and early-embryonic inheritance of telomere length — evolving context rather than a single breakthrough.
- **RNA-seq / transcriptomics:** Momentum is in single-cell aging clocks (immune sc-ImmuAging; microglia markers) — strong 2025 groundwork, no new flagship this week.

---

### Sources
- Cellular-aging proteomic clock — Nature Medicine: https://www.nature.com/articles/s41591-026-04446-y ; coverage: https://www.news-medical.net/news/20260616/Blood-proteins-reveal-which-aging-cells-may-raise-disease-risk.aspx
- Keto RCT in psychotic disorders (UCSF, Schizophrenia Bulletin): https://medicalxpress.com/news/2026-07-randomized-trial-ketogenic-diet-psychotic.html
- Tolvaptan in rapidly progressive ADPKD — Frontiers in Medicine: https://www.frontiersin.org/journals/medicine/articles/10.3389/fmed.2026.1739751/full
- Longevity foundation model ("The End of Aging Clocks") — bioRxiv: https://www.biorxiv.org/content/10.64898/2026.03.28.714980v1
- TRE timing network meta-analysis — medRxiv: https://www.medrxiv.org/content/10.64898/2026.01.29.26345140v1.full
- Colon-specific epigenetic clocks — bioRxiv: https://www.biorxiv.org/content/10.64898/2025.12.15.694318v1
- Prostate cancer functional outcomes — ASCO Educational Book: https://ascopubs.org/doi/full/10.1200/EDBK-26-515958
- Proteomic age clocks in two European cohorts — Nature Aging: https://www.nature.com/articles/s43587-026-01163-6
- Epigenetic clocks toward clinical use — eBioMedicine: https://www.thelancet.com/journals/ebiom/article/PIIS2352-3964(26)00056-3/fulltext

*Generated 2026-07-10. Items curated from PubMed, bioRxiv/medRxiv, and major-journal
sources by keyword scan of the focus areas; summaries are triage aids — verify
primary sources before citing.*
