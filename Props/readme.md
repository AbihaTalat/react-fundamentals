# Props

## What are Props?

Props (short for **properties**) are used to pass data from a parent component to a child component. They allow components to receive information and display different content without changing the component itself.

Props make components reusable because the same component can display different data depending on the values it receives.

---

## Why Use Props?

Without props, every component would display the same fixed content.

Props allow us to:

* Pass data between components.
* Reuse components with different values.
* Make components dynamic and flexible.
* Keep code organized and maintainable.

---

## Basic Syntax

### Parent Component

```jsx
function App() {
  return <Greeting name="Abiha" />;
}
```

### Child Component

```jsx
function Greeting(props) {
  return <h1>Hello, {props.name}!</h1>;
}
```

When the `Greeting` component is rendered, the value `"Abiha"` is passed as a prop and displayed on the screen.

---

## Destructuring Props

Instead of writing `props.name`, React developers commonly use **destructuring**.

```jsx
function Greeting({ name }) {
  return <h1>Hello, {name}!</h1>;
}
```

This produces the same result but is cleaner and easier to read.

---

## Passing Multiple Props

A component can receive more than one prop.

### Parent Component

```jsx
function App() {
  return (
    <Student
      name="Abiha"
      age={20}
      university="Bahria University"
    />
  );
}
```

### Child Component

```jsx
function Student({ name, age, university }) {
  return (
    <div>
      <h2>{name}</h2>
      <p>Age: {age}</p>
      <p>{university}</p>
    </div>
  );
}
```

---

## Passing Different Data to the Same Component

The same component can be reused with different values.

```jsx
function App() {
  return (
    <>
      <Greeting name="Ali" />
      <Greeting name="Sara" />
      <Greeting name="Abiha" />
    </>
  );
}
```

Each component displays different data even though the same `Greeting` component is used.

---

## Props are Read-Only

Props should **never** be modified inside the child component.

 Incorrect

```jsx
function Greeting({ name }) {
  name = "John";
}
```

 Correct

```jsx
function Greeting({ name }) {
  return <h1>Hello, {name}!</h1>;
}
```

If data needs to change, it should usually be managed with **state**, not props.

---

## Real-Life Analogy

Think of props as placing an order at a restaurant.

The chef (child component) prepares the meal based on the order you give.

* Parent component → Customer
* Props → Order details
* Child component → Chef

The chef doesn't change the order—they simply use the information they receive.

Similarly, a child component receives props from its parent and uses them to display information.

---

## Explanation

Props are a way for components to communicate. A parent component passes data to a child component by adding attributes when rendering it, similar to passing arguments to a function.

The child component receives those values through its `props` object (or by destructuring) and uses them to render dynamic content. Because props are read-only, they help keep data flowing in one direction—from parent to child—making React applications easier to understand and debug.

---

## Key Takeaways

* Props (properties) pass data from a parent component to a child component.
* They make components reusable and dynamic.
* Props are read-only and should not be modified.
* Destructuring props makes code cleaner and easier to read.
* Props are similar to function arguments—they provide data to a component.
