# Day 1 — Assignment Submission

**Assignment:** [Day 1 — JavaScript Foundations](../ASSIGNMENTS/day-01-assignment.md)  
**Date started:**  
**Date completed:**  

> Write your own prediction before running each snippet. Include actual output and explain any mismatch.

## Task 1 — Values and types

**My initial predictions (as submitted):**

```text
20, 28, 4, number, string, boolean
```

**Actual output from Node.js:**

```text
20
128
4
number
string
boolean
```

**Review and correction:**

- `12 + 8` produces the number `20`.
- `"12" + 8` produces the string `"128"`, not the number `28`. With `+`, JavaScript concatenates when one operand is a string. The number `8` is converted to the string `"8"`, then joined to `"12"`.
- `"12" - 8` produces the number `4`. The subtraction operator converts the numeric string `"12"` to the number `12` before subtracting.
- `typeof` itself returns a string. Therefore, the final three results are the strings `"number"`, `"string"`, and `"boolean"`.

**Correct result types:**

| Expression | Result | Type of result |
|---|---|---|
| `12 + 8` | `20` | `number` |
| `"12" + 8` | `"128"` | `string` |
| `"12" - 8` | `4` | `number` |
| `typeof 12` | `"number"` | `string` |
| `typeof "12"` | `"string"` | `string` |
| `typeof true` | `"boolean"` | `string` |

**My explanation (as submitted):**

> Adding a number to string converts the number into a string, but when we subtract the number from a string, subtraction converts the string to a number. The difference between value 12 and string "12" is the value 12 is number and string 12 is text.

**Mentor feedback:** The explanation is conceptually correct. The important missing detail is that `+` can mean numeric addition or string concatenation, depending on the operands. The `-` operator performs numeric subtraction. A numeric string is still a string until an operation converts it.

**Review status:** Needs one correction (`"12" + 8`) and a little more practice with left-to-right evaluation and result types. The additional check is pending.

## Task 2 — Functions, parameters, arguments and return

### 2A. Trace the code

**My predicted output (as submitted):**

```text
Inside: 550
Bill: 550
```

**Actual output:**

_Not yet reported; run the snippet locally and confirm._

