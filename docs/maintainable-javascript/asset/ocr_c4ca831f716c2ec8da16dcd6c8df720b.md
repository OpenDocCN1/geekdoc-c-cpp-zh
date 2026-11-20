# TypeError

Thrown when a variable is of an unexpected type—for example, `new 10` or `"prop"` in `true`.

# URIError

Thrown when an incorrectly formatted URI string is passed into `encodeURI`, `encodeURIComponent`, `decodeURI`, or `decodeURIComponent`.

Understanding that there are different types of errors can make it easier to handle them. All error types inherit from `Error`, so checking the type with `instanceof Error` doesn't give you any useful information. By checking for the more specific error types, you get more robust error handling:

```
try {
  // something that causes an error
} catch (ex) {
  if (ex instanceof TypeError) {
    // handle the error
  } else if (ex instanceof ReferenceError) {
    // handle the error
  } else {
    // handle all others
  }
}
```

If you're throwing your own errors, and you're throwing a data type that isn't an error, you can more easily tell the difference between your own errors and the ones that the browser throws. There are, however, several advantages to throwing actual `Error` objects instead of other object types.

First, as mentioned before, the error message will be displayed in the browser's normal error-handling mechanism. Second, the browser attaches extra information to `Error` objects when they are thrown. These vary from browser to browser, but they provide contextual information for the error such as line number and column number and, in some browsers, stack and source information. Of course, you lose the ability to distinguish between your own errors and browser-thrown ones if you just use the `Error` constructor.

The solution is to create your own error type that inherits from `Error`. Doing so allows you to provide additional information as well as distinguish your errors from the errors that the browser throws. You can create a custom error type using the following pattern:

```
function MyError(message) {
  this.message = message;
}

MyError.prototype = new Error();
```

There are two important parts of this code: the `message` property, which is necessary for browsers to know the actual error string, and setting the prototype to an instance