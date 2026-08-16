# Phase-by-Phase Implementation Plan

## AI Support Ticket Triage & Resolution Assistant

This plan is intentionally **narrow, sequential, and completion-oriented**. Follow the phases in order. Do not start the next phase until the current phase passes its checkpoint.

The plan follows the locked project specification and the Ostad capstone requirement for a working demo/API, clean GitHub repository, and short demonstration. 

---

# 0. Execution Rules

Before starting, establish these rules.

### Rule 1: Do not expand scope

Do **not** add:

* multi-agent systems
* LangGraph
* CrewAI
* Kubernetes
* Kafka
* Redis
* vLLM
* TensorRT
* real Jira/Zendesk integration
* WhatsApp integration
* mobile app
* distributed training
* large-model fine-tuning

unless something becomes genuinely necessary for the existing MVP.

### Rule 2: Notebook is not the final product

Use notebooks for experimentation only.

Final implementation should be modular Python code.

### Rule 3: Every phase has a checkpoint

Do not proceed because the code "looks right."

Proceed only after:

* implementation works
* output is inspected
* tests/checks pass
* required artifact exists

### Rule 4: AI-generated code must be verified

Since you will use ChatGPT/Gemini/Antigravity:

> Never accept generated code blindly.

For every generated component:

1. understand what it does
2. run it
3. inspect output
4. test edge cases
5. fix errors
6. only then commit

### Rule 5: Zero-cost first

Prefer:

* open-source models
* local inference
* scikit-learn
* FAISS
* SQLite
* Hugging Face models
* Streamlit
* FastAPI
* Docker

Avoid introducing a paid API dependency.

---

# Overall Roadmap

```text
Phase 0  → Project Initialization
Phase 1  → Dataset Discovery & Selection
Phase 2  → Data Understanding & Cleaning
Phase 3  → Dataset Preparation
Phase 4  → Classical ML Baseline
Phase 5  → Transformer Classification
Phase 6  → Model Selection & Confidence
Phase 7  → Semantic Retrieval
Phase 8  → LLM Assistance
Phase 9  → Integrated AI Pipeline
Phase 10 → FastAPI Backend
Phase 11 → Streamlit UI
Phase 12 → Testing & Evaluation
Phase 13 → Dockerization
Phase 14 → Final Documentation
Phase 15 → Deployment & Demo
Phase 16 → Final Submission Audit
```

---

# Phase 0: Project Initialization

## Goal

Create a clean repository and development environment before touching the dataset.

---

## 0.1 Create repository

Recommended name:

```text
ai-support-ticket-triage
```

Repository structure initially:

```text
ai-support-ticket-triage/
│
├── README.md
├── LICENSE
├── .gitignore
├── requirements.txt
│
├── data/
│   ├── raw/
│   ├── processed/
│   └── README.md
│
├── notebooks/
│
├── src/
│   ├── __init__.py
│   ├── data/
│   ├── models/
│   ├── retrieval/
│   ├── llm/
│   ├── pipeline/
│   └── utils/
│
├── api/
│
├── app/
│
├── tests/
│
├── artifacts/
│
└── configs/
```

Do not create unnecessary folders yet.

---

## 0.2 Create Python environment

Use a dedicated virtual environment.

Install only the initial dependencies.

Likely:

```text
pandas
numpy
scikit-learn
matplotlib
seaborn
jupyter
```

Add other packages only when their phase begins.

---

## 0.3 Create project configuration

Create:

```text
.env.example
```

Never commit secrets.

Example:

```text
LLM_PROVIDER=
LLM_MODEL=
LLM_API_KEY=
```

The project must remain functional without a paid LLM provider where practical.

---

## 0.4 Create initial README

README should initially contain:

* project name
* one-paragraph description
* planned architecture
* status
* planned features

Don't write the final README yet.

---

### Phase 0 checkpoint

You must have:

* [ ] repository created
* [ ] environment working
* [ ] dependencies install successfully
* [ ] project structure created
* [ ] initial README
* [ ] `.gitignore`
* [ ] `.env.example`
* [ ] initial Git commit

