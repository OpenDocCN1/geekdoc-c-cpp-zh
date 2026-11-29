As we'll learn later, JavaScript's handling of object and array arguments is also similar to Java's.

In Java, a compile error is generated if a method call's arguments do not match the number and data types of the formal parameters of the method. In JavaScript, the arguments and parameters do not have data types, so there is no need to match their types. What's more, a function call does not need to have the same number of arguments as there are formal parameters in the function declaration. If too few arguments are supplied, the formal parameters without arguments will be given the Undefined value. If too many arguments are supplied, the excess arguments are ignored.

If a var statement appears within a function body, then the variable declared is called a local variable, while variables that are declared outside of any function are called global variables. The relationship between global and local variables is very similar to the relationship between the instance variables of a Java object—those variables declared outside of any method of the class—and the variables declared within its methods. Global variables can be accessed from any part of a program, while local variables can only be accessed from the function that declares them. Also, global variables exist from the beginning of execution of a program until the program terminates, while a local variable exists only from the time the function declaring the variable is called until the function returns (see Section 4.10.5 for an exception to this rule). If a function is called multiple times, new copies of its local variables are created every time the function is called.

The following program demonstrates JavaScript's behavior if a local and a global variable share the same identifier:

```
```
// LocalScope.js
var j = 6;    // global variable declaration and initialization
function test() {
    var j;    // local variable declaration
    j = 7;    // which variable(s) does this change?
    return;
}
test();
window.alert(j);
```
```

When the program is run, it displays an alert box containing 6, even though the test() function is called and assigns the value 7 to a variable named j. This assignment does not affect the value of the global variable by the same name because of JavaScript's scope rules, which dictate that if a variable reference is ambiguous (could refer to either a local or a global variable) then the scripting engine should associate the reference with the local variable. In such a situation, the global variable is said to be shadowed by the local variable with the same name.

To override JavaScript's default scope rules and access a shadowed global variable, you can prefix the name of the variable with window. Thus, if we changed the assignment statement within test() to

```
```
window.j = 7;
```
```