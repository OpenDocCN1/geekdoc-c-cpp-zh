```
.then(ms => {
  console.log('waited ${ ms }ms');
})
.catch(err => {
  console.log( err );
});
```

This is the equivalent code using await:

```
try {
  const p1 = await pWait(100);
  console.log('waited ${ p1 }ms');
  const p2 = await pWait(p1 + 100);
  console.log('waited ${ p2 }ms');
  const p3 = await pWait(p2 + 100);
  console.log('waited ${ p3 }ms');
} catch(err) {
  console.log(err);
}
```

Put the await keyword before any promise-based asynchronous function and
the JavaScript interpreter will appear to _wait_ until it's resolved or rejected.
The syntax is cleaner and looks much like a series of synchronous function
calls.

The code above is a top-level await because it's not contained in a function.
This works in ES2015 modules, but not in CommonJS, where you must wrap
it in an asynchronous immediately invoked function expression (IIFE):

```
(async () => {
  try {
    const p1 = await pWait(100);
    console.log('waited ${ p1 }ms');
    const p2 = await pWait(p1 + 100);
    console.log('waited ${ p2 }ms');
    const p3 = await pWait(p2 + 100);
```