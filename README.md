<h1 align="center">Marzieh Niaki</h1>

<p align="center">
  <b>Data Scientist &nbsp;·&nbsp; Machine Learning Researcher &nbsp;·&nbsp; Healthcare &amp; Biomedical Data</b><br/>
  M.Sc. Applied Computer Science, University of Winnipeg &nbsp;·&nbsp; Published in IEEE JBHI
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/marzie-pouresmaeil-niaki-ba73561bb/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat&logo=linkedin&logoColor=white"/></a>
  <a href="mailto:marzie.niaki.psn@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-Contact-D14836?style=flat&logo=gmail&logoColor=white"/></a>
  <a href="https://doi.org/10.1109/JBHI.2025.3570187"><img alt="Publication" src="https://img.shields.io/badge/IEEE%20JBHI-2025-00629B?style=flat&logo=ieee&logoColor=white"/></a>
</p>

---

## About Me

I turn complex, messy data into clear, defensible answers. My work spans the full analytics workflow: designing relational data models and SQL pipelines, running statistical analyses that hold up to scrutiny, building and validating machine learning models, and presenting results in dashboards that decision-makers can use.

As first author, I published research on subject-independent EEG emotion recognition, using graph-transformer and domain-adversarial models, in the *IEEE Journal of Biomedical and Health Informatics*. Alongside the research, I build applied analytics projects on real-world healthcare data.

**Open to:** Data Scientist, Data Analyst, and Machine Learning roles, particularly in healthcare, health tech, and research-driven teams.

---

## Technical Skills

| Area | Skills |
|---|---|
| **Languages** | Python, SQL, MATLAB, JavaScript |
| **SQL & Data Engineering** | SQLite, relational data modeling (star schema), ETL pipelines, CTEs, window functions (`RANK`, `ROW_NUMBER`, `SUM() OVER`), conditional aggregation, data cleaning, data validation and reconciliation |
| **Statistics & Analytics** | pandas, NumPy, statsmodels, logistic regression, confounder adjustment, odds ratios and confidence intervals, exploratory data analysis |
| **Machine Learning** | scikit-learn, model evaluation (cross-validation, ROC AUC), feature selection, class-imbalance handling, risk modeling |
| **Deep Learning** | PyTorch, Graph Neural Networks, Transformers, domain adaptation (DANN), CNNs, RNNs/LSTMs, transfer learning |
| **Visualization & BI** | Power BI, matplotlib, Plotly, interactive dashboards, Tableau-ready datasets, technical documentation |
| **Signal Processing** | EEG preprocessing, feature extraction, time-series modeling, brain-computer interface (BCI) methods |
| **Tools & Practices** | Git, GitHub, Linux, automated testing of analysis results, reproducible pipelines |

---

## Featured Projects

### [Hospital Readmissions Analytics](https://github.com/Marzieniaki/Hospital-Readmissions-Analytics)
`SQL` `Python` `statsmodels` `scikit-learn` `Plotly`

End-to-end analysis of 30-day readmissions across **101,766 diabetic inpatient visits**.
- Designed a SQLite **star schema** and answered business questions with SQL (CTEs, window functions), reconciling every query to known totals.
- Used **adjusted logistic regression** to show that an apparent risk factor (odds ratio 1.12) disappears once patient differences are accounted for (OR 1.00, 95% CI 0.96–1.05).
- Built a readmission **risk model** (cross-validated ROC AUC 0.67) and showed that five features perform almost as well as all 44.
- Delivered an **interactive dashboard** with filters, a Power BI/Tableau-ready dataset, and automated checks that rebuild the database and verify every result.

---

## Research

### 1. Bipartite Graph Adversarial Network for Subject-Independent Emotion Recognition
*IEEE Journal of Biomedical and Health Informatics*, 2025 (first author) · [Paper](https://doi.org/10.1109/JBHI.2025.3570187) · [Code](https://github.com/Marzieniaki/Subject-independent-EEG-emotion-recognition-using-a-bipartite-graph-transformer-architecture)<br/>
Poster at IEEE-EMBS BHI 2025, Atlanta, USA<br/>
`PyTorch` `Graph Neural Networks` `Transformers` `Domain Adaptation`

**The problem.** Brain signals (EEG) can reveal a person's emotional state, which is useful for mental-health monitoring and human-computer interaction. But every person's brain signals look different, so a model trained on one group of people often fails on someone new. This gap, called *domain shift*, is the main barrier to using these models in practice.

**What I built.** A deep learning model that learns emotion patterns which carry over to new people:
- **Transformers** model which brain regions (62 EEG channels) activate together, and how the signal changes over time.
- **Bipartite graphs** match each sample from known subjects with similar samples from the new subject, aligning the two at the level of individual samples rather than only overall distributions.
- **Domain-adversarial training (DANN)** pushes the model to learn features that cannot tell people apart, so it relies on emotion rather than individual differences.

**Results.** Tested with leave-one-subject-out cross-validation, so the test person is completely unseen during training. Accuracy across five benchmark datasets: **85.4%** (SEED), **77.3%** (SEED-IV), **82.1%** (SEED-V), **90.7%** (SEED-FRA) and **87.6%** (SEED-GER).

### 2. EEG-Based Emotion and Intensity Recognition Using Bipartite Graph-Transformer Models
IEEE EMBC 2026, Toronto, Canada (first author, poster) · [Code](https://github.com/Marzieniaki/EEG-Intensity-Modeling-Loss-Weighting-Experiments)<br/>
`PyTorch` `Multi-Task Learning` `Class Imbalance` `Experiment Design`

**The problem.** Most emotion-recognition models only predict *which* emotion someone feels, and treat a mild reaction the same as a strong one. In mental-health settings, the difference between mild and severe distress matters. Negative emotions are also the hardest to recognize, and the most important to get right.

**What I built.**
- Extended the first model to predict **emotion intensity** (low or high) alongside the emotion category, using participants' self-reported ratings converted into per-person, per-emotion thresholds.
- Ran systematic **loss-weighting experiments**, giving more weight to negative emotions such as fear and sadness, and tuning the balance between the emotion and intensity tasks.
- Tuned hyperparameters with a per-fold grid search on held-out validation subjects.

**Results.** Class weighting raised accuracy on negative emotions from **64.2% to 70.4%** while keeping overall accuracy steady. On unseen subjects, the final model reached **78.6%** overall and **79.5%** negative-emotion accuracy on SEED-V (5 emotions), and **69.6%** and **72.9%** on SEED-VII (7 emotions).

---

## Currently

- Building from-scratch implementations of graph-transformer and GNN models for biosignal analysis
- Strengthening production skills: Docker, REST APIs (FastAPI/Flask), and unit testing

<p align="center"><i>Feel free to reach out on <a href="https://www.linkedin.com/in/marzie-pouresmaeil-niaki-ba73561bb/">LinkedIn</a> or by <a href="mailto:marzie.niaki.psn@gmail.com">email</a>.</i></p>
