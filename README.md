# Conflict-Aware Explainable Memory Retrieval for Long-Term AI Agents

## Overview

This project aims to build a long-term conversational AI memory system that can remember user information across multiple conversations, retrieve relevant memories, identify conflicting information, and generate explainable responses.

Unlike basic memory systems, this project focuses on temporal awareness, evidence-based conflict resolution, and transparent retrieval decisions.

## Problem Statement

Long-term AI agents need to remember information across conversations. However, user information can change over time, and stored memories may contradict one another.

A reliable memory system must identify these conflicts, understand their context, and determine which information should be used without silently overwriting previous memories.

## Key Features

- Persistent conversational memory
- Structured memory extraction
- Hybrid memory retrieval
- Temporal conflict detection
- Evidence-aware conflict resolution
- Explainable retrieval decisions
- Context-aware response generation
- Evaluation of retrieval accuracy and reliability

## Proposed Technology Stack

- **Frontend:** React
- **Backend:** Python, FastAPI
- **Database:** PostgreSQL, pgvector
- **AI Orchestration:** LangGraph
- **Embeddings:** Sentence Transformers
- **Evaluation:** Python, Ragas

## Project Structure

- `frontend/` – User interface
- `backend/` – Backend and AI processing
- `research/` – Research datasets and experiments
- `tests/` – Automated tests
- `docs/` – Project documentation

## Development Status

Currently in the initial project setup and architecture documentation phase.

## Research Direction

The project explores Temporal and Evidence-Aware Conflict Resolution (TECR), a proposed approach for resolving conflicting memories using relevance, temporal validity, evidence reliability, contextual consistency, and explicit update information.

Its effectiveness will be investigated through systematic experiments and evaluation.
