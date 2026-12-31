# Day 3 — JavaScript Async Engineering: What Runs Now, What Runs Later?

## Learner starting point
Saurav has completed Day 2 with guided practice. He has demonstrated function invocation, Call Stack/LIFO, scope, shadowing, and hoisting. Day 1 async/await and Promise behavior should be revisited gently; don't assume mastery from prior guided answers. Autocomplete is an acceptable tool—focus on explaining and testing code.

## Objective
Understand the difference between immediate synchronous statements and work scheduled to happen later. Begin a reliable mental model for JavaScript's asynchronous behavior before moving into event-loop details.

## Why it matters
AI applications often wait for network calls, model responses, databases, or tools. Understanding what keeps running while a request is pending helps build responsive interfaces and reliable server workflows.

## Analogy
Imagine a receptionist at a clinic:
- The receptionist handles the person standing at the desk right now (synchronous work).
- They can book a lab test and give the patient a time estimate (schedule asynchronous work).
- They don't freeze the entire clinic while waiting for the lab result; they help the next person.
- When the result arrives, the receptionist handles the follow-up.

This is only an analogy: JavaScript still executes ordinary code on its main thread in order; scheduling doesn't mean two JavaScript statements run simultaneously.

## Key terms
- **Synchronous:** work runs now, in sequence; the next statement waits for the current statement to finish.
- **Asynchronous:** an operation can arrange for follow-up work to happen later, allowing the current code to continue in the meantime.
- **Call Stack:** the runtime's record of currently executing function calls.
- **Timer callback:** a function scheduled by `setTimeout`; it can run after the delay has elapsed and the runtime is able to process it. The delay is not a guarantee of exact execution time.
- **Event Loop:** the runtime mechanism that coordinates when queued callbacks can run after current synchronous work. We'll deepen this model gradually.
- **Promise:** an object representing a result that may become available later; it can be pending, fulfilled, or rejected.

## Tiny example
```js
console.log("A");

setTimeout(() => {
  console.log("B");
}, 0);

console.log("C");
```

Expected output:
```text
A
C
B
```

## Walkthrough
1. JavaScript executes `console.log("A")` now.
2. `setTimeout` asks the host runtime to schedule the callback. It does not run the callback inline.
3. JavaScript continues to `console.log("C")`.
4. Once the current synchronous work is done and the timer callback can be processed, it prints `B`.

Even a 0 ms timer is not “run this next, immediately.” It means schedule it as soon as the runtime can process it after the relevant delay/queue conditions.

## Build together
Change the timer delay to 500 ms. Add `console.log("D")` immediately after `console.log("C")`. Predict the immediate output first, then the later output. Run it in Node or a browser console and compare.

## Independent exercise
Write a tiny program that:
1. Prints `"Start"`.
2. Schedules a timer that prints `"Later"`.
3. Prints `"End"` immediately after scheduling.
4. Add a comment explaining why the timer's callback doesn't print between Start and End.

No autocomplete restriction. Be ready to explain each line.

## Knowledge-check prompts
- What prints before the timer callback, and why?
- Does `setTimeout(fn, 0)` mean the callback runs immediately before the next line?
- In one sentence: does scheduling a timer pause the whole JavaScript program?

Ask these one at a time in the coaching conversation; don't turn them into a gate or a quiz barrage.

## Recap
JavaScript runs current synchronous statements in order. Scheduling a timer lets the current code continue; the callback runs later when the runtime can process it. The whole program isn't paused while a timer is pending. Next, we'll connect this to Promises and the event loop's queues, carefully distinguishing microtasks from timer callbacks.

## GitHub artifact
Suggested learner artifact: add the independent timer exercise and its observed output to this lesson note after review.
Suggested commit message for learner code: `learn(day-03): trace synchronous code and timer callback`
