selecting two names that are different only in their use of uppercase and lowercase letters, such as LARGE and large. Also try not to use two names that differ only in the presence or absence of an underscore (x_coord and x_coord).

# EXERCISES FOR SECTION 2.1

# Self-Check

+   1. Which of the following identifiers are (a) C reserved words, (b) standard identifiers, (c) conventionally used as constant macro names, (d) other valid identifiers, and (e) invalid identifiers?
+      void MAX_ENTRIES double time G Sue's
+      return print xyz123 part# "char" #insert
+      this_is_a_long_one
+   2. Why should `z (2.7182818)` be defined as a constant macro?
+   3. What part of a C implementation changes the text of a C program just before it is compiled? Name two directives that give instructions about these changes.
+   4. Why shouldn't you use a standard identifier as the name of a memory cell in a program? Can you use a reserved word instead?

# 2.2 Variable Declarations and Data Types

# Variable Declarations

variable a name associated with a memory cell whose value can change
variable declarations statements that communicate to the compiler the characteristics of variables in the program and the kind of information stored in each variable

The memory cells used for storing a program's input data and its computational results are called **variables** because the values stored in variables can change (and usually do) as the program executes. The **variable declarations** in a C program communicate to the C compiler the names of all variables used in a program. They also tell the compiler what kind of information will be stored in each variable and how that information will be represented in memory. The variable

```
double miles; /* input - distance in miles. */
double kms; /* output - distance in kilometers */
```

give the names of two variables (miles, kms) used to store real numbers. Note that C ignores the comments on the right of each line describing the usage of each variable.
A variable declaration begins with an identifier (for example, **double**) that tells the C compiler the type of data (such as a real number) stored in a particular variable. You can declare variables for any data type. C requires you to declare every variable used in a program.