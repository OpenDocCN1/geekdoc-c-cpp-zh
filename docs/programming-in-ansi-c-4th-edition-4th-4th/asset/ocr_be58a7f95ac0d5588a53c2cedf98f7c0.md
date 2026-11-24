# Situation 3

This is similar to the above situation and therefore the control directives take the following form:

```
#ifdef   ABC
        group-A lines
#else
        group-B lines
#endif
```

Group-A lines are included if the customer ABC is defined. Otherwise, group-B lines are included.

# Situation 4

Debugging and testing are done to detect errors in the program. While the Compiler can detect syntactic and semantic errors, it cannot detect a faulty algorithm where the program executes, but produces wrong results.

The process of error detection and isolation begins with the testing of the program with a known set of test data. The program is divided down and print statements are placed in different parts to see intermediate results. Such statements are called debugging statements and are not required once the errors are isolated and corrected. We can either delete all of them or, alternately, make them inactive using control directives as:

```
--
--
#ifdef   TEST
{
        printf("Array elements\n");
        for (i = 0; i < n; ++)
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

+   TEST <= 3
+   (LEVEL == 1) | LEVEL == 2)
+   MACHINE == 'A'

If the result of the constant-expression is nonzero (true), then all the statements between the #if and #endif are included for processing; otherwise they are skipped. The names TEST, LEVEL, etc. may be defined as macros.

# 14.5 ANSI ADDITIONS

ANSI committee has added some more preprocessor directives to the existing list given in Table 14.1. They are:

| Directive | Description |
|---|---|
| #elif | Provides alternate test facility |
| #pragma | Specifies certain instructions |
| #error | Stops compilation when an error occurs |

The ANSI standard also includes two new preprocessor operators:

+   # Stringizing operator
+   ## Token-pasting operator

# # elif Directive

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
```