# Phase 1: Programming Fundamentals

## Topics

- Variables

- Constants

# Constants (`const`)

> Understanding constants helps you write safer, more predictable
> JavaScript code.

------------------------------------------------------------------------

# Learning Objectives

By the end of this lesson you will be able to:

-   Understand what a constant is.
-   Explain the difference between variables and constants.
-   Know when to use `const`.
-   Understand why `const` improves code quality.
-   Learn common mistakes with constants.

------------------------------------------------------------------------

# What is a Constant?

A **constant** is a named value whose **binding cannot be reassigned**
after it has been created.

In JavaScript, constants are declared using the `const` keyword.

``` javascript
const PI = 3.14159;
```

Here:

-   Name: `PI`
-   Value: `3.14159`

The identifier `PI` cannot later be assigned to a different value.

------------------------------------------------------------------------

# Why Do We Need Constants?

Some values should never change during program execution.

Examples:

-   PI
-   Country codes
-   Tax rate (for a given calculation)
-   API base URL
-   Application name
-   Maximum file size
-   Days in a week

Using constants prevents accidental changes.

------------------------------------------------------------------------

# Variable vs Constant

  Variable (`let`)         Constant (`const`)
  ------------------------ -------------------------------------
  Can be reassigned        Cannot be reassigned
  Use when value changes   Use when value should stay the same

Example:

``` javascript
let score = 10;
score = 20; // ✅

const PI = 3.14;
// PI = 3.14159; ❌ TypeError
```

------------------------------------------------------------------------

# How Does `const` Work?

Conceptually:

``` text
PI ───► 3.14159
```

The binding between `PI` and its value cannot point somewhere else.

------------------------------------------------------------------------

# Important Note About Objects

`const` prevents **reassignment**, not **mutation**.

``` javascript
const user = {
  name: "Malaika"
};

user.name = "Sara"; // ✅ Allowed

// user = {}; ❌ Not allowed
```

The object itself can change, but the variable cannot reference a
different object.

------------------------------------------------------------------------

# Real-World Analogy

Imagine a classroom seat permanently assigned to Roll Number 1.

-   The seat number stays the same.
-   The student can keep books or remove books from the desk.
-   But Roll Number 1 cannot be assigned to another seat.

------------------------------------------------------------------------

# When Should You Use `const`?

Use `const` by default.

Only use `let` if you know the value needs to change.

This is a common professional practice.

------------------------------------------------------------------------

# Best Practices

-   Prefer `const` whenever possible.
-   Use descriptive names.
-   Write true constants in uppercase if they are global configuration
    values.

Example:

``` javascript
const MAX_LOGIN_ATTEMPTS = 5;
const API_BASE_URL = "https://api.example.com";
```

------------------------------------------------------------------------

# Common Mistakes

❌ Thinking `const` makes objects immutable.

❌ Using `let` for values that never change.

❌ Trying to reassign a constant.

------------------------------------------------------------------------

# Interview Questions

1.  What is a constant?
2.  Difference between `let` and `const`.
3.  Can a `const` object be modified?
4.  Why should developers prefer `const`?
5.  What happens if you reassign a constant?

------------------------------------------------------------------------

# Practice Questions

1.  Create a constant for PI.
2.  Create a constant for your country.
3.  Create a constant API URL.
4.  Create a constant tax rate.
5.  Create a constant object and update one property.
6.  Try reassigning a constant and observe the error.
7.  Explain why the error occurs.
8.  Identify five values in a shopping app that should be constants.
9.  Identify five values in a game that should be constants.
10. Rewrite code using `const` wherever possible.

------------------------------------------------------------------------

# Mini Assignment

Choose any application (Bank, Hospital, Portfolio, Game, E-commerce).

List **15 values** that should be declared using `const` and explain why
each should not change.

------------------------------------------------------------------------

# Key Takeaways

-   `const` creates a binding that cannot be reassigned.
-   Prefer `const` by default.
-   Use `let` only when re#  Operators

> Operators are symbols that tell JavaScript to perform operations on
> values and variables.

------------------------------------------------------------------------

# Learning Objectives

By the end of this lesson you will be:

-   Understand what operators are.
-   Learn the major categories of JavaScript operators.
-   Know when to use each operator.
-   Avoid common mistakes.
-   Build logical thinking using operators.

------------------------------------------------------------------------

# What is an Operator?

An operator is a symbol that performs an operation on one or more values
(called operands).

Example:

``` javascript
let sum = 10 + 5;
```

-   `10` and `5` are operands.
-   `+` is the operator.

------------------------------------------------------------------------

# Types of Operators

