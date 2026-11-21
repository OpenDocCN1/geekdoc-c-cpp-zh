

are still used under the hood. To make a function asynchronous, a Promise object must be returned immediately. The Promise constructor is passed two callback functions as parameters:

- resolve: the function that's run when processing successfully completes
- reject: the function that's run when an error occurs

In the case of our wait() function, it can be rewritten to return a promise that calls resolve(ms) after the timeout or reject(error) when an invalid ms parameter is passed:

```javascript
// wait for ms milliseconds
function pWait(ms) {
  ms = parseFloat(ms);
  return new Promise((resolve, reject) => {
    if (!ms || ms < 1 || ms > 3000) {
      reject(new RangeError('Invalid ms value'));
    } else {
      setTimeout(resolve, ms, ms);
    }
  });
}
```

## util.promisify()

util.promisify() converts any callback-based function with an error as the first argument into a promise. Rather than re-writing wait(), you could create a promisified alternative named pwait():

```javascript
import { promisify } from 'util';
const pwait = promisify(wait);
```

Anything that returns a promise can have:

- a then() method, which is passed a function that takes the result from the previous resolve()
- a catch() method, which is passed a function that runs when an error is returned from any reject()
- a finally() method, which is called at the end regardless

```javascript
pWait(100)
.then(ms => console.log(`waited ${ms}ms`))
.catch(err => console.log(err))
.finally(() => console.log('all done'));
```

Each .then() function can return a value or another promise so that sequential asynchronous function calls can be chained. For example:

```javascript
pWait(100)
.then(ms => {
  console.log(`waited ${ms}ms`);
  return pWait(ms + 100);
})
.then(ms => {
  console.log(`waited ${ms}ms`);
  return pWait(ms + 100);
})
.then(ms => {
  console.log(`waited ${ms}ms`);
})
.catch(err => {
  console.log(err);
});
```

![](img/d4731c5479f6bfd1ada49d65047b9e4c_162_0.png)

## then() Functions Are Promisified

The final then() in the code above runs a synchronous function, but JavaScript automatically converts it into a promise-based asynchronous function so you can append further then() methods when necessary.

## Parallel Promises

The example above executes each asynchronous function call one after the other. This is only necessary if the result from one function is required as input for the next.

You'll often encounter situations when several asynchronous functions are required but they aren't related to each other. For example, given a book ID, such as an ISBN, you want to:

- retrieve book information such as the title, author, etc. from a local database (getBook(ID))
- call a stock control system API to determine how many of those books are available (getStock(ID))
- get the latest recommended retail price from the publisher (getPrice(ID))

Assume each function returns a promise where resolve() returns an information object.

The following promise chain works but is inefficient, because each call occurs one after the other:

```javascript
// book data object
const bookData = { id: 123 };

getBook(bookData.id)
.then(book => {
    bookData.title = book.title;
    bookData.author = book.author;
    bookData.description = book.description;
})
.then(() => getStock(bookData.id))
.then(stock => {
    bookData.stock = stock;
})
.then(() => getPrice(bookData.id))
.then(price => {
    bookData.price = price;
})
.catch(err => {
  console.log(err);
});
```

A better option is Promise.all(), which takes an array of promises, runs each in parallel, and returns a new outer promise where resolve() returns an array of output values in the same order. This code is as fast as the slowest function:

```javascript
// book data object
const bookData = { id: 123 };
Promise.all([
  getBook(bookData.id),
  getStock(bookData.id),
  getPrice(bookData.id)
])
.then(result => {
  bookData.title = result[0].title;
  bookData.author = result[0].author;
  bookData.description = result[0].description;
  bookData.stock = result[1];
  bookData.price = result[2];
})
.catch(err => {
  console.log(err);
});
```

The .catch() is triggered whenever a single promise reject() runs, so any pending promises are aborted.

Similar options include:

- Promise.allSettled()

Runs all promises in the array and waits until every one has resolved or rejected. Each item in the returned array is an object with a .status property (either 'fulfilled' or 'rejected') and a .value property with the returned value.

- Promise.any()

