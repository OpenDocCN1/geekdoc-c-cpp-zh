
## The for-in Loop

The for-in loop is used to iterate over properties of an object. Instead of defining a control condition, the loop systematically goes through each named object property and returns the property name inside of a variable, as in:

```
var prop;

for (prop in object) {
    console.log("Property name is " + prop);
    console.log("Property value is " + object[prop]);
}
```

A problem with for-in is that it returns not only instance properties but also properties it inherits from the prototype. You may thus end up with unanticipated results when iterating through properties on your own object. For this reason, it's best to filter the for-in loop to only instance properties by using hasOwnProperty(). Here's an example:

```
var prop;

for (prop in object) {
    if (object.hasOwnProperty(prop)) {
        console.log("Property name is " + prop);
        console.log("Property value is " + object[prop]);
    }
}
```

Crockford's Code Conventions require the use of hasOwnProperty() for all for-in loops. Both JSLint and JSHint warn when a for-in loop is missing a call to hasOwnProperty() by default (both allow this option to be turned off). My recommendation is to always use hasOwnProperty() for for-in loops unless you're intentionally looking up the prototype chain, in which case it should be indicated with a comment, such as:

```
var prop;

for (prop in object) { // include prototype properties
    console.log("Property name is " + prop);
    console.log("Property value is " + object[prop]);
}
```

Another area of focus with for-in loops is their usage with objects. A common mistake is to use for-in to iterate over members of an array, as in this example:

```
// Bad
var values = [ 1, 2, 3, 4, 5, 6, 7],
    i;

for (i in values) {
    process(items[i]);
}
```

This practice is disallowed in Crockford's Code Conventions as well as the Google JavaScript Style Guide due to the potential errors it may cause. Remember, the `for-in` is iterating over object keys on both the instance and the prototype, so it's not limited to the numerically indexed properties of the array. The `for-in` loop should never be used in this way.

## Variables, Functions, and Operators

The real guts of any JavaScript program are the functions you write to accomplish tasks. Inside the functions, variables and operators are used to move bits around and make things happen. That’s why, after getting the basic formatting of your JavaScript down, it’s important to decide how to use functions, variables, and operators to reduce complexity and improve readability.

### Variable Declarations

Variable declarations are accomplished by using the var statement. JavaScript allows the var statement to be used multiple times and nearly anywhere within a script. This usage creates interesting cognitive issues for developers, because all var statements are hoisted to the top of the containing function regardless of where they actually occur in the code. For example:

```
function doSomething() {
    var result = 10 + value;
    var value = 10;
    return result;
}
```

In this code, it’s perfectly valid for the variable value to be used before it was declared, though it will cause result to have the special value NaN. To understand why, you need to be aware that this code is changed by the JavaScript engine to this:

```
function doSomething() {
    var result;
    var value;

    result = 10 + value;
    value = 10;

    return result;
}
```

The two var statements are hoisted to the top of the function; the initialization happens afterward. The variable value has the special value undefined when it's used on line 6, so result becomes NaN (not a number). Only after that value is finally assigned the value of 10.

One area where developers tend to miss variable declaration hoisting is with for statements, in which variables are declared as part of the initialization:

```
function doSomethingWithItems(items) {
    for (var i=0, len=items.length; i < len; i++) {
        doSomething(items[i]);
    }
}
```

JavaScript up to ECMAScript 5 has no concept of block-level variable declarations, so this code is actually equivalent to the following:

```
function doSomethingWithItems(items) {
    var i, len;

    for (i=0, len=items.length; i < len; i++) {
        doSomething(items[i]);
    }
}
```

Variable declaration hoisting means defining a variable anywhere in a function is the same as declaring it at the top of the function. Therefore, a popular style is to have all variables declared at the top of a function instead of scattered throughout. In short, you end up writing code similar to the manner in which the JavaScript engine will interpret it.

My recommendation is to have your local variables defined as the first statements in a function. This approach is recommended in Crockford's Code Conventions, the SproutCore Style Guide, and the Dojo Style Guide:

```
function doSomethingWithItems(items) {
    var i, len;
    var value = 10;
    var result = value + 10;

    for (i=0, len=items.length; i < len; i++) {
        doSomething(items[i]);
    }
}
```

Crockford goes on to recommend the use of a single var statement at the top of functions:

```
function doSomethingWithItems(items) {
    var i, len,
        value = 10,
        result = value + 10;

    for (i=0, len=items.length; i < len; i++) {
        doSomething(items[i]);
    }
}
```

The Dojo Style Guide allows combining var statements only when the variables are related to one another.

My personal preference is to combine all var statements with one initialized variable per line. The equals signs should be aligned. For variables that aren't initialized, they should appear last, as in the following example:

```
function doSomethingWithItems(items) {
    var value = 10,
        result = value + 10,
        i,
        len;

    for (i=0, len=items.length; i < len; i++) {
        doSomething(items[i]);
    }
}
```

At a minimum, I recommend combining var statements, as doing so makes your code smaller and therefore faster to download.

### Function Declarations

Function declarations, just like variable declarations, are hoisted by JavaScript engines. Therefore, it's possible to use a function in code before it is declared:

```
// Bad
doSomething();

function doSomething() {
    alert("Hello world!");
}
```

This approach works because the JavaScript engine interprets the code as if it were the following:

```
// Bad
function doSomething() {
    alert("Hello world!");
}

doSomething();
```

Due to this behavior, it's recommended that JavaScript functions always be declared before being used. This design appears in Crockford's Code Conventions. Crockford also recommends that local functions be placed immediately after variable declarations within a containing function, as in:

```
function doSomethingWithItems(items) {
    var i, len,
        value = 10,
        result = value + 10;

    function doSomething(item) {
        // do something
    }

    for (i=0, len=items.length; i < len; i++) {
        doSomething(items[i]);
    }
}
```

Both JSLint and JSHint will warn when a function is used before it is declared.

Additionally, function declarations should never appear inside of block statements. For example, this code won't behave as expected:

```
// Bad
if (condition) {
    function doSomething() {
        alert("Hi!");
    }
} else {
    function doSomething() {
        alert("Yo!");
    }
}
```

Exactly how this will work from browser to browser will vary. Most browsers automatically take the second declaration without evaluating condition; Firefox evaluates condition and uses the appropriate function declaration. This is a gray area in the ECMAScript specification and should thus be avoided. Function declarations should be used only outside of conditional statements. This pattern is explicitly forbidden in the Google JavaScript Style Guide.

### Function Call Spacing

Almost universally, the recommended style for function calls is to have no space between the function name and the opening parenthesis, which is done to differentiate it from a block statement. For example:

```
// Good
doSomething(item);
```
