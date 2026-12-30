# Day 02 — JavaScript execution model: when is a function execution context created?

**Status:** In progress  
**Objective:** Distinguish a function declaration from a function invocation and understand when a Function Execution Context is created.

## Starting point

Day 1 is complete. We are now rebuilding the JavaScript execution model step by step. We will not rush through terms; each idea should make sense before the next is introduced.

## The mental model

A useful teaching model describes an Execution Context in two broad phases:

1. **Creation phase:** JavaScript sets up the environment needed to execute code, including bindings for declarations and scope-related information.
2. **Execution phase:** JavaScript evaluates statements and runs the code.

This is a conceptual model. The ECMAScript specification describes execution contexts and environment records in more precise terms.

## Function declaration vs invocation

```js
function calculate() {
  let a = 10;
  let b = 20;
  return a + b;
}

console.log("Hello");
calculate();
console.log("Goodbye");
```

During the surrounding/global environment setup, the function declaration's binding is created and initialized so the function is available to call. The function body does not run merely because JavaScript encounters the declaration.

When the call expression `calculate()` is evaluated, JavaScript creates a new Function Execution Context for that invocation and begins running its body. Once the function completes, that invocation finishes and control returns to the caller.

**Key sentence:** A declaration makes a function available; an invocation causes it to execute.

## Learner response and feedback

Saurav chose **B: when JavaScript executes `calculate()`**.

His explanation: when JavaScript reaches the invocation point, it starts executing the function; the function is made available in the global execution context.

**Evaluation:** Correct understanding of this distinction. Refined terminology: during creation, JavaScript creates and initializes the function binding in the surrounding environment; on invocation, a new Function Execution Context is created.

## The Call Stack

The Call Stack tracks active function invocations. It follows **LIFO (Last In, First Out)**: the most recently called function is the first one to finish and be removed.

```js
function first() {
  console.log("First started");
  second();
  console.log("First finished");
}

function second() {
  console.log("Second started");
}

first();
```

When `second()` is called, its execution context is pushed above `first()`. When `second()` finishes, its context is removed and `first()` resumes at the statement immediately after the call.

A nested example:

```js
function alpha() {
  console.log("A");
  beta();
  console.log("B");
}

function beta() {
  console.log("C");
  gamma();
  console.log("D");
}

function gamma() {
  console.log("E");
}

alpha();
```

Output:

```text
A
C
E
D
B
```

Stack progression (top first):

```text
[alpha]
[Global]

[beta]
[alpha]
[Global]

[gamma]
[beta]
[alpha]
[Global]

[beta]       // gamma returned
[alpha]
[Global]

[alpha]      // beta returned
[Global]

[Global]     // alpha returned
```

The Global Execution Context is the bottom of this simplified stack illustration. Each function invocation adds its own Function Execution Context above it.

## Learner response and feedback

Saurav correctly answered that `first()` resumes after `second()` returns. He explained that `second()` was invoked in the middle of `first()`, and when the nested function finishes, the caller resumes.

He then correctly predicted the nested `alpha -> beta -> gamma` example as:

```text
A
C
E
D
B
```

His explanation correctly traced the stack: global context exists below; `alpha` calls `beta`; `beta` calls `gamma`; `gamma` returns, then `beta` resumes; after `beta` returns, `alpha` resumes.

**Evaluation:** Strong evidence that LIFO and nested-call resumption are understood. Continue reinforcing that a caller resumes at the next statement after the call, not from its beginning.

## Knowledge checkpoint completed so far

- [x] Identified that a function declaration does not execute the function body.
- [x] Identified that invocation creates a Function Execution Context.
- [x] Explained that the caller resumes when a nested call returns.
- [x] Traced a three-level nested call sequence correctly.
- [ ] Explain the Call Stack with a fresh example independently.
- [ ] Continue to scope, lexical environments, and variable lookup.

## Recap

