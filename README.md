# AI Support Ticket Triage & Resolution Assistant

An intelligent NLP and machine learning system for automated support ticket classification, priority assessment, semantic retrieval of similar historical tickets, and LLM-assisted resolution drafting.

## Project Status

**Phase 0 — Project Initialization** (Repository skeleton, dependency environment, and baseline configuration).

## Problem

Customer support teams face high ticket volumes, manual routing delays, inconsistent prioritization, and redundant efforts when answering recurring customer inquiries. This project automates support ticket triage and assists support agents with retrieval-augmented resolution drafting.

## Planned Solution

```text
Support Ticket
      ↓
Text Processing
      ↓
Ticket Classification
 ┌────┴─────┐
Category  Priority
      ↓
Confidence Check
 ┌────┴───────────┐
High           Low
 ↓               ↓
Retrieval    Human Review
 ↓
Similar Historical Tickets
 ↓
LLM Assistance
 ├─ Summary
 ├─ Suggested Response
 └─ Recommended Action
 ↓
FastAPI Backend
 ↓
Streamlit Interface
```

## Planned Capabilities

- **Category Classification**: Multi-class topic categorization of incoming tickets.
- **Priority Assessment**: Urgency ranking for support ticket routing.
- **Confidence-Based Routing**: Dynamic routing ensuring low-confidence predictions are routed to human review.
- **Similar-Ticket Retrieval**: Semantic vector search to locate past resolved tickets.
- **Grounded Ticket Summarization**: Concise summaries generated from historical context.
- **Suggested Response Generation**: Draft response generation to accelerate resolution time.
- **Human-in-the-Loop Review**: Manual review workflow for edge cases.
- **FastAPI Backend**: RESTful API endpoints serving triage and resolution pipelines.
- **Streamlit Interface**: User interface for support agents and administrators.

## Planned Technology Stack

### Currently Installed (Phase 0)
- **Python**: Core programming language runtime (`>=3.11,<3.13`).
- **scikit-learn**: Baseline NLP classifiers and evaluation metrics.
- **pandas & numpy**: Data structure handling and numerical processing.
- **matplotlib & seaborn**: Data visualization and error analysis.
- **jupyter**: Exploratory data analysis environment.
- **pytest**: Automated testing framework.
- **ruff**: Linter and code formatter.

### Planned (Future Phases)
- **PyTorch & Transformers**: Fine-tuned classification models.
- **Sentence Transformers**: Dense text embedding models.
- **FAISS**: Efficient vector indexing and retrieval.
- **LLM Provider API / Local LLM**: Grounded text summarization and resolution drafting.
- **FastAPI & Uvicorn**: High-performance backend API web framework.
- **Streamlit**: Interactive web dashboard.
- **SQLite**: Structured database storage.
- **Docker**: Containerized deployment environment.

## Repository Structure

```text
ai-support-ticket-triage/
├── README.md           # Main repository documentation
├── LICENSE             # Project license (MIT)
├── .gitignore          # Version control exclusion rules
├── .env.example        # Environment variable template
├── .python-version     # Pinned Python version
├── pyproject.toml      # Project configuration & dependencies
├── uv.lock             # Deterministic dependency lockfile
├── data/               # Raw and processed datasets (untracked)
├── notebooks/          # Exploratory analysis notebooks
├── src/                # Modular source code package
│   ├── data/           # Dataset loading & preprocessing
│   ├── models/         # Classification models & inference
│   ├── retrieval/      # Embeddings & vector search
│   ├── llm/            # LLM abstractions & prompt templates
│   ├── pipeline/       # Integrated end-to-end workflow
│   └── utils/          # Shared utilities
├── api/                # FastAPI application endpoints
├── app/                # Streamlit user interface
├── tests/              # Automated unit & integration tests
├── artifacts/          # Model checkpoints & index files (untracked)
└── configs/            # Application configuration parameters
```

## Development Setup

This project uses **[uv](https://github.com/astral-sh/uv)** for fast, reproducible Python environment and dependency management.

1. **Verify or install `uv`**:
   ```bash
   uv --version
   ```

2. **Sync the virtual environment & install dependencies**:
   ```bash
   uv sync
   ```

## Running Commands

All commands should be run within the `uv` managed environment:

```bash
# Sync environment dependencies
uv sync

# Run Python scripts
uv run python -c "import src; print('Package ready')"

# Run linting checks
uv run ruff check .

# Run test suite
uv run pytest
```

## Project Scope

This project is an applied AI capstone designed with strict architectural constraints to emphasize reproducibility, maintainability, and code quality. Complex production-only infrastructure (such as multi-agent orchestration frameworks, distributed message queues, or Kubernetes) is deliberately omitted in favor of a lean, reliable end-to-end system.

## License

Distributed under the [MIT License](LICENSE).
