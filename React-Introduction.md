React is able to take our markup files, and our script files, and can combine them both to no longer have that annoying separation.

JSX is the 'markup' language that showcases this integration.The code snippet below is an example of embedding Javascript expressions in the JSX markup.
```
const name = 'Josh Perez';
const element = <h1>Hello, {name}</h1>;

ReactDOM.render(
  element,
  document.getElementById('root')
);
```

React doesn’t require using JSX, but a benefit rather. Here is another example:
```
function getGreeting(user) {
  if (user) {
    return <h1>Hello, {formatName(user)}!</h1>;
  }
  return <h1>Hello, Stranger.</h1>;
}
```
If this function gets called, it checks if the parameter user was passed in, and sends in an h1 tag 'Hello, (another function that formats the user with user paramater)'. Otherwise just calls else statement. 