# Day 2 Assignment — Execution Contexts, Call Stack, Scope and Hoisting

**Estimated time:** 60–75 minutes  
**Prerequisites:** Day 2 lesson notes  
**Goal:** Trace how function calls execute, how JavaScript finds variables, and how declaration/initialization timing affects output.

## How to submit

Create `submissions/day-02-assignment.md` in your local clone. For every trace:
1. Write the expected output before running the code.
2. Draw or describe the Call Stack where requested.
3. Run the code with Node.js.
4. Explain each output and any error.

Do not ask AI to solve the traces before you make your own attempt. A wrong first prediction is useful evidence of what to practise.

---

## Task 1 — Declaration versus invocation

Study this code:

```js
function calculate() {
  console.log("Function body is running");
}

console.log("Before");
calculate();
console.log("After");
```

Answer:
1. Does the function body run when JavaScript encounters the declaration?
2. At which statement is the function invoked?
3. At what point is a Function Execution Context created for this call?

Then modify the code so that the function is declared but never invoked. Run it and record what changes.

## Task 2 — Call Stack and LIFO

Predict the output:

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

Before running it:
- Write the output in order.
- Draw the Call Stack after `alpha()`, after `beta()`, and after `gamma()` is called.
- Explain why `alpha()` does not continue to its next log while `beta()` is still running.
- Explain what LIFO means in this example.

## Task 3 — Global, function and block scope

Predict the output and identify any error:

```js
let company = "Kaiser";

function employee() {
  let name = "Saurav";

  if (true) {
    let team = "Digital";
    var role = "Engineer";
    console.log(team);
  }

  console.log(company);
  console.log(name);
  console.log(role);
  console.log(team);
}

employee();
console.log(company);
console.log(name);
```

For each identifier below, state where it is declared and where it can be accessed:
- `company`
- `name`
- `team`
- `role`

Important: because an uncaught `ReferenceError` stops the current script, later statements may not run. You may create separate copies of the snippet to investigate each error independently.

## Task 4 — Lexical scope and function definition location

Predict what each version prints.

### Version A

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

### Version B

```js
function travel() {
  let city = "Mumbai";

  function showCity() {
    console.log(city);
  }

  showCity();
}

travel();
```

Explain why the output differs. In particular, answer this question:

**Does a function use the scope where it was called, or the scope where it was defined?**

## Task 5 — Variable shadowing

Predict the output:

```js
let role = "Engineer";

function team() {
  let role = "Tech Lead";
  console.log("Inside:", role);
}

team();
console.log("Outside:", role);
```

Then modify the example so that the inner function has its own variable with the same name as an outer function's variable. Explain which value is selected at each log and why the outer variable is not changed.

## Task 6 — Hoisting and the Temporal Dead Zone

Treat each snippet as a separate program. Predict the output or error before running it.

### 6A. var

```js
console.log(status);
var status = "Ready";
console.log(status);
```

### 6B. let

```js
console.log(status);
let status = "Ready";
```

### 6C. Function declaration

```js
greet();

function greet() {
  console.log("Hello");
}
```

For each snippet, explain:
- whether the identifier/function binding is set up before normal execution;
- whether it is initialized and accessible at the point of the first statement;
- why the result differs across the snippets.

## Task 7 — Integrated challenge

This is the final independent trace. Do not run it until you have written all four predictions.

```js
let company = "Global";

function department() {
  console.log("A:", company);

  var company = "Department";

  function employee() {
    console.log("B:", company);
  }

  employee();
  console.log("C:", company);
}

department();
console.log("D:", company);
```

For your explanation, answer these questions in order:
1. Which `company` binding does the first log inside `department()` resolve to?
2. What is that binding's value before the assignment runs?
3. Which binding does `employee()` read, and why?
4. Does the assignment inside `department()` change the global variable?
5. What does the final global log read?

## Reflection

1. What is the difference between an Execution Context and scope?
2. What does the Call Stack track?
3. What is the difference between `var` and `let` inside a block?
4. What is the Temporal Dead Zone?
5. What is the most common mistake you made while predicting the outputs?

## Completion checklist

- [ ] I can distinguish declaration from invocation.
- [ ] I can trace nested calls and explain LIFO.
- [ ] I can distinguish global, function and block scope.
- [ ] I can explain lexical scope using function definition location.
- [ ] I can explain shadowing without assuming the outer value changes.
- [ ] I can distinguish `var` initialization from the TDZ behavior of `let`.
- [ ] I solved the integrated challenge independently and explained all four logs.

**Definition of done:** You can trace the integrated challenge from start to finish and justify each output using binding lookup, initialization timing, and the Call Stack.
