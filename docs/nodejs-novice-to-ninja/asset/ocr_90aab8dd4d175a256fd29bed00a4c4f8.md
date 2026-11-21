```
console.log('waited ${p3}ms`);
}
catch(err) {
    console.log(err);
}
})();
```

Any function that contains one or more await statements must have async prepended to indicate it's asynchronous. In effect, this turns it into a promise-based function:

```
// async function
async function waitSeries(ms) {
  try {
    const p1 = await pWait(ms);
    console.log('waited ${p1}ms`);

    const p2 = await pWait(p1 + 100);
    console.log('waited ${p2}ms`);

    const p3 = await pWait(p2 + 100);
    console.log('waited ${p3}ms`);
  } catch(err) {
    console.log(err);
  }
}

// top-level await to run the async function
await waitSeries(100);
```

# Promise.all() is Still Necessary

There's no async/await equivalent for Promise.all() and similar functions. However, async functions return a promise, so they can be passed in the processing array.

# try/catch is Ugly