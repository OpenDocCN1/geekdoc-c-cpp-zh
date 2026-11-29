```
window.onload = pageLoad(); // incorrect
window.onload = pageLoad; // correct
...
okayButton.onclick = okayClick(); // incorrect
okayButton.onclick = okayClick; // correct
```

# Example 9.8 Common error: Parentheses when attaching event handler

If you run your code through the JSLint checker linked from our web site, it should catch this mistake and report an error to help you find it. While we're at it, another common bug is to incorrectly capitalize the event property names. Event names are all lowercase, not capitalized like most variables. Example 9.9 shows an incorrect capitalization for an event followed by a correct version.

```
window.onload = pageload; // incorrect
window.onload = pageLoad; // correct
```

# Example 9.9 Common error: Incorrectly capitalized event name

# 9.1.2 Anonymous Functions

Sometimes you want to quickly create a function without bothering to give it a name. For example, the function you attach as the handler for the `window.onload` event is a function that you'll never call again. It wastes a few lines to declare it and name it, when you'll never refer to it by its name again in the rest of your code. For cases like these, JavaScript allows you to declare anonymous functions. An *anonymous function* is one that is not given a name and therefore can only be called if it is stored as a variable, attached to an event handler, etc. at the moment it's being declared. The syntax for creating an anonymous function is shown in Example 9.10.

**anonymous function** One that is not given a name; useful for quickly creating and attaching an event handler.

```
function(parameters) {
 statements;
 }
```

# Example 9.10 Syntax template for anonymous function declaration

Generally you create an anonymous function and immediately assign it as an event handler or pass it as a parameter. The most common place we'll use anonymous functions in this textbook is as `window.onload` handlers. The syntax for attaching an anonymous function as a `window.onload` handler is shown in Example 9.11. Notice that you should still place a semicolon after the anonymous function's closing brace.

```
window.onload = function() {
 statements;
 };
```

# Example 9.11 Syntax template for anonymous window.onload handler

Example 9.12 revises our previous Multiplier code to use an anonymous window.onload handler. The code is a few lines shorter and saves us the drudgery of coming up with a name for our onload handler function.