A program is nothing but a set of instructions. Different instructions saw us to achieve different tasks in a program. In the last chapter we saw how to write simple C programs by using different instructions. In this chapter we would explore the instructions that we used in these programs.

# Types of Instructions

There are three types of instructions in C:

+   (a) Type Declaration Instruction – This instruction is used to declare the types of variables used in a C program.
+   (b) Arithmetic Instruction – This instruction is used to perform arithmetic operations on constants and variables.
+   (c) Control Instruction – This instruction is used to control the sequence of execution of various statements in a C program.

Let us now take a closer look at these instructions.

# Type Declaration Instruction

This instruction is used to declare the types of variables being used in the program. The type declaration instruction is written at the beginning of main() function. A few examples are shown below.

```
int bas ;
float rs, grosssal ;
char name, code ;
```

Here are a few subtle variations of the type declaration instruction...

+   (a) While declaring the type of a variable, we can also initialize it as shown below.

```
int i = 10, j = 25 ;
float a = 1.5, b = 1.99 + 2.4 * 1.44 ;
```

+   (b) A variable must stand defined before using it. The following statement is illegal since we are using variable a before defining it.

```
float b = a + 3.1, a = 1.5 ;
```

+   (c) The following statements would work: