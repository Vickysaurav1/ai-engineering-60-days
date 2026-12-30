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

Consider:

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

## Next concept

The next lesson step is the **Call Stack**: how JavaScript tracks nested function calls and knows which function should resume after another function returns.

## Knowledge checkpoint completed

- [x] Identified that a function declaration does not execute the function body.
- [x] Identified that invocation creates a Function Execution Context.
- [ ] Explain the Call Stack with a nested function example.
- [ ] Trace a complete example from global code into nested functions and back.

## Recap

- Declaration: makes the function available through a binding.
- Invocation: calls the function.
- Function Execution Context: created for a function invocation.
- The function body runs in that function's execution context.

## GitHub commit suggestion

`learn(day-02): distinguish function declaration and invocation`


## Call Stack checkpoint — learner response

Saurav correctly chose **B: `first()` resumes** after `second()` completes. His reasoning: `second()` was invoked from inside `first()` while `first()` was in progress; once `second()` finishes, `first()` resumes.

Refinement: the call stack follows LIFO (Last In, First Out). The `second()` call is pushed above `first()`; when `second()` returns, its stack frame is popped, revealing `first()` again. Execution continues at the statement immediately after the `second()` call, not from the start of `first()`.
