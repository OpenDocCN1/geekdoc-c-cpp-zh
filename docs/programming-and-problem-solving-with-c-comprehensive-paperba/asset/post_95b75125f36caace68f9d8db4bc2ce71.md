
point only (the first executable statement) and exits at one point only (the end of the body). These programmers argue that multiple exits from a function make the program logic hard to follow and difficult to debug. Other programmers take a position somewhere between the two extremes, allowing occasional use of the Return statement when the logic is clear. Our advice is to use the Return statement sparingly; overuse can lead to confusing code.

## MATTERS OF STYLE Naming Void Functions

When you choose a name for a void function, keep in mind how calls to it will look. A call is written as a statement; therefore, it should sound like a command or an instruction to the computer. For this reason, it is a good idea to choose a name that is an imperative verb or has an imperative verb as part of it. (In English, an imperative verb is one representing a command: Listen! Look! Do something!) For example, the statement Lines (3) ; has no verb to suggest that it's a command. Adding the verb Print makes the name sound like an action. PrintLines (3) ; When you are picking a name for a void function, write down sample calls with different names until you come up with one that sounds like a command to the computer.

![](img/072322c3be4443731901ac3fb2a79d1a_388_0.png)

## QUICK CHECK

- 8.3.1 Where do declarations of functions that are called by main appear in the program with respect to main? (pp. 356–359)
- 8.3.2 Which parts of a program can access a local variable declared within a function's block? (pp. 359–360)
- 8.3.3 What is a function prototype? (p. 357)
- 8.3.4 Why are function prototypes useful? (p. 357)
- 8.3.5 Write a void function prototype for a function called UpdateRace that takes an integer and floating-point parameter in that order. (pp. 357–359)
- 8.3.6 What is a variable called when it is declared within a block and not accessible outside of that block? (p. 359)

## 8.4 Parameters

When a function is executed, it uses the arguments given to it in the function call. How is this done? The answer to this question depends on the nature of the parameters. C++ supports two kinds of parameters: value parameters and reference parameters. With a value parameter, which is declared without an ampersand (&) at the end of the data type name, the function receives a copy of the argument's value. With a reference parameter, which is declared by adding an ampersand (&) to the data type name, the function receives the location (memory address) of the caller’s argument. Before we examine in detail the difference between these two kinds of parameters, let’s look at an example of a function heading with a mixture of reference and value parameter declarations:

```
void Example(int& param1,    // A reference parameter
                 int param2,     // A value parameter
                 float param3)   // Another value parameter
```

With simple data types—int, char, float, and so on—a value parameter is the default (assumed) kind of parameter. In other words, if you don’t do anything special (add an ampersand), a parameter is assumed to be a value parameter. To specify a reference parameter, you have to do something extra (attach an ampersand). Now let’s look at both kinds of parameters, starting with value parameters.

### Value Parameters

In the NewWelcome program, the PrintLines function heading is

```
void PrintLines(int numLines)
```

The parameter numLines is a value parameter because its data type name doesn’t end in &. If the function is called using an argument LineCount,

```
PrintLines(LineCount);
```

then the parameter numLines receives a copy of the value of LineCount. At this moment, there are two copies of the data—one in the argument LineCount and one in the parameter numLines. If a statement inside the PrintLines function were to change the value of numLines, this change would not affect the argument LineCount (remember, there are two copies of the data). As you can see, using value parameters helps us avoid unintentional changes to arguments.

Because value parameters are passed copies of their arguments, anything that has a value may be passed to a value parameter. This includes constants, variables, and even arbitrarily complicated expressions. (The expression is simply evaluated and a copy of the result is sent to the corresponding value parameter.) For the PrintLines function, the following function calls are all valid:

```
PrintLines(3);
PrintLines(LineCount);
PrintLines(2 * abs(10 - someInt));
```

There must be the same number of arguments in a function call as there are parameters in the function heading.4 Also, each argument should have the same data type as the parameter in the same position. Notice how each parameter in the following example is matched to the argument in the same position (the data type of each argument is what you would assume from its name):

```
Function heading: void ShowMatch(float num1, int num2, char letter)
```

```
Function call: ShowMatch(floatVariable, intVariable, CharVariable);
```

If the matched items are not of the same data type, implicit type coercion takes place. For example, if a parameter is of type `int`, an argument that is a `float` expression is coerced to an `int` value before it is passed to the function. As usual in C++, you can avoid unintended type coercion by using explicit type cast or, better yet, by not mixing data types at all.

As we have stressed, a value parameter receives a copy of the argument and, therefore, the caller's argument cannot be accessed directly or changed. When a function returns, the contents of its value parameters are destroyed, along with the contents of its local variables. The difference between value parameters and local variables is that the values of local variables are undefined when a function starts to execute, whereas value parameters are automatically initialized to the values of the corresponding arguments.

Because the contents of value parameters are destroyed when the function returns, they cannot be used to return information to the calling code. What if we do want to return information by modifying the caller's arguments? We must use the second kind of parameter available in C++: reference parameters. Let's look at these in more detail now.

### Reference Parameters

A reference parameter is one that you declare by attaching an ampersand to the name of its data type. It is called a reference parameter because the called function can refer to the corresponding argument directly. Specifically, the function is allowed to inspect and modify the caller's argument.

When a function is invoked using a reference parameter, it is the location (memory address) of the argument—not its value—that is passed to the function. Only one copy of the information exists, and it is used by both the caller and the called function. When a function is called, the argument and the parameter become synonyms for the same location in memory. When a function returns control to its caller, the link between the argument and the parameter is broken. They are synonymous only during a particular call to the function. The only evidence that a matchup between the two ever occurred is that the contents of the argument may have changed (see FIGURE 8.3).

When flow of control is in the main function, temperature can be accessed as shown by the arrow.

![](img/072322c3be4443731901ac3fb2a79d1a_390_0.png)

When flow of control is in function GetTemp, every reference to temp accesses the variable temperature.

![](img/072322c3be4443731901ac3fb2a79d1a_390_1.png)

FIGURE 8.3 Using a Reference Parameter to Access an Argument

Whatever value is left by the called function in this location is the value that the caller will find there. You must be careful when using a reference parameter, because any change made to it affects the argument in the calling code. Here is an example of a heading and a call:

```
Function heading: void ShowMatch(float& num1, int num2, char& letter)
```

```
Function call: ShowMatch(floatVar, intVar, CharVar);
```

For the highlighted arguments, the addresses of floatVar and charVar are passed to num1 and letter, respectively. Because num2 is a value parameter, it receives the value stored in intVar.

Another important difference between value and reference parameters relates to matching arguments with parameters. With value parameters, we said that implicit type coercion occurs (the value of the argument is coerced, if possible, to the data type of the parameter). In contrast, reference parameters require that the matched items must have exactly the same data type.

Earlier in this chapter, we discussed documenting data flow direction in modules. Function parameters corresponding to Out and In/out module parameters must have an ampersand attached to their type when converting them to C++ code. We do not attach an ampersand to In parameters.

The following table summarizes the usage of arguments and parameters.

| Item | Usage |
| :--- | :--- |
| Argument | Appears in a function call. The corresponding parameter may be either a reference parameter or a value parameter. |
| Value parameter | Appears in a function heading. Receives a copy of the value of the corresponding argument, which will be coerced if necessary. |
| Reference parameter | Appears in a function heading. Receives the address of the corresponding argument. Its corresponding type must have an ampersand (&) appended to it. The type of an argument must exactly match the type of the parameter. |
