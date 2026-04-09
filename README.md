# Confirmatory Factor Analysis for Service Quality

## Overview

This project analyzes and validates service quality indicators using Confirmatory Factor Analysis (CFA) based on survey data. The goal is to examine whether the observed variables appropriately represent the underlying construct of service quality.

## Objectives

* Evaluate the validity of service quality indicators
* Test the measurement model using CFA
* Assess how well observed variables reflect the latent variable

## Methodology

The analysis uses Confirmatory Factor Analysis (CFA) with one latent variable:

**Service Quality**, measured by:

* Service Requirements
* Service Procedures
* Service Time
* Service Cost
* Service Output
* Staff Competency
* Staff Behavior
* Facilities and Infrastructure
* Complaint Handling

## Analysis Steps

* Data preprocessing (cleaning and renaming variables)
* Assumption testing (KMO and Bartlett’s Test)
* Correlation analysis and visualization
* CFA model implementation using `semopy`
* Model evaluation (RMSEA, CFI)
* Validity assessment (factor loadings, AVE)

## Results

* KMO: 0.926
* RMSEA: 0.0047
* CFI: 1.012

The model shows a good fit, indicating that the indicators are valid in measuring service quality.

## Tools

Python, Pandas, NumPy, Matplotlib, Seaborn, Semopy, Factor Analyzer

## How to Run

1. Install dependencies:

   ```
   pip install -r requirements.txt
   ```
2. Open and run the notebook file.

## Conclusion

The CFA results confirm that the measurement model is valid and reliable, and all indicators contribute significantly to the service quality construct.

## Author

Shafira Amanda Putri
