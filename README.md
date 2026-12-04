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

My research on subject-independent EEG emotion recognition, using graph-transformer and domain-adversarial models, is published in the *IEEE Journal of Biomedical and Health Informatics*. Alongside the research, I build applied analytics projects on real-world healthcare data.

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
| **Visualization & Reporting** | matplotlib, Plotly, interactive dashboards, BI-ready datasets for Power BI and Tableau, technical documentation |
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

### [Subject-Independent EEG Emotion Recognition](https://github.com/Marzieniaki/Subject-independent-EEG-emotion-recognition-using-a-bipartite-graph-transformer-architecture)
`PyTorch` `Graph Neural Networks` `Transformers` `Domain Adaptation`

Implementation accompanying my IEEE JBHI (2025) paper. A Domain-Adversarial Neural Network (DANN) combined with bipartite graphs and transformers at both spatial and temporal levels, so the model generalizes to people it has never seen.

### [EEG Intensity Modeling & Loss-Weighting Experiments](https://github.com/Marzieniaki/EEG-Intensity-Modeling-Loss-Weighting-Experiments)
`PyTorch` `Experiment Design` `Class Imbalance`

Extended the base model to predict emotion intensity, and ran systematic experiments on class and loss weighting to handle negative-class imbalance.

---

## Publications & Presentations

- **Bipartite Graph Adversarial Network for Subject-Independent Emotion Recognition**
  *IEEE Journal of Biomedical and Health Informatics*, 2025. [DOI: 10.1109/JBHI.2025.3570187](https://doi.org/10.1109/JBHI.2025.3570187)
  Poster, IEEE-EMBS International Conference on Biomedical and Health Informatics (BHI), 2025, Atlanta, USA

- **EEG-Based Emotion and Intensity Recognition Using Bipartite Graph-Transformer Models**
  Poster, International Conference of the IEEE Engineering in Medicine and Biology Society (EMBC), 2026, Toronto, Canada

---

## Currently

- Building from-scratch implementations of graph-transformer and GNN models for biosignal analysis
- Strengthening production skills: Docker, REST APIs (FastAPI/Flask), and unit testing

<p align="center"><i>Feel free to reach out on <a href="https://www.linkedin.com/in/marzie-pouresmaeil-niaki-ba73561bb/">LinkedIn</a> or by <a href="mailto:marzie.niaki.psn@gmail.com">email</a>.</i></p>
