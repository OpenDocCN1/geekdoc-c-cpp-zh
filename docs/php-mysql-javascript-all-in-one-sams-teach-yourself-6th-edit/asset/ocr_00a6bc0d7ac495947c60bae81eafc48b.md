Whereas functions enable you to group sections of code, objects enable you to group data—you can use objects to combine related data items and functions for working with the data. You’ll learn how to define and use objects and their methods, and you’ll work specifically with two more useful objects built in to JavaScript: Math and Date.

Finally, you’ll learn about flow control. Statements in a JavaScript program generally execute in the order in which they appear, one after the other. Because this order isn’t always practical, most programming languages provide flow control statements that let you control the order in which code is executed. Functions are one type of flow control—although a function might be defined first in your code, its statements can be executed anywhere in the script. You’ll look at two other types of flow control in JavaScript: conditions, which allow a choice of different options depending on values that are tested, and loops, which allow statements to repeat based on certain conditions.

# # Using Functions

The JavaScript scripts you’ve seen so far in this book have generally been simple lists of instructions. The browser begins with the first statement after the `<script>` tag and follows each instruction in order until it reaches the closing `</script>` tag (or encounters an error).

Although this is a straightforward approach for short scripts, it can be confusing to read a longer script written in this fashion. To make it easier for you to organize your scripts, JavaScript supports functions. In this section, you will learn how to define and use functions.

# ## Defining a Function

Functions are groups of JavaScript statements that can be treated as a single unit. To use a function, you must first define it. Here is a simple example of a function definition:

```
function greet() {
  alert("Greetings!");
}
```

This snippet defines a function that displays an alert message to the user. This begins with the `function` keyword followed by the name you’re giving to the function—in this case, the function’s name is `greet`. Notice the parentheses after the function’s name. As you’ll learn in short order, the space between them is not always empty as it is here.

The first and last lines of the function include curly braces (that is, { and }). You use these curly braces to enclose all the statements within the function. The browser uses the curly braces to determine where the function begins and ends.

Between the braces is the core JavaScript code of the function. This particular function contains a single line that invokes the JavaScript `alert` method, which displays an alert message to the user. The message contains the text “Greetings!”