# Conflict-Aware Explainable Memory Retrieval for Long-Term AI Agents

## Project Overview

Explainable Memory Intelligence is an AI-powered memory retrieval project designed to explore how intelligent systems can retain, organise, retrieve, and interpret information over time.

The project focuses on making AI memory systems more reliable by considering context, temporal changes, conflicting information, and the relevance of stored memories.

Unlike basic retrieval systems that primarily depend on similarity matching, this project aims to explore context-aware retrieval and explainable conflict resolution to improve the quality of AI-generated responses.

## Problem Statement

AI systems that interact with users over multiple sessions need an effective way to retain and retrieve relevant information.

However, traditional memory retrieval approaches can face challenges such as:

- Retrieving outdated or irrelevant information.
- Handling contradictory information from different conversations.
- Understanding changes in user preferences over time.
- Distinguishing between temporary context and long-term information.
- Explaining why particular information was retrieved or ignored.

This project explores approaches to address these challenges.

## Project Objectives

1. Explore persistent memory storage for conversational AI systems.
2. Implement semantic and hybrid memory retrieval approaches.
3. Investigate temporal changes and contradictory information.
4. Develop context-aware conflict detection and resolution methods.
5. Provide explanations for memory retrieval and resolution decisions.
6. Evaluate retrieval quality, conflict handling, and system performance.

## Proposed System Architecture

The proposed architecture consists of the following major components:

1. **User Interface:** Enables users to interact with the conversational memory system.
2. **Backend API:** Handles requests, application logic, and communication between components.
3. **Memory Extraction:** Identifies and structures relevant information from conversations.
4. **Memory Storage:** Maintains structured memories and their historical information.
5. **Retrieval Engine:** Retrieves relevant memories using semantic and keyword-based approaches.
6. **Conflict Resolution:** Examines contradictions, temporal validity, evidence, and contextual consistency.
7. **Explanation Layer:** Provides reasons behind memory selection and resolution decisions.
8. **AI Response Generation:** Produces responses grounded in the retrieved information.


## Proposed System Architecture

The proposed system follows a modular, multi-layer architecture designed to support persistent conversational memory, intelligent retrieval, temporal reasoning, conflict resolution, and explainable AI responses.

The architecture separates memory ingestion, persistent storage, hybrid retrieval, conflict detection, conflict resolution, and response generation into independent components. This modular design supports scalability, maintainability, and independent evaluation of individual system components.

### 1. High-Level System Architecture

```mermaid
flowchart TD
    A["User Interaction Layer<br/>React Chat Interface and Memory Dashboard"]
    B["Application Layer<br/>FastAPI Backend and Session Management"]

    C["Memory Ingestion Pipeline"]
    D["Persistent Memory Storage"]
    E["Hybrid Memory Retrieval Engine"]
    F["Conflict Detection Engine"]
    G["Temporal and Evidence-Aware Conflict Resolution (TECR)"]
    H["Explainability Layer"]
    I["AI Response Generation"]
    J["Final Response<br/>Answer, Evidence and Decision Explanation"]

    A --> B
    B --> C
    C --> D
    B --> E
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
    J --> A
```

### 2. Detailed Technical Architecture Diagram

The detailed architecture illustrates the internal processing pipeline, the interaction between system modules, persistent storage, and the evaluation infrastructure.

