# Capstone Project Reference Document

## AI Support Ticket Triage & Resolution Assistant

### 1. Project Overview

**Project Type:** Applied AI / NLP / ML Engineering
**Difficulty:** Medium
**Primary Goal:** Build a practical AI-assisted support operations system that automatically analyzes incoming support tickets, assists with triage, retrieves relevant historical cases, and drafts a response for human review.

The project is based on the Ostad capstone guide's **Support-Ticket Triage & Auto-Draft Bot**, which is categorized as a Medium-difficulty project and explicitly covers NLP, classification, LLM integration, confidence-based routing, human-in-the-loop handling, FastAPI, and Docker. 

The project will be implemented as a **complete but intentionally constrained system**, prioritizing completion, demonstrability, zero-cost tooling, and portfolio value over unnecessary architectural complexity.

---

# 2. Problem Statement

Customer-support teams receive large volumes of unstructured tickets.

A support agent may need to manually:

1. Read the ticket.
2. Determine its category.
3. Determine its urgency.
4. Search previous tickets for similar problems.
5. Understand the previous resolution.
6. Write an appropriate response.
7. Decide whether the ticket can be handled automatically or requires escalation.

This repetitive workflow consumes time and can produce inconsistent triage decisions.

The proposed system provides AI-assisted support for these tasks while keeping a **human-in-the-loop** for uncertain cases.

---

# 3. Proposed Solution

The system accepts a support ticket containing a title and description.

It processes the ticket through several controlled stages:

```text
                  Support Ticket
                        │
                        ▼
               Text Preprocessing
                        │
                        ▼
              Ticket Classification
                ┌───────┴───────┐
                ▼               ▼
             Category         Priority
                │               │
                └───────┬───────┘
                        ▼
                 Confidence Check
                        │
             ┌──────────┴──────────┐
             ▼                     ▼
        High Confidence        Low Confidence
             │                     │
             │                Human Review
             ▼
       Semantic Retrieval
             │
             ▼
    Similar Historical Tickets
             │
             ▼
        LLM Assistance
        ┌────┴─────┐
        ▼          ▼
     Summary    Response Draft
        │          │
        └────┬─────┘
             ▼
        Final Result
```

The system is **not intended to replace support agents**.

Its purpose is to reduce repetitive work and provide structured assistance.

---

# 4. Project Objectives

The project has six primary objectives.

### Objective 1: Automated Ticket Classification

Predict the ticket's:

* **Category**
* **Priority**

### Objective 2: Confidence-Aware Processing

Use model confidence to determine whether the system should:

* continue automated processing, or
* request human review.

### Objective 3: Historical Ticket Retrieval

Find semantically similar historical tickets using embeddings and vector similarity search.

### Objective 4: AI-Assisted Response Generation

Use an LLM to generate:

* concise ticket summary
* suggested response
* recommended next action

### Objective 5: Human-in-the-Loop Safety

Low-confidence or high-risk tickets should be explicitly flagged for human review.

### Objective 6: Deployable Application

Provide the system through:

* API
* simple web interface
* Dockerized application

The Ostad guide specifically expects a working demo/API rather than only a notebook, together with a clean GitHub repository and demonstration video. 

---

# 5. Functional Scope

## 5.1 Ticket Input

The user provides:

```text
Title
Description
```

Example:

```text
Title:
Payment failed but money was deducted

Description:
I tried to make a payment twice. The payment failed,
but the amount was deducted from my account.
```

---

## 5.2 Ticket Classification

The system predicts:

### Category

The initial categories should remain small and manageable.

Recommended:

```text
Account
Billing
Payment
Technical
Delivery
Authentication
Other
```

The exact categories should ultimately be determined by the selected dataset.

### Priority

```text
Low
Medium
High
Critical
```

Do not increase the number of classes unless the dataset genuinely requires it.

---

# 6. Machine Learning Strategy

The project will use **two levels of modeling**.

## Model A: Classical ML Baseline

```text
Ticket Text
    ↓
TF-IDF
    ↓
Logistic Regression
    ↓
Prediction
```

This establishes a lightweight baseline.

---

## Model B: Transformer Model

A small pretrained Transformer will be evaluated against the classical baseline.

Conceptually:

```text
Ticket Text
    ↓
Tokenizer
    ↓
Transformer
    ↓
Classification Head
    ↓
Prediction
```

The final model should not be selected simply because it is more sophisticated.

The selection should consider:

* F1 score
* precision
* recall
* inference latency
* model complexity

This allows the project to demonstrate **engineering trade-offs**, rather than simply model usage.

---

# 7. Semantic Retrieval

Historical tickets will be converted into vector representations.

```text
Historical Tickets
       ↓
Sentence Embedding Model
       ↓
Embedding Vectors
       ↓
FAISS Index
```

When a new ticket arrives:

```text
New Ticket
    ↓
Embedding
    ↓
FAISS Search
    ↓
Top-K Similar Tickets
```

The returned records should include information such as:

