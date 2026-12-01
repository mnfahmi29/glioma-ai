# 🧠 Glioma-AI

**AI-based Image Classification for Glioma Diagnosis, IDH Genotype Prediction, and Prognostic Modeling**

An end-to-end, region-aware AI pipeline that combines H&E whole-slide images (WSIs) with clinical, radiological and molecular data to support glioma diagnosis, grading, molecular prediction and prognosis.

> **Project update (December 2026)**
> - 💰 **Funded:** Glioma-AI is funded under UGM's **EQUITY World Class University Research Grant, Skema A (World Class Academic Excellence, with postgraduate students), 2026/2027**.
> - 🗂️ **Dataset ready:** the WSI cohort is now curated on the UGM OMERO server (FK-KMK UGM), with 500+ brain tumor slides available for the project (see [Dataset](#-dataset)).
> - 🛠️ **Next:** the code is being built, starting with data access and preprocessing (Steps 1–2).

---

## 💰 Funding

| | |
|---|---|
| **Program** | Enhancing Quality Education for International University Impacts and Recognition (EQUITY), World Class University |
| **Scheme** | Research Grants with Postgraduate Students: World Class Academic Excellence, **Skema A** |
| **Title** | *Pengembangan Alat Diagnostik Berbasis Kecerdasan Buatan untuk Diagnosis Tumor Otak Glioma* (Development of an AI-based diagnostic tool for glioma brain tumors) |
| **Institution** | Faculty of Medicine, Public Health and Nursing (FK-KMK), Universitas Gadjah Mada |
| **Period** | 2026/2027 |
| **SDG** | SDG 3: Good Health and Well-Being |
| **National research priority (PRN)** | Health and AI digitalization |

### Research team

| Name | Role | Affiliation |
|---|---|---|
| Prof. dr. Rusdy Ghazali Malueka, Ph.D., Sp.N., Subsp.N.Onk(K) | Principal Investigator (neurogenetics & molecular neuro-oncology) | FK-KMK UGM |
| dr. Ery Kus Dwianingsih, Ph.D., Sp.PA., Subsp.MS(K), Subsp.SM(K) | Neuropathology | Dept. of Anatomical Pathology, FK-KMK UGM |
| Dr. dr. Nurhuda Hendra Setyawan, Sp.Rad, M.Sc | Neuroradiology | Dept. of Radiology, FK-KMK UGM |
| dr. Rose Khasana Dewi, Sp.PA, Subsp. S.M. | Doctoral student | Doctoral Program in Medical and Health Sciences, FK-KMK UGM |
| Muhammad Nur Fahmi, MD | AI pipeline development & repository maintainer | Physician–researcher |

---

## 🗂️ Dataset

WSIs (`.svs`) are hosted on the **GamaPath–OMERO** digital pathology platform at UGM (OMERO.web, group *FKKMK UGM*). The slides come from the Dr. Sardjito Hospital / FK-KMK archive.

![Brain tumor WSI collection on GamaPath–OMERO](figure/omero-collection.png)
*The brain tumor WSI collection on GamaPath–OMERO (High Grade Glioma dataset shown). Slide accession numbers are hidden.*

Slide counts on OMERO as of December 2026:

| Dataset group | WSIs | Use in this project |
|---|---:|---|
| Astrocytoma (01–03) | 18 | Glioma core cohort |
| Glioblastoma | 7 | Glioma core cohort (IDH-wildtype reference) |
| High Grade Glioma | 43 | Glioma core cohort |
| **Glioma subtotal** | **68** | |
| Germinoma (01–02) | 18 | Non-glioma comparator |
| Primary CNS lymphoma (01–02) | 11 | Non-glioma comparator |
| Meningioma (01–03) | 9 | Non-glioma comparator |
| Ependymoma | 6 | Non-glioma comparator |
| Medulloblastoma | 5 | Non-glioma comparator |
| **Labeled subtotal** | **117** | |
| Archive rack (to be curated and labeled) | 384 | Expands the glioma cohort toward the target |
| **Total available** | **501** | |

The target is **≥100 QC-passed glioma WSIs**, each matched to its:
- **Clinical data:** age, sex, KPS, treatment, follow-up/survival
- **Radiological findings:** MRI/CT reports
- **Molecular status:** IDH1, MGMT, 1p/19q (classified under WHO CNS5 2021)

> **Data access:** the slides and patient data are **not** distributed with this repository. Access is restricted to approved project members through the UGM OMERO server, under the project's ethical clearance. The repository will only hold code, configuration and de-identified summary results.

---

## 📌 Project Overview

Glioma-AI is developing and validating a multi-modal AI framework, built on H&E WSIs plus clinical, radiological and molecular data, for:

- Glioma subtype classification
- WHO CNS grade prediction
- IDH1 genotype prediction
- Prognostic risk and survival modeling

## 🎯 Research Objectives

1. Build a reproducible AI pipeline for glioma analysis that combines histopathology WSIs, clinical data, radiological findings and molecular status.
2. Predict:
   - Tumor type (astrocytoma vs. oligodendroglioma vs. glioblastoma)
   - Glioma grade
   - Binary IDH1 mutation status (mutant vs. wild-type)
   - Individualized prognosis: risk scores, 1–2-year survival probability, time-to-event estimates
3. Benchmark modeling strategies against each other to find methods that are both accurate and efficient.

## 🧠 Scientific Background

Gliomas are the most common primary tumors of the central nervous system in adults. Treatment planning and prognosis depend on accurate grading and molecular characterization, especially IDH status.

In Indonesia, limited access to neuropathology expertise and molecular diagnostics often delays diagnosis. The curated WSI archive on GamaPath–OMERO is an opportunity to build diagnostic support from H&E slides, which every hospital already produces.

Earlier studies reached high accuracy in glioma grading and IDH prediction with CNNs, but most workflows:
- address a single task (grading *or* mutation prediction),
- offer little interpretability, and
- do not include prognosis.

Glioma-AI addresses these gaps with one region-aware, clinically grounded pipeline.

---

## 🧩 Technical Workflow

![Glioma-AI Research Workflow](figure/Research%20Workflow.jpg)

| Step | What happens | Output |
|---|---|---|
| **1. Data acquisition & preprocessing** | Pull WSIs from OMERO; QC (tissue detection, blur check); Macenko color normalization; 256×256 px patches (stride 128); link metadata; split data at the patient level | Curated dataset of QC-passed WSIs with structured metadata |
| **2. Semi-automated region annotation** | Pretrained GBM_WSSM produces provisional 8-class masks (IT, LE, CT, CTpnz, CTpan, CTmvp, CTne, BG); outlier regions are flagged automatically; a pathologist reviews them in QuPath | Expert-verified region masks |
| **3. Region-based feature extraction** | Handcrafted features per region (vessel density, necrosis fraction and clustering, infiltration depth, texture entropy, nuclear alignment) plus deep features (ResNet50, 2048-d), summarized per slide | Slide-level feature matrix |
| **4. Glioma grading model** | SMOTE for class imbalance, ANOVA feature selection, XGBoost with inner cross-validation | WHO grade classifier with accuracy, precision, recall, F1, AUROC |
| **5. Hybrid IDH1 prediction** | Attention-MIL CNN on tumor-region patches, fused with the region-morphology model through a meta-classifier; attention heatmaps for interpretability | IDH1 model with confidence estimates |
| **6. Prognostic modeling** | Cox proportional hazards with clinical (age, sex, KPS), molecular (IDH, MGMT, 1p/19q) and morphological features; Kaplan–Meier analysis; PH-assumption checks | Hazard ratios (95% CI), survival curves, risk groups |
| **7. Validation & deployment** | Nested cross-validation; external benchmarking on TCGA/CPTAC; Dockerized inference; QuPath plugin | AI-assisted glioma diagnosis & prognosis research prototype |

---

## 🗓️ Roadmap (2026/2027)

- [x] Study design and workflow
- [x] Funding secured (EQUITY WCU Skema A)
- [x] WSI cohort available on GamaPath–OMERO
- [ ] Curate the 384-slide archive rack and link clinical, radiological and molecular metadata
- [ ] Code for Steps 1–2: OMERO data access, QC, patching, region masks
- [ ] Code for Steps 3–5: feature extraction, grading and IDH1 models
- [ ] Step 6: survival analysis
- [ ] Step 7: external validation (TCGA/CPTAC) and deployment prototype
- [ ] **Mandatory grant output:** systematic review manuscript under review at a Scopus-indexed journal (Q1 preferred, Q2 minimum)
- [ ] Original research article on the Glioma-AI pipeline

---

## 🧠 Key Contributions

- A single AI framework for diagnosis, molecular prediction and prognosis
- Region-aware modeling that follows glioma histopathology
- An Indonesian WSI cohort with survival follow-up
- Built on an open, extensible digital pathology platform (GamaPath–OMERO)

## 📁 Repository Status

The code is under active development. This repository currently holds the project description and workflow figure. Code for each step will be added in phases following the roadmap above.

## 📬 Contact

**Muhammad Nur Fahmi, MD**, Physician–Researcher
Repository: [github.com/mnfahmi29/glioma-ai](https://github.com/mnfahmi29/glioma-ai)
