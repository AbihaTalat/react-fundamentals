# useEffect

## What is useEffect?

`useEffect` is a React Hook that allows you to perform **side effects** in a functional component.

A side effect is any operation that interacts with something outside of the component's rendering process, such as fetching data from an API, setting a timer, updating the document title, or adding event listeners.

By default, React components should only return JSX. When you need to perform additional tasks after rendering, `useEffect` is used.

---

## Why Use useEffect?

`useEffect` is used whenever your component needs to perform actions after it has been rendered.

Some common uses include:

* Fetching data from an API.
* Setting timers or intervals.
* Adding event listeners.
* Updating the browser's document title.
* Synchronizing data with local storage.

---

## Basic Syntax

```jsx
import { useEffect } from "react";

function App() {
  useEffect(() => {
    console.log("Component rendered");
  });

  return <h1>Hello React!</h1>;
}
```

The function inside `useEffect` runs **after** the component renders.

---

## Dependency Array

The second argument of `useEffect` is called the **dependency array**. It controls **when** the effect runs.

### 1. No Dependency Array

```jsx
useEffect(() => {
  console.log("Runs after every render");
});
```

The effect runs after **every render**.

---

### 2. Empty Dependency Array

```jsx
useEffect(() => {
  console.log("Runs only once");
}, []);
```

The effect runs only **once**, when the component is first mounted.

---

### 3. Dependency Array with Values

```jsx
useEffect(() => {
  console.log("Count changed");
}, [count]);
```

The effect runs:

* When the component first renders.
* Whenever `count` changes.

---

## Example: Updating the Page Title

```jsx
import { useState, useEffect } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    document.title = `Count: ${count}`;
  }, [count]);

  return (
    <button onClick={() => setCount(count + 1)}>
      {count}
    </button>
  );
}
```

Each time the button is clicked:

1. The state changes.
2. The component re-renders.
3. `useEffect` runs.
4. The browser tab title updates.

---

## Cleanup Function

Sometimes an effect creates something that should be removed later, such as an event listener or timer.

In those cases, return a cleanup function.

```jsx
useEffect(() => {
  console.log("Component mounted");

  return () => {
    console.log("Component unmounted");
  };
}, []);
```

The cleanup function runs before the component is removed from the page or before the effect runs again (when dependencies change).

---

## Real-Life Analogy

Imagine baking a cake.

* First, you bake the cake (React renders the component).
* After it's baked, you decorate it (the side effect).

Decorating isn't part of baking—it happens afterward.

Similarly, `useEffect` runs **after** React has finished rendering the component.

---

## Explanation

`useEffect` separates rendering from side effects. React first renders the user interface, then executes the effect.

The dependency array tells React when the effect should run. By choosing the correct dependencies, you can control whether the effect runs after every render, only once, or only when specific values change.

This makes `useEffect` the standard way to perform operations such as fetching data, interacting with the browser, or working with external resources.

---

## Key Takeaways

* `useEffect` is used to perform side effects.
* Effects run after a component renders.
* No dependency array → runs after every render.
* Empty dependency array (`[]`) → runs only once.
* Dependencies (`[count]`) → runs whenever those values change.
* Cleanup functions help remove timers, event listeners, or other resources.


| Dependency Array               | Runs When                                           |
| ------------------------------ | --------------------------------------------------- |
| `useEffect(() => {})`          | After every render                                  |
| `useEffect(() => {}, [])`      | Once, after the first render                        |
| `useEffect(() => {}, [count])` | After the first render and whenever `count` changes |
