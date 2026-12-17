# DIDSR/OSEL tools for [HARBOR](https://arpa-h.gov/explore-funding/awards/4790) 

This repository contains OSEL/CDRH/FDA-developed Regulatory Science Toolkits (RSTks) created in 
support of the HARBOR program at ARPA-H aimed at advancing AI-enabled 
medical device development. 

OSEL's role: Develop regulatory science toolkits (RSTks) for a mixed-federated data broker addressing current regulatory science challenges.

> ⚠️ **Important:** The repositories linked below are **early-stage research prototypes** 
> maintained for internal development and exploratory purposes. They are **not** the 
> finalized RSTk deliverables intended for integration into the HARBOR platform. 
> Official RSTk releases will be communicated separately through the FDA's HARBOR team.
---
![HARBOR RSTKs](HARBOR_RSTKs.png)
---

## 📦 Deliverables

For every RSTk, there are three core deliverables:
1. **Developer Guide** — Documentation detailing features, inputs, outputs, and requirements.
2. **Codebase** — A tested, containerized codebase with all dependencies for reproducible deployment.
3. **Consultation** — Scheduled sessions with our program manager or technical lead for more information on HARBOR RSTKs.

---

## 🗂️ RSTks by Phase

> 🔬 All linked repositories represent **research prototypes** and are subject to significant 
> change. They should not be used as final deliverables or integrated into the HARBOR platform 
> without explicit coordination with our team.

### 🟢 Phase 1

| RSTk |Repository | Description |
|------------|------------|-----------|
| **DCard-q** &nbsp;&nbsp;&nbsp;&nbsp; | [HistoArt](https://github.com/DIDSR/histoart) · [MammoQC](https://github.com/DIDSR/mammoqc) | Detects image artifacts in mammography and WSIs, scoring datasets on quality to flag samples unsuitable for AI development. |
| **DCard-d** | [M3C](https://github.com/DIDSR/m3c) | Assesses completeness, coverage, and consistency of image datasets submitted by a single HARBOR data provider at ingest time. |
| **DRep-b** | [DART](https://github.com/DIDSR/dart) | Measures metadata distributional similarity between datasets to flag representativeness gaps across subgroups. |

---

### 🔵 Phase 2

| RSTk | Repository | Description |
|------|------------|-------------|
| **COMPASS** | *(coming soon)* | Recommends appropriate data characteristics and testing protocols for medical device submissions based on product codes and IFU. |
| **MIC-MET Tree** | [MIC_MET_Tree](https://github.com/DIDSR/MIC_MET_Tree) | Decision tree guiding AI/ML developers in selecting appropriate performance metrics and endpoints for medical imaging classification tasks. |
| **DCard-c** | [DataCard](https://github.com/DIDSR/datacard) | Provides structured reports of dataset and cohort characteristics that enable stakeholders to assemble, assess, and validate data for AI development. |
| **SynAPSE** | [HistoGen](https://github.com/DIDSR/histogen) · ShapeGen *(TBD)* | Generates synthetic medical images (pediatric brain CT and WSI) to augment scarce or underrepresented real-world training datasets. |
| **DPath** | [DataPath](https://github.com/DIDSR/datapath) | Preprocesses WSIs via normalization, registration, and patch extraction to produce AI-ready pathology datasets for model development. |

---

### 🟡 Phase 3

| RSTk | Repository | Description |
|------|------------|-------------|
| **ValidPath** | [ValidPath](https://github.com/DIDSR/validpath) | Evaluates ML model performance, computing ROC, AUC, and standard binary metrics with confidence intervals for pathology AI validation. |
| **iMRMC** | [iMRMC](https://github.com/DIDSR/iMRMC) | Statistical tool for analyzing MRMC reader studies, estimating performance, uncertainty, and statistical power for AI/ML devices. |
| **DRep-r** | *(in progress)* | Analyzes AI training data using optimal transport to identify subgroups at risk of biased performance before model deployment. |
| **DRep-g** | [DRAGen](https://github.com/DIDSR/DRAGen) | Assesses AI model generalizability by generating virtual interpolated samples to reveal decision-space biases. |
| **Re3D** | *(coming soon)* | Recommends how to responsibly reuse test datasets across sequential AI/ML device versions to control bias and error rates. |
| **DDrift** | *(coming soon)* | Monitors deployed AI models for data drift in patient data, alerting stakeholders to performance risks. |

---

## ⚠️ Notes

- Toolkits are subject to addition, modification, substitution, or removal in coordination 
  with ARPA-H to reflect changing technical or administrative conditions.
- Technical approaches and validation metrics may evolve as regulatory science standards develop.
- The FDA will consider imaging modalities preferred by performers when determining research 
  directions and potential expansions.

---

## 📬 Disclaimer
The information provided in this repository reflects the views of the author(s) and do not necessarily represent the official position of the U.S. Food and Drug Administration (FDA), the Department of Health and Human Services (HHS), or the U.S. Government. Mention of trade names, commercial products or tools, or organizations does not imply endorsement by the U.S. Government. This software and documentation (the “Software”) were developed at the Food and Drug Administration (FDA) by employees of the Federal Government in the course of their official duties. Pursuant to Title 17, Section 105 of the United States Code, this work is not subject to copyright protection and is in the public domain. Permission is hereby granted, free of charge, to any person obtaining a copy of the Software, to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, or sell copies of the Software or derivatives, and to permit persons to whom the Software is furnished to do so. FDA assumes no responsibility whatsoever for use by other parties of the Software, its source code, documentation or compiled executables, and makes no guarantees, expressed or implied, about its quality, reliability, or any other characteristic. Further, use of this code in no way implies endorsement by the FDA or confers any advantage in regulatory decisions. Although this software can be redistributed and/or modified freely, we ask that any derivative works bear some notice that they are derived from it, and any modified versions bear some notice that they have been modified.





---

## 📬 Contact

For questions regarding individual RSTks, please contact the relevant FDA scientific lead **[seyed.kahaki@fda.hhs.gov](mailto:seyed.kahaki@fda.hhs.gov)**.  
For general program inquiries, reach out to the HARBOR team (Program Manager: Jason.Granstedt@fda.hhs.gov, Manager Lead: aldo.badano@fda.hhs.gov, Technical Lead: seyed.kahaki@fda.hhs.gov).


