# Obhishondhi: Two-Stage Framework for Bangla Regional Dialects

**Undergraduate Thesis | Department of CSE, Ahsanullah University of Science and Technology (AUST)**  
**Supervisor:** Prof. Dr. S.M.A. Al-Mamun (Professor & Head, Dept. of CSE, AUST)

---

### Overview
**Obhishondhi** is a unified two-stage Natural Language Processing (NLP) pipeline designed to identify **12 regional Bangla dialects** and translate dialectal utterances into grammatically normalized Standard Bangla (*Cholit Bhasha*).

### Pipeline Architecture
1. **Stage 1 — Dialect Classification:** Fine-tuned pretrained `BanglaBERT-Base` on multi-dialect text to classify regional origin.
2. **Stage 2 — Dialect-to-Standard Translation:** Fine-tuned sequence-to-sequence models (`BanglaT5` and `mT5`) on a curated parallel corpus spanning 10+ Bangla dialect regions.

### Key Results
| Task | Model | Metric | Score |
| :--- | :--- | :--- | :--- |
| Dialect Classification (12 Regions) | `BanglaBERT-Base` | Accuracy | **87.87%** |
| Dialect Classification (12 Regions) | `BanglaBERT-Base` | Macro F1-Score | **0.88** |
| Dialect Normalization (Narsingdi) | `BanglaT5 / mT5` | BLEU Score | **73.38** |

### Documentation
* Complete methodology, parallel corpus curation protocols, and evaluation benchmarks are available in the attached **Thesis Defense Report PDF** in this repository. *(Note: Training notebooks were hosted on an institutional Google Colab environment prior to graduation.)*
