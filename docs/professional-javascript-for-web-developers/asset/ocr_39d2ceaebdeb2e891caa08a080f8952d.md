```
alert(inner.caller);
}

outer();
```

FunctionTypeArgumentsCallerExample01.htm

This code displays an alert with the source text of the outer() function. Because outer() calls inner(), then inner.caller points back to outer(). For looser coupling, you can also access the same information via arguments.callee.caller:

![](bbox=[0.1, 0.29, 0.15, 0.35])

```
function outer() {
    inner();
}
function inner() {
    alert(arguments.callee.caller);
}
outer();
```

FunctionTypeArgumentsCallerExample02.htm

The caller property is supported in all versions of Internet Explorer, Firefox, Chrome, and Safari, as well as Opera 9.6.

When function code executes in strict mode, attempting to access arguments.callee results in an error. ECMAScript 5 also defines arguments.caller, which also results in an error in strict mode and is always undefined outside of strict mode. This is to clear up confusion between arguments.callee and the caller property of functions. These changes were made as security additions to the language, so third-party code could not inspect other code running in the same context.

Strict mode places one additional restriction: you cannot assign a value to the caller property of a function. Doing so results in an error.

# Function Properties and Methods

Functions are objects in ECMAScript and, as mentioned previously, therefore have properties and methods. Each function has two properties: length and prototype. The length property indicates the number of named arguments that the function expects, as in this example:

```
function sayName(name) {
    alert(name);
}
```

```
function sum(num1, num2){
    return num1 + num2;
}
```

```
function sayHi() {
```