# # Error-first Callbacks

The code example above uses the error-first callback style popularized by Node.js. In this coding pattern, callbacks have two arguments. The first is the error argument, which is an error object provided if something goes wrong when completing the operation. The second argument is any data returned by the operation that can be used in the body of the callback.

# # Promises

A **promise** represents the future result of an asynchronous operation. Promises don't do anything that can't already be achieved using callbacks, but they help simplify the process, and avoid the convoluted code that can result from using multiple callbacks.

# # The Promise Life Cycle

When a promise is created, it calls an asynchronous operation and is then said to be _pending_. It remains in this state while the operation is taking place. At this stage, the promise is said to be _unsettled_. Once the operation has completed, the promise is said to have been _settled_. A settled promise can result in two different outcomes:

+   - Resolved — the asynchronous operation was completed successfully.

+   - Rejected — the asynchronous operation didn't work as expected, wasn't successfully completed or resulted in an error.

Both these outcomes will return any relevant data, and you can take the appropriate action based on the outcome of the promise.

# # A Super Promise

Imagine if a shady character gave you a red pill, and promised that if you took it, you'd be a superhero. Being an adventurous sort, you swallow the pill and wait to see what happens. You're currently in the pending phase of a promise, waiting to see what the result will be.