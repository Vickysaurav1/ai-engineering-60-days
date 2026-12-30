# Day 01 — Foundations: variables, types, functions, Promises, and async/await

**Status:** Complete  
**Objective:** Rebuild core JavaScript confidence and begin understanding how asynchronous work is scheduled.  
**Approach:** One idea at a time. This is guided learning, not an exam. Saying “I don't know yet” is completely acceptable.

## What we covered

### 1. Variables and bindings

A variable is a named place in a program through which a value can be referenced and reused.

```js
let userName = "Saurav";
let age = 30;
```

During execution, JavaScript establishes bindings for these names in the relevant lexical environment. That environment is a conceptual structure for resolving variable names; it is not simply a literal two-column table in memory.

**Learner evidence:** Saurav explained that a variable stores a value for later reuse and correctly identified the two values. He initially described this as a “context”; we refined it to bindings in a lexical environment.

### 2. Basic data types

- **String:** text, for example `"30"`.
- **Number:** numeric value, for example `30`.
- **Boolean:** `true` or `false`.
- **Array:** ordered collection of values, for example `["React", "Node.js"]`.
- **Object:** properties represented as key/value pairs, for example `{ name: "Saurav", age: 30 }`.

```js
let numberAge = 30;
let textAge = "30";

console.log(numberAge + 5); // 35
console.log(textAge + 5);   // "305"
console.log(typeof numberAge); // "number"
console.log(typeof textAge);   // "string"
```

JavaScript may perform type coercion. In this example, plus with a string operand results in concatenation. Note that `typeof` returns lowercase strings.

**Learner evidence:** Saurav identified the five basic types accurately. After one refinement, he correctly predicted numeric addition vs string concatenation and identified `typeof` results.

### 3. Functions, parameters, arguments, and return

A function is a reusable block of code. Parameters are the named placeholders in the function definition; arguments are the actual values passed at the call site.

```js
function calculateTotal(price, quantity) {
  return price * quantity;
}

const result = calculateTotal(100, 3); // 300
```

`return` sends a value back to the caller and exits the current function invocation. It does not stop the entire program.

```js
function greet(name) {
  console.log("Hello " + name);
  return "Welcome!";
  console.log("Goodbye " + name); // unreachable
}

const message = greet("Saurav");
console.log(message);
```

Output:
```text
Hello Saurav
Welcome!
```

**Learner evidence:** Saurav explained functions as reusable code, identified parameters, and calculated 300 correctly. He initially thought `console.log` and `return` could not coexist, then correctly predicted that statements after a return in the same execution path do not run.

### 4. Synchronous and asynchronous work

- **Synchronous:** the current operation runs to completion before the next synchronous statement proceeds.
- **Asynchronous:** an operation can be started and its completion handled later, while other work continues in the meantime.

Restaurant analogy: a waiter who stands idle until one order is ready blocks their next task; a waiter who sends the order to the kitchen and serves another table can make progress while the first order is prepared.

```js
console.log("Order placed");

setTimeout(() => {
  console.log("Food is ready");
}, 2000);

console.log("Serving another customer");
```

The output is:
```text
Order placed
Serving another customer
Food is ready
```

A zero-delay timer does not run synchronously; its callback is scheduled for later.

**Learner evidence:** Saurav first described asynchronous work as “multiline format” and selected the blocking waiter analogy. We corrected the distinction. He then correctly predicted that a zero-delay timer callback prints after the remaining synchronous statements, though the detailed scheduling explanation still needs reinforcement.

### 5. Promises

A Promise represents the eventual outcome of an asynchronous operation. It has three states:

- `pending`: not settled yet.
- `fulfilled`: completed successfully.
- `rejected`: failed.

`resolve(value)` fulfills it; `reject(reason)` rejects it. `.then()` handles fulfillment and `.catch()` handles rejection. A Promise can settle only once; later attempts to resolve or reject it do not change the settled state.

```js
const payment = new Promise((resolve, reject) => {
  reject("Payment failed");
  resolve("Payment successful"); // ignored; already settled
});

payment
  .then(value => console.log(value))
  .catch(error => console.log(error)); // Payment failed
```

Creating a Promise does not automatically print its result. A handler such as `.then()` or `.catch()` must do something with the outcome (or another mechanism must observe it).

**Learner evidence:** Saurav understood that an operation can succeed or fail. He noticed correctly that a Promise with no logging handlers prints nothing. After practicing both resolution orders, he correctly identified that the first settlement wins.

### 6. async/await and the current checkpoint

`async/await` is syntax that makes Promise-based code easier to read in a sequential-looking style. An `async` function returns a Promise. `await` pauses the current async function until the awaited value settles; it does not freeze the whole JavaScript application.

```js
async function getData() {
  console.log("A");
  const result = await fetchData();
  console.log("B");
  return result;
}

console.log("C");
getData();
console.log("D");
```

Assuming `fetchData()` returns a Promise that resolves later and does not itself print, output is:

```text
C
A
D
B
```

The important detail: after `getData()` reaches `await`, its remaining body pauses. Control returns to the caller, so the caller prints `D`. Later, after the Promise fulfills, `getData()` resumes and prints `B`.

`return result` sends a value back through the Promise returned by `getData()`; it does not print the value.

**Learner evidence:** Saurav initially predicted `C, A, B, result, D`. After explanation and a final checkpoint, he correctly identified that only the current async function pauses at `await`, not the entire application. His wording was that `await` pauses until the Promise is resolved. Refine this next: a Promise can fulfil or reject; on rejection, the async function resumes by throwing at the `await` expression unless the error is handled. The core pause/resume model is now understood.

## Final checkpoint — completed

Saurav answered **B: only the remaining execution of the current async function is paused**. He explained that `await` pauses until the Promise resolves. This demonstrates the central idea. Precision to reinforce later: await continues after either fulfilment or rejection; rejection is thrown at the await point and can be caught with `try/catch`.

## Recap

- Variables give names to values.
- JavaScript values have types; arrays and objects organize multiple values.
- Functions accept arguments through parameters and can return values.
- `return` exits the current function invocation.
- Promises represent eventual success or failure and settle only once.
- `await` pauses the current async function, while the caller can continue.

## GitHub commit suggestion

`learn(day-01): rebuild JavaScript foundations and async mental model`

Day 1 is complete based on the guided checks and the final correct explanation of what `await` pauses. The separate independent exercise to add a result log was not submitted. No learner-authored exercise code was committed.
