before executing any code. The interpreter finds these functions and loads then. It then looks for any script that is meant to be executed immediately (including those that call a named function) and then begins executing your code line by line as we will see next. Some functions are only called based on user action (click a button, select a value, etc.). The browser works with the JavaScript interpreter to execute those functions too.

# Anonymous Functions

You will often write functions without names; a function without a name is known as an anonymous function. You write anonymous functions when you need the power of a function but do not intend to reuse that function throughout your code. These functions can also help prevent name conflict between multiple scripts used in the same page (as there is less likely a conflict if the function is unnamed).

For example, assigning a function to a variable uses an anonymous function. However, this creates a function expression. A function expression is when a function is used where the interpreter might normally expect to see an expression. The interpreter does not find these in advance of running your script. Instead, the interpreter encounters them as it executes your code, line by line. Therefore, you must declare your function expression (using an anonymous function) first, before calling it. The following shows the prior example now written (and executed) using a function expression.

Click here to view code image

```
//Calculate average speed with function expression.
var speed = function(distanceMiles, timeMinutes) {
return distanceMiles / (timeMinutes / 60)
}
var mySpeed = speed(22, 90);
```

# Immediately Invoked Function Expressions (IIFE)

There are also times when you will need the power of an anonymous function directly inside a line of executing code. These type of functions are known as immediately invoked function expressions, or IIFE (pronounced “iffy”). You write an IIFE by enclosing the function in parentheses, as in (myFunction()()); You call the function directly using parentheses after the declaration, as in (myFunction()()()):

The following shows the average speed calculation as an IIFE. In this case, the function is immediately executed by the interpreter when it encounters the line of code. It returns the value to the variable bikeSpeed. This value is then used in the alert message. (The function is not and cannot be called a second time.)

Click here to view code image

```
var bikeSpeed = (function (distanceMiles, timeMinutes)
{
return distanceMiles / (timeMinutes / 60)
})(22, 90));

alert(bikeSpeed);
```