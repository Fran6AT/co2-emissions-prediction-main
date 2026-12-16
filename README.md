
 PREDICTING CO2 EMISSIONS USING TOTAL ENERGY SUPPLY AND SOCIOECONOMIC
 INDICATORS
 A comparative analysis of regression models


Repository : https://github.com/Fran6AT/co2-emissions-prediction-main
Context    : MSc Data Science group assessment (AI and Machine Learning)
Status     : Data inspection and cleaning complete; modelling in progress



1. OVERVIEW
Environmental analysts need to understand how energy supply, population and
economic activity relate to national CO2 emissions. These relationships can
vary across countries and over time.

This project investigates how effectively regression models can estimate
annual country-level CO2 emissions from same-year indicators. Three
regression algorithms will be compared. The study estimates emissions for a
given year; it does not forecast future emissions from earlier data.

Predictive associations are NOT interpreted as causal effects.


2. VARIABLES

  Variable              Role         Definition / unit
  --------------------  -----------  ------------------------------------------
  country               Identifier   Geographic entity
  year                  Identifier   Observation year
  iso_code              Screening    Three-letter code where available
  co2                   TARGET       Annual territorial CO2 emissions,
                                     excluding land-use change (million tonnes)
  total_energy_supply   Predictor    Total energy supply (TWh)
  population            Predictor    Number of people
  gdp                   Predictor    GDP, international $ at 2011 prices (PPP)

Identifiers are kept for checking, grouping and evaluation design. They are
not automatically used as predictors.


3. DATASET

Source        : Our World in Data (OWID), CO2 and Greenhouse Gas Emissions
Documentation : https://catalog.ourworldindata.org/emissions/owid_co2/
Catalogue update date at download: 10 November 2026

Raw file      : data/raw/owid_co2.csv
                56,269 rows x 79 columns, 259 entities, years 1750-2025

OWID combines several original sources, and their licensing conditions
still apply. Source attribution and applicable terms should be recorded
before redistributing any data.


4. PROJECT STRUCTURE

  co2-emissions-prediction-main/
  |
  |-- READme                                  Project proposal / plan
  |-- data/
  |   |-- raw/
  |   |   `-- owid_co2.csv                    Original download (unchanged)
  |   `-- processed/
  |       |-- co2_clean_1990_2022.csv         Cleaned modelling dataset
  |       |-- co2_excluded_missing_1990_2022.csv
  |       |                                   Excluded rows + missing variables
  |       `-- co2_cleaning_summary.csv        Row counts at each cleaning step
  `-- notebooks/
      |-- 1_data_inspection.ipynb             Exploratory inspection
      `-- 2_data_cleaning.ipynb               Applies the cleaning decisions

Planned additions: modelling, optimisation and evaluation notebooks,
src/ (reusable code) and reports/figures/ (figures for the assessment).



5. WORKFLOW

5.1 Data inspection (notebooks/1_data_inspection.ipynb)

  - Checked structure, data types and identifiers.
    No duplicate rows and no repeated country-year combinations.
  - Separated regional/world aggregates (e.g. "Africa", "Europe (GCP)")
    from individual countries and territories.
  - Measured missingness by variable, year and entity.
  - Compared candidate study periods by complete-row coverage:

        Period       Candidate rows   Complete rows   Complete %   Entities
        1990-2022         7,359           5,358          72.81        164
        2000-2022         5,129           3,760          73.31        164
        2010-2022         2,899           2,132          73.54        164

  - Checked ranges, zeros and very large values. Zeros appear only in rows
    that are incomplete for at least one required variable.
  - Identified variables that could leak target information.

5.2 Data cleaning (notebooks/2_data_cleaning.ipynb)

  Decisions applied:

  a) Geographic scope - keep entities whose iso_code is three uppercase
     letters. This removes regional and world aggregates. The scope covers
     countries AND territories; it is not a sovereignty classification.
     Entities without a qualifying code (e.g. Kosovo) are out of scope.

  b) Study period - 1990 to 2022. Later start years improve completeness
     by under 1 percentage point and add no entities. GDP availability
     sets the 2022 endpoint.

  c) Variables - keep identifiers, the target and the three predictors.
     Emissions components and emissions-derived ratios (e.g. coal_co2,
     oil_co2, co2_per_capita, co2_per_gdp) are excluded to avoid leakage.

  d) Missing data - complete-case selection. Rows missing the target or any
     predictor are excluded and saved to an exclusion file with the names
     of the missing variables. No values are filled with zero, means or
     interpolation.

  Cleaning summary:

        Stage                              Rows    Entities   Rows removed
        Original dataset                  56,269      259              0
        After geographic screening        48,306      223          7,963
        After selecting 1990-2022          7,359      223         40,947
        After complete-case selection      5,358      164          2,001

  Of the 223 candidate entities:
    - 153 have complete data for all 33 years
    -  11 have complete data for part of the period (kept years retained)
    -  59 have no complete observations and are excluded

  The result is an UNBALANCED PANEL: entities contribute different numbers
  of years.

  Validation checks run on the cleaned data (all pass):
    - no missing identifiers or required values
    - all required variables numeric, finite and strictly positive
    - no duplicate country-year records
    - all years within 1990-2022
    - all rows meet the geographic screening rule
    - final shape is 5,358 rows x 7 columns
    - saved CSV re-loaded and matched against the in-memory table

  No outlier removal, scaling or imputation is done at this stage.

5.3 Modelling (planned)

  - Compare three regression algorithms (to be documented before fitting).
  - Choose a validation design that respects repeated countries and years:
      * holding out later years tests performance on later periods;
      * holding out countries tests transfer to unseen countries.
  - Fit scaling, imputation and feature selection inside training folds
    only.
  - Reserve a final test set that is not used for model selection.
  - Evaluate with MAE, RMSE and R-squared.


6. HOW TO RUN

Requirements:
  - Python 3.9 or later
  - pandas, numpy
  - Jupyter (Notebook or Lab)
  - scikit-learn (for the modelling stage)

Setup:

  git clone https://github.com/Fran6AT/co2-emissions-prediction-main.git
  cd co2-emissions-prediction-main
  pip install pandas numpy scikit-learn jupyter
  jupyter notebook

Run the notebooks in order:
  1. notebooks/1_data_inspection.ipynb
  2. notebooks/2_data_cleaning.ipynb

The notebooks find data/raw/owid_co2.csv whether they are launched from the
notebooks/ folder or the project root. The cleaning notebook writes its
outputs to data/processed/.

Note: the expected counts (5,358 rows, 164 entities) apply to the OWID file
version included here. A newer OWID download may change these counts and
cause the validation asserts to fail.


7. LIMITATIONS

  - Uneven country and year coverage; 59 entities are excluded entirely.
  - Complete-case selection may introduce selection bias. Results should not
    be assumed to represent excluded entities.
  - Missing GDP and energy observations, especially for small territories.
  - Changes in national boundaries and reporting over time.
  - Large differences in country size; very large values (e.g. China) are
    likely valid observations, not errors.
  - Predictors may not be available at the time a model would be used.
  - Predictive feature importance does not establish causation.
