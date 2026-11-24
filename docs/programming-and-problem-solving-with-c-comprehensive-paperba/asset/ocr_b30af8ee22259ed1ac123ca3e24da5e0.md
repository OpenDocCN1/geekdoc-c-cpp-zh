point only (the first executable statement) and exits at one point only (the end of the body). These programmers argue that multiple exits from a function make the program logic hard to follow and difficult to debug. Other programmers take a position somewhere between the two extremes, allowing occasional use of the Return statement when the logic is clear. Our advice is to use the Return statement sparingly; overuse can lead to confusing code.

# MATTERS OF STYLE Naming Void Functions

When you choose a name for a void function, keep in mind how calls to it will look. A call is written as a statement; therefore, it should sound like a command or an instruction to the computer. For this reason, it is a good idea to choose a name that is an imperative verb or has an imperative verb as part of it. (In English, an imperative verb is one representing a command: Listen! Look! Do something!) For example, the statement Lines (3) ; has no verb to suggest that it's a command. Adding the verb Print makes the name sound like an action. PrintLines (3) ; When you are picking a name for a void function, write down sample calls with different names until you come up with one that sounds like a command to the computer.

![](bbox=[0.58, 0.18, 0.82, 0.35])

# QUICK CHECK

+   8.3.1 Where do declarations of functions that are called by main appear in the program with respect to main? (pp. 356–359)
+   8.3.2 Which parts of a program can access a local variable declared within a function's block? (pp. 359–360)
+   8.3.3 What is a function prototype? (p. 357)
+   8.3.4 Why are function prototypes useful? (p. 357)
+   8.3.5 Write a void function prototype for a function called UpdateRace that takes an integer and floating-point parameter in that order. (pp. 357–359)
+   8.3.6 What is a variable called when it is declared within a block and not accessible outside of that block? (p. 359)

# 8.4 Parameters

When a function is executed, it uses the arguments given to it in the function call. How is this done? The answer to this question depends on the nature of the parameters. C++ supports two kinds of parameters: value parameters and reference parameters. With a value parameter, which is declared without an ampersand (&) at the end of the data type name, the function receives a copy of the argument's value. With a reference parameter, which is declared by

> Value parameter A parameter that receives a copy of the value of the corresponding argument. Reference parameter A parameter that receives the location (memory address) of the caller's argument.