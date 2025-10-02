# Control Flow in JavaScript: Conditionals and Loops

In any programming language, **control flow** refers to the order in which the computer executes statements in a script. By default, code runs from the first line to the last. However, you can control this flow using conditionals and loops to make your programs dynamic and powerful.

## Conditionals: Making Decisions

Conditionals allow your code to make decisions and execute different blocks of code based on whether a condition is true or false.

### 1. The `if` Statement

The most fundamental conditional is the `if` statement. It executes a block of code only if a specified condition evaluates to **true**.

**Syntax:**
```javascript
if (condition) {
  // Code to execute if the condition is true
}
```

**Example:**
Let's check if a user is old enough to vote.
```javascript
let age = 20;

if (age >= 18) {
  console.log("You are eligible to vote! ✅");
}
```
**Output:**
```
You are eligible to vote! ✅
```
In this example, since `age` (20) is greater than or equal to 18, the message is printed.

---

### 2. The `if...else` Statement

The `if...else` statement provides a secondary block of code to execute if the initial condition is **false**.

**Syntax:**
```javascript
if (condition) {
  // Code to execute if the condition is true
} else {
  // Code to execute if the condition is false
}
```

**Example:**
Let's expand our voting example to handle users who are too young.
```javascript
let age = 16;

if (age >= 18) {
  console.log("You are eligible to vote! ✅");
} else {
  console.log("You are not old enough to vote yet. ❌");
}
```
**Output:**
```
You are not old enough to vote yet. ❌
```

---

### 3. The `else if` Statement

To check multiple conditions in sequence, you can use `else if`.

**Syntax:**
```javascript
if (condition1) {
  // Code for condition1
} else if (condition2) {
  // Code for condition2
} else {
  // Code if no conditions are met
}
```

**Example:**
Let's categorize a grade based on a score.
```javascript
let score = 85;

if (score >= 90) {
  console.log("Grade: A ✨");
} else if (score >= 80) {
  console.log("Grade: B 👍");
} else if (score >= 70) {
  console.log("Grade: C");
} else {
  console.log("Grade: F");
}
```
**Output:**
```
Grade: B 👍
```

---

### 4. The `switch` Statement

The `switch` statement is a cleaner way to handle multiple exact-match conditions on a single value.

**Syntax:**
```javascript
switch (expression) {
  case value1:
    // Code for value1
    break;
  case value2:
    // Code for value2
    break;
  default:
    // Code if no case matches
}
```
**Note:** The `break` keyword is crucial. If omitted, the code will "fall through" and execute the next case's block as well.

**Example:**
Let's determine the day of the week.
```javascript
let day = "Monday";

switch (day) {
  case "Monday":
    console.log("It's the start of the week.");
    break;
  case "Friday":
    console.log("Weekend is almost here!");
    break;
  default:
    console.log("It's a regular day.");
}
```
**Output:**
```
It's the start of the week.
```

---

## Loops: Performing Repetitive Tasks

Loops are used to execute a block of code repeatedly as long as a certain condition is met.

### 1. The `for` Loop

The `for` loop is the most common type of loop. It's ideal when you know how many times you want the loop to run.

**Syntax:**
It has three parts: **initialization**, **condition**, and **final expression**.
```javascript
for (initialization; condition; finalExpression) {
  // Code to execute in each iteration
}
```

**Example:**
Let's count from 1 to 5.
```javascript
for (let i = 1; i <= 5; i++) {
  console.log(`Count: ${i}`);
}
```
**Output:**
```
Count: 1
Count: 2
Count: 3
Count: 4
Count: 5
```

---

### 2. The `while` Loop

A `while` loop executes a block of code as long as its condition remains true. It's best used when you don't know the exact number of iterations beforehand.

**Syntax:**
```javascript
while (condition) {
  // Code to execute
}
```

**Example:**
Let's simulate a countdown.
```javascript
let countdown = 3;

while (countdown > 0) {
  console.log(countdown);
  countdown--; // Don't forget to change the condition variable!
}
console.log("Liftoff! 🚀");
```
**Output:**
```
3
2
1
Liftoff! 🚀
```
**Warning:** Be careful to include logic that eventually makes the condition false, otherwise you'll create an infinite loop!

---

### 3. The `do...while` Loop

This loop is similar to the `while` loop, but it guarantees that the code block is executed **at least once** before the condition is checked.

**Syntax:**
```javascript
do {
  // Code to execute
} while (condition);
```

**Example:**
Let's ask for user input until a valid number is given.
```javascript
let input;
let attempts = 0;

do {
  // In a real scenario, this would be a prompt to the user.
  // We'll simulate it here.
  if (attempts === 0) {
      input = "hello"; // Simulate invalid input first
  } else {
      input = "123"; // Simulate valid input second
  }
  
  console.log(`Processing input: ${input}`);
  attempts++;

} while (isNaN(input)); // isNaN() checks if the value is "Not-a-Number"

console.log("Valid number received!");
```
**Output:**
```
Processing input: hello
Processing input: 123
Valid number received!
```