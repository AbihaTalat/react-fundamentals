# useState

## What is useState?

`useState` is a React Hook that allows functional components to store and update data. This data is called **state**.

State represents information that can change over time, such as a counter value, user input, or a list of tasks. Whenever state changes, React automatically re-renders the component to display the updated information.

---

## Why Use useState?

Without `useState`, components can only display static content.

`useState` allows components to:

* Store changing data.
* Update the user interface automatically.
* Respond to user interactions.
* Create dynamic and interactive applications.

---

## Basic Syntax

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return <h1>{count}</h1>;
}
```

### Understanding the Syntax

```jsx
const [count, setCount] = useState(0);
```

* `count` → Stores the current state value.
* `setCount` → Updates the state.
* `0` → The initial value of the state.

Whenever `setCount()` is called, React updates the state and re-renders the component.

---

## Updating State

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(count + 1)}>
      Count: {count}
    </button>
  );
}
```

Every time the button is clicked:

1. `setCount(count + 1)` updates the state.
2. React re-renders the component.
3. The new value is displayed on the screen.

---

## Multiple State Variables

A component can have more than one state variable.

```jsx
import { useState } from "react";

function User() {
  const [name, setName] = useState("Abiha");
  const [age, setAge] = useState(20);

  return (
    <>
      <h2>{name}</h2>
      <p>{age}</p>
    </>
  );
}
```

Each state variable is independent of the others.

---

## Updating State Based on the Previous Value

When the new state depends on the previous state, use the functional update form.

```jsx
setCount((prevCount) => prevCount + 1);
```

This ensures React always uses the latest state value.

---

## State Can Store Different Types of Data

A state variable can store many types of values.

### String

```jsx
const [name, setName] = useState("Abiha");
```

### Number

```jsx
const [count, setCount] = useState(0);
```

### Boolean

```jsx
const [isLoggedIn, setIsLoggedIn] = useState(false);
```

### Array

```jsx
const [todos, setTodos] = useState([]);
```

### Object

```jsx
const [user, setUser] = useState({
  name: "Abiha",
  age: 20,
});
```

---

## Real-Life Analogy

Think of state as a whiteboard.

* The whiteboard contains the current information.
* Whenever something changes, you erase the old information and write the new one.
* Everyone looking at the whiteboard immediately sees the updated information.

React state works similarly. When the state changes, React updates the user interface to reflect the latest data.

---

## Explanation

The `useState` Hook allows a component to remember information between renders. Instead of using regular variables, which reset every time a component renders, state persists and keeps track of the latest value.

When `setState` (such as `setCount`) is called, React updates the stored value and re-renders the component. During the new render, the updated state is displayed in the user interface.

This automatic update mechanism is what makes React applications interactive and responsive.

---

## Key Takeaways

* `useState` is a Hook used to manage state in functional components.
* State stores data that can change over time.
* Updating state causes React to re-render the component.
* A component can have multiple state variables.
* State can store strings, numbers, booleans, arrays, objects, and more.
* Use the functional update form when the new value depends on the previous state.


## Props vs State

|           Props             |               State          |
|------------------------------------------------------------|
| Passed from parent to child | Managed within the component |
| Read-only                   | Can be updated               |
| Used to pass data           | Used to store changing data  |
| Makes components reusable   | Makes components interactive |