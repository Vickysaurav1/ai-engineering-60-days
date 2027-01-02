# Day 4 — TypeScript: Catching Mistakes Before Runtime

## Starting point
Day 3 is complete for the synchronous-versus-timer foundation. The learner correctly traced synchronous statements and a timer callback, and explained why the timer cannot interrupt the current synchronous sequence. Day 4 begins a new topic gently. Do not assume TypeScript syntax or compiler knowledge.

## Objective
Understand the central purpose of TypeScript: it can identify certain incorrect uses of values before the program runs.

## Why it matters
In enterprise applications, values cross boundaries: forms, APIs, databases, and UI components. A value may be missing or have an unexpected shape. TypeScript helps make assumptions visible and catches many mismatches during development rather than waiting for a user to encounter a runtime bug.

## Analogy
Imagine a parcel sorting centre. A label says a parcel contains a book, but the parcel actually contains a glass bottle. JavaScript may let the parcel move through until a step tries to use it as a book. TypeScript is like a label-checking process before dispatch: it checks whether the declared expectations and the way the parcel is used agree. It cannot inspect every real-world parcel at runtime or guarantee the contents are true.

## Key terms
- **JavaScript (JS):** the language that runs in browsers and in environments such as Node.js.
- **Type:** a description of what kind of value something is and what operations are valid for it, such as string or number.
- **TypeScript (TS):** JavaScript plus a static type system and development tooling.
- **Static type-checking:** checking code for type-related inconsistencies before executing it.
- **Runtime:** the period when the program is actually running.
- **Compile/transpile:** transforming TypeScript source into JavaScript that a runtime can execute. Type annotations are removed from emitted JavaScript.

## First tiny example — JavaScript
```js
const patientName = "Asha";
console.log(patientName.toUpperCase());
```
Here, the value is a string, so `toUpperCase()` is a suitable string operation.

Now imagine a mistaken value:
```js
const patientName = 42;
console.log(patientName.toUpperCase());
```
JavaScript can parse this code, but when it runs, it throws a TypeError because a number does not have the string method `toUpperCase()`.

## TypeScript makes the expectation visible
```ts
const patientName: string = "Asha";
console.log(patientName.toUpperCase());

// Type error: a number cannot be assigned to a string variable.
const anotherName: string = 42;
```
The `: string` part is a **type annotation**. It tells TypeScript the variable is expected to hold a string. The checker can flag the last assignment before the program runs.

## Walkthrough
1. `const patientName` creates a variable binding.
2. `: string` says the expected value type is string.
3. `= "Asha"` assigns a string, so the assignment agrees with the annotation.
4. `toUpperCase()` is available on strings.
5. Assigning `42` to another variable annotated as `string` conflicts with the declared expectation, so TypeScript reports a type error.

Important boundary: TypeScript's checks do not automatically validate data arriving from an API, browser storage, or a user. External data still needs runtime validation. We'll study that later.

## Prediction exercise
Read this TypeScript:
```ts
let age: number = 30;
age = 31;
age = "thirty";
console.log(age);
```
Predict which assignment TypeScript will complain about and why. Don't worry about running a compiler yet.

## Build/modify exercise
After the prediction, change the example so that `age` can validly represent either a number or the text `"not provided"`. We will use this to introduce union types in a later step; for now, explain what changed in the declared expectation.

## Knowledge-check prompts
- What does `: number` communicate to TypeScript?
- Is a TypeScript type error necessarily the same thing as a JavaScript runtime error?
- Does TypeScript by itself validate the actual shape of an API response at runtime?

Ask one at a time in the coaching conversation. Accept “I don't know”; explain, then offer a simpler retry.

## Recap
JavaScript executes the program. TypeScript adds a development-time type checker that catches many mismatches before execution. A type annotation states an expectation; it does not magically change or validate the actual runtime value. TypeScript ultimately emits JavaScript.

## GitHub artifact
This lesson note is the Day 4 learning artifact. Suggested learner exercise commit after review: `learn(day-04): practice basic TypeScript type annotations`.

## Reference
- [Official TypeScript Handbook — The Basics](https://www.typescriptlang.org/docs/handbook/2/basic-types)
- [Official TypeScript Handbook — TypeScript for JavaScript Programmers](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes)


## Scheduled continuation — 2027-01-02

### Distinguish a type-checking error from runtime behavior

For the prediction exercise:
```ts
let age: number = 30;
age = 31;
age = "thirty";
console.log(age);
```

- The first assignment is valid: `30` is a number.
- The second assignment is valid: `31` is also a number.
- The third assignment is the type mismatch: the variable was declared as `number`, but the new value is a string.
- TypeScript reports this during type-checking. A type error is a development-time diagnostic, not itself a JavaScript exception thrown by the running program. Whether a build emits JavaScript despite type errors depends on the project's compiler/build configuration; don't assume a type error is automatically a runtime guard.

**Do not mark the exercise complete yet:** learner response is still pending. The next coaching turn should review the learner's prediction before introducing any new type syntax.
