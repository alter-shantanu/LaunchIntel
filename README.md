# LaunchIntel
**Public-Data Pharma Launch Intelligence Agent**

**Detailed end-to-end project manual**  
Prepared for: Shantanu  
Version: 1.0  
Date: 17 April 2026  

## Overview
LaunchIntel is a public-data-driven pharma launch intelligence platform designed to support HTA and market access decision-making. It integrates regulatory, reimbursement, and clinical trial data to generate analog-based insights and explainable predictions.

## What it does
- Retrieves comparable drugs (analogs)
- Predicts HTA / reimbursement outcomes
- Generates evidence-backed launch briefs
- Surfaces supporting public data sources

## Architecture
Public Sources → Data Ingestion → Warehouse → Analog Engine → HTA Models → Agent Layer → UI

## Tech Stack
Python, DuckDB/Postgres, FastAPI, Streamlit, scikit-learn, XGBoost, Sentence Transformers, Qdrant

## Key Features
- Analog similarity engine
- Country-specific HTA prediction models
- Source-grounded reporting
- Modular pipeline design

## Scope (v1)
- Markets: Germany, UK, Canada
- Data: Public regulatory + HTA + clinical sources
- Focus: Oncology (recommended)

## Output
- Top 10 analog drugs
- HTA prediction by country
- Key objections & risks
- Launch brief with citations

## Positioning
Decision-support system for public evidence synthesis and HTA risk estimation.
