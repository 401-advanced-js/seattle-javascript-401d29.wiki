# Hooks
### What are they
> Hooks are functions that let you “hook into” React state and lifecycle features from function components. Hooks don’t work inside classes — they let you use React without classes. (We don’t recommend rewriting your existing components overnight but you can start using Hooks in the new ones if you’d like.)

### Implementation
As said before, hooks are a way to pass state into function react components. Given the following code snippet in react: 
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
The very top import statement includes 'useState' which is a hook. 'useState' then instantiates state amongst several variables, and further below setCount is used to increment the count variable from 0. 

---
If you want to have multiple state variables, you do so with the code snippet below:
```js
  const [age, setAge] = useState(42);
  const [fruit, setFruit] = useState('banana');
  const [todos, setTodos] = useState([{ text: 'Learn Hooks' }]);
```