---

# Phase 1: Dataset Discovery & Selection

## Goal

Find a suitable ticket dataset **before designing the ML pipeline around assumptions**.

This is one of the most important phases.

---

## 1.1 Define required dataset fields

Minimum:

```text
ticket text
category
priority
```

Preferred:

```text
ticket_id
title
description
category
priority
resolution
```

---

## 1.2 Search for datasets

Search:

* Kaggle
* Hugging Face Datasets
* GitHub
* public customer-support datasets

Prioritize datasets that are:

* publicly usable
* sufficiently large
* text-based
* labeled
* downloadable without payment
* suitable for portfolio use

---

## 1.3 Inspect candidates

For every candidate, record:

| Property         | Result |
| ---------------- | ------ |
| Number of rows   |        |
| Text columns     |        |
| Category labels  |        |
| Priority labels  |        |
| Resolution field |        |
| Missing values   |        |
| Duplicate rate   |        |
| License          |        |
| Class balance    |        |

Do not select based only on dataset size.

---

## 1.4 Choose one dataset

Pick the dataset that best supports the locked project.

If the dataset lacks priority labels, **do not immediately invent them**.

First determine whether priority can be derived legitimately from available labels/metadata.

If not, choose another dataset or simplify the priority component while documenting the limitation.

---

### Phase 1 checkpoint

Do not continue until you have:

* [ ] one selected dataset
* [ ] source URL recorded
* [ ] license recorded
* [ ] dataset statistics
* [ ] available columns documented
* [ ] category labels documented
* [ ] priority availability verified
* [ ] resolution availability verified

---

# Phase 2: Data Understanding & Cleaning

## Goal

Understand the actual dataset rather than assuming it matches the project specification.

---

## 2.1 Load raw data

Create:

```text
notebooks/01_data_exploration.ipynb
```

Inspect:

```text
shape
columns
dtypes
missing values
duplicates
unique labels
```

---

## 2.2 Analyze text

Inspect:

* empty tickets
* extremely short tickets
* extremely long tickets
* duplicate tickets
* malformed text
* HTML
* URLs
* special characters

---

## 2.3 Analyze labels

For category:

```text
value_counts()
```

For priority:

```text
value_counts()
```

Visualize class distribution.

Identify severe imbalance.

---

## 2.4 Clean data

Create a reproducible cleaning function.

Example conceptual pipeline:

```text
Raw Text
 ↓
Missing-value handling
 ↓
Whitespace normalization
 ↓
HTML cleanup if required
 ↓
Duplicate removal
 ↓
Final text
```

Do **not** aggressively remove information.

For support tickets, terms such as:

```text
500
timeout
login
payment
API
database
```

can carry useful signal.

---

## 2.5 Create canonical text

If title and description exist:

```text
title + description
```

Create:

```text
text
```

This becomes the canonical model input.

---

### Phase 2 checkpoint

Produce:

```text
data/processed/cleaned_tickets.csv
```

And document:

* [ ] original row count
* [ ] removed rows
* [ ] duplicate count
* [ ] missing-value handling
* [ ] final row count
* [ ] category distribution
* [ ] priority distribution
* [ ] text preprocessing decisions

---

# Phase 3: Dataset Preparation

## Goal

Create leakage-safe train/validation/test datasets.

---

## 3.1 Split the data

Recommended:

```text
Train:      70%
Validation: 15%
Test:       15%
```

Use stratification where appropriate.

---

## 3.2 Prevent leakage

This is critical.

Do not:

* fit TF-IDF on the entire dataset
* generate model-dependent transformations using test data
* use resolution information as an input feature if it is only known after ticket resolution

The test set must remain unseen until final evaluation.

---

## 3.3 Save splits

Create:

```text
data/processed/
├── train.csv
├── validation.csv
└── test.csv
```

---

## 3.4 Define label mappings

Example:

```text
category:
Account → 0
Billing → 1
Payment → 2
...
```

