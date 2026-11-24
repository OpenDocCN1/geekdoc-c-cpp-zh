
## 14.4 COMPILER CONTROL DIRECTIVES

While developing large programs, you may face one or more of the following situations:

- 1. You have included a file containing some macro definitions. It is not known whether a particular macro (say, TEST) has been defined in that header file. However, you want to be certain that TEST is defined (or not defined).
- 2. Suppose a customer has two different types of computers and you are required to write a program that will run on both the systems. You want to use the same program, but you want to compile it differently for each system.
- 3. You are developing a program (say, for different basis) for selling in the open market. Some customers may insist on having certain additional features. However, you would like to have a single program that would satisfy both types of customers.
- 4. Suppose you are in the process of testing your program, which is rather a large one. You would like to have print calls inserted in certain places to display intermediate results and messages in order to trace the flow of execution and errors, if any. Such statements are called debugging statements. You want these statements to be a part of the program and to become 'active' only when you decide so.

One solution to these problems is to develop different programs to suit the needs of different situations. Another method is to develop a single, comprehensive program that includes all optional codes and then directs the compiler to skip over certain parts of source code when they are not required. Fortunately, the C preprocessor offers a feature known as conditional compilation, which can be used to switch on or off a particular line or group of lines in a program.

### Situation 1

This situation refers to the conditional definition of a macro. We want to ensure that the macro TEST is always defined, irrespective of whether it has been defined in the header file or not. This can be achieved as follows:

```
#include "DEFINE.H"
#ifndef TEST
#define TEST 1
#endif
```

DEFINE.H is the header file that is supposed to contain the definition of TEST macro. The directive.

```
#ifndef TEST
```

searches for the definition of TEST in the header file and if not defined, then all the lines between the #ifndef and the corresponding #endif directive are left 'active' in the program. That is, the preprocessor directive

```
# define TEST
```

is processed.
In case, the TEST has been defined in the header file, the #ifndef condition becomes false, therefore the directive #define TEST is ignored. Remember, you cannot simply write

```
# define TEST 1
```

because if TEST is already defined, an error will occur.

Similar is the case when we want the macro TEST never to be defined. Looking at the following code:

```
#ifdef TEST
#undef TEST
#endif
.....
```

This ensures that even if TEST is defined in the header file, its definition is removed. Here again we cannot simply say

```
#undef TEST
```

because, if TEST is not defined, the directive is erroneous.

### Situation 2

The main concern here is to make the program portable. This can be achieved as follows:

```
.....
main()
{
.....
#ifdef IBM_PC
{
..... code for IBM_PC
.....
}
#else
{
..... code for HP machine
.....
}
#endif
.....
```

If we want the program to run on IBM PC, we include the directive

```
#define IBM_PC
```

in the program; otherwise we don't. Note that the compiler control directives are inside the function. Care must be taken to put the # character at column one.
The compiler compiles the code for IBM PC if IBM-PC is defined, or the code for the HP machine if it is not.

### Situation 3

This is similar to the above situation and therefore the control directives take the following form:

```
#ifdef   ABC
        group-A lines
#else
        group-B lines
#endif
```

Group-A lines are included if the customer ABC is defined. Otherwise, group-B lines are included.

### Situation 4

Debugging and testing are done to detect errors in the program. While the Compiler can detect syntactic and semantic errors, it cannot detect a faulty algorithm where the program executes, but produces wrong results.

The process of error detection and isolation begins with the testing of the program with a known set of test data. The program is divided down and print statements are placed in different parts to see intermediate results. Such statements are called debugging statements and are not required once the errors are isolated and corrected. We can either delete all of them or, alternately, make them inactive using control directives as:

```
--
--
#ifdef   TEST
{
        printf("Array elements\n");
        for (i = 0; i < n; i++)
                printf("%d = %d\n", i, x[i]);
}
#endif
--
--
#ifdef   TEST
        printf(...);
#endif
--
```

The statements between the directives #ifdef and #endif are included only if the macro TEST is defined. Once everything is OK, delete or undefine the TEST. This makes the #ifdef TEST conditions false and therefore all the debugging statements are left out.

The C preprocessor also supports a more general form of test condition - #if directive. This takes the following form:

```
#if   constant expression
{
        statement-1;
        statement-2;
        --
        --
}
#endif
```

The constant-expression may be any logical expression such as:

- TEST <= 3
- (LEVEL == 1) | LEVEL == 2)
- MACHINE == 'A'

If the result of the constant-expression is nonzero (true), then all the statements between the #if and #endif are included for processing; otherwise they are skipped. The names TEST, LEVEL, etc. may be defined as macros.

## 14.5 ANSI ADDITIONS

ANSI committee has added some more preprocessor directives to the existing list given in Table 14.1. They are:

| Directive | Description |
|---|---|
| #elif | Provides alternate test facility |
| #pragma | Specifies certain instructions |
| #error | Stops compilation when an error occurs |

The ANSI standard also includes two new preprocessor operators:

- # Stringizing operator
- ## Token-pasting operator

### #elif Directive

The #elif enables us to establish an 'if..else..if.' sequence for testing multiple conditions. The general form of use of #elif is:

```
#if   expression 1
        statement sequence 1
#elif expression 2
        statement sequence 2
......
......
#elif expression N
        statement sequence N
#endif
```

For example:

```
#if   MACHINE == HCL
#define FILE "hdc.h"
#elif MACHINE == WIPRO
#define FILE "wipro.h"
#elif MACHINE == DCM
#define FILE "dcm.h"
#endif
#include FILE
```

### #pragma Directive

The #pragma is an implementation oriented directive that allows us to specify various instructions to be given to the compiler. It takes the following form:

```
#pragma name
```

where, name is the name of the pragma we want. For example, under Microsoft C,

```
#pragma loop_opt(on)
```

causes loop optimization to be performed. It is ignored, if the compiler does not recognize it.

### #error Directive

The #error directive is used to produce diagnostic messages during debugging. The general form is

```
#error error message
```

When the #error directive is encountered, it displays the error message and terminates processing. Example,

```
#if !defined(FILE_G)
#error NO GRAPHICS FACILITY
#endif
```

Note that we have used a special processor operator defined along with #if. defined is a new addition and takes a name surrounded by parentheses. If a compiler does not support this, we can replace it as follows:

```
#if defined by #ifndef
#if defined by #ifdef
```

### Stringizing Operator #

ANSI C provides an operator called stringizing operator to be used in the definition of macro functions. This operator allows a formal argument within a macro definition to be converted to a string. Consider the example below:

```
#define sum(xy) printf(#xy " = %f\n", xy)
main()
```

```
{
- -
- -
sum(a+b);
- -
}
```

The preprocessor will convert the line

```
sum(a+b);
```

into

```
printf("%a*b", "%f\n", a+b);
```

which is equivalent to

```
printf("%a*b +%f\n", a+b);
```

Note that the ANSI standard also stipulates that adjacent strings will be concatenated.

### Token Pasting Operator ##

The token pasting operator ## defined by ANSI standard enables us to combine two tokens within a macro definition to form a single token. For example:

```
#define combine(s1,s2) s1 ## s2
```

```
main()
{
... ...
... ...
printf("%s", combine(total, sales));
... ...
}
```

The preprocessor transforms the statement printf("%s", combine(total, sales)); into the statement printf("%s", totalsales);

Consider another macro definition: #define print(i) printf("a# i = %d", a##i)

This macro will convert the statement print(5); into the statement

```
printf("a5 = %f", a5)
```
