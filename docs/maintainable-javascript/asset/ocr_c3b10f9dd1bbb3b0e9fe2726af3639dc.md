```
// Bad: Too much error checking
function addClass(element, className) {
  if (!(element || typeof element.className !== "string")) {
    throw new Error("addClass(): First argument must be a DOM element.");
  }

  if (typeof className !== "string") {
    throw new Error("addClass(): Second argument must be a string.");
  }

  element.className += " " + className;
}
```

This function simply adds a CSS class to a given element; however, most of the function is taken up doing error checking. Even though it may be tempting to check each argument in every function (mimicking statically typed languages), doing so is often overkill in JavaScript. The key is to identifying parts of the code that are likely to fail in a particular way and throw errors only there. In short, throw errors only where errors will already occur.

The most likely cause of an error in the previous example is a null reference being passed in to the function. If the second argument is null, or a number, or a boolean, no error will be thrown, because JavaScript will coerce the value into a string. That may mean that the resulting display of the DOM element isn't as expected, but it certainly doesn't rise to the level of serious error. So I would check only for the DOM element, as in:

```
// Good
function addClass(element, className) {
  if (!(element || typeof element.className !== "string")) {
    throw new Error("addClass(): First argument must be a DOM element.");
  }

  element.className += " " + className;
}
```

If a function is only ever going to be called by known entities, error checking is probably unnecessary (this is the case with private functions); if you cannot identify all the places where a function will be called ahead of time, then you'll likely need some error checking and will even more likely benefit from throwing your own errors. The best place for throwing errors is in utility functions, such as the addClass() function, that are a general part of the scripting environment and may be used in any number of places, which is precisely the case with JavaScript libraries.

All JavaScript libraries should throw errors from their public interfaces for known error conditions. Large libraries such as jQuery, YUI, and Dojo can't possibly anticipate when and where you'll be calling their functions. It's their job to tell you when you're doing stupid things, because you shouldn't have to debug into library code to figure out what went wrong. The call stack for an error should terminate in the library's interface and no deeper. There's nothing worse than seeing an error that's 12 functions