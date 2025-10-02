# Operators in JavaScript

In JavaScript, an **operator** is a special symbol used to perform an operation on one or more values (operands) to produce a result. Understanding operators is fundamental to writing expressive and functional code, as they are the primary tools for manipulating data.

## 1. Assignment Operators

Assignment operators are used to assign values to variables.

-   **`=` (Assignment):** Assigns the value of the right operand to the left operand.
    ```javascript
    let x = 10; // x is now 10
    ```
-   **`+=` (Addition Assignment):** Adds the right operand to the left operand and assigns the result to the left operand.
    ```javascript
    let a = 5;
    a += 3; // Equivalent to: a = a + 3; (a is now 8)
    ```
-   **`-=` (Subtraction Assignment):** Subtracts the right operand from the left operand and assigns the result.
    ```javascript
    let b = 10;
    b -= 4; // Equivalent to: b = b - 4; (b is now 6)
    ```
-   Other similar operators include `*=`, `/=`, and `%=`.

---

## 2. Arithmetic Operators

These operators perform standard mathematical calculations.

-   **`+` (Addition):** Adds two numbers or concatenates two strings.
    ```javascript
    let sum = 10 + 5; // 15
    let greeting = "Hello" + " " + "World"; // "Hello World"
    ```
-   **`-` (Subtraction):** Subtracts the right operand from the left.
    ```javascript
    let difference = 20 - 8; // 12
    ```
-   **`*` (Multiplication):** Multiplies two numbers.
    ```javascript
    let product = 7 * 6; // 42
    ```
-   **`/` (Division):** Divides the left operand by the right.
    ```javascript
    let quotient = 20 / 4; // 5
    ```
-   **`%` (Modulus):** Returns the remainder of a division.
    ```javascript
    let remainder = 10 % 3; // 1 (10 divided by 3 is 3 with a remainder of 1)
    ```
-   **`++` (Increment):** Increases a number by one.
    ```javascript
    let counter = 5;
    counter++; // counter is now 6
    ```
-   **`--` (Decrement):** Decreases a number by one.
    ```javascript
    let counter2 = 10;
    counter2--; // counter2 is now 9
    ```
-   **`**` (Exponentiation):** Raises the left operand to the power of the right operand (ES6).
    ```javascript
    let power = 2 ** 3; // 8 (2*2*2)
    ```

---

## 3. Comparison Operators

Comparison operators compare two values and return a boolean (`true` or `false`).

-   **`==` (Equal To):** Returns `true` if the operands are equal after type coercion. **(Avoid using this in most cases!)**
    ```javascript
    console.log(5 == "5"); // true (string "5" is coerced to number 5)
    ```
-   **`===` (Strict Equal To):** Returns `true` if the operands are equal **and** of the same type. **(This is the recommended equality check!)**
    ```javascript
    console.log(5 === "5"); // false (number 5 is not the same type as string "5")
    ```
-   **`!=` (Not Equal To):** The opposite of `==`.
    ```javascript
    console.log(5 != "5"); // false
    ```
-   **`!==` (Strict Not Equal To):** The opposite of `===`. **(Recommended)**
    ```javascript
    console.log(5 !== "5"); // true
    ```
-   **`>` (Greater Than), `<` (Less Than)**
    ```javascript
    console.log(10 > 5); // true
    ```
-   **`>=` (Greater Than or Equal To), `<=` (Less Than or Equal To)**
    ```javascript
    console.log(5 >= 5); // true
    ```

---

## 4. Logical Operators

Logical operators are used to combine multiple boolean expressions.

-   **`&&` (Logical AND):** Returns `true` only if **both** operands are true.
    ```javascript
    let isLoggedIn = true;
    let hasPermissions = false;
    console.log(isLoggedIn && hasPermissions); // false
    ```
-   **`||` (Logical OR):** Returns `true` if **at least one** of the operands is true.
    ```javascript
    let isWeekend = true;
    let isHoliday = false;
    console.log(isWeekend || isHoliday); // true
    ```
-   **`!` (Logical NOT):** Reverses the boolean value of its operand.
    ```javascript
    let isEnabled = false;
    console.log(!isEnabled); // true
    ```

---

## 5. Ternary Operator

The ternary (or conditional) operator is a shortcut for the `if...else` statement. It's the only JavaScript operator that takes three operands.

**Syntax:**
```javascript
condition ? expressionIfTrue : expressionIfFalse;
```

**Example:**
```javascript
let age = 20;
let message = (age >= 18) ? "You can vote" : "You cannot vote";

console.log(message); // "You can vote"
```
This is a concise alternative to writing:
```javascript
let message;
if (age >= 18) {
  message = "You can vote";
} else {
  message = "You cannot vote";
}
```