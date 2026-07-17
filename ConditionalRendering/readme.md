# Conditional Rendering

## What is Conditional Rendering?

Conditional rendering is the process of displaying different user interface (UI) elements based on a condition.

Instead of always showing the same content, React allows components to render different JSX depending on the application's state, props, or other conditions.

For example, a website might display a **Login** button when a user is not signed in and a **Logout** button when they are.

---

## Why Use Conditional Rendering?

Many applications need to display different content based on specific conditions.

Conditional rendering is commonly used for:

* Showing loading messages.
* Displaying error messages.
* Showing or hiding components.
* Displaying different content based on user authentication.
* Rendering different UI based on application state.

---

## Using if Statements

An `if` statement can be used to return different JSX.

```jsx
function Greeting({ isLoggedIn }) {
  if (isLoggedIn) {
    return <h1>Welcome back!</h1>;
  }

  return <h1>Please log in.</h1>;
}
```

---

## Using the Ternary Operator

The ternary operator is useful for simple conditions.

```jsx
function Greeting({ isLoggedIn }) {
  return (
    <h1>
      {isLoggedIn ? "Welcome back!" : "Please log in."}
    </h1>
  );
}
```

Syntax:

```jsx
condition ? expression1 : expression2
```

If the condition is true, the first expression is displayed. Otherwise, the second expression is displayed.

---

## Using the Logical AND (`&&`) Operator

The `&&` operator is useful when you only want to display something if a condition is true.

```jsx
function Dashboard({ isAdmin }) {
  return (
    <div>
      <h1>Dashboard</h1>

      {isAdmin && <button>Delete User</button>}
    </div>
  );
}
```

If `isAdmin` is `true`, the button is rendered. If it is `false`, React renders nothing.

---

## Conditional Rendering with Variables

Sometimes it's easier to store the JSX in a variable.

```jsx
function Greeting({ isLoggedIn }) {
  let message;

  if (isLoggedIn) {
    message = <h1>Welcome back!</h1>;
  } else {
    message = <h1>Please log in.</h1>;
  }

  return message;
}
```

---

## Real-Life Analogy

Imagine a movie theater.

* If you have a ticket, you are allowed to enter.
* If you don't have a ticket, you are not allowed inside.

The action depends on a condition.

Conditional rendering works the same way. React decides what to display based on whether a condition is true or false.

---

## Explanation

Conditional rendering allows React components to display different user interfaces based on changing data.

Whenever state or props change, React re-evaluates the condition and renders the appropriate JSX. This enables applications to respond dynamically to user actions and changing data without manually manipulating the DOM.

Different techniques such as `if` statements, ternary operators, and the logical `&&` operator can be used depending on the complexity of the condition.

---

## Key Takeaways

* Conditional rendering displays different UI based on a condition.
* Conditions are often based on state or props.
* Use `if` statements for complex logic.
* Use the ternary operator for simple true/false conditions.
* Use `&&` when you only need to render something if a condition is true.
* Conditional rendering makes React applications dynamic and interactive.