- Declaration: makes the function available through a binding.
- Invocation: calls the function and creates a Function Execution Context.
- Call Stack: tracks active invocations.
- LIFO: last function called is the first one to finish.
- When a nested function returns, its caller resumes at the next statement after the call.

## GitHub commit suggestion

`learn(day-02): trace nested function calls with the call stack`


## Scope checkpoint — global vs function scope

Example:

```js
let company = "Kaiser Permanente";

function employee() {
  let name = "Saurav";
  console.log(company);
  console.log(name);
}

employee();
console.log(company);
console.log(name);
```

The first three log statements output:

```text
Kaiser Permanente
Saurav
Kaiser Permanente
```

The final `console.log(name)` throws a `ReferenceError` because `name` is not in the scope chain available to the global code.

**Learner evidence:** Saurav predicted the three values followed by an error, and correctly reasoned that `company` is globally accessible while `name` is local to `employee`.

**Important refinement:** Scope is determined by where identifiers are declared in the source code (lexical scope), not merely by whether an execution context remains on the call stack. An execution context is an execution-time mechanism; scope determines where a name can be accessed. A function's local bindings are not visible to its caller unless they are deliberately exposed, for example by returning a value.

**Evaluation:** Strong understanding of global vs function scope. Continue with block scope and lexical lookup before moving on to hoisting.


## Scope checkpoint — block scope and var

Example:

```js
if (true) {
  let company = "Kaiser Permanente";
  var role = "Engineer";
}

console.log(role);
console.log(company);
```

The first statement prints `Engineer`. The second statement throws a `ReferenceError` because `company` is not defined in the outer scope.

- `let` and `const` are block-scoped: they are accessible only inside the enclosing `{ ... }` block.
- `var` is function-scoped (or global-scoped when declared at the top level of a classic script), not block-scoped. An `if` block does not create a new function scope, so `role` remains accessible after the block.

**Learner evidence:** Saurav initially predicted both variables would be inaccessible outside the `if` block. This reveals a specific gap around `var` versus `let`/ `const`. We corrected the rule and walked through the actual output: `Engineer`, followed by a `ReferenceError` at `company`.

**Next practice:** Compare the same declarations inside a function, then compare `var` with `let` inside a loop. Explain which scope each variable belongs to.


## Follow-up practice — var inside function, let inside block

```js
function test() {
  if (true) {
    var a = 10;
    let b = 20;
  }

  console.log(a);
  console.log(b);
}

test();
```

**Actual result:** `10` is printed, then a `ReferenceError` occurs for `b`.

**Learner response:** Saurav answered “a”, correctly identifying that only the `var` variable is accessible after the `if` block.

**Explanation:** `var` is scoped to the surrounding function, while `let` is scoped to the `if` block. The error occurs when execution tries to resolve `b` outside its block.

**Status:** The learner identified the correct accessible variable. Continue reinforcing the boundary with examples; do not yet infer mastery of all hoisting or scope behavior.


## Scope-chain checkpoint — inner scope can read outward, not inward

Example:

```js
let company = "Kaiser Permanente";

function department() {
  let team = "Digital";

  function introduce() {
    console.log(team);
    console.log(company);
  }

  introduce();
}

department();
console.log(team); // ReferenceError
```

Inside `introduce()`, JavaScript looks for `team` in the current scope, finds it in the enclosing `department()` scope, and can also find `company` in the global scope. The call to `department()` prints `Digital` and `Kaiser Permanente`.

After `department()` finishes, the final global `console.log(team)` does **not** print `Digital`. It throws a `ReferenceError`, because `team` is local to `department()` and is not visible from the global scope.

**Golden rule:** Inner scopes can look outward through their scope chain. Outer scopes cannot look inward into variables declared inside a nested function.

**Learner evidence:** Saurav initially predicted that the final global `console.log(team)` would print `Digital`. We corrected the direction of lookup and clarified that a nested function can read an enclosing binding, but the enclosing/global code cannot read the nested function's local binding.

