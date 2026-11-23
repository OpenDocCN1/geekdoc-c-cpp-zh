
## Variable Declarations

All variables must be declared before they are used. The syntax for variable declarations is as follows:

### SYNTAX

```
Type_Name Variable_Name_1, Variable_Name_2, ...;
```

### EXAMPLES

```
int count, number_of_dragons, number_of_trolls;
double distance;
```

Variable declarations provide information the compiler needs in order to implement the variables. Recall that the compiler implements variables as memory locations and that the value of a variable is stored in the memory location assigned to that variable. The value is coded as a string of 0s and 1s. Different types of variables require different sizes of memory locations and different methods for coding their values as a string of 0s and 1s. The computer uses one code to encode integers as a string of 0s and 1s. It uses a different code to encode numbers that have a fractional part. It uses yet another code to encode letters as strings of 0s and 1s. The variable declaration tells the compiler—and, ultimately, the computer—what size memory location to use for the variable and which code to use when representing the variable’s value as a string of 0s and 1s.

### Syntax

The syntax for a programming language (or any other kind of language) is the set of grammar rules for that language. For example, when we talk about the syntax for a variable declaration (as in the box labeled “Variable Declarations”), we are talking about the rules for writing down a well-formed variable declaration. If you follow all the syntax rules for C++, then the compiler will accept your program. Of course, this only guarantees that what you write is legal. It guarantees that your program will do something, but it does not guarantee that your program will do what you want it to do.

### Assignment Statements

The most direct way to change the value of a variable is to use an assignment statement. An assignment statement is an order to the computer saying, “set the value of this variable to what I have written down.” The following line from the program in Display 2.1 is an example of an assignment statement:

```
total_weight = one_weight * number_of_bars;
```

This assignment statement tells the computer to set the value of total_weight equal to the number in the variable one_weight multiplied by the number in number_of_bars. (As we noted in Chapter 1, * is the sign used for multiplication in C++.)

An assignment statement always consists of a variable on the left-hand side of the equal sign and an expression on the right-hand side. An assignment statement ends with a semicolon. The expression on the right-hand side of the equal sign may be a variable, a number, or a more complicated expression made up of variables, numbers, and arithmetic operators such as * and +. An assignment statement instructs the computer to evaluate (that is, to compute the value of) the expression on the right-hand side of the equal sign and to set the value of the variable on the left-hand side equal to the value of that expression. A few more examples may help to clarify the way these assignment statements work.

You may use any arithmetic operator in place of the multiplication sign. The following, for example, is also a valid assignment statement:

```
total_weight = one_weight + number_of_bars;
```

This statement is just like the assignment statements in our sample program, except that it performs addition rather than multiplication. This statement changes the value of total_weight to the sum of the values of one_weight and number_of_bars. Of course, if you made this change in the program in Display 2.1, the program would give incorrect output, but it would still run.

In an assignment statement, the expression on the right-hand side of the equal sign can simply be another variable. The statement

```
total_weight = one_weight;
```

changes the value of the variable total_weight so that it is the same as that of the variable one_weight. If you were to use this in the program in Display 2.1, it would give out incorrectly low values for the total weight of a package (assuming there is more than one candy bar in a package), but it might make sense in some other program.

As another example, the following assignment statement changes the value of number_of_bars to 37:

```
number_of_bars = 37;
```

A number, like the 37 in this example, is called a **constant**, because unlike a variable, its value cannot change.

Since variables can change value over time and since the assignment operator is one vehicle for changing their values, there is an element of time involved in the meaning of an assignment statement. First, the expression on the right-hand side of the equal sign is evaluated. After that, the value of the variable on the left side of the equal sign is changed to the value that was obtained from that expression. This means that a variable can meaningfully occur on both sides of an assignment operator. For example, consider the assignment statement

```
number_of_bars = number_of_bars + 3;
```

This assignment statement may look strange at first. If you read it as an English sentence, it seems to say “the number_of_bars is equal to the number_of_bars plus three.” It may seem to say that, but what it really says is “Make the new value of number_of_bars equal to the old value of number_of_bars plus three.” The equal sign in C++ is not used the same way that it is used in English or in simple mathematics.

### Assignment Statements

In an assignment statement, first the expression on the right-hand side of the equal sign is evaluated, and then the variable on the left-hand side of the equal sign is set equal to this value.

### SYNTAX

```
Variable = Expression;
```

### EXAMPLES

```
distance = rate * time;
count = count + 2;
```

### PITFALL Uninitialized Variables

A variable has no meaningful value until a program gives it one. For example, if the variable minimum_number has not been given a value either as the left-hand side of an assignment statement or by some other means (such as being given an input value with a cin statement), then the following is an error:

```
desired_number = minimum_number + 10;
```

This is because minimum_number has no meaningful value, so the entire expression on the right-hand side of the equal sign has no meaningful value. A variable like minimum_number that has not been given a value is said to be uninitialized. This situation is, in fact, worse than it would be if minimum_number had no value at all. An uninitialized variable, like minimum_number, will simply have some “garbage value.” The value of an uninitialized variable is determined by whatever pattern of 0s and 1s was left in its memory location by the last program that used that portion of memory. Thus if the program is run twice, an uninitialized variable may receive a different value each time the program is run. Whenever a program gives different output on exactly the same input data and without any changes in the program itself, you should suspect an uninitialized variable.

One way to avoid an uninitialized variable is to initialize variables at the same time they are declared. This can be done by adding an equal sign and a value, as follows:

```
int minimum_number = 3;
```

This both declares minimum_number to be a variable of type int and sets the value of the variable minimum_number equal to 3. You can use a more complicated expression involving operations such as addition or multiplication when you initialize a variable inside the declaration in this way. However, a simple constant is what is most often used. You can initialize some, all, or none of the variables in a declaration that lists more than one variable. For example, the following declares three variables and initializes two of them:

```
double rate = 0.07, time, balance = 0.0;
```

C++ allows an alternative notation for initializing variables when they are declared. This alternative notation is illustrated by the following, which is equivalent to the preceding declaration:

```
double rate(0.07), time, balance(0.0);
```

Whether you initialize a variable when it is declared or at some later point in the program depends on the circumstances. Do whatever makes your program the easiest to understand.

### Initializing Variables in Declarations

You can initialize a variable (that is, give it a value) at the time that you declare the variable.

### SYNTAX

```
Type_Name Variable_Name_1 = Expression_for_Value_1,
Variable_Name_2 = Expression_for_Value_2, ... ;
```

### EXAMPLES

```
int count = 0, limit = 10, fudge_factor = 2;
double distance = 999.99;
```

### ALTERNATIVE SYNTAX FOR INITIALIZING IN DECLARATIONS

```
Type_Name Variable_Name_1 (Expression_for_Value_1),
Variable_Name_2 (Expression_for_Value_2), ... ;
```

(continued)
