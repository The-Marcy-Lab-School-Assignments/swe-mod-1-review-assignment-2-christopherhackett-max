# Short Responses

For this short response assignment, aim to write a response with the following qualities (your instructor will give you feedback on these areas):
- [] Addresses all parts of the prompt
- [] Accurately uses relevant technical terminology
- [] Is free of grammar and spelling mistakes (double check with grammarly!)
- [] Uses markdown to enhance readability (preview in VS Code with Command/Control + Shift + V)
- [] Is easy to comprehend

For each prompt below, write your response in the space provided. Aim to answer each prompt in 2-5 concise sentences. Make sure to preview your markdown to check how it is rendered before submitting.

## Prompt 1

Read the following code:

```js
const playlist1 = { name: "My Favorites", songCount: 10 };
const playlist2 = playlist1;
playlist2.songCount = 15;
console.log(playlist1.songCount);
```

Part A: What will be logged to the console? Why?

Part B: How would you modify the code so that reassigning `playlist2.songCount` does NOT affect `playlist1`.songCount? Write the corrected code below your response (we've provided the broken code again for you to fix).

### Response 1

`15` is going to be logged to the console, this is because `playlist2` is defined as `playlist1` and because objects are **reference types** `playlist2` is **referencing the same location in memory** as `playlist1`. So when `playlist2.songCount` is updated to `15`, `playlist1.songCount` is also updated to `15`

I would modify `playlist2` to be a **copy** of `playlist1` instead of the actual object itself.

**Corrected Code:**

```js
// fix this!
const playlist1 = { name: "My Favorites", songCount: 10 };
const playlist2 = {...playlist1};
playlist2.songCount = 15;
console.log(playlist1.songCount);
```

---

## Prompt 2

```js
const students = [
  { name: "Maya", grade: 92, passed: true },
  { name: "Jamal", grade: 78, passed: true },
  { name: "Destiny", grade: 88, passed: true },
  { name: "Marcus", grade: 95, passed: true }
];
```

For each task below, identify which array method (forEach, filter, map, find, or reduce) you would use.

1. You need to get an array containing only students who scored above 85.
2. You need to find the student named "Destiny" and update their grade to 90.
3. You need to calculate the average grade of all students.
4. You need to create an array of strings in the format: "Maya: 92"

### Response 2


1. I would use `students.filter()` to find all students who scored over 85 and return a new array only containing those students. 

2. I would use `students.find()` to **only** find the specified student.

3. I would use `students.reduce()` to add all of the grades then divide by the amount of students then return the result.

4. I would use `students.forEach()` and push a string of each student into an empty array

## Prompt 3

We should expect that the code below prints the array `[ 'A', 'B', 'C', 'D' ]` but an error is thrown when the third line of code is executed.

Explain why this error occurs, how to fix it, and provide a suggestion for how to avoid this error in the future.

```js
const letters = ['a', 'b', 'c', 'd'];
const capitalize = (str) => str.toUpperCase();

const upperCaseLetters = letters.map(capitalize());
// Uncaught TypeError: Cannot read properties of undefined (reading 'toUpperCase')

console.log(upperCaseLetters);
```

### Response 3

The error occurs because `capitalize()` is being **called immediately** instead of passed as a callback to `map`. This executes `capitalize()` with no arguments, returning `undefined`, which `map` then tries to use as a function. Fix it by removing the parentheses `letters.map(capitalize)`. To avoid this in the future, remember that `map`, `filter`, and similar array methods expect a function reference, not a function call.

---

## Prompt 4

Given this code:

```js
const orders = [
  { id: 1, total: 45 },
  { id: 2, total: 23 },
  { id: 3, total: 67 }
];

const grandTotal = orders.reduce((sum, order) => {
  return sum + order.total;
}, 0);
```

- Part A: What will `grandTotal` equal after this code runs?
- Part B: Explain what the `0` at the end of the reduce method does. Why is it important?
- Part C: Walk through what happens in the FIRST iteration of reduce:
    - What is the value of sum?
    - What is the value of order?
    - What gets returned?

### Response 4

A: `grandTotal` will equal `135` 

B: The `0` at the end of reduce is the `initalValue` of `sum` (the `accumulator`). It is important because it makes sure that every element of the array is being processed. If the `initalValue` isn't provided, the first value of the `accumulator` will be set to the first element of the array instead.

C. In the first iteration of reduce the value of `sum` is `0`, the value of `order` is `45`. What gets returned is `sum` (0) plus `order.total` (45). Now `sum` is equal to 45 and in the next iteration it adds the next `order.total`.