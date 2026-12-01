# Agentic AI for EBV-Associated Gastric Cancer Pathology

Research prototype for explainable prescreening of Epstein-Barr
virus-associated gastric cancer (EBVaGC) from routine H&E
whole-slide images.

## Project Goal

The goal of this project is to investigate an agentic AI framework
that combines:

- whole-slide image preprocessing
- learned tumour localization
- pathology foundation models
- EBV prediction using MIL/MBIL
- spatial immune analysis
- uncertainty and quality assessment
- agentic verification and reporting

The system is intended as a research and prescreening framework,
not as a replacement for confirmatory EBER-ISH testing.

## Current Pipeline

```text
TCGA-STAD H&E WSI
        ↓
Tissue Detection
        ↓
Tumour Localization
        ↓
UNI / UNI2 Features
        ↓
MIL / Spatial MBIL
        ↓
EBV Prescreening Score
        ↓
Spatial Evidence + Uncertainty
        ↓
Agentic Verification