Do this programmatically rather than hardcoding scattered mappings.

Save mappings as an artifact.

---

### Phase 3 checkpoint

* [ ] Train/validation/test created
* [ ] Stratification verified
* [ ] No obvious leakage
* [ ] Label mapping saved
* [ ] Dataset reproducibility verified
* [ ] Test set untouched

---

# Phase 4: Classical ML Baseline

## Goal

Create a strong, cheap baseline.

This phase is important because it gives you a benchmark for the Transformer.

---

## 4.1 Category classifier

Pipeline:

```text
Text
 ↓
TF-IDF
 ↓
Logistic Regression
 ↓
Category
```

---

## 4.2 Priority classifier

Separate model:

```text
Text
 ↓
TF-IDF
 ↓
Logistic Regression
 ↓
Priority
```

Do not unnecessarily create one complex multi-task architecture.

---

## 4.3 Evaluate

Calculate:

* Accuracy
* Precision
* Recall
* Macro F1
* Weighted F1
* confusion matrix

---

## 4.4 Save models

Save the complete preprocessing + classifier pipeline.

For example:

```text
artifacts/
├── category_baseline.joblib
└── priority_baseline.joblib
```

---

## 4.5 Record inference latency

Measure approximate prediction latency on a small batch.

Record:

```text
model
latency
F1
```

This becomes useful later.

---

### Phase 4 checkpoint

You must have:

* [ ] category baseline
* [ ] priority baseline
* [ ] evaluation metrics
* [ ] confusion matrices
* [ ] saved models
* [ ] inference timing
* [ ] baseline results documented

---

# Phase 5: Transformer Classification

## Goal

Determine whether a small Transformer provides enough improvement over the classical baseline to justify its additional cost.

This is **comparison**, not "Transformer because Transformers are better."

---

## 5.1 Select a small model

Prefer a relatively lightweight pretrained text classification backbone.

Do not start with a huge model.

---

## 5.2 Prepare tokenizer

Pipeline:

```text
Text
 ↓
Tokenizer
 ↓
Transformer
 ↓
Classification Head
```

---

## 5.3 Train category classifier

Train using the training split.

Validate using validation data.

---

## 5.4 Train priority classifier

Repeat for priority.

---

## 5.5 Evaluate

Use the same metrics as Phase 4.

This is necessary for a fair comparison.

---

## 5.6 Record resource usage

Record:

* training time
* inference latency
* model size
* F1

Don't obsess over exact hardware-independent numbers.

Document your actual environment.

---

### Phase 5 checkpoint

You must have:

* [ ] Transformer category model
* [ ] Transformer priority model
* [ ] validation results
* [ ] test results
* [ ] latency measurements
* [ ] model comparison table

---

# Phase 6: Model Selection & Confidence System

## Goal

Choose the actual production model and implement confidence-based routing.

---

## 6.1 Compare models

Example:

| Model       | Category F1 | Priority F1 | Latency | Size |
| ----------- | ----------: | ----------: | ------: | ---: |
| TF-IDF + LR |             |             |         |      |
| Transformer |             |             |         |      |

Choose based on actual evidence.

---

## 6.2 Don't automatically choose Transformer

If:

```text
Transformer F1 = 0.84
Baseline F1 = 0.82
```

but Transformer is dramatically slower/heavier, the baseline may be preferable.

If the Transformer clearly improves results with acceptable cost, select it.

---

## 6.3 Confidence extraction

For the selected classifier, expose:

```text
predicted_label
confidence
```

For example:

```text
Payment
0.91
```

---

## 6.4 Determine threshold

Use validation data to investigate thresholds such as:

```text
0.60
0.65
0.70
0.75
0.80
0.85
```

Choose a reasonable threshold based on the trade-off between:

* correct automated processing
* escalation rate

Do not simply choose `0.75` because it sounds reasonable.

---

## 6.5 Implement routing

Conceptually:

```text
Prediction
    ↓
Confidence
    ↓
┌───────────────┐
│ >= threshold? │
└───────┬───────┘
    Yes │ No
        │
        ▼
    Continue      Human Review
```

