# Molecular Farming Analysis

Welcome to the **molecular-farming-analysis** wiki!  

This project showcases reproducible R workflows for common experimental pipelines in biotechnology and bioanalytics. Each workflow is implemented in **R Markdown** and produces both human-readable reports (HTML) and machine-readable outputs (CSV, PNG).

---

## Included Workflows

- **Protein Purification — Yield & Mass Balance**  
<img src="https://github.com/user-attachments/assets/da905b54-a3f3-43e2-a147-d36b69c494f6" alt="Calibration curves" width="600" height="400"/>

Simulation of multi-step purification processes, tracking yield, concentration, and mass balance across harvest → polishing.

- **LC–MS Quantification — Normalization & Reporting**  
<img width="600" height="400" alt="plot_unknowns_hist" src="https://github.com/user-attachments/assets/30f0447a-2172-4cc9-af14-76d64a214591" />

Batch simulation with calibration standards, QC samples, and unknowns. Includes internal standard normalization, calibration curve fitting, QC evaluation, and reporting.

- **ELISA Plate Analysis — Standard Curves & Concentration Estimation**  
<img width="600" height="500" alt="elisa_residuals" src="https://github.com/user-attachments/assets/38fcfee6-4e51-4905-82a5-ee7a587329e3" />

Generation and fitting of ELISA data with 4-parameter logistic (4PL) models, back-calculation of concentrations, QC summaries, and curve visualizations.

- **Transfection Efficiency Analysis**  
Exploratory analysis of simulated transfection experiments with replicate variability and QC summaries.

---

## Purpose

This repository and wiki serve as a **portfolio** to demonstrate:

- Proficiency in R and the tidyverse ecosystem  
- Statistical modeling (4PL/5PL fits, calibration curves, regression)  
- QC/QA reporting for lab workflows  
- Reproducible research practices (R Markdown → HTML + outputs)  

For rendered reports, see:  
**https://<jujuakd888>.github.io/molecular-farming-analysis/**
