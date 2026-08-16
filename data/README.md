# Data Directory

This directory stores datasets used by the AI Support Ticket Triage & Resolution Assistant.

## Subdirectory Structure

- `data/raw/`: Original source data. Never modify source files in place.
- `data/processed/`: Cleaned and transformed datasets produced by project pipelines.

## Data Guidelines

- Datasets are intentionally excluded during Phase 0 initialization. Dataset selection occurs in Phase 1.
- Source data in `data/raw/` must remain immutable.
- Raw and processed dataset files are excluded from version control via `.gitignore` to maintain repository hygiene and avoid committing large binaries.
- Dataset sources, schemas, and licensing information will be documented here once selected in Phase 1.
