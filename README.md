# PMO Integrated Data Intelligence Platform

Digilians capstone project (SPAN Team), 2026. The project connects Primavera P6 with Power BI to give a project management office one view of its portfolio: **"From Schedule to Decision."**

## The problem the team set out to solve
PMO data sat in separate Excel sheets and Primavera P6 schedules that did not talk to each other, so portfolio reporting was manual, inconsistent and out of date.

## The pipeline the team built
Excel intake → Python cleaning and ETL → Primavera P6 / XER → SQL Server database (`P6_ProjectManagement_DB`) → Power BI dashboards, with project management and earned value (EVM) KPIs, drill-through and early-warning indicators.

**Tools:** Python, Primavera P6, SQL Server, Power BI, Excel.

## Scope, as the project documents state it
8 projects · 251 activities · 42 resources · 43 risks. The team's poster reports portfolio **SPI 0.96** and **CPI 0.91** across 8 active projects.

## Nourhan's part
Taken from the team's own documents, not added to:
- The final report's contribution matrix lists her as **Data Cleaning & BI Development**: investigated P6–Power BI integration methods, performed data cleaning and preparation, and contributed to DAX calculations, SQL views and Power BI visual development.
- The defence deck lists her as **ETL & UI Layout Lead**: automated Python ETL scripts, dashboard layout design, schema enforcement logic and data pipeline orchestration.

Nothing beyond those two descriptions is claimed here. The files do not show a finer split of the work.

## Team
Tasneem El-Abd, Noha Ahmed, Nourhan Omar, Aya Sleem, Omima Mohamed.
Team project for the Digilians Professional Data Analysts track (Egypt's Presidential National Initiative for Artificial Intelligence), defended June 2026.

## What is in this repository
| Path | What it is |
| --- | --- |
| `docs/PMO_Integrated_Data_Intelligence_Platform_Final.pdf` | The final project report: problem, objectives, architecture, tools, deliverables, testing, team roles. |
| `docs/PMO_Data_Intelligence_Platform_Redesign.pptx` | The 28-slide defence deck. |
| `dashboard/pmo-capstone-dashboard.pbix` | The team's Power BI dashboard, on the project's own earned-value model: projects, resources, WBS tasks, EVM and resource-allocation facts, with a portfolio page, a Risk Radar page and a Resource Pulse page. |
| `notebooks/01_pmo_data_cleaning.ipynb` | Python cleaning of the raw PMO dataset: merging the raw and clean tables, standardising dates, handling missing values and duplicates. |
| `notebooks/02_pmo_risk_model.ipynb` | Risk model: predicting project risk level (High / Medium / Low) with Random Forest and Logistic Regression. |
| `notebooks/03_data_cleaning_steps.ipynb` | Step-by-step cleaning walkthrough, written in Arabic: date-format unification on the raw workbook, `#REF!` and placeholder handling, then generalising the cleaning across every date column. |
| `media/project-poster.jpg` | The one-page project poster with the pipeline and results summary. |
| `media/project-demo.mp4` | Short demo of the project. |

## About the risk model, honestly
The dataset is small: 200 rows for training and 51 for testing. In the notebook's own output, test accuracy was about **0.45 for the Random Forest and 0.57 for Logistic Regression**, with cross-validation means near 0.41. The model is an exploratory exercise, not a production predictor.

## The Power BI dashboard
`dashboard/pmo-capstone-dashboard.pbix` is the team's dashboard. Its model holds `Dim_Project`, `Dim_Resource`, `Dim_WBS_Task`, `Fact_Project_EVM`, `Fact_Task_EVM` and `Fact_Resource_Allocation`; the report has three pages (portfolio overview, Risk Radar, Resource Pulse). Open it in Power BI Desktop (free): GitHub stores a `.pbix` as a binary, so the report is not previewed here. The copy that was shared in the project folder could not be downloaded (its link resolved to a file that asks for sign-in), so this copy comes from Nourhan's own Drive.

## Program
Digilians — Professional Data Analysts track, in cooperation with the Ministry of Communications and Information Technology and the Egyptian Military Academy. Project defence June 2026; final documentation September 2026.
