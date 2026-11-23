```
function sum(num1, num2) {
    return num1 + num2;
}
```

This is almost exactly equivalent to using a function expression, such as this:

```
var sum = function(num1, num2) {
    return num1 + num2;
};
```

In code, a variable sum is defined and initialized to be a function. Note that there is no name included after the function keyword, because it's not needed — the function can be referenced by the variable sum. Also note that there is a semicolon after the end of the function, just as there would be after any variable initialization.

The last way to define functions is by using the Function constructor, which accepts any number of arguments. The last argument is always considered to be the function body, and the previous arguments enumerate the new function's arguments. Take this for example:

```
var sum = new Function("num1", "num2", "return num1 + num2"); //not recommended
```

This syntax is not recommended because it causes double interpretation of the code (once for the regular ECMAScript code and once for the strings that are passed into the constructor) and thus can affect performance. However, it's important to think of functions as objects and function names as pointers — this syntax is great at representing that concept.

Because function names are simply pointers to functions, they act like any other variable containing a pointer to an object. This means it's possible to have multiple names for a single function, as in this example:

![](bbox=[0.1, 0.59, 0.16, 0.65])

```
function sum(num1, num2){
    return num1 + num2;
}
alert(sum(10,10)); //20
var anotherSum = sum;
alert(anotherSum(10,10)); //20
sum = null;
alert(anotherSum(10,10)); //20
```

This code defines a function named sum() that adds two numbers together. A variable, anotherSum, is declared and set equal to sum. Note that using the function name without parentheses accesses the function pointer instead of executing the function. At this point, both anotherSum and sum point to the same function, meaning that anotherSum() can be called and a result returned. When sum is set to null, it severs its relationship with the function, although anotherSum() can still be called without any problems.