**Next practice:** Trace a new example where an inner function reads an outer variable and the outer function attempts to read an inner variable. Revisit this rule before hoisting.


## Scope-chain reinforcement — learner answers correctly

Example:

```js
function outer() {
  let city = "Pune";

  function inner() {
    console.log(city);
  }

  inner();
}

outer();
console.log(city);
```

**Expected behavior:** The call to `inner()` prints `Pune`. The final global `console.log(city)` throws a `ReferenceError` because `city` is local to `outer()`.

**Learner response:** Saurav correctly answered that the inner function can print `Pune`, the global statement cannot, and explained that a child function can access its parent's and further enclosing scopes' bindings, while a parent cannot access a child's local bindings.

**Evaluation:** Correct. This confirms the direction of lexical scope-chain lookup for this pattern. Keep practicing with shadowing and block-scope examples later.


## Variable shadowing checkpoint — 2026-12-30

Example:

```js
let company = "Kaiser";

function department() {
  let company = "Digital";

  function employee() {
    console.log(company);
  }

  employee();
  console.log(company);
}

department();
console.log(company);
```

**Expected output:**

```text
Digital
Digital
Kaiser
```

**Learner response:** Saurav correctly gave all three outputs. His initial explanation mistakenly suggested that `employee()` would resolve `company` from the global scope.

**Correction:** `employee` is lexically defined inside `department`, so its lookup goes from its own scope to the enclosing `department` scope first. It finds `company = "Digital"` there and stops. The second log also reads the department-local value. The final global log reads `"Kaiser"`.

**Evaluation:** Output correct; explanation refined. Shadowing is the inner declaration taking precedence for lookup within its scope. The outer binding is not changed.

**Next:** Hoisting, then an independent combined execution trace.


## Hoisting checkpoint — 2026-12-30

Example:

```js
console.log(a);
console.log(b);

var a = 10;
let b = 20;

console.log(a);
console.log(b);
```

**Learner response:** Saurav correctly identified that `a` initially prints `undefined` and that accessing `b` throws a `ReferenceError` due to the Temporal Dead Zone. He correctly attributed the different behavior to `var` versus `let`.

**Important correction:** The actual execution output is only:

```text
undefined
ReferenceError
```

Because the error is uncaught, execution of the current script stops at `console.log(b)`. The later assignments and log statements are never executed. They are not additional output after the error.

**Evaluation:** The declaration/initialization distinction is understood. Reinforce the consequence of an uncaught runtime error: subsequent statements in that execution path do not run.

**Remaining before Day 2 completion:** one independent combined execution trace involving scope, shadowing, hoisting, and nested calls.


## Day 2 final challenge — hoisting, shadowing, and lexical definition — 2026-12-30

Challenge:

```js
let company = "Kaiser";

function department() {
  console.log("1:", company);
  var company = "Digital";
  employee();
  console.log("3:", company);
}

function employee() {
  console.log("2:", company);
}

department();
console.log("4:", company);
```

**Correct output:**

```text
1: undefined
2: Kaiser
3: Digital
4: Kaiser
```

**Learner attempt:** Predicted the first log as `Kaiser` and the employee log as `Digital`. Correctly reasoned that `department()` calls `employee()` and resumes after `employee()` returns. Did not include the final global log.

**Corrections:**
1. `var company` is function-scoped and its binding is initialized to `undefined` when the `department()` execution context is set up. It shadows the global `company` throughout `department()`, including before the assignment line. Thus log 1 prints `undefined`.
2. `employee()` was defined in the global scope, not inside `department()`. Lexical lookup follows the function's definition location, not its call site. Therefore it resolves the global `company` and prints `Kaiser`, not the department-local `Digital`.
3. Log 3 reads the department-local variable after it has been assigned `Digital`.
4. Log 4 runs in global scope and prints the unchanged global `Kaiser`.

