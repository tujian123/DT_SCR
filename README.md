# Digital Transformation, Dynamic Capabilities, and Supply Chain Resilience (DT_SCR)

This repository contains the research data, survey instrument, and supporting documentation underlying the manuscript examining how digital transformation (DT) and dynamic capabilities (sensing, seizing, reconfiguring) affect supply chain resilience (SCR) among Chinese manufacturing firms, with local government policy (LGP) as a moderator.

## Contents

| File | Description |
|---|---|
| `raw_data/` | Unprocessed survey responses (301 collected questionnaires), anonymized prior to upload. No names, contact details, or firm identifiers are included. |
| `processed_data/` | Cleaned analysis dataset (274 valid responses) used for PLS-SEM, ANN, and fsQCA analyses. |
| `codebook.docx` (or `.pdf`) | Variable definitions, item codes, and coding scheme for all variables (demographic and construct items). |
| `Survey_Questionnaire.docx` | Full survey instrument (English version), including screening questions, demographic items, and construct measurement items. No participant data included. |

## Data collection

Data were collected via an online survey (Wenjuanxing platform) from January to June 2025, targeting managerial respondents at manufacturing firms in China's Yangtze River Delta region. 345 questionnaires were distributed; 301 were returned; 274 valid responses remained after data cleaning. See Section 3.1 of the manuscript for full sampling and screening procedures.

## Variables

All construct items were measured on a 5-point Likert scale (1 = Strongly Disagree, 5 = Strongly Agree). See `codebook.docx` for full item-level definitions and coding.

- **DT** — Digital Transformation (5 items)
- **DCs** — Dynamic Capabilities: Sensing (3 items), Seizing (3 items), Reconfiguring (3 items)
- **LGP** — Local Government Policy (4 items)
- **SCR** — Supply Chain Resilience (6 items)
- Demographic/organizational variables: gender, work experience, job position, firm ownership, firm size, firm age

## Analysis software

No custom analysis scripts are included, as all analyses were performed using dedicated statistical software via graphical interfaces (no exportable code):

- **PLS-SEM**: SmartPLS 4.0 / 4.1.1.2 (see Section 3.4 of the manuscript for model specification and settings)
- **Artificial Neural Network (ANN)**: IBM SPSS Statistics, Neural Networks module (see Section 4.6)
- **fsQCA**: fsQCA 4.0 (Ragin) (see Section 4.7 for calibration rules and thresholds, Table 13)

Formulae, thresholds, and calibration parameters used in each analysis are reported in the manuscript (Sections 3.4, 4.6, and 4.7, and Table 13).

## Access

This repository is publicly accessible. No participant-identifying information is included in any file.

## Contact

For questions about the data or materials, please contact the corresponding author.