```text
Ticket ID
Title
Category
Priority
Similarity Score
Resolution
```

The retrieval system should be used as **supporting context**, not as an autonomous decision maker.

---

# 8. LLM Component

The LLM is deliberately restricted to tasks where generative models provide clear value.

### It may generate:

1. Ticket summary
2. Suggested response
3. Recommended next action

The LLM should receive structured context such as:

```text
Original ticket
Predicted category
Predicted priority
Similar historical tickets
Relevant resolutions
```

The system should not allow the LLM to independently invent historical information.

---

# 9. Confidence-Based Human Routing

This is a core design feature.

Example:

```text
Prediction confidence = 0.91
        ↓
Continue processing
```

Whereas:

```text
Prediction confidence = 0.48
        ↓
Human review required
```

A configurable threshold should be used.

For example:

```text
confidence >= 0.75
    → normal AI-assisted processing

confidence < 0.75
    → human review
```

The threshold is a system parameter, not a universal truth. It should be selected using validation data.

Additionally, **Critical** tickets should be eligible for human review regardless of confidence.

---

# 10. Human-in-the-Loop Design

The final UI should make the AI recommendation transparent.

Example:

```text
Ticket #1042

Category:
Payment

Priority:
High

Confidence:
91%

Similar Tickets:
#812   0.89
#643   0.84
#991   0.81

AI Summary:
...

Suggested Response:
...

Recommended Action:
Investigate payment gateway transaction status.

Status:
AI-assisted

[Approve] [Edit] [Escalate]
```

For an uncertain ticket:

```text
⚠ Human Review Required

Reason:
Classification confidence below threshold.
```

This is more realistic than presenting every LLM output as automatically correct.

---

# 11. System Architecture

The implementation should use a simple architecture.

```text
┌─────────────────────────────┐
│       Streamlit UI          │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│          FastAPI            │
│        Application API      │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│     Ticket Processing       │
│          Pipeline           │
└───────┬─────────┬───────────┘
        │         │
        ▼         ▼
┌────────────┐ ┌─────────────┐
│ Classifier │ │  Retriever  │
│            │ │             │
│ Category   │ │ Embeddings  │
│ Priority   │ │ FAISS       │
└─────┬──────┘ └──────┬──────┘
      │               │
      └───────┬───────┘
              ▼
       ┌──────────────┐
       │ LLM Service  │
       │              │
       │ Summary      │
       │ Draft        │
       │ Next Action  │
       └──────┬───────┘
              │
              ▼
       ┌──────────────┐
       │ Confidence & │
       │ Human Review │
       └──────────────┘
```

---

# 12. Technology Stack

The stack should remain intentionally small.

| Component        | Technology                         |
| ---------------- | ---------------------------------- |
| Programming      | Python                             |
| Data processing  | Pandas                             |
| Classical ML     | scikit-learn                       |
| Transformer      | Hugging Face Transformers          |
| Embeddings       | Sentence Transformers              |
| Vector search    | FAISS                              |
| LLM              | Free/local or available API option |
| Backend          | FastAPI                            |
| Frontend         | Streamlit                          |
| Storage          | SQLite                             |
| Containerization | Docker                             |
| Version control  | Git/GitHub                         |

### Zero-cost principle

The project must not depend on paid APIs.

The architecture should allow the LLM component to use a **free/local model or free-tier service where available**.

The core ML and retrieval components must work without a paid API.

---

# 13. Data Strategy

The dataset is a critical dependency.

The target dataset should contain, as far as possible:

```text
ticket_id
title
description
category
priority
resolution
```

Not every dataset will contain all fields.

If `resolution` is unavailable, the project should still work, but the historical-ticket component will be slightly less informative.

### Target size

Approximately:

**2,000–10,000 tickets**

is sufficient for this project.

The objective is not to maximize dataset size.

The objective is to obtain a sufficiently clean dataset that supports:

* classification
* retrieval
* evaluation

---

# 14. Data Processing

The preprocessing pipeline should include:

```text
Raw Dataset
    ↓
Remove duplicates
    ↓
Handle missing values
    ↓
Normalize text
    ↓
Validate labels
    ↓
Train/Validation/Test Split
    ↓
Processed Dataset
```

Data leakage must be avoided.

In particular, information that would not be available when a ticket arrives must not be used as an input feature.

---

# 15. Evaluation Strategy

Evaluation is divided into four areas.

## 15.1 Classification

Metrics:

* Accuracy
* Precision
* Recall
* Macro F1
* Weighted F1
* Confusion Matrix

Macro F1 should receive particular attention if the classes are imbalanced.

---

## 15.2 Retrieval

Evaluate:

* Precision@K
* Recall@K

For example:

```text
K = 3
K = 5
```

A manually verified evaluation subset can be used if the dataset does not provide explicit similarity labels.

---

## 15.3 Confidence Routing

Evaluate:

* overall model coverage
* escalation rate
* accuracy at different confidence thresholds

The goal is to demonstrate the trade-off:

