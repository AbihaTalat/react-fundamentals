# Functional Components

## What are Functional Components?

A functional component is a JavaScript function that returns JSX. It is the most common way to create components in modern React.

Components are the building blocks of a React application. Each component represents a specific part of the user interface and can be reused throughout an application.

For example, a navigation bar, footer, button, or card can each be created as separate components.

---

## Why Use Functional Components?

Instead of writing all the HTML for an application in one file, React allows developers to split the UI into smaller, reusable components.

Benefits of functional components include:

* Reusable and modular code.
* Easier to read and maintain.
* Can receive data through props.
* Can manage data using Hooks such as `useState` and `useEffect`.
* Simpler than class components.

---

## Basic Syntax

```jsx
function Welcome() {
  return <h1>Welcome to React!</h1>;
}

export default Welcome;
```

A component can also be written using an arrow function.

```jsx
const Welcome = () => {
  return <h1>Welcome to React!</h1>;
};

export default Welcome;
```

Both examples create the same component.

---

## Using a Component

Once a component has been created, it can be imported and rendered inside another component.

### Welcome.jsx

```jsx
function Welcome() {
  return <h1>Welcome to React!</h1>;
}

export default Welcome;
```

### App.jsx

```jsx
import Welcome from "./Welcome";

function App() {
  return (
    <div>
      <Welcome />
    </div>
  );
}

export default App;
```

---

## Component Naming Rules

* Component names must begin with a capital letter.
* A component should return JSX.
* Components should represent one logical part of the user interface.
* Each component should have a single responsibility whenever possible.

Correct:

```jsx
function Header() {
  return <h1>My Website</h1>;
}
```

Incorrect:

```jsx
function header() {
  return <h1>My Website</h1>;
}
```

React treats lowercase names as HTML elements instead of components.

---

## Reusing Components

One of React's biggest advantages is component reusability.

```jsx
function Button() {
  return <button>Click Me</button>;
}

function App() {
  return (
    <div>
      <Button />
      <Button />
      <Button />
    </div>
  );
}
```

The same component can be rendered multiple times without rewriting the code.

---

## Real-Life Analogy

Think of building a house.

Instead of building every room from scratch each time, you create separate parts:

*  House

  *  Door
  *  Window
  *  Living Room
  *  Kitchen
  *  Bedroom

Each room has its own purpose, but together they form the complete house.

React works the same way. Small components combine to build a complete application.

---

## Explanation

A functional component is simply a JavaScript function that returns JSX. When React renders a component, it calls that function and displays the JSX it returns.

Components can be reused throughout an application, making code cleaner, more organized, and easier to maintain. Since components are independent, updating one component usually doesn't require changing the rest of the application.

Modern React applications primarily use functional components because they are simpler to write and support Hooks, making them the preferred approach over class components.
