
## Call and Apply Methods

The call() method can be used to set the value of this inside a function to an object that is provided as the first argument.

In the following example, the sayHello() function refers to an unspecified object called this that has a property called name:

```
function sayHello(){
  return `Hello, my name is ${this.name}`;
}
```

We can create some objects that have a name property, then use the call() method to invoke the sayHello() function, providing each object as an argument. This will then take the value of this in the function:

```
const clark = { name: 'Clark' };
const bruce = { name: 'Bruce' };

sayHello.call(clark);
<< 'Hello, my name is Clark'

sayHello.call(bruce);
<< 'Hello, my name is Bruce'
```

If the function that's called requires any parameters, these need to be provided as arguments after the first argument, which is always the value of this. For example, let's update the sayHello() function to give a more generalized greeting that's provided as an argument:

```
function sayHello(greeting='Hello'){
  return `${greeting}, my name is ${this.name}`;
}

sayHello.call(clark, 'How do you do');
<< 'How do you do, my name is Clark'

sayHello.call(bruce);
<< 'Hello, my name is Bruce'
```

If a function doesn't refer to an object as `this` in its body, it can still be called using the `call()` method, but you need provide `null` as its first argument. For example, we could call the `square()` function using the `call()` method, like so:

```
square.call(null, 4)
<< 16
```

The `apply()` method works in the same way, except the arguments of the function are provided as an array, even if there is only one argument:

```
square.apply(null, [4])
<< 16
```

This can be useful if the data you're using as an argument is already in the form of an array, although it's not really needed in ES6, as the spread operator can be used to split an array of values into separate parameters.

These are two powerful methods, as they allow generalized functions to be written that are not tied to specific objects by being methods of that object. This gives flexibility over how the functions can be used.

## Custom Properties

There is nothing to stop you adding your own properties to functions in the same way that you can add properties to any object in JavaScript. For example, you could add a `description` property to a function that describes what it does:

```
square.description = 'Squares a number that is provided as an argument'
<< 'Squares a number that is provided as an argument'
```

## Memoization

A useful feature of this is that it provides result caching, or **memoization**.

If a function takes some time to compute a return value, we can save the result in a cache property. Then if the same argument is used again later, we can return the value from the cache, rather than having to compute the result again. For example, say squaring a number was an expensive computational operation that took a long time. We could rewrite the square() function so it saved each result in a cache object that is a property of the function:

```
function square(x){
  square.cache = square.cache || {};
  if (!square.cache[x]) {
    square.cache[x] = x*x;
  }
  return square.cache[x]
}
```

If we try calling the function a few times, we can see that the cache object stores the results:

```
square(3);
<< 9
square(-11);
<< 121
square.cache;
<< {"3": 9, "-11": 121}
```

## Immediately Invoked Function Expressions

An Immediately Invoked Function Expression – or IIFE (pronounced “iffy”) – is an anonymous function that, as the name suggests, is invoked as soon as it’s defined. This is easily achieved by placing parentheses at the end of the function definition (remember we use parentheses to invoke a function). The function also has to be made into an expression, which is done by placing the whole declaration inside parentheses, as in this example:

```
(function(){
const temp = 'World';
console.log(`Hello ${temp}`);
})();
<< 'Hello World'
```

IIFEs are a useful way of performing a task while keeping any variables wrapped up within the scope of the function. This means the global namespace is not polluted with lots of variable names.

### Temporary Variables

There is no way to remove a variable from a scope once it’s been declared. If a variable is only required temporarily, it may cause confusion if it’s still available later in the code. Even worse, the name of the variable may clash with another piece of code (an external JavaScript library, for example) resulting in errors. Placing any code that uses the temporary variable inside an IIFE will ensure it’s only available while the IIFE is invoked, then it will disappear. The example that follows uses an IIFE to swap the value of two global variables, a and b. This process requires the use of a temporary variable, called temp, which only exists while the IIFE is invoked:

```
let a = 1;
let b = 2;
(() => {
const temp = a;
a = b;
b = temp;
})();

a;
<< 2

b;
<< 1

console.log(temp);
<< Error: 'temp is not defined'
```

This shows the variable `temp` does not exist after the function has been invoked.

Note that this technique is not needed to swap the values of two variables in ES6, as destructuring can be used, as shown below:

```
let [a,b] = [1,2];
[a,b] = [b,a];

a;
<< 2

b;
<< 1
```

## Initialization Code

An IIFE can be used to set up any initialization code that there'll be no need for again. Because the code is only run once, there's no need to create any reusable, named functions, and all the variables will also be temporary. An IIFE will be invoked once, and can set up any variables, objects and event handlers when the page loads. The following example logs a welcome message to the console, then eliminates all the temporary variables used in putting the message together:

```
(function() {
const name = 'Peter Parker'; // This might be obtained from a cookie in reality
const days = ['Sunday','Monday','Tuesday','Wednesday','Thursday','Friday','Saturday'];
const date = new Date(); today = days[date.getDay()];
console.log(`Welcome back ${name}. Today is ${today}`);
})();
<< 'Welcome back Peter Parker. Today is Tuesday'
```

Note that much of this can be achieved in ES6 by simply placing the code inside a block. This is because variables have block scope when const or let are used, whereas in previous versions of JavaScript, only functions maintained the scope of variables. The example above would work just as well using the following code:

```
{
const name = 'Peter Parker'; // This might be obtained from a cookie in reality
const days = ['Sunday','Monday','Tuesday','Wednesday','Thursday','Friday','Saturday'];
const date = new Date(); today = days[date.getDay()];
console.log(`Welcome back ${name}. Today is ${today}`);
}
<< 'Welcome back Peter Parker. Today is Tuesday'
```

## Safe Use of Strict Mode

In the last chapter we discussed using strict mode to avoid any sloppy coding practices. One of the problems with simply placing 'use strict' at the beginning of a file is that it will enforce strict mode on all the JavaScript in the file, and if you're using other people's code, there's no guarantee that they've coded in strict mode.

To avoid this, the recommended way to use strict mode is to place all your code inside an IIFE, like so:

```
(function() {
'use strict';

// All your code would go inside this function
})();
```

This ensures that only your code inside the IIFE is forced to use strict mode.

## Creating Self-contained Code Blocks

An IIFE can be used to enclose a block of code inside its own private scope so it doesn't interfere with any other part of the program. Using IIFEs in this way means code can be added or removed separately. The example shows two blocks, A and B, that are able to run code independently of each other:

```
(function() {
// block A
const name = 'Block A';
console.log(`Hello from ${name}`);
})();

(function() {
// block B
const name = 'Block B';
console.log(`Hello from ${name}`);
})();

<< Hello from Block A
 Hello from Block B
```
