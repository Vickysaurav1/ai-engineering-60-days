# Day 1 Assignment — JavaScript Foundations, Functions, Promises and async/await

**Estimated time:** 60–75 minutes  
**Prerequisites:** Day 1 lesson notes  
**Goal:** Demonstrate that you can reason about values, functions, return values, asynchronous work, Promises, and `async/await` without relying on guesswork.

## How to submit

Create `submissions/day-01-assignment.md` in your local clone. For every prediction task:
1. Write the expected output before running the code.
2. Run the snippet with Node.js.
3. Record the actual output.
4. Explain why it happened. If your prediction was wrong, explain the correction in your own words.

Do not use AI to predict the outputs on your first attempt. You may use a mentor or AI after recording your independent answer and actual run.

---

## Task 1 — Values and types

For each expression, predict both the result and the result's type. Then verify with Node.js.

```js
console.log(12 + 8);
console.log("12" + 8);
console.log("12" - 8);
console.log(typeof 12);
console.log(typeof "12");
console.log(typeof true);
```

In your submission, explain:
- Why does adding a number to a string behave differently from subtracting a number from a numeric string?
- What is the difference between the value `12` and the string `"12"`?

## Task 2 — Functions, parameters, arguments and return

### 2A. Trace the code

Predict the output and explain which lines execute.

```js
function calculateTotal(price, tax) {
  const total = price + tax;
  console.log("Inside:", total);
  return total;
  console.log("This line is after return");
}

const bill = calculateTotal(500, 50);
console.log("Bill:", bill);
```

### 2B. Implement it yourself

Write a function named `calculateDiscountedPrice(price, discount)` that:
- accepts the original price and discount amount as parameters;
- calculates the final price;
- returns the final price;
- does not print from inside the function.

Call it with at least two different inputs and print the returned values from outside the function.

In your explanation, distinguish **parameters**, **arguments**, and the value returned by the function.

## Task 3 — Synchronous versus asynchronous execution

Predict the output order. Do not run the code until you have written your prediction.

```js
console.log("A");

setTimeout(() => {
  console.log("B");
}, 0);

console.log("C");
```

Then answer:
- Why does `B` not appear between `A` and `C`?
- Does the timer make the whole JavaScript program stop and wait?
- What does the callback do?

## Task 4 — Promise behavior

### 4A. Promise states

In your own words, explain the three states of a Promise:
- pending;
- fulfilled;
- rejected.

### 4B. First settlement wins

Predict what this code logs:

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

Explain why the other settlement attempts do or do not change the outcome.

### 4C. Handle a rejected Promise

Write a Promise that rejects with an `Error` containing the message `"Service unavailable"`. Handle the rejection with `.catch()` and print the error message. Make sure your code does not leave an unhandled rejection.

## Task 5 — async/await and the caller

Predict the output order:

```js
function pause() {
  return new Promise(resolve => {
    setTimeout(() => resolve("Timer finished"), 300);
  });
}

async function runTask() {
  console.log("Inside: start");
  const message = await pause();
  console.log("Inside:", message);
  return "Task complete";
}

console.log("Outside: before");
const taskResult = runTask();
console.log("Outside: after");
taskResult.then(value => console.log("Result:", value));
```

Explain:
- Which function pauses at `await`?
- Does the calling code continue while `runTask()` is waiting?
- What does the async function return to its caller?
- What happens if the Promise awaited by `await` rejects?

## Task 6 — Build a tiny asynchronous workflow

Implement the following without using external APIs:

1. Create a function `wait(ms)` that returns a Promise. It should fulfil after the requested number of milliseconds.
2. Create an `async` function named `getWelcomeMessage(name)`.
3. Inside it, log `"Preparing message"`, await `wait(300)`, and return `"Welcome, <name>"`.
4. Call the function and print the returned message.
5. Handle a possible rejection with `try/catch` inside an async entry-point function, or with `.catch()` at the call site.

Your output should make it clear that the caller can continue doing other work while the asynchronous function is waiting.

**Acceptance criteria**
- `wait(ms)` returns a Promise rather than blocking with a synchronous delay.
- `getWelcomeMessage(name)` uses `await` and returns a string.
- The returned message is printed by the caller.
- Errors are handled intentionally.

## Reflection

Answer briefly:
1. What is the difference between `console.log()` and `return`?
2. What does an `async` function return?
3. What does `await` pause, and what does it not pause?
4. Which concept from Day 1 still feels least clear?

## Completion checklist

- [ ] I predicted each output before running it.
- [ ] I recorded actual output and explained any mismatch.
- [ ] I implemented both functions without copying a solution.
- [ ] I can explain Promise states and first-settlement-wins.
- [ ] I can explain why the caller continues while an async function awaits.
- [ ] I can explain my code line by line.

**Definition of done:** You can explain and run every task, including the asynchronous workflow, without needing to copy a finished answer.
