# CRE Pattern Reference: Advanced Algorithms

This document contains canonical CRE implementations for well-known algorithmic constructs. These patterns are designed for token-efficient, verifiable reasoning.

---

### 1. State Management: Scoped Variables

For algorithms requiring state (e.g., Dijkstra's, Dynamic Programming), use scoped key-value pairs instead of a global dictionary to prevent state pollution.

- **Constructs:**
  - `📤`: `( val key -- )` Pops value and stores it in `key`.
  - `📥`: `( key -- val )` Pushes value associated with `key`.

- **Example (Memoization):**
  ```cre
  : CHECK_CACHE ⟲ "cache" 📥 ∋ ; ( Checks if item exists in cache )
  : SAVE_CACHE ⟲ "cache" 📤 ; ( Saves item to cache )
  ```

---

### 2. Sequence Processing: Sliding Window

For string/array matching (e.g., KMP, Rolling Hashes), use a "view" operator to avoid index arithmetic.

- **Construct:**
  - `size ⊞`: `( sequence -- windows )` Pushes a list of overlapping windows of `size`.

- **Example (2-element windows):**
  ```cre
  [1, 2, 3, 4, 5] 2 ⊞
  ( Result: [[1,2], [2,3], [3,4], [4,5]] )
  ```

---

### 3. Ordered Sets: Priority Queues & Sorting

For algorithms requiring ordered data (e.g., A* Search), define words that maintain stack order.

- **Construct:**
  - `≺`: `( a b -- bool )` A comparison operator (e.g., less-than).

- **Algorithm (Sorted Insert):**
  ```cre
  : SORT_INS ⟲ ⟲ ≺ ✓[ ⇋ ] ✗[ ] ⑂ ⚡ ;
  ( Duplicates top two items, compares them, and swaps if out of order. )
  ```

---

### 4. Graph Traversal: Worklist Pattern

For graph algorithms (e.g., BFS), use an explicit worklist on the stack to avoid deep recursion and token limits.

- **Algorithm Pattern (BFS):**
  ```cre
  ( 1. Initialize )
  [root] "queue" 📤

  ( 2. Define Step Logic )
  : BFS_STEP
    "queue" 📥 pop_front   ( Get next node - Domain Word )
    ⟲ VISIT ⚡             ( Process node )
    "neighbors" 📥         ( Get its neighbors )
    [ "queue" 📥 ++ "queue" 📤 ] ϵ  ( Add neighbors to queue )
  ;

  ( 3. Execute Loop )
  [ BFS_STEP ⚡ ] queue_not_empty? WHILE
  ```

---

### 5. Divide and Conquer: Recursive Splitting

For algorithms like Merge Sort or Quick Sort, use a split operator and recursion on quotations.

- **Construct:**
  - `½`: `( list -- left_half right_half )` Splits a list into two halves.

- **Algorithm Template (e.g., Merge Sort):**
  ```cre
  : DIVIDE_CONQUER
    ⟲ len 1 ≻
    ✓[
      ½                     ( Split list )
      [ DIVIDE_CONQUER ⚡ ] μ ( Recurse on both halves )
      MERGE ⚡               ( Merge sorted halves )
    ]
    ✗[ ]                   ( Base case: list of 1 is sorted )
    ⑂ ⚡
  ;
  ```

---

### 6. Search Algorithms: Binary Search

This demonstrates range-narrowing without explicit `low`/`high` index variables.

- **Algorithm (Binary Search):**
  ```cre
  ( target list -- index )
  : BIN_SEARCH
    ⟲ len ½ 📥                ( Get middle index and value )
    ⟲ ↻ ↷ ≡                   ( Check if middle is target )
    ✓[ index ]                 ( Found: return index )
    ✗[
       ⟲ ↻ ≺                   ( Target < middle? )
       ✓[ left_half ⇋ ⚡ ]     ( Recurse left )
       ✗[ right_half ⇋ ⚡ ]    ( Recurse right )
       ⑂ ⚡
     ]
    ⑂ ⚡
  ;
  ```