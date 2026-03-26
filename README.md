# Customer Churn Risk Pipeline with RDF + RSF

This project implements a three-stage churn prediction workflow in Azure Machine Learning using Jupyter notebooks, Azure CLI compute management, and Azure Blob Storage for model outputs.

The goal is to:

- score churn risk with a classification model
- estimate expected time-to-churn with a survival model
- merge both views into a single business-ready output

## What This Project Tries To Achieve

The pipeline combines two perspectives on churn:

- `rdf02.ipynb` identifies who is likely to churn
- `rsf02.ipynb` estimates when churn is likely to happen
- `rdf_rsf.ipynb` merges both outputs into one actionable file for downstream use

This creates a richer retention view than using only a binary churn score.

## Pipeline Overview

```mermaid
flowchart LR
    A[Primary Input File<br/>MachineLearningReadyPrint_YYYY-MM-DD.csv]
    B[rdf02.ipynb<br/>Random Forest / DRF churn scoring]
    C[Blob Storage<br/>MachineLearningOutputs/rdf]
    D[rsf02.ipynb<br/>Random Survival Forest]
    E[Blob Storage<br/>MachineLearningOutputs/rsf]
    F[rdf_rsf.ipynb<br/>Merge churn score + churn timing]
    G[Blob Storage<br/>MachineLearningOutputs/rdf_rsf]

    A --> B
    B --> C
    C --> D
    D --> E
    C --> F
    E --> F
    F --> G
```

## Notebook Responsibilities

### `rdf02.ipynb`

Purpose:

- reads the latest primary input file
- derives the input date from the filename
- starts Azure ML compute when needed
- trains and scores a churn classification model
- writes the RDF output to Blob Storage
- triggers `rsf02.ipynb`

Key output:

- `MachineLearningOutputs/rdf/churnPredictions_RDF_YYYY-MM.csv`

What it adds:

- churn probability columns
- predicted churn flag
- segment-level churn analysis

### `rsf02.ipynb`

Purpose:

- uses the same input-date context passed from RDF
- starts Azure ML compute when needed
- trains a Random Survival Forest model
- estimates `estimated_months_to_churn`
- generates `call_urgency`
- writes the RSF output to Blob Storage
- triggers `rdf_rsf.ipynb`

Key output:

- `MachineLearningOutputs/rsf/churnPredictions_RSF_YYYY-MM.csv`

What it adds:

- survival-based churn timing
- urgency bucket for retention action planning

### `rdf_rsf.ipynb`

Purpose:

- loads the RDF and RSF outputs from Blob Storage
- merges them into one final dataset
- standardizes final output columns and data types
- writes the merged result to Blob Storage
- waits 5 minutes, then stops the compute instance

Key output:

- `MachineLearningOutputs/rdf_rsf/churnPredictions_RDF_RSF_YYYY-MM.csv`

Final output includes:

- churn probability
- predicted churn
- price segment
- estimated months to churn
- call urgency

## Operational Design

The notebooks are stored in the Azure ML Studio workspace folder.

Only data artifacts are written to Blob Storage:

- RDF output in `MachineLearningOutputs/rdf/`
- RSF output in `MachineLearningOutputs/rsf/`
- merged output in `MachineLearningOutputs/rdf_rsf/`

Background execution status is tracked with:

- `rsf02_status.txt`
- `rsf02_background.log`
- `rdf_rsf_status.txt`
- `rdf_rsf_background.log`

## Reference Date Logic

The input file date is extracted from filenames like:

- `MachineLearningReadyPrint_2026-03-25.csv`

That date is then reused across the pipeline so scoring references stay aligned between notebooks.

## Public Repo Notes

If you plan to publish this repository publicly, do not expose:

- Azure subscription IDs
- resource group names
- AML workspace names
- compute instance names
- storage account names
- container names
- real customer data or generated prediction files

Recommended approach:

1. replace environment-specific constants with placeholders or environment variables
2. keep only notebook logic, diagrams, and sample structure
3. do not commit raw input/output CSV files

## Suggested Public Positioning

You can present this project as:

> A multi-stage churn analytics workflow in Azure ML combining classification and survival modeling to predict both churn likelihood and expected churn timing.

## Repo Structure

```text
.
├── config.example.json
├── rdf02.ipynb
├── rsf02.ipynb
├── rdf_rsf.ipynb
└── README.md
```

## Local Configuration

The public repo is designed to keep Azure-specific values out of version control.

Use:

- `config.example.json` as the template
- `local_config.json` for your real values

`local_config.json` is gitignored and should contain your:

- Azure subscription and workspace settings
- compute instance name
- storage account and container names

## Future Improvements

- parameterize Azure settings through environment variables
- package shared utility code into a helper module
- add notebook-to-script conversion for cleaner deployment
- add automated validation for blob outputs and chaining status
