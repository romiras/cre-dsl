# CRE Use Case Showcase

The Concatenative Reasoning Engine (CRE) is more than a theoretical exercise; it's a practical tool for solving complex, real-world problems that often cause LLMs to fail. By forcing logic into a verifiable, step-by-step process, CRE allows for the creation of robust and reliable systems.

This document showcases several of these use cases.

---

### 1. Data-Driven Policy: Role-Based Access Control (RBAC)

LLMs are often used to interpret and enforce business rules, but prose-based logic can be ambiguous. CRE makes these rules explicit and token-efficient.

**The Problem:** An LLM needs to decide if a user has permission to perform an action, without re-stating the complex logic every time.

**The CRE Solution:**
We define a single, high-level word, `AUTHORIZE`, that encapsulates the entire permission-checking process.

```cre
( -- The Logic -- )
( user required_perm -- bool )
: CHECK_PERM 
  ⇋ "admin" ≡       ( Check if user is admin )
  ⇋ "write" ≡ ∧     ( AND check if they want to write )
;

: AUTHORIZE CHECK_PERM ⚡ ;
```

**How It's Used:**
Instead of a long prompt like "Check if the user with 'admin' role has the 'write' permission...", the LLM simply executes:

`"admin" "write" AUTHORIZE ⚡`

This returns a clear `[true]` or `[false]`, and the `AUTHORIZE` word can be reused thousands of times without repeating the underlying logic, saving tokens and ensuring consistency.

---

### 2. Algorithmic State Machine: API Rate Limiter

Implementing stateful algorithms like a rate limiter can be tricky for LLMs, which struggle to track multiple changing variables. CRE's stack acts as a natural state machine.

**The Problem:** An LLM needs to track a user's request count and decide if they have exceeded a limit, all while managing the state correctly.

**The CRE Solution:**
We define a word, `EVAL_REQUEST`, that takes the current count and the limit, and returns whether the request is allowed, along with the new count.

```cre
( count limit -- is_allowed new_count )
: EVAL_REQUEST
  ↷ ↷ ≺        ( Check if current count < limit )
  ⇋ 1 + ⇋ ;    ( Increment count and swap results into correct order )
```

**How It's Used:**
The LLM can trace the state clearly through each request:

- `5 10 EVAL_REQUEST ⚡` -> `[true, 6]` (Allowed, count is now 6)
- `10 10 EVAL_REQUEST ⚡` -> `[false, 11]` (Denied, count is now 11)

The stack makes the state changes explicit and easy to follow, avoiding the confusion of tracking multiple variables in natural language.

---

### 3. Structural Transformation: A JSON-to-SQL Engine

LLMs are great at translation, but they can make subtle syntax errors. CRE can be used as a "translation layer" where small, verifiable words build up a complex output.

**The Problem:** Transform a JSON key into a valid SQL `SELECT` statement without making a syntax error.

**The CRE Solution:**
We define a "mapping" word that handles the string concatenation correctly every time.

```cre
: MAP_TO_SQL
  "SELECT " ⇋ " FROM table;" ++ ++ ;
```

**How It's Used:**
The LLM's only job is to provide the desired key. CRE handles the rest.

`"user_id" MAP_TO_SQL ⚡` -> `["SELECT user_id FROM table;"]`

This "factors" the complexity. The LLM's role is simplified to providing the "what," while the CRE word handles the "how," dramatically reducing the chance of error.

---

### 4. A Self-Correcting Multi-Step Planner

For complex tasks like planning a travel itinerary, LLMs often proceed with a faulty step and ruin the rest of the plan. CRE enables a "self-correcting" loop.

**The Problem:** An LLM needs to validate each step of a plan against a set of constraints (e.g., budget, time) and backtrack immediately if a step is invalid.

**The CRE Solution:**
We define a `VALIDATE_STEP` word that checks all constraints at once.

```cre
: BUDGET_CHECK 500 ≺ ; ( < 500 )
: TIME_CHECK 24 ≺ ;    ( < 24 )

: VALIDATE_STEP
  ⟲ BUDGET_CHECK ⚡    ( Check the budget )
  ⇋ TIME_CHECK ⚡    ( Check the time )
  ∧                  ( Combine results )
;
```

**How It's Used:**
The LLM "pipes" its proposed steps through the validator and watches the result.

1.  `[Step 1 Data] VALIDATE_STEP ⚡` -> `[true]` (Good, proceed.)
2.  `[Step 2 Data] VALIDATE_STEP ⚡` -> `[false]` (**Stop!** Backtrack and try a different Step 2.)

The immediate `false` on the stack is an unmistakable signal to the LLM that its last thought was wrong, enabling it to correct course instantly without needing a human to intervene.