**Explanation (learner's reasoning):**

> The line `console.log("This line is after return");` will not execute because after return the function stops.

**Mentor review:**

Correct. The function receives `500` and `50`, calculates `550`, and logs `Inside: 550`. The `return total` statement sends `550` back to the caller, where it is assigned to `bill`. The caller then logs `Bill: 550`.

The statement after `return` is unreachable in this execution path because `return` immediately ends the current function invocation.

**Important distinction:**
- `console.log()` displays a value; it does not send that value back to the caller.
- `return` sends a value back to the caller and ends the current function invocation.

**Review status:** Prediction and core explanation correct. Run the snippet locally and record the actual output to complete the evidence.
### 2B. My implementation

**My original code (as submitted):**

```js
function calculateDiscountedPrice(price, discount) {
  finalPrice = price - discount;
  return finalPrice;
}

calculateDiscountedPrice(1000, 50);
```

**Review:** The calculation and return are correct, but `finalPrice` must be declared. Without `const`, `let`, or `var`, this assignment can create an unintended global in non-strict mode and throws a `ReferenceError` in strict mode.

**Corrected implementation:**

```js
function calculateDiscountedPrice(price, discount) {
  const finalPrice = price - discount;
  return finalPrice;
}
```

**Requested test cases:**

```js
console.log(calculateDiscountedPrice(1000, 200)); // 800
console.log(calculateDiscountedPrice(500, 50));   // 450
```

**Expected caller output:**

```text
800
450
```

**Learner's explanation (as submitted):**

> parameters = price, discount  
> arguments = 1000, 50  
> because we don't want to print the value rather return the value

**Mentor review:**
- Parameters: `price` and `discount` — correct.
- Arguments: `1000` and `50` in the learner's example call — correct. For the assignment's first requested test, the arguments should be `1000` and `200`.
- Return: the function sends its calculated value back to the caller. The caller can then store it, pass it to another function, or print it. Returning and printing are not opposites: `console.log(calculateDiscountedPrice(...))` returns the value from the function and then prints it at the call site.

**Execution evidence:** The learner supplied a function call without logging or storing its returned value. Actual local Node.js test output has not yet been reported.

**Review status:** Calculation, parameters, arguments and return concept are understood. Correct the missing `const`, then run both requested tests and record their output.

## Task 3 — Synchronous versus asynchronous execution

**My prediction (as submitted):**

```text
A
C
B
```

**Actual output:** _Not yet reported; run the snippet locally to confirm._

**My explanation (as submitted):**

> B didn't appear in between A and B because due to synchronous nature of JavaScript, the code started executing and A printed then it encountered setTimeout which will wait for its interval in the call stack and till that time the program will execute the C and then B gets executed. No, only the program affected by setTimeout. The callback I am not getting.

**Mentor review:**

- The output prediction `A, C, B` is correct.
- Correct: JavaScript continues with the next synchronous statement instead of waiting for the timer.
- Refinement: the timer is managed by the JavaScript runtime, not held waiting inside the Call Stack. Once the timer is ready, its callback can be queued for execution. The event loop allows it to run when the current synchronous work has finished and the stack is clear.
- The statement "only the program affected by setTimeout" needs a little precision: `setTimeout` does not pause the program or block other synchronous work. It schedules a function to run later.
- **Callback explanation:** A callback is a function passed to another function so that it can be called later or at an appropriate time. In `setTimeout(() => { console.log("B"); }, 0)`, the arrow function is the callback. `setTimeout` receives the function itself and arranges for it to run after the timer is ready.

**Learning analogy:** Giving a restaurant your phone number and asking it to call when your table is ready is like registering a callback. You continue with other work instead of waiting at the restaurant counter.

**Review status:** Prediction passed. Callback explanation taught; learner's own explanation and local execution output still pending.
## Task 4 — Promise behavior

### 4A. Promise states

**My explanation (as submitted):**

> Promise has 3 states:
> 1. pending — when the operation is going on
> 2. Resolve — when the operation is successful
> 3. Reject — when the operation is not successful
>
> Analogy: If I ordered a book from Amazon, once the order is placed the delivery process is pending. If delivery is successful, it is resolved; if delivery is not completed for an unforeseen reason, it is rejected.

**Mentor review:**

The lifecycle and delivery analogy are sound. Correct technical terminology:

| Promise state | Meaning |
|---|---|
| `pending` | The operation has not completed yet. |
| `fulfilled` | The operation completed successfully. |
| `rejected` | The operation failed. |

`resolve` and `reject` are functions used to settle a Promise; they are not state names:
- `resolve(value)` fulfils the Promise with a value.
- `reject(reason)` rejects the Promise with a reason (often an `Error`).

A Promise may remain pending before it settles. Once settled, it cannot transition to the other outcome. Also, placing an order does not guarantee successful delivery; the Promise represents the eventual outcome, which may be success or failure.

**Review status:** Core understanding passed. Terminology refined: use `fulfilled` and `rejected` for states, and `resolve()` / `reject()` for settlement functions.

### 4B. First settlement wins

**Challenge:**

```js
const result = new Promise((resolve, reject) => {
  resolve("First result");
  reject(new Error("Second result"));
  resolve("Third result");
});

result
  .then(value => console.log("Success:", value))
  .catch(error => console.log("Failure:", error.message));
```

**Learner's answers:**
- Predicted the result as `First result`.
- Said `reject()` would not execute.
- Said the second `resolve()` would not change anything.
- Explained that once the Promise is resolved, its state cannot change; later settlement attempts are ineffective.

**Expected output:**

```text
Success: First result
```

**Mentor review:**

The output and core first-settlement-wins principle are correct. One important distinction: the Promise constructor's executor function runs synchronously. Therefore, JavaScript calls all three settlement functions in order:

```js
resolve("First result");              // fulfils the Promise
reject(new Error("Second result"));   // called, but has no effect
resolve("Third result");              // called, but has no effect
```

The later `reject` and `resolve` calls do execute as function calls, but they cannot change the Promise's already-settled state or value. The attached `.then()` handles the fulfilled result, so it logs the first value.

**Terminology refinement:** Say "the later reject/resolve functions are called but ignored by the already-settled Promise", rather than "they do not execute."

**Review status:** First-settlement-wins concept passed; corrected distinction between a settlement function being called and a Promise's state changing.

### 4C. Rejected Promise implementation

**My implementation (as submitted):**

```js
const result = new Promise((resolve, reject) => {
  reject(new Error("Service unavailable"));
});

result
  .then(value => console.log("Success:", value))
  .catch(error => console.log(error.message));
```

**Expected output:**

```text
Service unavailable
```

**Mentor review:**

Correct implementation. The Promise executor runs immediately and calls `reject()`, settling the Promise as rejected. The success callback passed to `.then()` is skipped. The rejection handler in `.catch()` receives the `Error` object and prints its `message`.

**Good practice noted:** Rejected with an `Error` object rather than a plain string. This preserves useful debugging information, including a stack trace.

**Execution evidence:** The code is syntactically and conceptually correct. Actual local Node.js execution output has not yet been reported.

**Review status:** Task 4C passed by code review; run it locally and confirm the output to complete execution evidence.

## Task 5 — async/await and the caller

**My initial prediction (as submitted):**

```text
Outside: before
Outside: after
Inside: start
```

**Review:** The prediction is partially correct. `Outside: before` is first, and `Outside: after` appears before the timer finishes. However, `Inside: start` actually runs synchronously when `runTask()` is called, before control returns to the caller.

**Correct output:**

```text
Outside: before
Inside: start
Outside: after
Inside: Timer finished
Result: Task complete
```

**Execution trace:**
1. Global code prints `Outside: before`.
2. Calling `runTask()` begins executing its body immediately.
3. It prints `Inside: start`.
4. `pause()` creates a Promise and schedules a timer. At `await`, only the current async function suspends.
5. Control returns to the caller, which prints `Outside: after`.
6. When the timer resolves the Promise, `runTask()` resumes and prints `Inside: Timer finished`.
7. The async function returns `"Task complete"`, fulfilling `taskResult`; its `.then()` callback prints `Result: Task complete`.

**Key rule:** An async function executes synchronously until it reaches its first `await`. The await suspends that async function while the caller continues.

**Mentor review:** The learner correctly understood that the caller continues without waiting for the timer. The missing detail was that the async function's body begins immediately and runs up to the first `await`.

**Remaining questions to answer:**
- Does `runTask()` pause the entire JavaScript program at `await`?
- What does `runTask()` return to its caller?
- Why does `"Outside: after"` appear before `"Inside: Timer finished"`?

**Execution evidence:** Local Node.js output has not yet been reported.

## Task 6 — Tiny asynchronous workflow

**My implementation (as submitted):**

```js
function wait(ms) {
  return new Promise(resolve => setTimeout(resolve, ms));
}

const getWelcomeMessage = async (name) => {
  console.log("preparing message...");
  await wait(300);
  try {
    if (!name) {
      throw new Error("Name is required");
    }
  } catch (error) {
    console.error(error.message);
    return "Error: Name is required";
  }
  return `Welcome, ${name}!`;
};

getWelcomeMessage("Saurav").then(message => console.log(message));
```

**Mentor review — what is correct:**
- `wait(ms)` returns a Promise and uses `setTimeout` to call `resolve` later without blocking the JavaScript thread.
- `getWelcomeMessage` is an async function.
- It uses `await wait(300)` to suspend its own continuation while the timer is pending.
- It returns a personalized message.
- The caller uses `.then()` to receive and print the fulfilled value.

**Expected output for the supplied call:**

```text
preparing message...
Welcome, Saurav!
```

The message appears after the timer delay. The capitalization and punctuation differ slightly from the assignment's sample output, but the behavior is correct.

**Important error-handling refinement:**

The current `catch` catches the validation error and returns an ordinary string. That means the async function's Promise is fulfilled with the string `"Error: Name is required"`; it is not rejected. Also, `await wait(300)` is outside the `try` block, so a rejection from `wait()` would not be caught by that internal `catch`.

A clearer pattern is to let the function throw and handle the rejected Promise at the caller:

```js
function wait(ms) {
  return new Promise(resolve => setTimeout(resolve, ms));
}

async function getWelcomeMessage(name) {
  console.log("Preparing message");

  if (!name) {
    throw new Error("Name is required");
  }

  await wait(300);
  return `Welcome, ${name}`;
}

async function main() {
  try {
    const message = await getWelcomeMessage("Saurav");
    console.log(message);
  } catch (error) {
    console.error(error.message);
  }
}

main();
```

This demonstrates both Promise outcomes correctly:
- With a valid name, `getWelcomeMessage()` returns a fulfilled Promise carrying the welcome message.
- With a missing name, throwing an Error causes its Promise to reject; the caller's `catch` handles it.

**Review status:** Core asynchronous implementation passed. Error-handling approach needs refinement and a test of the rejected path.

**Suggested local tests:**
1. Call `main()` with `"Saurav"`; confirm the welcome message.
2. Call `main()` with an empty string; confirm `Name is required` is handled without an unhandled rejection.
3. Confirm that `wait(300)` does not block the caller from executing other synchronous work.

## Reflection

1. Difference between `console.log()` and `return`:

   TODO

2. What does an `async` function return?

   TODO

3. What does `await` pause, and what does it not pause?

   TODO

4. Least clear concept and what I will revisit:

   TODO

## Self-review

- [ ] I attempted the predictions before running the code.
- [ ] I recorded actual outputs.
- [ ] I explained mismatches in my own words.
- [ ] I implemented the functions myself.
- [ ] I can explain every line of my implementation.


### Task 1 — Additional type-coercion and evaluation-order check

**Challenge expressions:**

```js
console.log("10" + 5 + 2);
console.log("10" - 5 + 2);
console.log(10 + 5 + "2");
```

**Saurav's predictions:** `1052`, `7`, `152`.

**Review:** All three predictions are correct.

**Expected values and types:**

| Expression | Expected value | Result type |
|---|---|---|
| `"10" + 5 + 2` | `"1052"` | `string` |
| `"10" - 5 + 2` | `7` | `number` |
| `10 + 5 + "2"` | `"152"` | `string` |

**Reasoning:**
- Expressions are evaluated left to right.
- In the first expression, the first `+` concatenates to create `"105"`, then the next `+` concatenates to create `"1052"`.
- In the second expression, `-` coerces `"10"` to the number `10`; subtraction gives `5`, then numeric addition gives `7`.
- In the third expression, numeric addition gives `15`, then `15 + "2"` concatenates to `"152"`.

**Evidence note:** These are confirmed correct predictions. Actual local Node.js execution output has not yet been reported.

**Task 1 review status:** Conceptual follow-up passed. Initial `"12" + 8` prediction was corrected through review; the learner then correctly handled all three left-to-right coercion examples. Run the snippets locally and record actual output to finish the evidence.


### Task 3 — Callback follow-up exercise

Example:

```js
function sayHello() {
  console.log("Hello Saurav");
}

setTimeout(sayHello, 1000);
console.log("End");
```

**Learner answers:**
1. Predicted output order: `End`, then `Hello Saurav`.
2. Identified `sayHello` as the callback.
3. Explained that `sayHello` is passed as a function reference rather than invoked immediately.

**Review:** All three answers are correct.

**Key distinction:**
- `sayHello` refers to the function and passes it to `setTimeout`.
- `sayHello()` invokes the function immediately and passes its return value. In this example, that return value is `undefined`, not a callback function.

**Review status:** The learner correctly identified callback function reference vs immediate invocation. Local execution output for the original Task 3 snippet has not yet been reported.


### Task 5 — async function return value check

**Learner answer:** Chose **B** — `runTask()` returns a Promise that will eventually fulfil with `"Task complete"`. Explanation: `runTask` uses async/await, which the learner described as a modern way to write Promises.

**Review:** Correct choice. Refinement: an `async` function always returns a Promise. The `async` keyword does not merely decorate a Promise; it defines the function's return behavior. A normal returned value is wrapped in a fulfilled Promise. An uncaught error/throw causes the returned Promise to reject. `await` is syntax for pausing the async function until a Promise settles and then obtaining its fulfilment value (or throwing on rejection).

Equivalent simplified example:

```js
async function runTask() {
  return "Task complete";
}

// Conceptually equivalent:
function runTask() {
  return Promise.resolve("Task complete");
}
```

**Review status:** Correct choice and developing explanation. Continue reinforcing the difference between the `async` function's Promise return and the value eventually carried by that Promise.


### Task 5 — Follow-up: what pauses at await?

**Learner explanation (as submitted):**

> runTask() - this will pause because then the pause() calls -setTimeout. outside:after executes before inside:timer finished because of the synchronous nature of JS it makes the program wait for runTask but simultaneously it continues to execute the other tasks.

**Mentor review:**

The learner correctly recognized that `runTask()` suspends and that the caller continues. The causal explanation needed refinement:

- Calling `runTask()` starts executing its body immediately and synchronously, up to the first `await`.
- `await pause()` suspends only the current async function (`runTask`) while the Promise is pending.
- The caller is not blocked or made to wait for `runTask`; it continues with the next statement and prints `Outside: after`.
- When the timer fulfils the Promise, the suspended async function is scheduled to resume and later prints `Inside: Timer finished`.

**Correct mental model:** `await` pauses the current async function, not the whole JavaScript program. JavaScript executes synchronously until it reaches the `await`; then the caller can continue while the awaited operation is pending.

**Review status:** Core behavior understood with a wording/causality correction. Continue with one small independent output trace to reinforce the rule.


### Task 5 — Final mini-check: already-fulfilled Promise at await

**Challenge:**

```js
async function first() {
  console.log("1");
  await Promise.resolve();
  console.log("2");
}

console.log("A");
first();
console.log("B");
```

**Learner prediction:** `A`, `B`, `1`, `2`.

**Correct output:**

```text
A
1
B
2
```

**Mentor explanation:**
- Global code prints `A`.
- Calling `first()` starts executing its body synchronously, so it prints `1` before returning to the caller.
- `await Promise.resolve()` suspends the remainder of `first()` and schedules its continuation as a microtask. This happens even though the Promise is already fulfilled.
- The caller resumes and prints `B`.
- The microtask resumes `first()`, which prints `2`.

**Key distinction reinforced:** An async function runs synchronously until its first `await`; code after the `await` resumes asynchronously, even for an already-fulfilled Promise.

**Review status:** The earlier await/caller concept is developing. This mini-check identified a remaining misconception about code before the first `await`; revisit with one more short trace before treating Task 5 as fully understood.


### Task 5 — Explaining why code before and after await runs at different times

**Learner's explanation (as submitted):**

> because first() calls the first which will immediatly executes the 1 and then await wait for the promise to resolve hence the program pauses this section and goes to execute the other log and then come back to this function again

**Mentor review:** Correct core explanation. Calling `first()` starts the async function immediately, so `console.log("1")` runs synchronously. At `await`, only the remaining part of `first()` is suspended; the caller continues and prints `B`. When the awaited Promise settles, the continuation is scheduled as a microtask and later resumes to print `2`.

**Subtle point:** In this particular example, `Promise.resolve()` is already fulfilled. Nevertheless, `await` still suspends the rest of the async function and schedules its continuation as a microtask. It does not continue inline before the caller's synchronous `console.log("B")`.

**Expected output:**

```text
A
1
B
2
```

**Review status:** Learner correctly explained why `1` runs before `B` and `2` runs after `B`. The microtask scheduling detail has been introduced for deeper understanding.


**Learner process note:** Saurav reported that he completed the Task 6 implementation with help from editor autocomplete. This is valid tool-assisted development practice. The implementation should be considered autocomplete-assisted rather than fully typed independently. The learning objective remains to understand each line, validate both success and failure paths, and be able to modify/debug the implementation without relying on suggestions.


**Mentor rating for Task 6:** **7/10**

| Area | Score |
|---|---:|
| Promise-based `wait()` implementation | 9/10 |
| Correct use of `async/await` | 9/10 |
| Returning the welcome message | 10/10 |
| Error handling | 5/10 |
| Testing and validation evidence | 6/10 |

**Reason for the score:** The Promise-based delay, async function, await usage, and successful return path are implemented correctly. The main weakness is the error path: the local catch logs the error and returns an ordinary string, so the async function fulfils rather than rejects; the caller's `.then()` will then print that returned error string as well. The catch also does not include the awaited `wait(300)` operation. The learner has not yet submitted evidence of running both success and failure tests or independently explaining each line.

**Autocomplete note:** No deduction for using editor autocomplete. The score reflects the solution's behavior and demonstrated understanding, not whether every character was typed manually.

**Next improvement to reach 9–10/10:** Use one consistent error-handling strategy (prefer throwing from `getWelcomeMessage` and catching at the caller), then run success and failure tests and explain the flow.


---

## Overall Day 1 Assignment Review

**Mentor score: 7/10**  
**Assessment type:** Formative review based on submitted answers, explanations, code and follow-up checks. This is not a standardized test score.

### Topic-level assessment

| Topic | Score | Evidence / next step |
|---|---:|---|
| Variables, data types and coercion | 7/10 | Initial string-concatenation prediction needed correction; later correctly predicted three left-to-right coercion examples. |
| Functions, parameters and return | 8/10 | Correctly traced return behavior and identified parameters/arguments; implementation needed a local variable declaration and requested test cases. |
| Synchronous vs asynchronous execution | 7/10 | Correct initial timer output and callback reference exercise; local execution evidence for the original snippet not reported. |
| Promise states and settlement | 8/10 | Understood first settlement wins and wrote a correct rejection handler; refined fulfilled/rejected terminology and distinction between calling reject and changing an already-settled Promise. |
| Callbacks | 8/10 | Initially unsure of callback; then correctly identified callback reference and distinguished `sayHello` from `sayHello()`. |
| async/await and execution order | 6/10 | Initial trace missed synchronous code before the first await; later explained caller continuation and microtask behavior after guided correction. Needs spaced practice. |
| Asynchronous workflow implementation | 7/10 | Built a Promise-based delay and async welcome function with autocomplete assistance; error handling returned an error string rather than rejecting, and both success/failure paths still need execution evidence. |

### Demonstrated strengths

- Can explain the basic roles of parameters, arguments, and return values.
- Can reason about Promise fulfilment/rejection and the first-settlement-wins rule after correction.
- Correctly identifies a callback function reference and distinguishes passing a function from invoking it.
- Can assemble a small asynchronous workflow using `Promise`, `setTimeout`, `async`, and `await`.

### Main revision priorities

1. Trace the exact order of synchronous statements before and after the first `await`, including already-fulfilled Promises and microtask continuation.
2. Distinguish returning an ordinary error string (fulfilled Promise) from throwing/rejecting (rejected Promise).
3. Practise modifying and debugging the Task 6 workflow, including success and failure tests. Autocomplete use is recorded as tool-assisted work and was not penalized.

### Evidence limitations

Some tasks were evaluated from predictions and code review rather than reported local Node.js runs. Specifically, local execution output was not reported for the original Task 1 coercion snippets, Task 2A/2B test cases, Task 3, Task 4B/4C, Task 5, and Task 6 success/failure tests. The score reflects demonstrated reasoning and submitted code, not verified execution of every snippet.

### Recommended next step

Before or during Day 3 spaced recall, revisit one small exercise each on:
- synchronous code before the first `await`;
- the Promise microtask continuation;
- returning versus throwing an error from an async function.

**Overall verdict:** Good foundation and meaningful progress. Keep using autocomplete, but make sure you can explain, test, and change every line of code you accept.
