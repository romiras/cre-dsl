# CRE Standard Library (v1.3)

This file contains the **CRE Standard Library**, designed to be prepended to any prompt given to an LLM. It provides a robust toolkit of primitives and higher-order abstractions for complex logical operations.

---

## 📚 Core-Words Library

```cre
( --- CRE STANDARD LIBRARY v1.3 --- )

( 1. Stack Primitives )
: ⟲ ( a -- a a )   ; ( DUP )
: ⌿ ( a -- )       ; ( DROP )
: ⇋ ( a b -- b a ) ; ( SWAP )
: ↷ ( a b -- a b a ) ; ( OVER )
: ↻ ( a b c -- b c a ) ; ( ROT )
: ⚡ ( [q] -- ... ) ; ( EXEC )

( 2. Logic & Boolean )
: ∧ ( a b -- bool ) ; ( AND )
: ∨ ( a b -- bool ) ; ( OR )
: ⊕ ( a b -- bool ) ; ( XOR )
: ¬ ( bool -- !bool ) ; ( NOT )

( 3. Control Flow )
: ⑂ ( true_q false_q bool -- ) ; ( IF )
: ✓ ( -- [ ) ; ( TRUE QUOT )
: ✗ ( -- [ ) ; ( FALSE QUOT )
: ? ( condition [q] -- ) ; ( ASSERT )

( 4. Iterators & Functional )
: ϵ ( [list] [q] -- ) ; ( EACH )
: μ ( [list] [q] -- [list'] ) ; ( MAP )
: σ ( [list] init [q] -- result ) ; ( REDUCE )
: λ ( [q] -- ) ; ( LAMBDA )

( 5. Memory/State )
: 📤 ( val key -- ) ; ( STORE - Push to context )
: 📥 ( key -- val ) ; ( FETCH - Pull from context )

( 6. Math )
: + ( a b -- sum ) ; ( ADD )
: - ( a b -- diff ) ; ( SUB )
: * ( a b -- prod ) ; ( MUL )
: / ( a b -- quot ) ; ( DIV )
: % ( a b -- rem ) ; ( MOD )

( 7. Comparison )
: ≡ ( a b -- bool ) ; ( EQUAL - Deep Value Equality )
: ≶ ( x min max -- bool ) ; ( BETWEEN )
: ≺ ( a b -- bool ) ; ( LESS THAN )
: ≻ ( a b -- bool ) ; ( GREATER THAN )

( 8. Lists )
: len ( list -- int ) ; ( LENGTH )
: @ ( list i -- val ) ; ( GET - Fetch at index )
: ++ ( list list -- list ) ; ( CONCAT )

( 9. Composed Logic )
: LTE ( a b -- bool ) ≻ ¬ ; ( <= )
: GTE ( a b -- bool ) ≺ ¬ ; ( >= )
: NEQ ( a b -- bool ) ≡ ¬ ; ( != )
: AND ( a b -- bool ) ∧ ;   ( English Alias )
: OR  ( a b -- bool ) ∨ ;   ( English Alias )
: NOT ( bool -- !bool ) ¬ ; ( English Alias )
```

---

## 🚀 Instructional Wrapper

To get the best results, wrap your problem in the following instructional block when prompting an LLM.

> **Instruction:** Solve the following problem using the **CRE Standard Library**.
>
> 1.  **Definitions:** Define any domain-specific words using the `:` syntax.
> 2.  **Execution:** Show the step-by-step stack trace using `[...]`.
> 3.  **Final State:** Return the final stack value.
>
> **Problem:** [Insert your logic-heavy task here]