Critical tickets should also be flagged for human review according to the locked specification.

---

### Phase 6 checkpoint

* [ ] Final classifier selected
* [ ] Selection justified
* [ ] Confidence exposed
* [ ] Threshold evaluated
* [ ] Human-routing logic implemented
* [ ] Routing evaluation completed

---

# Phase 7: Semantic Retrieval

## Goal

Implement historical-ticket similarity search.

---

## 7.1 Prepare retrieval corpus

Use historical tickets from the training/reference corpus.

Avoid using the test ticket's future information.

---

## 7.2 Generate embeddings

Use a small sentence embedding model.

Pipeline:

```text
Historical Ticket
      ↓
Embedding Model
      ↓
Vector
```

---

## 7.3 Build FAISS index

Store:

```text
vector
ticket_id
metadata
```

The metadata should allow you to retrieve:

* title
* description
* category
* priority
* resolution if available

---

## 7.4 Implement search

Input:

```text
new ticket
```

Output:

```text
Top K similar tickets
```

Start with:

```text
K = 3
```

You can evaluate K=3 and K=5 later.

---

## 7.5 Create retrieval evaluation set

If the dataset has no similarity labels:

Create a small manually reviewed evaluation set.

For each query:

```text
Query ticket
Relevant historical ticket IDs
```

Then calculate retrieval metrics.

---

### Phase 7 checkpoint

* [ ] Embedding model working
* [ ] FAISS index created
* [ ] Search function working
* [ ] Top-K results correct
* [ ] Metadata retrieval working
* [ ] Retrieval evaluation documented

---

# Phase 8: LLM Assistance

## Goal

Add controlled generative assistance.

This is **not** an agent.

---

## 8.1 Define structured output

The LLM should return something like:

```json
{
  "summary": "...",
  "suggested_response": "...",
  "recommended_action": "..."
}
```

Use structured output if the selected LLM interface supports it.

Otherwise validate the response before using it.

---

## 8.2 Build context

The prompt should contain:

```text
Original ticket
+
Predicted category
+
Predicted priority
+
Similar historical tickets
+
Relevant resolutions
```

---

## 8.3 Generate summary

Ask for a concise summary.

---

## 8.4 Generate response draft

The response should be:

* professional
* concise
* grounded in supplied context
* editable by a human

---

## 8.5 Generate recommended action

Keep this simple.

For example:

```text
Investigate payment gateway transaction status.
```

Not:

> "Perform a full autonomous root-cause investigation."

---

## 8.6 Add safeguards

The LLM should be explicitly instructed:

* do not invent ticket history
* do not claim an action was performed
* do not invent policies
* indicate uncertainty
* use retrieved information when available

---

### Phase 8 checkpoint

* [ ] LLM integration working
* [ ] structured response working
* [ ] summary generated
* [ ] response draft generated
* [ ] recommended action generated
* [ ] retrieved context included
* [ ] hallucination safeguards implemented
* [ ] several outputs manually inspected

---

# Phase 9: Integrated AI Pipeline

## Goal

Combine everything into one deterministic pipeline.

---

## 9.1 Create a single pipeline interface

Conceptually:

```python
result = process_ticket(
    title=...,
    description=...
)
```

It should return structured data.

---

## 9.2 Final processing flow

```text
Input
 ↓
Preprocess
 ↓
Category prediction
 ↓
Priority prediction
 ↓
Confidence calculation
 ↓
Human-routing decision
 ↓
Embedding
 ↓
FAISS retrieval
 ↓
LLM assistance
 ↓
Structured response
```

---

## 9.3 Define output schema

Example:

```json
{
  "ticket": {},
  "classification": {
    "category": "",
    "priority": "",
    "category_confidence": 0.0,
    "priority_confidence": 0.0
  },
  "routing": {
    "human_review_required": false,
    "reason": ""
  },
  "similar_tickets": [],
  "ai_assistance": {
    "summary": "",
    "suggested_response": "",
    "recommended_action": ""
  }
}
```

