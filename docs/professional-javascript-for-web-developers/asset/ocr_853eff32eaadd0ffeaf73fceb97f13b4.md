In this code, the function `showValue()` has a single named argument called `value`. The function is called with an argument of `"Hi"`, which is assigned to `value`. Inside the function, `value` is changed to `"Foo"`. In nonstrict mode, this also changes the value in `arguments[0]`, but in strict mode they are kept separate.

Another change is the elimination of `arguments.callee` and `arguments.caller`. In nonstrict mode, these refer to the function itself and the calling function, respectively. In strict mode, attempting to access either property throws a `TypeError`. For example:

```
//Attempt to access arguments.callee
//Non-strict mode: Works as expected
//Strict mode: Throws a TypeError

function factorial(num) {
    if (num < 1) {
        return 1;
    } else {
        return num * arguments.callee(num-1)
    }
}

var result = factorial(5);
```

Similarly, the `caller` and `arguments` properties of a function now throw a `TypeError` when an attempt is made to read or write them. So in this example, attempts to access `factorial.caller` and `factorial.callee` would also throw an error.

Also, as with variables, strict mode imposes restrictions on function names, disallowing functions named `implements`, `interface`, `let`, `package`, `private`, `protected`, `public`, `static`, and `yield`.

The last change to functions is disallowing function declarations unless they are at the top level of a script or function. That means functions declared, for instance, in an `if` statement are now a syntax error:

```
//Function declaration in an if statement
//Non-strict mode: Function hoisted outside of if statement
//Strict mode: Throws a syntax error

if (true) {
    function doSomething() {
        //...
    }
}
```

This syntax is tolerated on all browsers in nonstrict mode but will now throw a syntax error in strict mode.

# EVAL()

The much-maligned `eval()` function receives an upgrade in strict mode. The biggest change to `eval()` is that it will no longer create variables or functions in the containing context. For example: