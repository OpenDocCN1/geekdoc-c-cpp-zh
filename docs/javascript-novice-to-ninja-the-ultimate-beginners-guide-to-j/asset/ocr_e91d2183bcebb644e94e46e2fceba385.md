```
divider(10,5);
<< 2
```

We can now use our curry() function to create a more specific function that finds the reciprocal of numbers:

```
const reciprocal = curry(divider,1);
```

This creates a new function called reciprocal() that is basically the divider() function, with the first argument set as 1. If we test it out, we can see that it does indeed find the reciprocal of the argument provided:

```
reciprocal(2);
<< 0.5
```

This example shows how currying uses generic functions as the building blocks for creating more specific functions.

# Getting Functional

Advocates of functional programming can be quite partisan about its benefits. But even adopting some of its principles, such as keeping functions as pure as possible, and keeping changes in state to a minimum, will help improve the standard of your programming.

There's a lot more you can learn about functional programming. Find out more by having a look at the numerous articles published on SitePoint^10.