1.  Arithmetic Operators
2.  Assignment Operators
3.  Comparison Operators
4.  Logical Operators
5.  Increment & Decrement
6.  String Operators
7.  Conditional (Ternary) Operator
8.  Nullish Coalescing (`??`)
9.  Optional Chaining (`?.`)
10. Type Operators

------------------------------------------------------------------------

# 1. Arithmetic Operators

  Operator   Meaning          Example
  ---------- ---------------- ----------
  \+         Addition         5 + 3
  \-         Subtraction      5 - 3
  \*         Multiplication   5 \* 3
  /          Division         10 / 2
  \%         Remainder        10 % 3
  \*\*       Exponent         2 \*\* 3

``` javascript
let a = 10;
let b = 3;

console.log(a + b);
console.log(a % b);
console.log(a ** 2);
```

------------------------------------------------------------------------

# 2. Assignment Operators

``` javascript
let x = 10;

x += 5;
x -= 2;
x *= 3;
x /= 2;
```

  Operator   Equivalent
  ---------- ----------------
  +=         x = x + value
  -=         x = x - value
  \*=        x = x \* value
  /=         x = x / value
  %=         x = x % value

------------------------------------------------------------------------

# 3. Comparison Operators

Return either `true` or `false`.

``` javascript
10 > 5
10 < 5
10 >= 5
10 <= 5
10 == "10"
10 === "10"
10 != 5
10 !== "10"
```

## Important

Use `===` instead of `==` because it compares both value and type.

------------------------------------------------------------------------

# 4. Logical Operators

  Operator   Meaning
  ---------- ---------
  &&         AND
             
  !          NOT

Example:

``` javascript
let age = 20;
let hasID = true;

console.log(age >= 18 && hasID);
```

------------------------------------------------------------------------

# 5. Increment & Decrement

``` javascript
let count = 5;

count++;
count--;

++count;
--count;
```

Understand the difference between:

``` javascript
count++
++count
```

(Postfix vs Prefix)

------------------------------------------------------------------------

# 6. String Operator

``` javascript
let first = "Hello";
let second = "World";

console.log(first + " " + second);
```

------------------------------------------------------------------------

# 7. Ternary Operator

``` javascript
let age = 20;

let result = age >= 18 ? "Adult" : "Minor";
```

------------------------------------------------------------------------

# 8. Nullish Coalescing

``` javascript
let username = null;

console.log(username ?? "Guest");
```

Returns the right value only if the left side is `null` or `undefined`.

------------------------------------------------------------------------

# 9. Optional Chaining

``` javascript
const user = {};

console.log(user.address?.city);
```

Prevents errors when nested properties don't exist.

------------------------------------------------------------------------

# 10. Type Operators

``` javascript
typeof 10;
typeof "Hello";
typeof true;
```

Useful for checking data types.

------------------------------------------------------------------------

# Real-World Example

Online Shopping

Input: - Product Price = 100 - Quantity = 2 - Discount = 10%

Process:

``` javascript
let total = 100 * 2;
let finalPrice = total - total * 0.10;
```

Output:

180

------------------------------------------------------------------------

# Common Mistakes

-   Using `==` instead of `===`.
-   Confusing `=` with `===`.
-   Forgetting operator precedence.
-   Misunderstanding `count++` vs `++count`.

------------------------------------------------------------------------

# Best Practices

-   Prefer `===` and `!==`.
-   Use parentheses to improve readability.
-   Keep expressions simple.
-   Don't combine too many operators in one line.

------------------------------------------------------------------------

# Interview Questions

1.  What is an operator?
2.  Difference between `==` and `===`?
3.  Explain `&&` and `||`.
4.  Difference between postfix and prefix increment?
5.  What does `??` do?
6.  What is optional chaining?

------------------------------------------------------------------------

# Practice Questions

1.  Add two numbers.
2.  Find the remainder.
3.  Calculate area of a rectangle.
4.  Check if a number is even.
5.  Compare two numbers.
6.  Check voting eligibility.
7.  Join first and last name.
8.  Use a ternary operator for grades.
9.  Use `typeof` on five values.
10. Build a simple calculator using operators.

------------------------------------------------------------------------

# Mini Project

Create a **Simple Calculator** that supports:

-   Addition
-   Subtraction
-   Multiplication
-   Division
-   Modulus
-   Exponent

------------------------------------------------------------------------

# Key Takeaways

-   Operators perform actions on values.
-   Arithmetic operators calculate.
-   Comparison operators return booleans.
-   Logical operators combine conditions.
-   Prefer `===` over `==`.
-   Learn operator precedence for complex expressions.

------------------------------------------------------------------------

# Next Lesson

Data Types in JavaScript
assignment is required.
-   `const` does not make objects immutable.
-   Using `const` reduces accidental bugs.

------------------------------------------------------------------------

# Next Lesson

