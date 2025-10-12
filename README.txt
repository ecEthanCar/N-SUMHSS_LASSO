Ethan Carlson - README

--Project Overview--

This project analyzes national survey data on behavioral health treatment facilities to identify trends in service availability and key predictors of facility characteristics. Using over 25 years of data from SAMHSA surveys covering 30,000+ facilities nationwide, I examined changes in mental health and substance use treatment provision, geographic patterns, and the relationship between funding sources and service delivery. The analysis employs chunked LASSO regression for variable selection across 800+ facility characteristics. Primary findings include:

- Facilities offering sliding fee scales are 2.7x more likely to provide mental health services (coefficient 2.69).
- Government funding acceptance increases likelihood by 1.7x (coefficient 1.68)
- Outpatient treatment settings are 1.9x more likely to offer mental health care (coefficient 1.91). 
- Temporal analysis shows mental health service availability increased from 84% (2012) to 92% (2020) within consistent survey methodology, while substance use treatment remained consistently high at 95-98% throughout the study period.

--Repository Contents--

This folder contains all materials required to understand and replicate my analysis of substance use and mental health treatment facilities across the United States (1997-2023).

Files included:
- Report.Rmd: R Markdown source file with all code and analysis
- Report.pdf: Final rendered report with all findings and visualizations
- README.txt: This file explaining the submission structure
- All data needed to replicate the results of my final report can be found and the folders provided.

If one wishes to replicate my document extraction results, you will need to download the following codebooks from the SAMHSA website and put them inside 2021-23_var_descriptions, next to doc_extraction.ipynb:

- N-SUMHSS-2021-DS0001-info-codebook.pdf
- N-SUMHSS-2022-DS0001-info-codebook.pdf
- N-SUMHSS-2023-DS0001-info-codebook_v1.pdf

These were excluded from the submission due to their size but are necessary for the variable extraction process detailed in Section 2.2 of the report. But of course the results are already provided.

The R Markdown file contains all necessary code to:
1. Load and process the datasets
2. Generate all visualizations in the report
3. Conduct the LASSO regression experiments
4. Produce all results described in the analysis

Data Source: Substance Abuse and Mental Health Services Administration. (1997-2023). National Substance Use and Mental Health Services Survey (N-SUMHSS), National Survey of Substance Abuse Treatment Services (N-SSATS), and National Mental Health Services Survey (N-MHSS) [Data files]. Retrieved from https://www.samhsa.gov/data/data-we-collect/n-sumhss-national-substance-use-and-mental-health-services-survey/datafiles?data_collection=1050

Data Availability Statement: All data used in this analysis are publicly available through the Substance Abuse and Mental Health Services Administration (SAMHSA) website. The datasets can be freely downloaded without restrictions from the URL provided in the citation. The original data files are large, so processed versions are included in this submission for convenience. The complete raw datasets can be obtained directly from SAMHSA if needed for further analysis.
