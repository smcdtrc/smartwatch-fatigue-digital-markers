# Interpretable Multimodal Fatigue Digital Markers from Smartwatch PPG and IMU

Code for the manuscript **"Interpretable Multimodal Fatigue Digital Markers from Smartwatch PPG and IMU for Continuous Monitoring in Post-Stroke Patients"** (under review, *IEEE Journal of Biomedical and Health Informatics*).

## Overview

Post-stroke fatigue (PSF) is commonly assessed with the Fatigue Severity Scale (FSS), which has limited temporal resolution. This project identifies candidate fatigue-related digital markers from longitudinally collected smartwatch photoplethysmography (PPG) and accelerometer (IMU) signals:

1. **Modality-specific self-supervised pretraining** of a signal-statistic-aware vector-quantized representation model (512-code codebook) on large-scale public datasets (PPG: VitalDB and MIMIC-III; IMU: NHANES 2011–2014).
2. **Fine-tuning** on a separate smartwatch cohort of post-stroke patients (Samsung Galaxy Watch 6).
3. **Tokenization** of 10-s smartwatch segments and day-normalized token frequency distributions.
4. **Marker identification** by volcano analysis between High-FSS and Low-FSS groups (Welch's t-test, Benjamini–Hochberg FDR, top-10% effect size).
5. **Downstream analyses**: covariate sensitivity analysis, 24-h time-of-day analysis, 90-day longitudinal analysis (linear mixed-effects models), and nested leave-one-patient-out FSS estimation.

## Repository contents

The following will be released upon publication:

- Preprocessing code for the public pretraining datasets and the smartwatch recordings
- Model implementation (training, fine-tuning, and tokenization)
- Preprocessed public datasets, subject to the licenses and terms of use of the original sources
- Pretrained weights for the PPG and IMU models

## Data availability

The public pretraining datasets are available from their original providers:

- NHANES 2011–2014 Physical Activity Monitor (CDC/NCHS)
- MIMIC-III Waveform Database Matched Subset (PhysioNet)
- VitalDB

Clinical data and raw smartwatch recordings from the post-stroke cohort are not publicly available because of patient privacy and institutional ethics requirements.

## Citation

Citation information will be added upon publication.

## Contact

Sanghoon Choi (csh4938@skku.edu)
Digital Therapeutics Research Center, Samsung Medical Center