Runs all promises in the array but resolves as soon as the first promise resolves. A single value is returned.

- Promise.race()

Runs all promises in the array but resolves or rejects as soon as the first promise resolves or rejects. A single value is returned.

## Promising Problems

Promises help prevent callback hell, but I found them confusing at first, and it’s easy to mangle the .then()/.catch() chain syntax. You should also note that the whole promise chain is asynchronous, so any function using a series of promises should return its own promise (or it could run a callback to confuse other developers!)

## async/await

ES2017 introduced the async and await keywords, which enable asynchronous, promise-based behavior to be written in a cleaner and clearer syntax. Again, they’re more syntactical sugar, but they make promises sweeter.

A promise chain to make three successive pWait() calls is long and difficult to read:

```javascript
pWait(100)
.then(ms => {
  console.log(`waited ${ms}ms`);
  return pWait(ms + 100);
})
.then(ms => {
  console.log(`waited ${ms}ms`);
  return pWait(ms + 100);
})
.then(ms => {
  console.log(`waited ${ms}ms`);
})
.catch(err => {
  console.log(err);
});
```

This is the equivalent code using await:

```javascript
try {
  const p1 = await pWait(100);
  console.log(`waited ${p1}ms`);
  const p2 = await pWait(p1 + 100);
  console.log(`waited ${p2}ms`);
  const p3 = await pWait(p2 + 100);
  console.log(`waited ${p3}ms`);
} catch(err) {
  console.log(err);
}
```

Put the await keyword before any promise-based asynchronous function and the JavaScript interpreter will appear to _wait_ until it's resolved or rejected. The syntax is cleaner and looks much like a series of synchronous function calls.

The code above is a top-level await because it's not contained in a function. This works in ES2015 modules, but not in CommonJS, where you must wrap it in an asynchronous immediately invoked function expression (IIFE):

```javascript
(async () => {
  try {
    const p1 = await pWait(100);
    console.log(`waited ${p1}ms`);
    const p2 = await pWait(p1 + 100);
    console.log(`waited ${p2}ms`);
    const p3 = await pWait(p2 + 100);
    console.log(`waited ${p3}ms`);
  } catch(err) {
    console.log(err);
  }
})();
```

Any function that contains one or more await statements must have async prepended to indicate it's asynchronous. In effect, this turns it into a promise-based function:

```javascript
// async function
async function waitSeries(ms) {
  try {
    const p1 = await pWait(ms);
    console.log(`waited ${p1}ms`);

    const p2 = await pWait(p1 + 100);
    console.log(`waited ${p2}ms`);

    const p3 = await pWait(p2 + 100);
    console.log(`waited ${p3}ms`);
  } catch(err) {
    console.log(err);
  }
}

// top-level await to run the async function
await waitSeries(100);
```

## Promise.all() is Still Necessary

There's no async/await equivalent for Promise.all() and similar functions. However, async functions return a promise, so they can be passed in the processing array.

## try/catch is Ugly

async functions silently exit if you omit try/catch and the current await is rejected. Unless you can examine the error type, it's not possible to know which await triggered the problem, so multiple try/catch blocks may be necessary.

You could consider using a higher-order function to catch errors when they can be processed in the same way. For example:

```javascript
// async function
async function waitSeries(ms) {
  const p1 = await pWait(ms);
  console.log(`waited ${p1}ms`);

  const p2 = await pWait(p1 + 100);
  console.log(`waited ${p2}ms`);

  const p3 = await pWait(p2 + 100);
  console.log(`waited ${p3}ms`);
}

// higher-order function handle errors
function catchErrors(fn) {
  return function(...args) {
    return fn(...args).catch(err => {
      console.log('ERROR', err);
    });
  };
}

// top-level await
await catchErrors(waitSeries)(100);
```

Whether this results in more readable code is another matter.

## Asynchronous Awaits in Synchronous Loops

Be wary about using a await in looping methods such as forEach(), which are passed a function. Loops are synchronous and continue to run even when the function they call is asynchronous. Consider this example:

```javascript
const ms = [100, 200, 300];
let totalWait = 0;
```