Keep this schema stable.

---

## 9.4 Test pipeline

Test at least:

1. normal ticket
2. ambiguous ticket
3. critical ticket
4. empty/invalid input
5. very long ticket

---

### Phase 9 checkpoint

The complete pipeline must run without the UI.

You should be able to execute:

```text
ticket
→ final structured JSON
```

successfully.

---

# Phase 10: FastAPI Backend

## Goal

Expose the pipeline as a real API.

---

## 10.1 Create endpoints

Minimum:

```text
GET  /health
POST /predict
```

Optional:

```text
GET /model-info
```

Don't build unnecessary endpoints.

---

## 10.2 Request schema

Example:

```json
{
  "title": "Payment failed",
  "description": "..."
}
```

---

## 10.3 Response schema

Return the structured pipeline result.

Use Pydantic models.

---

## 10.4 Error handling

Handle:

* empty title
* empty description
* malformed requests
* model loading failure
* LLM failure
* retrieval failure

The application should fail gracefully.

---

## 10.5 Test API

Use:

* Swagger UI
* curl
* Python requests

---

### Phase 10 checkpoint

* [ ] `/health` works
* [ ] `/predict` works
* [ ] request validation works
* [ ] response schema stable
* [ ] errors handled
* [ ] Swagger tested

---

# Phase 11: Streamlit Interface

## Goal

Create a simple demonstration UI.

Do not waste time designing a complex frontend.

---

## 11.1 Main page

Include:

```text
Project title

Ticket Title
[              ]

Ticket Description
[              ]

[Analyze Ticket]
```

---

## 11.2 Result section

Show:

### Classification

```text
Category
Priority
Confidence
```

### Routing

```text
AI-assisted
```

or:

```text
Human Review Required
```

### Similar Tickets

Display top 3.

### AI Assistance

Display:

* summary
* suggested response
* recommended action

---

## 11.3 Human-review controls

Buttons:

```text
Approve
Edit
Escalate
```

These can initially be UI-level actions.

You do **not** need a complete ticket-management backend.

---

### Phase 11 checkpoint

A recruiter should be able to open the UI and understand the project within **30 seconds**.

---

# Phase 12: Testing & Evaluation

## Goal

This is the phase that turns the project from a demo into an actual ML project.

---

# 12.1 Unit tests

Test:

* preprocessing
* classification
* confidence logic
* retrieval
* routing
* API validation

---

# 12.2 Integration tests

Test:

```text
API
 ↓
Pipeline
 ↓
Models
 ↓
Retrieval
 ↓
LLM
 ↓
Response
```

---

# 12.3 Classification evaluation

Produce the final table:

| Model       | Task     | Accuracy | Macro F1 | Weighted F1 | Latency |
| ----------- | -------- | -------: | -------: | ----------: | ------: |
| TF-IDF + LR | Category |          |          |             |         |
| Transformer | Category |          |          |             |         |
| TF-IDF + LR | Priority |          |          |             |         |
| Transformer | Priority |          |          |             |         |

---

# 12.4 Retrieval evaluation

Example:

|  K | Precision@K | Recall@K |
| -: | ----------: | -------: |
|  3 |             |          |
|  5 |             |          |

---

# 12.5 Routing evaluation

Report:

```text
Threshold
Automated coverage
Escalation rate
Accuracy among accepted predictions
```

---

# 12.6 LLM evaluation

Create a small manually reviewed dataset.

Example:

| Ticket | Relevance | Grounding | Completeness | Usefulness |
| ------ | --------: | --------: | -----------: | ---------: |
| 1      |         5 |         4 |            4 |          5 |
| 2      |         4 |         5 |            4 |          4 |

Report averages.

Do not manufacture evaluation results.

---

# 12.7 Failure analysis

Find examples where:

* category was wrong
* priority was wrong
* retrieval was poor
* LLM generated an unsuitable response
* confidence was misleading

Document several representative failures.

This is valuable in interviews.

---

