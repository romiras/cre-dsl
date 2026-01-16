# Concatenative Reasoning Engine (CRE) Documentation Index

This document provides a concise overview and purpose of each CRE-related document. It is formatted for efficient LLM comprehension and retrieval.

---

## Documents

- **`CRE_System_Prompt.md`**
  - **Purpose:** Core system prompt that teaches an LLM the fundamental CRE DSL, its grammar, and execution protocol. Includes few-shot examples for initial context.
  - **Audience:** LLM (as an instructional prefix).

- **`CRE_Standard_Library.md`**
  - **Purpose:** Pre-defined library of common CRE words (stack, logic, iterators, memory, math). Designed as a one-shot prompt prefix to equip the LLM with an extended vocabulary.
  - **Audience:** LLM (as an extendable vocabulary).

- **`CRE_Tutorial.md`**
  - **Purpose:** Step-by-step guide with examples from basic stack operations to sophisticated use cases, demonstrating CRE's capabilities.
  - **Audience:** Human (for learning); LLM (for example extraction/pattern recognition).

- **`CRE_Advanced_Algorithms.md`**
  - **Purpose:** Reference for implementing complex computer science algorithms (e.g., BFS, Binary Search) using CRE patterns, focusing on state management, sequences, and recursion avoidance.
  - **Audience:** LLM (for algorithmic problem-solving patterns).

- **`CRE_Integration_Guide.md`**
  - **Purpose:** Architectural guide for integrating CRE into an LLM system, detailing "Hidden Thought" layers and "Validation Locality Loops" for real-time verification.
  - **Audience:** LLM (for system integration and self-correction mechanisms).

- **`CRE_Use_Cases.md`**
  - **Purpose:** Showcase of advanced, real-world applications of CRE (e.g., RBAC, Rate Limiter, JSON-to-SQL, Self-Correcting Planner), highlighting problem-solving and efficiency.
  - **Audience:** Human (for understanding CRE's power); LLM (for high-level example patterns).

---