```text
Higher threshold
      ↓
More human escalation
      ↓
Higher reliability
```

---

## 15.4 LLM Output

Use a small manually evaluated test set.

Score:

* relevance
* factual consistency
* completeness
* usefulness

using a simple 1–5 scale.

This is sufficient for a capstone.

---

# 16. What Is Explicitly Out of Scope

To protect the deadline, the following are **not part of the project**.

### ❌ Multi-agent architecture

### ❌ LangGraph requirement

### ❌ CrewAI

### ❌ Autonomous agents

### ❌ Kubernetes

### ❌ Kafka

### ❌ Redis

### ❌ vLLM

### ❌ TensorRT

### ❌ Distributed training

### ❌ Real-time streaming

### ❌ Production observability platform

### ❌ Fine-tuning large LLMs

### ❌ Mobile application

### ❌ WhatsApp/Telegram integration

### ❌ Real Jira/Zendesk integration

### ❌ Complex microservice architecture

These can appear in a **Future Improvements** section, but they must not enter the MVP.

---

# 17. Minimum Viable Product

The project is considered complete when the following work:

### Input

User submits a support ticket.

### Output

The system produces:

```text
Category
Priority
Confidence
Similar Tickets
Summary
Suggested Response
Recommended Action
Human Review Status
```

### Technical requirements

```text
✓ Trained ML classifier
✓ Transformer comparison
✓ Embedding generation
✓ FAISS retrieval
✓ LLM generation
✓ Confidence routing
✓ FastAPI API
✓ Streamlit interface
✓ Docker configuration
✓ Evaluation
✓ GitHub repository
```

---

# 18. Final User Workflow

The final demonstration should follow this sequence:

```text
1. Open application
        ↓
2. Enter support ticket
        ↓
3. Submit
        ↓
4. Classification
        ↓
5. Confidence evaluation
        ↓
6. Similar-ticket retrieval
        ↓
7. AI summary
        ↓
8. Suggested response
        ↓
9. Recommended action
        ↓
10. Human-review decision
```

A second example should intentionally demonstrate:

```text
Low confidence
       ↓
Human Review Required
```

This makes the safety mechanism visible during the presentation.

---

# 19. Portfolio Positioning

The project should **not** be presented as:

> "A customer support chatbot."

Instead:

> **An AI-assisted support operations system for automated ticket triage, semantic incident retrieval, response drafting, and confidence-based human escalation.**

The distinction is important.

The system is an **operational AI workflow**, not a conversational product.

---

# 20. Expected Skills Demonstrated

The finished project should demonstrate practical understanding of:

### Machine Learning

* supervised classification
* train/validation/test methodology
* model evaluation
* class imbalance
* confidence thresholds

### NLP

* text preprocessing
* TF-IDF
* tokenization
* Transformer-based classification
* semantic embeddings

### Generative AI

* structured prompting
* contextual generation
* grounding LLM output with retrieved information
* controlled generation

### Retrieval

* embeddings
* vector similarity
* FAISS
* top-K retrieval

### AI Engineering

* pipeline orchestration
* model routing
* human-in-the-loop design
* API integration
* failure handling

### Software Engineering

* modular Python
* REST API
* Docker
* Git/GitHub
* configuration management

---

# 21. Definition of Done

The project is **done** when:

* [ ] A user can submit a ticket through the UI.
* [ ] The system predicts category and priority.
* [ ] The system reports prediction confidence.
* [ ] Low-confidence tickets can be escalated.
* [ ] Historical tickets can be retrieved semantically.
* [ ] An LLM generates a grounded response draft.
* [ ] The system produces a structured result.
* [ ] FastAPI exposes the processing pipeline.
* [ ] Streamlit provides a working interface.
* [ ] The application can run through Docker.
* [ ] Classification results are evaluated.
* [ ] Retrieval results are evaluated.
* [ ] LLM outputs have a documented evaluation method.
* [ ] README explains setup, architecture, dataset, evaluation and usage.
* [ ] A short demo can be recorded.

---

# 22. Final Scope Lock

### Project

**AI Support Ticket Triage & Resolution Assistant**

### Core pipeline

```text
Ticket
 ↓
Classification
 ↓
Confidence
 ↓
Semantic Retrieval
 ↓
LLM Assistance
 ↓
Human Review
 ↓
Final Recommendation
```

### Core technologies

```text
Python
scikit-learn
Transformers
Sentence Transformers
FAISS
FastAPI
Streamlit
SQLite
Docker
```

### Complexity

**Medium**

### Primary optimization target

**Finishability + portfolio value**

### Cost target

**৳0**

### Development strategy

The project will be implemented **incrementally with AI coding assistants**, but every generated component must be tested and verified before moving to the next phase.

### Hard constraint

> **No new feature should be added unless it is necessary for the Definition of Done or directly improves the project's evaluation/portfolio value without threatening completion.**

That is the constraint I recommend maintaining throughout implementation.

---

This document should now serve as the **canonical project reference**.