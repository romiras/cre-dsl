# CRE by Example: A Tutorial

Welcome to the Concatenative Reasoning Engine (CRE). CRE is a stack-based DSL designed to make an LLM's reasoning process explicit, verifiable, and efficient. This tutorial will walk you through its core concepts with practical examples.

---

### 1. Basic Stack Operations

Everything in CRE happens on a stack. You push values onto it, and operators manipulate those values.

**Example:** Calculate the area of a circle with radius 5. (Area = π * r²)

```cre
5 ⟲ * 3.14 *
```

**Trace:**

1.  `5` -> Stack: `[5]`
2.  `⟲` (DUP) -> Stack: `[5, 5]`
3.  `*` -> Stack: `[25]`
4.  `3.14` -> Stack: `[25, 3.14]`
5.  `*` -> Stack: `[78.5]`

The final stack `[78.5]` holds the result.

---

### 2. Defining New Words (Extensibility)

You can define your own reusable commands, called "words," to encapsulate logic.

**Example:** Define a word `EVEN?` that checks if a number is even.

```cre
: EVEN? 2 % 0 ≡ ;
```

Now, you can use `EVEN?` just like a built-in operator. The `⚡` (EXEC) operator runs the word.

```cre
8 EVEN? ⚡
```

**Trace:**

1.  `8` -> Stack: `[8]`
2.  `EVEN? ⚡` executes the defined word:
    1. `2` -> Stack: `[8, 2]`
    2. `%` -> Stack: `[0]`
    3. `0` -> Stack: `[0, 0]`
    4. `≡` -> Stack: `[true]`
3.  Final Stack: `[true]`

---

### 3. Conditional Logic (Branching)

CRE handles `if/else` logic by pushing two "quotations" (code blocks) onto the stack and using the `⑂` (IF) operator to choose which one to execute based on a boolean.

- `✓[...]` is the "true" path.
- `✗[...]` is the "false" path.

**Example:** If a user has a phone number, validate it. Otherwise, ignore it.

```cre
: CHECK_PHONE
  ✓[ IS_STR ⚡ ]   ( True path: validate it )
  ✗[ ⌿ true ]      ( False path: drop data, return true )
  ⇋ "phone" 📥     ( Check if phone key exists )
  ⑂ ⚡             ( Branch and execute )
;
```
This demonstrates how logic is "factored" into small, testable pieces rather than being nested.

---

### 4. Iteration Over Lists

To process arrays, CRE uses "combinator" words like `μ` (MAP) that apply a quotation to each element.

**Example:** Validate a list of scores to ensure all are above 50.

```cre
: >50? 50 ≻ ;

[65, 42, 88] [ >50? ⚡ ] μ
```

**Trace:**

1.  `[65, 42, 88]` and `[ >50? ⚡ ]` are on the stack.
2.  `μ` (MAP) applies the quotation to each element:
    - `65 >50? ⚡` -> `[true]`
    - `42 >50? ⚡` -> `[false]`
    - `88 >50? ⚡` -> `[true]`
3.  Final Stack: `[[true, false, true]]`

You can then use `[ ∧ ] σ` (REDUCE) to get a single `[false]` result, pinpointing that a validation failed.

---

### 5. Sophisticated Example: JSON Schema Validator

By combining these primitives, we can build complex validation logic that is still easy to read.

**Schema:** A user must have a username (string, min length 3) and an age (number, 18-99).

**Definition:**
```cre
: CHECK_USER
  ⟲ IS_STR ⚡ ⇋ len 3 ≻ ∧          ( Check String & Length > 3 )
  ⇋                                ( Bring Age to top )
  ⟲ IS_NUM ⚡ ⇋ 18 99 ≶ ∧          ( Check Number & Range 18-99 )
  ∧                                ( Combine both results )
;
```

**Execution:**
```cre
["Kouz", 25] CHECK_USER ⚡
```

This will leave `[true]` on the stack, as the data is valid. The logic is linear, with no nested `if` statements, making it easy for an LLM to trace and debug.

---

### 6. Challenge Case: Multi-Tier Billing Engine

This example uses CRE to implement business rules for a subscription service, preventing common order-of-operations errors.

**Requirements:**
1.  **Tiers**: `Basic` ($10), `Pro` ($50), `Enterprise` ($200).
2.  **Tax**: 20% VAT for "EU" region.
3.  **Discount**: 10% for loyalty > 2 years.

**Business Logic as CRE Words:**
```cre
: GET_PRICE 
  ⟲ "Basic" ≡ ✓[ 10 ] ✗[ 
    ⟲ "Pro" ≡ ✓[ 50 ] ✗[ 200 ] ⑂ ⚡ 
  ] ⑂ ⚡ ⇋ ⌿ ;

: APPLY_DISCOUNT
  ⟲ 2 ≻ ✓[ 0.9 * ] ✗[ ] ⑂ ⚡ ⇋ ⌿ ;

: APPLY_TAX
  "EU" ≡ ✓[ 1.20 * ] ✗[ ] ⑂ ⚡ ;
```

**Execution for a "Pro" user (3 years, EU):**
The input stack `["Pro", 3, "EU"]` is processed through the words in a strict order (`GET_PRICE` -> `APPLY_TAX` -> `APPLY_DISCOUNT`). The unchangeable sequence of operations ensures the discount is applied to the post-tax price, yielding a final, verifiable result of `[54]`.