### Phase 12 checkpoint

You must have:

* [ ] unit tests
* [ ] integration tests
* [ ] classification metrics
* [ ] retrieval metrics
* [ ] routing metrics
* [ ] LLM evaluation
* [ ] failure analysis

---

# Phase 13: Dockerization

## Goal

Make the project reproducibly runnable.

---

## 13.1 Create Dockerfile

Containerize the application.

---

## 13.2 Create requirements

Freeze the required dependencies.

Do not include every package installed in your environment.

Only production-required dependencies.

---

## 13.3 Environment variables

Keep secrets/configuration outside the image.

---

## 13.4 Build

Test:

```text
docker build
```

---

## 13.5 Run

Test:

```text
docker run
```

Then verify:

```text
API
UI
model loading
retrieval
LLM configuration
```

---

### Phase 13 checkpoint

A clean environment should be able to run the application through Docker.

---

# Phase 14: Final Documentation

## Goal

Turn the implementation into a portfolio-quality repository.

---

# 14.1 Final README

Structure:

```text
# AI Support Ticket Triage & Resolution Assistant

## Problem

## Solution

## Features

## Architecture

## Tech Stack

## Dataset

## ML Approach

## Retrieval

## LLM Pipeline

## Human-in-the-Loop

## Evaluation

## Installation

## Running Locally

## Docker

## API Usage

## Screenshots

## Limitations

## Future Improvements

## Project Structure

## License
```

---

# 14.2 Architecture diagram

Create one clean diagram showing:

```text
UI
 ↓
FastAPI
 ↓
ML
 ↓
Retrieval
 ↓
LLM
 ↓
Routing
```

Do not create ten architecture diagrams.

---

# 14.3 Evaluation documentation

Include actual numbers.

Never invent numbers.

---

# 14.4 Limitations

Explicitly mention:

* dataset limitations
* limited evaluation size
* simulated support environment
* LLM dependency
* absence of production traffic
* retrieval limitations

Being honest improves credibility.

---

# 14.5 Future improvements

Keep this short.

Possible future work:

* Jira/Zendesk integration
* monitoring
* drift detection
* multilingual/Bangla support
* better retrieval reranking
* local LLM deployment
* model quantization
* feedback-based retraining

These remain **future work**, not MVP requirements.

---

### Phase 14 checkpoint

* [ ] README complete
* [ ] architecture diagram
* [ ] installation instructions
* [ ] API documentation
* [ ] evaluation results
* [ ] screenshots
* [ ] limitations
* [ ] future work
* [ ] project structure documented

---

# Phase 15: Deployment & Demo

## Goal

Create the actual portfolio artifact.

Ostad requires a working demo/API and a 3–5 minute walkthrough. 

---

## 15.1 Deploy

Use a free hosting option that can run your chosen architecture.

If full deployment becomes difficult because of model size or free-tier limitations:

**Prioritize a working API/demo over forcing a complex cloud deployment.**

Do not spend several days fighting cloud infrastructure.

---

## 15.2 Prepare three demo tickets

### Demo A: Normal

Expected:

```text
High confidence
Similar tickets
Generated response
AI-assisted
```

### Demo B: Ambiguous

Expected:

```text
Low confidence
Human review required
```

### Demo C: Critical

Expected:

```text
Critical
Human review
```

These three cases demonstrate most of the system.

---

# 15.3 Record 3–5 minute video

Recommended structure:

### 0:00–0:30

Problem.

### 0:30–1:00

Architecture.

### 1:00–2:30

Live demonstration.

### 2:30–3:15

ML/evaluation results.

### 3:15–4:00

Engineering decisions and limitations.

Do not spend the entire video explaining code.

---

# Phase 16: Final Submission Audit

This is the final gate.

Do not submit until every item is checked.

---

## Functional

* [ ] Ticket submission works
* [ ] Category prediction works
* [ ] Priority prediction works
* [ ] Confidence displayed
* [ ] Human escalation works
* [ ] Similar tickets displayed
* [ ] Summary generated
* [ ] Response draft generated
* [ ] Recommended action generated

