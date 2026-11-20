```
toFahrenheit(30);
<< 86
```

# # A Counter Example

Closures not only have access to variables declared in a parent function's scope, they can also change the value of these variables. This allows us to do things like create a counter() function like the one in the example below:

```
function counter(start){
let i = start;
return function() {
return i++;
}
}
```

This function starts a count using the variable i. It then returns a function that uses a closure that traps and maintains access to the value of i. This function also has the ability to change the value of i, so it increments i by one every time it's invoked. The reference to the variable i that is defined in the original function is maintained in the new function via a closure.

We can create a counter by assigning the return value of the counter() function to a variable:

```
const count = counter(1);
```

The variable count now points to a function that has full access to the variable i that was created in the scope of the counter() function. Every time we invoke the count() function, it will return the value of i and then increment it by 1:

```
count();
<< 1
```