`let` vs `var` vs `const` --- Scope, Hoisting, and Modern JavaScript
Best Practices
  
- Data types
- Operators

  
- Expressions

  # Expressions

> Expressions are one of the most fundamental concepts in JavaScript.
> Almost every line of code you write contains an expression.

------------------------------------------------------------------------

# Learning Objectives

By the end of this lesson you will be able to:

-   Understand what an expression is.
-   Differentiate between expressions and statements.
-   Identify different kinds of expressions.
-   Understand how JavaScript evaluates expressions.
-   Write cleaner and more predictable code.

------------------------------------------------------------------------

# What is an Expression?

An **expression** is any piece of JavaScript code that **produces
(evaluates to) a value**.

In simple words:

> **If JavaScript can calculate it and produce a result, it is an
> expression.**

Example:

``` javascript
10 + 5
```

This evaluates to:

``` text
15
```

Therefore, it is an expression.

------------------------------------------------------------------------

# Everyday Analogy

Think of a calculator.

You type:

``` text
20 + 30
```

The calculator gives:

``` text
50
```

The entire calculation is an expression because it produces a value.

------------------------------------------------------------------------

# Examples of Expressions

## Number Literal

``` javascript
100
```

Produces:

``` text
100
```

------------------------------------------------------------------------

## String Literal

``` javascript
"Hello"
```

Produces:

``` text
"Hello"
```

------------------------------------------------------------------------

## Boolean

``` javascript
true
```

Produces:

``` text
true
```

------------------------------------------------------------------------

## Arithmetic Expression

``` javascript
5 * 10
```

Produces:

``` text
50
```

------------------------------------------------------------------------

## Variable Expression

``` javascript
let age = 20;

age
```

Produces:

``` text
20
```

------------------------------------------------------------------------

## Function Call Expression

``` javascript
Math.max(10, 20)
```

Produces:

``` text
20
```

------------------------------------------------------------------------

# Assignment Expression

``` javascript
let score = 95;
```

The assignment itself is an expression that assigns a value.

------------------------------------------------------------------------

# Expression vs Statement

## Expression

Produces a value.

Example:

``` javascript
10 + 5
```

Value:

``` text
15
```

------------------------------------------------------------------------

## Statement

Performs an action.

Example:

``` javascript
if (age >= 18) {
    console.log("Adult");
}
```

The `if` statement controls program flow. It does not itself evaluate to
a useful value.

------------------------------------------------------------------------

# Types of Expressions

-   Arithmetic
-   String
-   Logical
-   Comparison
-   Assignment
-   Conditional (Ternary)
-   Function Call
-   Object Literal
-   Array Literal

------------------------------------------------------------------------

# Expression Evaluation

``` javascript
10 + 5 * 2
```

JavaScript follows operator precedence.

Steps:

``` text
5 * 2 = 10
10 + 10 = 20
```

Final value:

``` text
20
```

------------------------------------------------------------------------

# Real-World Example

Shopping App

``` javascript
const price = 200;
const quantity = 3;

const total = price * quantity;
```

Expression:

``` javascript
price * quantity
```

Produces:

``` text
600
```

------------------------------------------------------------------------

# Common Mistakes

-   Confusing expressions with statements.
-   Ignoring operator precedence.
-   Writing overly complex expressions.
-   Assuming every line is an expression.

------------------------------------------------------------------------

# Best Practices

-   Keep expressions simple.
-   Use parentheses when needed.
-   Split long expressions into smaller parts.
-   Choose descriptive variable names.

------------------------------------------------------------------------

# Interview Questions

1.  What is an expression?
2.  Difference between an expression and a statement?
3.  Give five examples of expressions.
4.  Does an `if` statement return a value?
5.  Why are expressions important?

------------------------------------------------------------------------

# Practice Questions

1.  Write five arithmetic expressions.
2.  Write three string expressions.
3.  Create a logical expression.
4.  Create a comparison expression.
5.  Create an assignment expression.
6.  Create a ternary expression.
7.  Evaluate `10 + 5 * 3`.
8.  Write an expression using variables.
9.  Write an expression using `Math.max()`.
10. Identify expressions in a small JavaScript program.

------------------------------------------------------------------------

# Mini Assignment

Create a simple shopping bill.

Store:

-   Product price
-   Quantity
-   Tax rate

Use expressions to calculate:

-   Subtotal
-   Tax
-   Final Total

------------------------------------------------------------------------

# Key Takeaways

-   Expressions always produce a value.
-   Statements perform actions.
-   JavaScript evaluates expressions before using their results.
-   Understanding expressions makes debugging and reading code easier.

------------------------------------------------------------------------

# Next Lesson

Statements and Control Flow

- Conditions
- Loops
- Functions
- Input/output thinking
- Debugging basics