---

## ML

* [ ] Baseline implemented
* [ ] Transformer comparison completed
* [ ] Final model selected based on evidence
* [ ] Test set evaluated
* [ ] F1 reported
* [ ] Confusion matrix available

---

## Retrieval

* [ ] Embeddings generated
* [ ] FAISS index works
* [ ] Top-K retrieval works
* [ ] Retrieval evaluated

---

## LLM

* [ ] Structured output
* [ ] Context grounding
* [ ] Failure handling
* [ ] Manual evaluation
* [ ] No unsupported claims

---

## Engineering

* [ ] FastAPI works
* [ ] Streamlit works
* [ ] Docker works
* [ ] Environment variables handled
* [ ] Error handling implemented
* [ ] Tests pass

---

## Documentation

* [ ] README
* [ ] Architecture diagram
* [ ] Dataset documentation
* [ ] Evaluation results
* [ ] Limitations
* [ ] Future improvements
* [ ] Screenshots

---

## Submission

* [ ] GitHub repository clean
* [ ] No secrets committed
* [ ] No huge unnecessary files
* [ ] Demo works
* [ ] Video recorded
* [ ] Final repository tested from a clean environment

---

# Recommended Execution Order

If you're using AI coding tools, **do not ask an AI assistant to build the entire project in one prompt**.

Use this sequence:

```text
Phase 0
   ↓
Phase 1
   ↓
Phase 2
   ↓
Phase 3
   ↓
Phase 4
   ↓
Phase 5
   ↓
Phase 6
   ↓
Phase 7
   ↓
Phase 8
   ↓
Phase 9
   ↓
Phase 10
   ↓
Phase 11
   ↓
Phase 12
   ↓
Phase 13
   ↓
Phase 14
   ↓
Phase 15
   ↓
Phase 16
```

For each phase, give your coding assistant **only that phase's objective and tasks**.

After it finishes, inspect the result before proceeding.

---

# Critical Stop Conditions

If you encounter one of these, **do not immediately add complexity**.

### Dataset problem

First reconsider the dataset.

### Transformer performs poorly

Don't automatically fine-tune a larger model.

Analyze the errors.

### LLM API problem

Use a free/local alternative or temporarily mock the interface while continuing the rest of the system.

### Deployment problem

Simplify deployment.

Do not introduce Kubernetes.

### Retrieval problem

Improve the embedding/retrieval setup before adding an agent.

### UI problem

Keep Streamlit simple.

### Time shortage

Cut optional polish, **never cut the core pipeline or evaluation**.

---

# The Priority Hierarchy

If your deadline becomes extremely tight, work in this order:

```text
1. Dataset
2. Classification
3. Confidence routing
4. Retrieval
5. LLM response generation
6. Integrated pipeline
7. FastAPI
8. Streamlit
9. Evaluation
10. Docker
11. Documentation
12. Deployment polish
```

The first **8** create the actual product.

Evaluation is not optional for the final submission, but if time becomes constrained, reduce UI polish before reducing evaluation.

---

# Final Definition of Success

You should be able to clone the repository and demonstrate:

```text
                    USER
                      │
                      ▼
               Support Ticket
                      │
                      ▼
             ┌─────────────────┐
             │ ML Classification│
             └────────┬────────┘
                      │
             Category + Priority
                      │
                      ▼
                Confidence
                 /        \
                /          \
             High          Low
              │             │
              ▼             ▼
         Continue       Human Review
              │
              ▼
       Semantic Retrieval
              │
              ▼
       Similar Historical
             Tickets
              │
              ▼
          LLM Assistance
              │
       ┌──────┼──────┐
       ▼      ▼      ▼
    Summary Response Action
       │      │      │
       └──────┼──────┘
              ▼
         Final Result
```

And you should be able to defend **why each component exists**.

That is the real target.

**Do not optimize this project for the number of technologies used. Optimize it for one thing: a complete, working, measurable AI system that you can explain technically in an interview.**
