# Naming Collisions

The potential for naming collisions increases as the number of global variables and functions increase in a script, as do the chances that you'll use an already declared variable accidentally. The easiest code to maintain is code in which all of its variables are defined locally.

For instance, consider the sayColor() function from the previous example. This function relies on the global variable color to function correctly. If sayColor() were defined in a separate file than color, it would be hard to track down:

```
function sayColor() {
    alert(color);    // Bad: where'd this come from?
}
```

Further, if color ends up being defined in more than one place, the result of sayColor() could be different depending on how this function is included with the other code.

The global environment is where native JavaScript objects are defined, and by adding your own names into that scope, you run the risk of picking a name that might be provided natively by the browser later on. The name color, for example, is definitely not a safe global variable name. It's a plain noun without any qualifiers, so the chances of collision with an upcoming native API, or another developer's work, is quite high.

# Code Fragility

A function that depends on globals is tightly coupled to the environment. If the environment changes, the function is likely to break. In the previous example, the sayColor() method will throw an error if the global color variable no longer exists. That means any change to the global environment is capable of causing errors throughout the code. Also, globals can be changed at any point by any function, making the reliability of their values highly suspect. The function from the previous example is much more maintainable if color is passed in as an argument:

```
function sayColor(color) {
    alert(color);
}
```

This version of the function has no global dependencies and thus won't be affected by changes to the global environment. Because color is now a named argument, all that matters is that a valid value is passed into the function. Other changes will not affect this function's ability to complete its task.

When defining functions, it's best to have as much data as possible local to the function. Anything that can be defined within the function should be written as such; any data that comes from outside the function should be passed in as an argument. Doing so isolates the function from the surrounding environment and allows you to make changes to either without affecting the other.