# CRE Integration & Verification Architecture

This document specifies the architectural patterns for integrating the Concatenative Reasoning Engine (CRE) into a larger system to ensure logical grounding and verifiability.

---

### 1. The "Hidden Thought" Layer

This is the primary integration pattern. All logical deliberation by the LLM MUST occur in a non-visible "thought" block using the CRE DSL. The final, natural-language answer is derived *from* the final stack state of the CRE execution.

**Workflow:**

1.  **User Query:** A user submits a logic-heavy prompt.
2.  **System Instruction:** The system prepends an instruction to the LLM: "Reason through this problem using the CRE DSL in a <thought> block. Provide the final answer in natural language."
3.  **LLM Execution:** The LLM generates a response containing a `<thought>` block with the full CRE execution trace.
    ```xml
    <thought>
      : EVEN? 2 % 0 ≡ ;
      8 EVEN? ⚡ [true]
    </thought>
    <answer>
      The number 8 is even.
    </answer>
    ```
4.  **System Action:** The system parses the `<answer>` block to display to the user. The `<thought>` block is logged for verification and debugging.

**Benefit:** This forces the LLM to ground its reasoning in the deterministic, verifiable stack, preventing the "logical drift" common in prose-heavy reasoning.

---

### 2. The "Validation Locality" Loop

This pattern describes an automated, programmatic loop to verify the LLM's CRE output in real-time. It requires a lightweight interpreter for the CRE DSL.

**Interpreter Requirements:**

- The interpreter MUST implement all operators defined in the **CRE Standard Library**.
- It must maintain its own internal stack state.
- It must be able to parse and execute a sequence of CRE tokens.

**Verification Workflow:**

1.  **LLM Generates Step:** The LLM generates a segment of its reasoning chain, culminating in an explicit stack snapshot.
    - LLM Output: `10 20 ⇋ - [10]`

2.  **System Parses Tokens:** The system's CRE interpreter consumes the same tokens: `10`, `20`, `⇋` (SWAP), `-`.
    - Stack: `[10]` -> `[10, 20]` -> `[20, 10]` -> `[10]` (20 - 10).

3.  **State Comparison:**
    - LLM's asserted state: `[10]`
    - Interpreter's calculated state: `[10]`

4.  **Correction Trigger:** If states do not match.
    - Example Error: LLM writes `10 20 - [10]` (Implying 20-10, but stack op is 10-20).
    - Interpreter calculates: `[-10]`.
    - System Response: `State mismatch. Expected [-10], got [10]. Please re-evaluate the last operation.`

**Benefit:** This creates a tight feedback loop that catches hallucinations or logical errors the moment they occur, forcing the LLM to self-correct and maintain a valid reasoning path. This is more efficient than waiting for a complete, and potentially incorrect, response.