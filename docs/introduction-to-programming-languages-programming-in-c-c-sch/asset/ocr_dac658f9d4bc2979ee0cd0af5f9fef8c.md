Macros are more efficient than procedure calls because the body part of the macro is copied into the statement where the macro is called. No control flow change is necessary. This process is also called inlining. On the other hand, if the macro is implemented as a procedure/function:

```
```
#define MAXVAL 100
int QUADFN(a,b) { return a*a + b*b - 2*a*b; }
...
x = MAXVAL + QUADFN(5,16);
y = MAXVAL - QUADFN(1,3);
```
```

a procedure will cause a control flow change that usually needs to save the processor environment, including registers and the program counter (return address), onto the stack. This process sometimes is called out-lining. Obviously, inlining is much more efficient than out-lining.

Macro preprocessing is a very simple and straightforward substitution of the macro body for the macro name. It is the programmer's responsibility to make sure that such a simple substitution will produce the correct code. A slight overlook could lead to a programming error. For example, if we want to define a macro to obtain the absolute value of a variable, we write the following macro in C:

```
```
#define abs(a) ((a<0) ? -a : a)
```
```

where the C statement ((a<0) ? -a : a) returns -a if a<0; otherwise, it returns a.

This macro definition of the absolute-value function looks correct, but it is not. For example, if we call the macro in the following statement:

```
```
j = abs(2+5); // we expect 7 to be assigned to j.
```
```

The statement does produce a correct result. However, if we call the macro in the following statement:

```
```
j = abs(2-5); // we expect +3 to be assigned to j.
```
```

The statement will produce an incorrect result. The reason is that the macro-processor will replace "abs (2-5)" by "((a<0) ? -a : a)" and then replace the parameter "a" by "2-5", resulting in the statement:

```
```
j = ((2-5 < 0) ? -2-5 : 2-5);
```
```

Since (2-5 < 0) is true, this statement will produce the result of -2-5 = -7, which is assigned to the variable j. Obviously, this result is incorrect, because we expect +3 to be assigned to j.

Examine a further example. If we write a statement:

```
```
j = abs(-2-5);
```
```

The macro-processor will replace "abs (-2-5)" by "((a<0) ? -a : a)" and then replace the parameter "a" by "-2-5", resulting in the statement:

```
```
j = ((-2-5 < 0) ? --2-5 : -2-5);
```
```

The "--2" in the preprocessed statement may result in a compiler error.

The problem in this abs(a) macro is that we expect the expression that replaces a to be a unit. All operations within the unit should be done before -a is performed. This is the case when we write a function or procedure. However, the macro replacement is not guarantee this order of operation, and the programmer must understand the difference. A correct version of the abs(a) macro is:

```
```
#define abs(a) ((a<0) ? -(a) : a) // correct version of abs(a) macro
```
```