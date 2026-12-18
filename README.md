# Learn JavaScript Basics

![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-DOM-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-Styling-1572B6?style=for-the-badge&logo=css3&logoColor=white)

A structured, beginner-to-intermediate code archive and study guide covering core JavaScript fundamentals—from variables, operators, and control flow to objects, array methods, functions, DOM manipulation, and hands-on coding exercises.

---

## Table of Contents

- [Repository Curriculum](#repository-curriculum)
- [Quick Start](#quick-start)
- [Core JavaScript Study Notes](#core-javascript-study-notes)
- [License](#license)

---

## Repository Curriculum

| # | Module | Key Concepts Covered | Files |
| :--- | :--- | :--- | :--- |
| **01** | **[Getting Started](./01-getting-started)** | Console output, basic execution | `hello-world.js` |
| **02** | **[Basics](./02-basics)** | `var`/`let`/`const`, primitive vs. reference types, dynamic typing | `constants.js`, `dynamic-typing.js`, `primitive-type.js`, `reference-type.js`, `variable.js` |
| **03** | **[Operators](./03-operators)** | Arithmetic, assignment, bitwise, comparison, equality (`==` vs `===`), logical & ternary operators | `arithmetic-operators.js`, `assignment-operators.js`, `bitwise-operators.js`, `comparison-operators.js`, `equality-operators.js`, `logical-operators.js`, `ternary-operators.js` |
| **04** | **[Control Flow](./04-control-flow)** | `if...else`, `switch`, `for`, `while`, `do...while`, `for...in`, `for...of` | `do-while-loop.js`, `for-in-loop.js`, `for-loop.js`, `for-of-loop.js`, `if-else-statement.js`, `switch-case.js`, `while-loop.js` |
| **05** | **[Objects](./05-objects)** | Object literals, factory & constructor functions, cloning, enumerating properties | `cloning-object.js`, `constructor-function.js`, `dynamic-nature-of-object.js`, `enumerating-properties.js`, `factory-function.js`, `object.js` |
| **06** | **[Arrays](./06-arrays)** | Adding/removing, searching, `map`, `filter`, `reduce`, `every`, `some`, sorting, spread | `adding-element.js`, `arrow-function.js`, `combine-and-slice-array.js`, `count-occurrence.js`, `emptying-array.js`, `every-and-some-function.js`, `filter-array-element.js`, `finding-element-primitive.js`, `finding-element-reference.js`, `iterating-array-elements.js`, `joining-array.js`, `map-function.js`, `moving-element.js`, `reduce-function.js`, `removing-element.js`, `sorting-array.js`, `spread-operator.js` |
| **07** | **[Functions](./07-functions)** | Declarations vs. expressions, hoisting, closures, `this`, getters/setters, `try...catch` | `area-of-circle.js`, `arguments.js`, `closure.js`, `default-function-parameters.js`, `function-declaration-vs-function-expression.js`, `getter-and-setter.js`, `hoisting.js`, `local-vs-global.js`, `rest-operator.js`, `this-keyword.js`, `try-catch.js`, `var-and-let.js` |
| **08** | **[Exercises](./08-exercises)** | 21 practical coding challenges + interactive HTML/CSS/JS Calculator | `calculate-grade.js`, `calculator.html`, `calculator.js`, `count-truthy.js`, `demerit-points.js`, `even-odd-number.js`, `except-function-array.js`, `factorial-number.js`, `fizz-buzz.js`, `is-landscape-or-portrait.js`, `max-value.js`, `min-max-array-function.js`, `number-pattern.js`, `palindrome.js`, `search-element-array.js`, `show-primes.js`, `show-properties.js`, `show-stars-pattern.js`, `simple-interest.js`, `star-pattern.js`, `sum-function.js`, `sum-of-multiples.js` |

---

## Quick Start

1. **Clone the repository**
   ```bash
   git clone https://github.com/farhan1386/learn-javascript-basics.git
   cd learn-javascript-basics
   ```

2. **Run any JavaScript file with Node.js**
   ```bash
   node 01-getting-started/hello-world.js
   ```

3. **Run the interactive Calculator or browser examples**
   Open `index.html` or `08-exercises/calculator.html` directly in any web browser.

---

## Core JavaScript Study Notes

### 1. What is JavaScript?
JavaScript is a scripting programming language used to make HTML web pages interactive and is natively understood by all modern web browsers. It is a multi-paradigm, prototype-based, object-oriented language.

### 2. What are the Data Types Supported by JavaScript?
JavaScript categorizes data into two main groups:

| Primitives (Value Types) | Reference Types |
| :--- | :--- |
| `String` | `Object` |
| `Number` | `Array` |
| `Boolean` | `Function` |
| `Undefined` | |
| `Null` | |
| `Symbol` & `BigInt` | |

### 3. What are the Ways to Define a Variable in JavaScript?
* **`var`:** Function-scoped variable declaration that allows re-declaration and is hoisted to the top of its scope (e.g., `var a = 10;`).
* **`let`:** Block-scoped variable declaration that allows reassignment (such as loop counters) but cannot be re-declared in the same scope.
* **`const`:** Block-scoped constant declaration whose binding cannot be reassigned after initialization.

### 4. `null` vs. `undefined`
* **`undefined`:** Indicates a variable has been declared but not yet assigned a value (`let x;`). Its type is `undefined`.
* **`null`:** An explicit assignment value representing "no value" or an empty object reference (`let x = null;`).

### 5. Variable Scope
* **Global Scope:** Variables declared outside any function or block are accessible anywhere in the script.
* **Local / Block Scope:** Variables declared inside a function or `{}` block (with `let`/`const`) are accessible only within that scope.

### 6. The `this` Keyword
* Inside an object method, `this` refers to the **owner object**.
* Inside a standalone function, `this` refers to the **global object** (`window` in browsers) or `undefined` in strict mode.

### 7. HTML Attributes vs. DOM Properties
* **Attributes:** Defined in HTML markup to provide initial configuration (e.g., `id`, `type`, `value`).
* **Properties:** Live fields on the parsed DOM object in JavaScript that reflect the current state.

### 8. `var` vs. `let` vs. `const`
```javascript
var count = 10;
var count = 20; // Allowed (function-scoped)

let score = 50;
// let score = 60; // SyntaxError: Identifier 'score' has already been declared

const limit = 100;
// limit = 200; // TypeError: Assignment to constant variable
```

### 9. Callback Functions
A callback is a function passed as an argument into another function to be executed after a task or event completes:

```javascript
function greet(user) {
  console.log("Welcome, " + user);
}

function runWithUser(callback) {
  const userName = "Farhan";
  callback(userName);
}

runWithUser(greet);
```

### 10. Hoisting
JavaScript moves function declarations and `var` declarations to the top of their scope before execution begins:

```javascript
console.log(sayHi("Hello")); // Works due to function hoisting

function sayHi(prefix) {
  return `${prefix} world`;
}
```

### 11. Selecting DOM Elements
* **`getElementById('id')`:** Returns the single element matching the given ID.
* **`getElementsByClassName('class')`:** Returns a live collection of elements with the given class.
* **`getElementsByTagName('tag')`:** Returns elements matching the HTML tag name.
* **`querySelector('selector')`:** Returns the first element matching a CSS selector.

### 12. Including JavaScript in HTML
JavaScript can be added to an HTML document in three ways: **Inline** (inside element event attributes), **Internal** (inside `<script>` tags), and **External** (`<script src="index.js"></script>`).

### 13. Dynamic vs. Static Typing
* **Dynamically Typed (JavaScript):** Type checks happen at runtime; a single variable can hold different types over time.
* **Statically Typed (Java / TypeScript):** Variables are bound to a specific type at compile time.

### 14. Loose Equality (`==`) vs. Strict Equality (`===`)
* **`==` (Loose Equality):** Compares values after performing type coercion (e.g., `"5" == 5` is `true`).
* **`===` (Strict Equality):** Compares both **value and data type** without coercion (e.g., `"5" === 5` is `false`).

### 15. `innerHTML` vs. `innerText`
* **`innerHTML`:** Parses and renders HTML tags inside a string.
* **`innerText`:** Treats everything as plain text without parsing HTML markup.

### 16. `NaN` (Not-a-Number)
`NaN` represents an invalid or unrepresentable numeric result (such as dividing zero by zero or parsing non-numeric text as a number).

### 17. Strict Mode (`"use strict";`)
Enabling `"use strict";` at the top of a script or function enforces stricter parsing and error handling—such as preventing accidental global variables.

---

## License

This project is open source and available under the [MIT License](https://opensource.org/licenses/MIT).