```mermaid
flowchart TB

    USER["User / Client"]
    UI["React Frontend<br/>Chat Interface and Memory Dashboard"]

    API["FastAPI Application Layer<br/>Request Validation · Session Context · API Routing"]

    USER --> UI
    UI --> API

    subgraph INGEST["1. MEMORY INGESTION PIPELINE"]
        MSG["Conversation Messages"]
        PRE["Message Preprocessing"]
        EXT["LLM-Based Memory Extraction"]
        CLASS["Memory Classification<br/>Semantic · Episodic · Procedural"]
        META["Metadata and Temporal Extraction<br/>Source · Timestamp · Validity · Confidence"]
        EMB["Embedding Generation"]

        MSG --> PRE --> EXT --> CLASS --> META --> EMB
    end

    API --> MSG

    subgraph STORE["2. PERSISTENT MEMORY STORAGE"]
        DB[("PostgreSQL Database")]
        VEC[("pgvector Embeddings")]
        FTS["Full-Text Search Index"]
        REL["Memory Relationships<br/>Supersedes · Contradicts · Supports"]

        DB --- REL
        DB --- VEC
        DB --- FTS
    end

    EMB --> DB

    subgraph RETRIEVAL["3. HYBRID MEMORY RETRIEVAL"]
        QUERY["Incoming User Query"]
        QPROC["Query Understanding and Embedding"]
        SEM["Semantic Vector Search"]
        KEY["Keyword / Full-Text Search"]
        FUSION["Hybrid Candidate Fusion"]
        RERANK["Relevance Reranking"]
        TOPK["Ranked Memory Candidates"]

        QUERY --> QPROC
        QPROC --> SEM
        QPROC --> KEY
        SEM --> FUSION
        KEY --> FUSION
        FUSION --> RERANK --> TOPK
    end

    API --> QUERY
    VEC --> SEM
    FTS --> KEY
    DB --> TOPK

    subgraph CONFLICT["4. CONFLICT DETECTION AND RESOLUTION ENGINE"]
        DETECT["Conflict Detection"]
        DIRECT["Direct Contradiction"]
        TEMP["Temporal Change"]
        CONTEXT["Contextual Conflict"]
        DUP["Duplicate Detection"]

        TECR["Temporal and Evidence-Aware<br/>Conflict Resolution (TECR)"]

        RELSCORE["Relevance Assessment"]
        TIMESCORE["Temporal Validity Assessment"]
        EVIDENCE["Evidence and Source Reliability"]
        CONTEXTSCORE["Contextual Consistency"]
        UPDATE["Explicit Update / Supersession Evidence"]

        DECISION["Decision and Confidence Assessment"]

        DIRECT --> DETECT
        TEMP --> DETECT
        CONTEXT --> DETECT
        DUP --> DETECT

        DETECT --> TECR
        TECR --> RELSCORE
        TECR --> TIMESCORE
        TECR --> EVIDENCE
        TECR --> CONTEXTSCORE
        TECR --> UPDATE

        RELSCORE --> DECISION
        TIMESCORE --> DECISION
        EVIDENCE --> DECISION
        CONTEXTSCORE --> DECISION
        UPDATE --> DECISION
    end

    TOPK --> DETECT
    REL --> DETECT

    DECISION --> RESOLVE["Resolution Outcome<br/>Select · Preserve Alternatives · Clarify · Abstain"]

    subgraph GENERATION["5. EXPLAINABILITY AND RESPONSE GENERATION"]
        EVID["Evidence Assembly"]
        EXPLAIN["Decision Explanation Generator"]
        LLM["LLM Response Generation"]
        VALID["Grounding and Consistency Validation"]
        OUTPUT["Final Response with Supporting Memories"]

        RESOLVE --> EVID
        EVID --> EXPLAIN
        EVID --> LLM
        EXPLAIN --> OUTPUT
        LLM --> VALID --> OUTPUT
    end

    OUTPUT --> UI

    subgraph OBS["6. EVALUATION AND OBSERVABILITY"]
        LOG["Retrieval and Resolution Logs"]
        METRIC["Evaluation Metrics"]
        MONITOR["Latency · Token Cost · Errors"]
    end

    TOPK --> LOG
    DECISION --> LOG
    OUTPUT --> LOG
    LOG --> METRIC
    API --> MONITOR
    LOG --> DB
```
## Proposed Visual System Architecture

![Conflict-Aware Memory Project Architecture](./assets/system-architecture.png)

### 3. Architecture Layer Descriptions

