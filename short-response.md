# Short Response: Intro to React, Components, and useState

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1 — Components and JSX

What is a React component, and what is JSX? Explain how JSX differs from plain HTML. Use a brief code example to support your answer.

**Your answer:**

--- A React component is a reusable piece of code that returns part of a user interface. JSX is a syntax that has various similarities to HTML but is actually JavaScript, allowing you to write UI code easier. In JSX you use `classname` instead of class and you place your JavaScript code inside of {}. 

``` js 
function Greeting() {
  return <h1> hello Gabe!</h1>;
}
```

## Question 2 — The Build Step and Vite

A browser cannot run a `.jsx` file directly. Why not? Explain the role of a build step and what it means to "compile" code in simple terms.

**Your answer:**

--- The browser cannot run a `jsx` file directly because it does not understand JSX syntax, that is why we use a tool like Vite to convert the JSX into regular JavaScript so the browser understands. Compiling means to change the code into a different format that can run. Another addition that Vite adds is that it helps with faster development because it is faster to rebuild the app whenever changes are made.

## Question 3 — useState

What does `useState` return, and what are the two things you get back from it? Describe how to use those values to render data and to update that data.

**Your answer:**

--- `useState` returns an array with two values. First value is the current state and the second one is a setter function used to update the state. For example `<p>{count}</p>` will display the current count. To update it, you call the setter function like `setCount(count + 1)`, which tells React to re-render the component with the new value.

## Question 4 — Lifting State Up

What does it mean to "lift state up," and when is it necessary? Use a concrete example.

**Your answer:**

--- "lift state up," means to move state from the oldest common ancestor and help to pass it down to the child components so they can use the same data. This is useful when sibling components have to use the same data for an application like REACT that flows downwards through props. One example is Search Bar component captures user input and a Product List component needs to filter based on that input, neither component can directly share state with the other. The solution is to store the search term in their shared parent, pass it down to Product List as a prop, and pass the setter function down to Search Bar so it can update the parent's state. 

## Question 5 — Bug Fix

The component below has a bug. When the user clicks "Add Cherries," the list never updates on screen. Identify what is wrong, write the corrected code, and explain **why** the original code fails in React.

```jsx
const ShoppingList = () => {
  const [items, setItems] = useState(['apples', 'bananas']);

  const addItem = () => {
    items.push('cherries');
    setItems(items);
  };

  return (
    <>
      <ul>
        {items.map((item, i) => <li key={i}>{item}</li>)}
      </ul>
      <button onClick={addItem}>Add Cherries</button>
    </>
  );
};
```

**Your answer:**

---   The issue with this code is that items.push() mutates the existing array in place. React compares state by reference so since the array is the same reference it skips the re-render. The fix is using the spread operator [...items, 'cherries'] which creates a new array and triggers the re-render correctly.

Below is the example of the corrected code that would works in React:

```js
const ShoppingList = () => {
  const [items, setItems] = useState(['apples', 'bananas']);

  const addItem = () => {
    setItems([...items, 'cherries']); // ← create a new array instead of mutating
  };

  return (
    <>
      <ul>
        {items.map((item, i) => <li key={i}>{item}</li>)}
      </ul>
      <button onClick={addItem}>Add Cherries</button>
    </>
  );
};
```
This is the Corrected code with a comment indication inside the code where they made a mistake.



