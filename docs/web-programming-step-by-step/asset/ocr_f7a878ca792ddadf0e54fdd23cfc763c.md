# 8.4 Advanced JavaScript Syntax

In this section we cover some of the more advanced syntax of JavaScript, such as subtleties of variable scope, arrays for storing lists of data, functions that use parameters and return values, and dialog boxes for user input.

# 8.4.1 Scope and Global Variables

+   - **local variable**: One that exists only within a particular function.
+   - **global variable**: One that can be seen and modified by any JavaScript code on the page.

In JavaScript, there are two types of variable scope: local and global. A local variable is one that is declared with the var keyword inside of a function. A local variable is only available inside the function in which it was declared. A global variable is declared outside a function or implicitly declared. Even variables that are implicitly declared within a function are considered global variables. Global variables are usually declared at the top of a JavaScript file so they are easy to find and notice. Because implicitly declared variables are always global, we highly recommend you always use var to declare your variables. Declaring variables with var, especially those within functions, can prevent confusing bugs where the programmer intends to have two local variables in two separate functions with the same name, but gets one global variable with the common name because the programmer used implicit declaration. Example 8.43 shows a mixture of global and local variables and the behavior of each.

```
var a = 2;              // global variable

// out here, a = 2, b = undefined, c = undefined

function scopeTest() {
  a = 2 * 2;
  b = 3;              // implicitly declared (global) by assignment
  var c = 8;          // local variable
} // in here, a = 4, b = 3, c = 8

scopeTest();

// out here, a = 4, b = 3, c = undefined
```

# Example 8.43 Global and local variables

It should be noted that in most languages global variables are considered poor style, and in JavaScript we try to minimize their use as much as possible. Sometimes a global variable is the best way to store a long-lived piece of data that we want to exist outside of any particular function, but programs with lots of global variables usually show a lack of understanding of proper ways to share data between functions, such as parameters and returns, which we'll discuss later in this section.

# 8.4.2 Arrays

JavaScript provides an Array type; an array stores an indexed list of values. The syntax for creating an array is shown in Example 8.44.