| Layer | Components | Responsibility |
|---|---|---|
| User Interaction | React, Chat Interface | User interaction, conversation management, and memory visualisation |
| Application Layer | FastAPI | API routing, request validation, and session management |
| Memory Ingestion | LLM, Python, Embeddings | Extracts, classifies, and structures information from conversations |
| Memory Storage | PostgreSQL, pgvector | Stores messages, memories, embeddings, timestamps, and relationships |
| Hybrid Retrieval | Vector Search, Full-Text Search | Retrieves relevant memories using semantic and keyword-based matching |
| Conflict Detection | Rule-Based and Semantic Analysis | Identifies contradictory, outdated, contextual, and duplicate memories |
| Conflict Resolution | Proposed TECR Method | Evaluates evidence, temporal validity, relevance, context, and explicit updates |
| Explainability | Evidence Tracking and Decision Logs | Explains why memories were selected, rejected, or considered uncertain |
| Response Generation | LLM | Generates responses grounded in selected memories |
| Evaluation | Python, Pytest, Custom Metrics | Measures retrieval quality, conflict resolution performance, and system efficiency |

### 4. Core Processing Workflow

1. **Conversation Input:** The user interacts with the AI through the frontend.
2. **Memory Extraction:** The ingestion pipeline extracts meaningful information from conversations.
3. **Memory Classification:** Extracted information is classified into semantic, episodic, and procedural memories.
4. **Memory Storage:** Structured memories, timestamps, source references, and embeddings are persisted.
5. **Hybrid Retrieval:** Relevant memories are retrieved using semantic vector search and keyword search.
6. **Conflict Detection:** Retrieved candidates are analysed for contradictions, temporal changes, contextual conflicts, and duplicates.
7. **Conflict Resolution:** The proposed TECR method evaluates the available evidence and determines an appropriate resolution.
8. **Explainability:** The system records and presents the reasoning behind its memory decisions.
9. **Response Generation:** The language model generates a context-aware response using the selected evidence.
10. **Evaluation and Logging:** Retrieval decisions, resolution outcomes, and system performance are recorded for evaluation.

**Architecture Status:** Proposed design. Individual components will be implemented, integrated, and evaluated incrementally.
## Proposed Technology Stack

| Component | Technology |
|---|---|
| Frontend | React |
| Backend | Python, FastAPI |
| AI Orchestration | LangGraph |
| Language Models | Gemini / Groq |
| Embeddings | Sentence Transformers |
| Database | PostgreSQL, pgvector |
| Retrieval | Semantic Search, Keyword Search |
| Testing | Pytest |
| Version Control | Git and GitHub |

## Setup Instructions

### Prerequisites

- Python 3.13 or compatible version
- Node.js and npm
- Git
- Visual Studio Code

### Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
cd YOUR_REPOSITORY_NAME
```

### Backend Environment Setup

```bash
python -m venv .venv
```

Activate the environment on Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Install the dependencies once the backend dependency file is available:

```bash
pip install -r backend/requirements.txt
```

### Frontend Setup

Once the frontend application is available:

```bash
cd frontend
npm install
npm run dev
```

*Note: These are planned setup instructions. The application dependencies and runnable components are still under development.*

## Usage

The intended workflow is:

1. A user interacts with the AI system.
2. Relevant information is extracted and stored as memories.
3. The retrieval engine searches for relevant stored information.
4. Potential conflicts and temporal changes are examined.
5. The system explains its retrieval and resolution decisions.
6. The AI generates a response using the selected information.

## Expected Outcomes

- Improved retrieval of relevant conversational memories.
- Better identification of contradictory and outdated information.
- Context-aware handling of changes over time.
- More transparent and explainable memory decisions.
- Evaluation of retrieval accuracy, conflict resolution, and response reliability.

## Current Project Status

**Status: Initial Development**

The project repository and initial documentation have been established. Development environment configuration and implementation of the proposed architecture are planned as incremental milestones.

## Future Scope

- Advanced hybrid retrieval and reranking.
- Temporal and evidence-aware conflict resolution.
- Explainable retrieval logs and visualisations.
- Comprehensive evaluation using benchmark scenarios.
- Deployment of the completed application.

## Author

B.E. Computer Science and Engineering Student

**Project:** Explainable Memory Intelligence