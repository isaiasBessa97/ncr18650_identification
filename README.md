# NCR18650 Identification

This repository contains the data, scripts, and models used in the study on State of Charge (SoC) estimation and identification of lithium-ion batteries. It includes raw experimental data, data treatment scripts, RC model identification routines, and validation functions.

If you use this dataset or code in your work, please cite the corresponding publication (see the `CITATION.cff` file).

## Table of Contents
1. [Repository Structure](#repository-structure)
2. [Requirements](#requirements)
3. [Data Format and Nomenclature](#data-format-and-nomenclature)
4. [Datasets](#datasets)
5. [Scripts Overview](#scripts-overview)
6. [Experimental Setup](#experimental-setup)
7. [Future Work](#future-work)

---


## Repository Structure
.
├── dataset/                  # Primary experimental dataset (BID001-BID006)
├── dataset-thermal/          # Thermal dataset with relays (BID001-BID008)
├── dataset-thermal-norelay/  # Thermal dataset without relays (BID001-BID008)
├── functions/                # Helper functions (e.g., ecm1.m, ecm2.m)
├── DOC_000_verify.m          # Script to verify and plot a specific dataset
├── DOC_001_openData.m        # Script to open and load dataset files
├── DOC_002_treatmentData.m   # Script to preprocess raw data into treated format
├── DOC_003_identificationRC.m # Script for 2nd-order RC model identification
├── DOC_003_identificationRC_firstOrder.m # Script for 1st-order RC model identification
├── DOC_004_validation.m      # Script to validate the 2nd-order model
├── DOC_004_validationFirstOrder.m # Script to validate the 1st-order model
└── CITATION.cff              # Citation metadata


---

## Requirements

The scripts in this repository are written in **MATLAB** (or GNU Octave, with minor compatibility adjustments). No additional toolboxes are strictly required, though some plotting utilities may benefit from standard MATLAB toolboxes.

---

## Data Format and Nomenclature

All tests were performed with a **sampling period of 1 second**.

### File Naming Convention
Files follow the pattern:  
`[Battery ID]_[Test Name]_[Start Date: DDMMAAAA]`

*   **Battery IDs:** `BID001` to `BID006` (in the primary dataset).
*   **Test Names:**
    *   `ChConst[C-rate]`: Constant charge at a specific C-rate (e.g., `ChConst005` = 5% of nominal current, 3.08 A).
    *   `DchConst[C-rate]`: Constant discharge at a specific C-rate (same logic).
    *   `HPPC`: **Note:** Despite the label, these tests are actually **Multiple Pulse Discharge (MPDch)**. They are used for RC parameter identification and consist of a sequence of four pulses (0.25C, 0.50C, 1.00C, 1.50C) with equal durations and 15-minute rest intervals, discharging 5% of nominal capacity per cycle.
    *   `RANDCh`: Random discharge with pulses of random amplitude and duration.

### Key Columns
For the primary dataset, the three key columns are:
1.  **Time** (seconds)
2.  **Battery Voltage** (Volts)
3.  **Current** (Amperes)

> **Note:** Some files in the primary dataset are `.txt` and others are `.csv`. This inconsistency stems from the early stages of the project before formalization.

---

## Datasets

### 1. `dataset/`
The primary dataset used in the reference article. It contains data for batteries `BID001` to `BID004` subjected to the **MPDch** profile (labeled as `HPPC` in the files). Some files are `.txt` and some are `.csv`.

### 2. `dataset-thermal/`
Data collected when temperature measurements began, but **without** ambient temperature control (thermal chamber was not yet available). Contains data for batteries `BID001` to `BID008`. In addition to the primary tests, it includes a **Random Stress Discharge (RSDch)** test (continuous discharge with random amplitude/duration pulses until full discharge).

*Columns in this dataset:*
`time; voltage; current; ambient_temperature; surface_temperature_plus; surface_temperature_minus`
*(seconds; volts; ampere; degrees; degrees; degrees)*

### 3. `dataset-thermal-norelay/`
A repeat of the `dataset-thermal/` tests, but **without relays** switching between the electronic load and power supply, as it was found that relays could affect measurements.

---

## Scripts Overview

| Script | Description |
| :--- | :--- |
| `DOC_000_verify.m` | Verifies a specific dataset by plotting the collected voltage and current curves. |
| `DOC_001_openData.m` | Helper script to open and load the data files. |
| `DOC_002_treatmentData.m` | Preprocesses the raw data from `dataset/` and generates `DS_001_treatedData.mat`. |
| `DOC_003_identificationRC.m` | Identifies a **2nd-order RC model** (used in the reference article) and generates `DS_002_RCpar.mat` (lumped parameters + OCV curve coefficients). |
| `DOC_003_identificationRC_firstOrder.m` | Identifies a **1st-order RC model** and generates `DS_002_RCpar_firstOrder.mat`. |
| `DOC_004_validation.m` | Validates the 2nd-order model using the `ecm2.m` function. |
| `DOC_004_validationFirstOrder.m` | Validates the 1st-order model using the `ecm1.m` function. |

---

## Experimental Setup

The data was collected using the following hardware:
*   **Power Supply:** IT6722A (80 V / 20 A / 400 W)
*   **Electronic Load:** DL3021 (150 V / 40 A / 200 W)
*   **Communication Protocol:** VISA
*   **Battery Cell:** Panasonic NCR 18650BD (3.08 Ah / 3.6 V). Limits: 4.2 V (max), 2.5 V (min); max discharge current: 8 A; max charge current: 3.08 A.

For the primary dataset, the **MPDch** profile was applied to batteries `BID001` through `BID004`.

---

## Future Work

*   Additional datasets will be included soon, acquired with a **battery cycler** under **controlled temperature conditions** (thermal chamber).
*   This will allow for more robust identification and validation across varying temperatures.

---

## License

Please refer to the repository's license file for usage terms.
