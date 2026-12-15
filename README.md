# FDA Regulatory Science Toolkits (RSTks) for the  [HARBOR](https://arpa-h.gov/explore-funding/awards/4790) 

This repository contains FDA-developed Regulatory Science Toolkits (RSTks) created in 
support of the HARBOR program, a collaboration with ARPA-H aimed at advancing AI-enabled 
medical device development. Each toolkit addresses cutting-edge regulatory science challenges 
and is designed to help sponsors improve the quality and completeness of premarket submissions.

> ⚠️ **Important:** The repositories linked below are **early-stage research prototypes** 
> maintained for internal development and exploratory purposes. They are **not** the 
> finalized RSTk deliverables intended for integration into the HARBOR platform. 
> Official RSTk releases will be communicated separately through the FDA's HARBOR team.

---

## 📦 Deliverables

For every RSTk, there are three core deliverables:
1. **Developer Guide** — Documentation detailing features, inputs, outputs, and integration requirements.
2. **Codebase** — A tested, containerized codebase with all dependencies for reproducible deployment.
3. **Consultation** — Scheduled sessions with our program manager or technical lead for more information on HARBOR RSTKs.

---

## 🗂️ RSTks by Phase

> 🔬 All linked repositories represent **research prototypes** and are subject to significant 
> change. They should not be used as final deliverables or integrated into the HARBOR platform 
> without explicit coordination with our team.

### 🟢 Phase 1

| RSTk | Name | Repository | Description |
|------|---------------|------------|-------------|
| **DCard-q** | DataCard | [histoart](https://github.com/DIDSR/histoart) · [mammoqc](https://github.com/DIDSR/mammoqc) | Detects image artifacts in mammography and WSIs, scoring datasets on quality to flag samples unsuitable for AI development. |
| **DCard-d** | DataCard | [m3c](https://github.com/DIDSR/m3c) | Assesses completeness, coverage, and consistency of image datasets submitted by a single HARBOR data provider at ingest time. |
| **DRep-b** | DART | [dart](https://github.com/DIDSR/dart) | Measures metadata distributional similarity between datasets to flag representativeness gaps across subgroups. |

---

### 🔵 Phase 2

| RSTk | Name | Repository | Description |
|------|---------------|------------|-------------|
| **COMPASS** | CLEARR-AI | *(coming soon)* | Recommends appropriate data characteristics and testing protocols for medical device submissions based on product codes and IFU. |
| **MIC-MET Tree** | MIC Tree | [MIC_MET_Tree](https://github.com/DIDSR/MIC_MET_Tree) | Decision tree guiding AI/ML developers in selecting appropriate performance metrics and endpoints for medical imaging classification tasks. |
| **DCard-c** | DataCard | [datacard](https://github.com/DIDSR/datacard) | Provides structured reports of dataset and cohort characteristics that enable stakeholders to assemble, assess, and validate data for AI development. |
| **SynAPSE** | TBD | [histogen](https://github.com/DIDSR/histogen) · ShapeGen *(TBD)* | Generates synthetic medical images (pediatric brain CT and WSI) to augment scarce or underrepresented real-world training datasets. |
| **DPath** | DataPath | [datapath](https://github.com/DIDSR/datapath) | Preprocesses WSIs via normalization, registration, and patch extraction to produce AI-ready pathology datasets for model development. |

---

### 🟡 Phase 3

| RSTk | Name | Repository | Description |
|------|---------------|------------|-------------|
| **ValidPath** | ValidPath | [validpath](https://github.com/DIDSR/validpath) | Evaluates ML model performance, computing ROC, AUC, and standard binary metrics with confidence intervals for pathology AI validation. |
| **iMRMC** | iMRMC | [iMRMC](https://github.com/DIDSR/iMRMC) | Statistical tool for analyzing MRMC reader studies, estimating performance, uncertainty, and statistical power for AI/ML devices. |
| **DRep-r** | TBD | *(in progress)* | Analyzes AI training data using optimal transport to identify subgroups at risk of biased performance before model deployment. |
| **DRep-g** | DRAGen | [DRAGen](https://github.com/DIDSR/DRAGen) | Assesses AI model generalizability by generating virtual interpolated samples to reveal decision-space biases. |
| **Re3D** | Re3D | *(coming soon)* | Recommends how to responsibly reuse test datasets across sequential AI/ML device versions to control bias and error rates. |
| **DDrift** | AIM-CU | *(coming soon)* | Monitors deployed AI models for data drift in patient data, alerting stakeholders to performance risks. |

---

## ⚠️ Notes

- Toolkits are subject to addition, modification, substitution, or removal in coordination 
  with ARPA-H to reflect changing technical or administrative conditions.
- Technical approaches and validation metrics may evolve as regulatory science standards develop.
- The FDA will consider imaging modalities preferred by performers when determining research 
  directions and potential expansions.

---

## 📬 Contact
The information provided in this repository reflects the views of the author(s) and do not necessarily represent the official position of the U.S. Food and Drug Administration (FDA), the Department of Health and Human Services (HHS), or the U.S. Government. Mention of trade names, commercial products or tools, or organizations does not imply endorsement by the U.S. Government. 



---

## 📬 Contact

For questions regarding individual RSTks, please contact the relevant FDA scientific lead **[seyed.kahaki@fda.hhs.gov](mailto:seyed.kahaki@fda.hhs.gov)**.  
For general program inquiries, reach out to the HARBOR team (Program Manager: Jason.Granstedt@fda.hhs.gov, Manager Lead: aldo.badano@fda.hhs.gov, Technical Lead: seyed.kahaki@fda.hhs.gov).


