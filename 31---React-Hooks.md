# React Hooks

------

## State Hook (Built-in)

```js
import React, { useState } from 'react';

function Example() {
  // Declare a new state variable, which we'll call "count"
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>You clicked {count} times</p>
      <button onClick={() => setCount(count + 1)}>
        Click me
      </button>
    </div>
  );
}
```



`useState` is a Hook. Can call it inside a function component to add some local state to it. React will preserve this state between re-renders. 

**`useState` returns a pair:** 

- the current state value
- a function that lets you update it.
  - can call this function from an event handler or somewhere else. similar to `this.setState` in a class, except **it doesn't merge the old and new state together**



### Declaring Multiple State Variables

Can use the State Hook more than once in a single component:

```js
function ExampleWithManyStates() {
  // Declare multiple state variables!
  const [age, setAge] = useState(42);
  const [fruit, setFruit] = useState('banana');
  const [todos, setTodos] = useState([{ text: 'Learn Hooks' }]);
  // ...
}
```



### But what is a Hook?

Hooks are functions that let you "hook into" React state and lifecycle features from function components. **Hooks don't work inside classes** — they let you use React without classes.



React provides a few built-in Hooks like `useState`. You can also create your own Hooks to resure stateful behavior between differenct components.

------

## Effect Hook (Built-in)

You've likely performed data fetching, subscriptions, or manually changing the DOM from React components before. These operations are called "**side effects**" (or "**effects**" for short) because they can affect other components and can't be done during rendering.



The Effect Hook, `useEffect`, adds the ability to perform side effects from a function component. It serves the same purpose as `componentDidMount`, `componentDidUpdate`, and `componentWillUnmount` in React classes, but unified into a single API. 



```js
import React, { useState, useEffect } from 'react';

function Example() {
  const [count, setCount] = useState(0);

  // Similar to componentDidMount and componentDidUpdate:
  useEffect(() => {
    // Update the document title using the browser API
    document.title = `You clicked ${count} times`;
  });

  return (
    <div>
      <p>You clicked {count} times</p>
      <button onClick={() => setCount(count + 1)}>
        Click me
      </button>
    </div>
  );
}
```



When you call `useEffect`, you're telling React to run your "effect" function after flushing changes to the DOM. Effects are declared inside the component so they have access to its props and state. By default, React runs the effects after every render — including the first render.



Effects may also optionally specify how to "clean up" after them by returning a function. 

```js
// this component uses an effect to subscribe to a friend's online status, and clean up by unsubscribing from it:

import React, { useState, useEffect } from 'react';

function FriendStatus(props) {
  const [isOnline, setIsOnline] = useState(null);

  function handleStatusChange(status) {
    setIsOnline(status.isOnline);
  }

  useEffect(() => {
    ChatAPI.subscribeToFriendStatus(props.friend.id, handleStatusChange);

    return () => {
      ChatAPI.unsubscribeFromFriendStatus(props.friend.id, handleStatusChange);
    };
  });

  if (isOnline === null) {
    return 'Loading...';
  }
  return isOnline ? 'Online' : 'Offline';
}
```

In this example, React would unsubscribe from our ChatAPI when the component unmounts, as well as before re-running the effect due to a subsequent render.





































