# Groundwater-Arsenic-Risk-Prediction-BD
# An Explainable Spatial Deep Learning Framework with Uncertainty Quantification for Historical Groundwater Arsenic Risk Prediction in Bangladesh


## 📌 Overview
Groundwater arsenic contamination (> 50 µg/L) remains a major public health challenge in rural Bangladesh. This repository contains the complete research workflow, codebase, dataset artifacts, proposal, presentation slides, and IEEE LaTeX manuscript for a **Dual-Branch Multitask Deep Neural Network (DNN)** designed to jointly predict:
1. **Binary Exceedance Risk:** Probability that a tube well exceeds the Bangladesh national standard (As > 50,g/L}).
2. **Continuous Concentration:** Log-transformed arsenic concentration (ln(1 +As)).

To ensure realistic spatial evaluation and clinical interpretability, the framework integrates **coordinate-grouped splitting**, **leakage-controlled k-nearest spatial-lag features**, **SHAP explainability**, **Monte Carlo (MC) Dropout uncertainty estimation**, and an **interactive Folium Web-GIS risk map**.

## 📂 Repository Structure

```text
├── dataset/
│   └── NationalSurveyData.csv            # BGS/DPHE (1998–1999) national hydrochemical survey dataset
├── sourcecodefinaldlproject.ipynb        # End-to-end pipeline: preprocessing, dual-branch DNN, baselines, SHAP, MC Dropout & Folium map
├── Project Proposal.pdf                  # Research proposal and methodology plan
├── Presentation.pptx                     # Presentation slide
├── Latexfolder.zip                       # Complete IEEEtran LaTeX manuscript source, figures & bibliography
└── README.md
```
🧠 Methodology Highlights
Dataset: BGS/DPHE National Hydrochemical Survey of Bangladesh (1998–1999; 3,534 wells across 61 districts), incorporating half-detection-limit substitution and binary censoring flags.
1. Leakage-Free Validation:Coordinate-Grouped Random Split (80/20): Co-located wells sharing identical coordinates are grouped prior to splitting (n = 704 test wells).Risk-Stratified District Hold-Out: Out-of-region evaluation across three unseen districts representing low-, medium-, and high-risk regimes (n = 139 test wells).
2. Dual-Branch Multitask Architecture (PyTorch):
   - Branch 1 (Hydrochemical): Chemical measurements (ln(1+P), ln(1+Fe),Mn,Ca,Na etc.) + censoring indicators.
   - Branch 2 (Geospatial): Latitude, longitude, well depth, standardized well type, and training-reference k=5 spatial-lag unsafe proportion.
3.Explainability & Uncertainty: SHAP feature attributions paired with 50-pass Monte Carlo Dropout epistemic uncertainty estimation and interactive Folium mapping.

⚙️ How to Run
1.Open sourcecodefinaldlproject.ipynb in Google Colab or Jupyter Notebook.

2.Upload dataset/NationalSurveyData.csv (or update the file path in the first cell).

3.Install required packages if running locally:

pip install numpy pandas scikit-learn torch xgboost shap folium matplotlib

4.Execute all cells sequentially to reproduce preprocessing, model training, baseline comparisons, ablation experiments, SHAP plots, MC Dropout evaluation, and the interactive Folium map.
