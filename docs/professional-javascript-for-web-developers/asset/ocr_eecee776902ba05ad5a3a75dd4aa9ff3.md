Both of these statements add a variable object to the front of the scope chain. For the with statement, the specified object is added to the scope chain; for the catch statement, a new variable object is created and contains a declaration for the thrown error object. Consider the following:

```
function buildUrl() {
    var qs = "?debug=true";
    with(location) {
        var url = href + qs;
    }
    return url;
}
```

ExecutionContextExample03.htm

In this example, the with statement is acting on the location object, so location itself is added to the front of the scope chain. There is one variable, qs, defined in the buildUrl() function. When the variable href is referenced, it's actually referring to location.href, which is in its own variable object. When the variable qs is referenced, it's referring to the variable defined in buildUrl(), which is in the function context's variable object. Inside the with statement is a variable declaration for url, which becomes part of the function's context and can, therefore, be returned as the function value.

> There is a deviation in the Internet Explorer implementation of JavaScript through Internet Explorer 8, where the error caught in a catch statement is added to the execution context's variable object rather than the catch statement's variable object, making it accessible even outside the catch block. This was fixed in Internet Explorer 9.

# No Block-Level Scopes

JavaScript's lack of block-level scopes is a common source of confusion. In other C-like languages, code blocks enclosed by brackets have their own scope (more accurately described as their own execution context in ECMAScript), allowing conditional definition of variables. For example, the following code may not act as expected:

```
if (true) {
    var color = "blue";
}
alert(color); //"blue"
```

Here, the variable color is defined inside an if statement. In languages such as C, C++, and Java, that variable would be destroyed after after the if statement is executed. In JavaScript, however, the variable declaration adds a variable into the current execution context (the global context, in