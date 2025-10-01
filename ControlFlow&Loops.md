# Control Flow and Loops

## Overview

In JavScript , **ControlFlow** Statements control the order in which code is executed . These statements are Broadly used and **Loops** Allow to repeat steps without rewriting the code multiple Times

This section will cover :

- [Different types of Control Statements](#Different-Control-flow-in-JavaScript)
- [Type of Loops](#Types-of-Loops-in-JavaScript)
- [Control Flow Examples](#Control-Flow-Examples-in-JavaScript)

## What is Control Statements

Control flow statements in JavaScript control the order in which code is executed.
These statements allow you to make decisions, repeat tasks, and jump between parts of a program based on specific conditions.

### Example

```
 To make a function it checks whether it is positive or negative then
 if num  > 0 : positive else negative 
 leave the case of zero
```

## Different Control flow in JavaScript

 Control Flow are divided into different types to use them as their suitable

### 1. JavaScript If Statement

 The if statement executes a block of code only if a specified condition is true.

```javascript
const age = 18;

if (age >= 18) {
    console.log("You are an adult.");
}
```

OutPut : You are an adult;

### 2. JavaScript if...else statement 

The if...else statement provides an alternate block of code to execute if the condition is false.

```javascript
const score = 40;

if (score >= 50) {
    console.log("You passed.");
} else {
    console.log("You failed.");
}
```

OutPut : You Failed

### 3. JavaScript if...else if...else Statement

The if...else if...else statement is used when you want to handle multiple conditions.

```javascript
onst temp = 25;
if (temp > 30) {
    console.log("It's hot.");
} else if (temp >= 20) {
    console.log("It's warm.");
} else {
    console.log("It's cold.");
}
```

OutPut : It's warm

### 4. JavaScript Switch Statement

The switch statement evaluates an expression and executes a block of code based on matching cases. It provides an alternative to long if-else chain.

```javascript
const day = "Monday";
switch (day) {
    case "Monday":
        console.log("Start of the week.");
        break;
    case "Friday":
        console.log("End of the workweek.");
        break;
    default:
        console.log("It's a regular day.");
}
```

OutPut : Start of the week.

### 5. JavaScript Conditional Operator

In some programming languages, a Conditional operator is used to assign a value to a variable based on a condition.

```javascript
let a = 10;
console.log(a === 5 ? "a is equal to 5" : "a is not equal to 5");
```

OutPut : a is not equal to 5

### Uses of Control Flow Statements 

Control flow statements are backbone in programming for

--->Decision-Making: To execute specific blocks of code based on conditions (e.g., if, if...else).

--->Branching: To exit loops or skip iterations (break, continue).

--->Looping: To repeat tasks (for, while, do...while).

--->Switching: To handle multiple conditions effectively (switch).

### Types of Loops in JavaScript

- [JavaScript For Loop](#JavaScript-For-Loop)
- [JavaScript While Loop](#JavaScript-While-Loop)

### JavaScript For Loop

JavaScript for loop is a control flow statement that allows code to be executed repeatedly based on a condition. 
It consists of three parts: initialization, condition, and increment/decrement.

```javascipt
for (statement 1 ; statement 2 ; statement 3){    code here...}
```

--->Statement 1: It is the initialization of the counter. It is executed once before the execution of the code block.

--->Statement 2: It defines the testing condition for executing the code block

--->Statement 3: It is the increment or decrement of the counter & executed (every time) after the code block has been executed.

### Example 1

```javascript
// for loop begins when x=2
// and runs till x <= 4
for (let x = 2; x <= 4; x++) {
    console.log("Value of x:" + x);
}
```

OutPut:
Value of x:2
Value of x:3
Value of x:4

### Example 2

```javascript
let x = 5
for (let i = 1; i <= 10; i++) {
  console.log(x * i); 
}
```

OutPut:
5
10
15
20
25
30
35
40
45
50

### Example 3

```javascript
let arr = [10, 20, 30, 40];
for (let i = 0; i < arr.length; i++) {
  console.log(arr[i]); 
}
```

OutPut:
10
20
30
40

### More Loops in JavaScript

| Loop          | Description                                                                                   |
|---------------|-----------------------------------------------------------------------------------------------|
| `for` loop    | A loop that repeats a block of code a specific number of times based on a conditional expression. |
| `while` loop  | A loop that repeats a block of code as long as a specified condition is true.                  |
| `do-while` loop | A loop that executes a block of code at least once, then repeats the block as long as a specified condition is true. |
| `for...of` loop | Iterates over the values of an iterable object (like arrays, strings, maps, sets, etc.).     |
| `for...in` loop | Iterates over the enumerable properties of an object (including inherited properties).       |


### JavaScript While Loop

The while loop executes a block of code as long as a specified condition is true. In JavaScript,
this loop evaluates the condition before each iteration and continues running as long as the condition remains true.

### Example 1

```javascript
let count = 1;
while (count <= 5) {
  console.log(count);
  count++;
}
```
OutPut:
1
2
3
4
5

### Example 2

```javascript
let arr = [10, 20, 30, 40];
let i = 0;
while (i < arr.length) {
  console.log(arr[i]);
  i++;
}
```

OutPut:
10
20
30
40

### Do-While Loop

A Do-While loop is another type of loop in JavaScript that is similar to the while loop, but with one key difference: the do-while loop guarantees that the block of code inside the loop will be executed at least once, regardless of whether the condition is initially true or false .

### Example 1

```javascript
let count = 1;
do {
  console.log(count);
  count++;
} while (count <= 5);
```

OutPut:
1
2
3
4
5

### Comparison between the while and do-while loop

## While vs Do-While Loop

| While Loop | Do-While Loop |
|------------|---------------|
| It is an entry condition looping structure. | It is an exit condition looping structure. |
| The number of iterations depends on the condition mentioned in the while block. | Irrespective of the condition mentioned in the do-while block, there will a minimum of 1 iteration. |
| The block control condition is available at the starting point of the loop. | The block control condition is available at the endpoint of the loop. |
|Syntax : while (condition) {Code block to b executed } | do {// code block to be executed } while (condition); |

### Control Flow Examples in JavaScript

### Example 1

(Categorize Score into Grades)

```javascript
function categorizeGrade(score) {
    if (score >= 90) {
        console.log("Grade: A");
    } else if (score >= 80) {
        console.log("Grade: B");
    } else if (score >= 70) {
        console.log("Grade: C");
    } else {
        console.log("Grade: D");
    }
}

// Test the function
categorizeGrade(85);  
categorizeGrade(92);  
categorizeGrade(75);
```

Output:
Grade: B
Grade: A
Grade: C

### Example 2

(Identify Weekday or Weekend)

```javascript
function checkDay(day) {
    switch (day) {
        case "Sunday":
            console.log("Weekend");
            break;
        default:
            console.log("Weekday");
    }
}

// Test the function
checkDay("Monday");   
checkDay("Sunday");
```

OutPut:
Weekday
Weekend

### Example 3

(Factorial of a Number)

```javascript
function factorial(n) {
    let result = 1;
    for (let i = 1; i <= n; i++) {
        result *= i;
    }
    return result;
}

// Example usage:
console.log(factorial(5));  
console.log(factorial(0));  
console.log(factorial(1));
```

Output:
120
1
1

### Example 4

(Find All Prime Nu9mbers Between 1 and 20)

```javascript
function findPrimes() {
    
    // Starting from the first prime number
    let num = 2; 
    while (num <= 20) {
        let isPrime = true;
        for (let i = 2; i <= Math.sqrt(num); i++) {
            if (num % i === 0) {
                isPrime = false;
                break;
            }
        }
        if (isPrime) {
            console.log(num);
        }
        num++;
    }
}

// Test the function
findPrimes();
```

OutPut:
2
3
5
7
11
13
17
19

## Test YourSelf Knowledge

1.Which of the follo99w9i9ng i99s NO9T a valid operator conditional statement in JavaScript?

a)if

b)else if

c)switch

d)elseif

2.Which loop always execute at least once , even if the condition is false?

a)for

b)while

c)do...while

d)for...in

## Conclusion

Understanding ControlFlow and Loops is crucial for effective JavaScript programming. Mastery of these concepts will enable you to create dynamic and interactive applications. It enables us to create great functions.
