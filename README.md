# CRE: The Concatenative Reasoning Engine

> [!CAUTION]
> **Project Status: Early Alpha**
> This project is currently in an experimental phase. The **CRE DSL is not yet established** and is subject to frequent breaking changes as we refine the syntax for optimal LLM performance and tokenizer compatibility.

---

This repository contains an experiment in designing a domain-specific language (DSL) for Large Language Models (LLMs), based on the principles of Forth and concatenative programming. We call it the **Concatenative Reasoning Engine (CRE)**.

## The Problem: Why Do LLMs Struggle with Logic?

LLMs are powerful, but their reasoning can be fragile. When asked to solve complex problems using traditional programming languages like Python or JavaScript, they often make subtle errors that are hard to detect. This fragility stems from how these languages are structured:

1.  **Deep Nesting & Syntax Noise:** The nested functions, brackets, and indentation rules of many languages create "attentional overhead." An LLM can get lost trying to track which scope it's in, leading to "logical hallucinations" where code looks correct but is functionally wrong.
2.  **Lack of Verifiable Thoughts:** An LLM's "thought process" is a black box. If it generates a 50-line code block with a single flawed calculation, the entire output is compromised, and pinpointing the error is difficult.
3.  **Token Inefficiency:** Syntactic sugar, boilerplate, and precedence rules (like parentheses) consume valuable tokens in the context window, limiting the complexity of the logic an LLM can handle in a single prompt.

## Our Hypothesis: The CRE Approach

We propose that a stack-based, concatenative language provides a more natural and robust framework for an LLM's reasoning process. Instead of thinking in nested trees, the LLM thinks in a linear sequence of operations.

CRE is designed to address the problems above:

-   **Linear Reasoning Flow:** By using a simple, postfix notation (e.g., `2 3 +` instead of `2 + 3`), we eliminate complex syntax trees and reduce the cognitive load on the model. The logic flows in a straight line.
-   **Verifiable State:** CRE forces the LLM to externalize its "hidden state" onto an explicit stack. By outputting the stack's contents `[...]` after each critical step, its reasoning becomes transparent and can be programmatically verified or self-corrected in real-time.
-   **Token Density:** The syntax is minimal and highly regular. Common operations are mapped to single Unicode characters (`⟲` for DUP, `⇋` for SWAP, `≡` for EQUAL), allowing for more complex logic to be packed into a smaller token footprint.
-   **Extensibility:** The LLM can define new "words" to create "reasoning shorthands," compressing complex, multi-step operations into single, reusable tokens.

## CRE in Action: A Glimpse (v1.3 Syntax)

Here are a few examples to illustrate the power of CRE.

### 1. Defining New Concepts

An LLM can teach itself new words. Here, it defines `EVEN?` and then uses it.

```cre
: EVEN? 2 % 0 ≡ ;  ( Defines a new word "EVEN?" )
8 EVEN? ⚡          ( Executes the word on the number 8 )
```
**Stack Trace:** `[8]` -> `[8, 2]` -> `[0]` -> `[0, 0]` -> `[true]`

### 2. Clear, Nesting-Free Conditionals

CRE handles branching without nested `if/else` statements. This checks if a number is valid and returns a "Success" or "Error" message.

```cre
is_valid ✓[ "Success" ] ✗[ "Error" ] ⑂ ⚡
```
The logic is linear and easy to follow: the boolean `is_valid` simply picks which quotation (`✓` for true, `✗` for false) to execute (`⑂`).

### 3. A Self-Correcting Planner

CRE's real power shines in complex logic. Here, we define a word to validate a step in a plan against budget and time constraints.

```cre
: BUDGET_CHECK 500 ≺ ;
: TIME_CHECK 24 ≺ ;
: VALIDATE_STEP ⟲ BUDGET_CHECK ⚡ ⇋ TIME_CHECK ⚡ ∧ ;
```
When the LLM uses this, it gets immediate, verifiable feedback:

-   `[Step 1 Data] VALIDATE_STEP ⚡` -> `[true]` (The step is valid, proceed.)
-   `[Step 2 Data] VALIDATE_STEP ⚡` -> `[false]` (The step is invalid. **Stop and backtrack.**)

The LLM sees the `false` on the stack and immediately knows its last action was wrong, allowing it to self-correct without generating a long, flawed plan.

---

## Repository Contents

This repository contains a series of documents that build out the CRE concept:

-   `TOC.md`: The Table of Contents for all documents.
-   `docs/CRE_System_Prompt.md`: The core system prompt to teach an LLM to use CRE.
-   `docs/CRE_Standard_Library.md`: A "standard library" of pre-defined words.
-   `docs/CRE_Tutorial.md`: A guide to learning CRE by example.
-   `docs/CRE_Advanced_Algorithms.md`: Patterns for implementing classic algorithms in CRE.
-   `docs/CRE_Integration_Guide.md`: Architectural advice for integrating CRE into real-world systems.
-   `docs/CRE_Use_Cases.md`: A showcase of practical applications for CRE.