# Day 2 — Assignment Submission

**Assignment:** [Day 2 — Execution Contexts and Scope](../ASSIGNMENTS/day-02-assignment.md)  
**Date started:**  
**Date completed:**  

> For every trace, record your prediction before execution. When an error occurs, identify the exact failing statement and which later statements therefore do not run.

## Task 1 — Declaration versus invocation

**My answers:**

TODO

**Modified code where the function is declared but not invoked:**

```js
// TODO
```

**What changed and why:**

TODO

## Task 2 — Call Stack and LIFO

**My predicted output:**

```text
TODO
```

**Call Stack snapshots:**

- After `alpha()`: TODO
- After `beta()`: TODO
- After `gamma()`: TODO

**Actual output:**

```text
TODO
```

**Explanation of LIFO and caller resumption:**

TODO

## Task 3 — Global, function and block scope

**My predicted output / error:**

TODO

**Actual output / error:**

TODO

**Scope table:**

| Identifier | Where declared? | Where accessible? |
|---|---|---|
| `company` | TODO | TODO |
| `name` | TODO | TODO |
| `team` | TODO | TODO |
| `role` | TODO | TODO |

**Explanation:**

TODO

## Task 4 — Lexical scope and function definition location

### Version A

**Prediction and actual output:**

TODO

### Version B

**Prediction and actual output:**

TODO

**Why are the outputs different?**

TODO

## Task 5 — Variable shadowing

**My predicted output:**

TODO

**Actual output:**

TODO

**My modified nested-scope example:**

```js
// TODO
```

**Explanation of which binding each log reads:**

TODO

## Task 6 — Hoisting and Temporal Dead Zone

### 6A. var

**Prediction:** TODO

**Actual output:** TODO

**Explanation:** TODO

### 6B. let

**Prediction:** TODO

**Actual output:** TODO

**Explanation:** TODO

### 6C. Function declaration

**Prediction:** TODO

**Actual output:** TODO

**Explanation:** TODO

## Task 7 — Integrated challenge

**My predicted output:**

```text
TODO
```

**Actual output:**

```text
TODO
```

**Explanation, one log at a time:**

1. Binding selected by the first log: TODO
2. Value before assignment: TODO
3. Binding read by `employee()` and why: TODO
4. Whether the global variable changes: TODO
5. Value read by the final global log: TODO

## Reflection

1. Difference between Execution Context and scope:

   TODO

2. What does the Call Stack track?

   TODO

3. Difference between `var` and `let` inside a block:

   TODO

4. What is the Temporal Dead Zone?

   TODO

5. Most common mistake I made while predicting outputs:

   TODO

## Self-review

- [ ] I can distinguish declaration from invocation.
- [ ] I can trace nested calls and LIFO.
- [ ] I can identify global, function and block scope.
- [ ] I can explain lexical scope using function definition location.
- [ ] I can explain shadowing without assuming the outer value changes.
- [ ] I can explain `var` initialization and the TDZ.
- [ ] I completed the integrated trace independently.