**Evaluation:** Call-stack tracing is sound for this nested call. The key remaining gaps are the effect of function-scoped `var` hoisting on the entire function and the distinction between lexical definition scope and dynamic call location.

**Day 2 status:** Not complete yet. Re-teach and retest these two distinctions with one smaller example before marking the day complete.


## Reinforcement — function-scoped var shadows global before assignment — 2026-12-30

Example:

```js
let value = "Global";

function test() {
  console.log(value);
  var value = "Local";
}

test();
console.log(value);
```

**Correct output:**

```text
undefined
Global
```

**Learner attempt:** Answered `Local, global`.

**Correction:** The local `var value` binding belongs to the entire function and is initialized to `undefined` during the function environment setup. It shadows the global `value` from the start of the function. The first log occurs before the assignment and therefore prints `undefined`. The assignment then sets the local variable to `"Local"`. After the function returns, global code reads the unchanged global binding and prints `"Global"`.

**Learning need:** Continue focused repetition of function-scoped `var` hoisting and shadowing before advancing. The learner is mixing up declaration availability, initialization, assignment timing, and which binding name resolution selects.


## Lexical scope final check — function definition vs call site — 2026-12-30

Example:

```js
let city = "Pune";

function showCity() {
  console.log(city);
}

function travel() {
  let city = "Mumbai";
  showCity();
}

travel();
```

**Expected output:** `Pune`.

**Learner response:** Saurav correctly predicted Pune and explained that the functions have different scopes.

**Refinement:** The decisive detail is that `showCity` is defined in global scope. Its lexical scope chain is determined at its definition, so its lookup for `city` reaches the global binding `"Pune"`. Calling it from `travel()` does not add `travel`'s local environment to `showCity`'s lexical scope chain. The local `"Mumbai"` belongs to `travel` and is not visible to `showCity`.

**Evaluation:** Correct output and partially correct explanation; learner recognizes scope separation. Reinforce the precise rule: scope follows function definition location, not call site.


## Final Day 2 independent reinforcement — 2026-12-30

Example:

```js
let status = "Ready";

function check() {
  console.log(status);
  var status = "Running";
  console.log(status);
}

check();
console.log(status);
```

**Learner answer:** Correctly predicted `undefined`, `Running`, `Ready`.

**Explanation confirmed:**
- The local function-scoped `var status` shadows the global `status` throughout `check()`.
- Its local binding is initialized to `undefined` before function-body execution reaches the assignment.
- The assignment changes the local variable to `"Running"`.
- The global binding remains `"Ready"` after the function returns.

**Assessment:** Correct independent answer. This demonstrates the learner can now apply function-scoped `var` hoisting and shadowing to a fresh example, including the distinction between local and global bindings.

## Day 2 completion summary — 2026-12-30

**Status: Complete.** Saurav has worked through and practised:
- Execution Context: conceptual creation and execution phases; declaration vs invocation.
- Call Stack: LIFO order and nested function return/resumption.
- Scope: global, function and block scope.
- `var` vs `let` / `const`, including function scope vs block scope.
- Lexical scope and scope-chain lookup.
- Variable shadowing.
- Hoisting, `undefined`, and the Temporal Dead Zone.
- Function definition scope vs call-site scope.

**Evidence-based strengths:** Correctly traced nested calls; correctly identified block-scope behavior in the follow-up; correctly predicted lexical-scope output for a globally defined function called from another function; and correctly predicted the final fresh `var` hoisting exercise.

**Revision targets for spaced recall:** In a fresh code trace, first identify which lexical binding is selected, then its initialization state, then the exact point at which an uncaught exception stops execution. In particular, keep reinforcing that a function's scope chain follows its definition location, not its caller.

**Confidence:** 4/5 (formative estimate, not a standardized score). The concepts have been learned through guided examples and several independent checks; a little more spaced practice is appropriate.

**Next lesson:** Day 3 — asynchronous JavaScript engineering / event loop foundations, building on Day 1's Promise and async/await learning.
