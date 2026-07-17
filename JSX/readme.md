# JSX (JavaScript XML)

## What is JSX?

JSX (JavaScript XML) is a syntax extension for JavaScript that allows developers to write HTML-like code inside JavaScript. It makes React code easier to read and write by combining the structure of HTML with the power of JavaScript.

Although JSX looks like HTML, it is **not HTML**. Before the code runs in the browser, React converts JSX into regular JavaScript.

---

## Why Use JSX?

Writing user interfaces using plain JavaScript can become difficult to read and maintain. JSX provides a cleaner and more intuitive way to describe what the UI should look like.

Benefits of JSX include:

* Easier to read and write.
* Makes UI code more organized.
* Allows JavaScript expressions inside HTML-like syntax.
* Improves developer experience.

---

## JSX Syntax

A simple JSX example:

```jsx
function App() {
  return <h1>Hello, World!</h1>;
}
```

React converts this into JavaScript behind the scenes before rendering it in the browser.

---

## Rules of JSX

### 1. Return a Single Parent Element

Every component must return one parent element.

 Correct

```jsx
function App() {
  return (
    <div>
      <h1>Hello</h1>
      <p>Welcome!</p>
    </div>
  );
}
```

 Incorrect

```jsx
function App() {
  return (
    <h1>Hello</h1>
    <p>Welcome!</p>
  );
}
```

If you don't want an extra `<div>`, you can use a React Fragment.

```jsx
<>
  <h1>Hello</h1>
  <p>Welcome!</p>
</>
```

---

### 2. Close Every Tag

JSX requires every element to be properly closed.

 Correct

```jsx
<img src="logo.png" />
```

```jsx
<input type="text" />
```

 Incorrect

```jsx
<img src="logo.png">
```

---

### 3. Use `className` Instead of `class`

Since `class` is a reserved keyword in JavaScript, React uses `className`.

HTML

```html
<div class="container"></div>
```

JSX

```jsx
<div className="container"></div>
```

---

### 4. JavaScript Goes Inside Curly Braces `{}`

JSX allows JavaScript expressions inside curly braces.

```jsx
const name = "Abiha";

function App() {
  return <h1>Hello, {name}!</h1>;
}
```

You can also use expressions.

```jsx
const age = 20;

<p>Next year you'll be {age + 1}.</p>
```

---

## Embedding Expressions

You can use:

* Variables
* Arithmetic expressions
* Function calls
* Ternary operators

Example:

```jsx
const user = "React";

function greet(name) {
  return `Hello, ${name}!`;
}

function App() {
  return <h1>{greet(user)}</h1>;
}
```

---

## Comments in JSX

Comments are written inside curly braces.

```jsx
function App() {
  return (
    <div>
      {/* This is a JSX comment */}
      <h1>Hello React!</h1>
    </div>
  );
}
```

---

## Explanation

In React, JSX describes what the user interface should look like. When a component returns JSX, React converts it into JavaScript objects using `React.createElement()`. Those objects are then used to build the Virtual DOM, compare changes, and efficiently update the browser.

Although JSX resembles HTML, it is actually JavaScript syntax, which is why JavaScript expressions can be embedded directly using curly braces.
