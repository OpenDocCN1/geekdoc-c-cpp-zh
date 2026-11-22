The extra semicolon in the first line below

```
if (csr_or_frgt == 'C'); /* error - improper placement of ;*/
printf("Cruiser\n");
printf("Combat ship\n");
```

does not cause a violation of C syntax rules because the compiler translates the first line as a single-alternative if statement with an empty statement implying no action if the condition is true. The first printf loses its dependency on the value of the condition, so both calls to printf are executed unconditionally.

# if Statement (One Alternative)

FORM: if (condition) statement;

EXAMPLE:
if (x > 0.0)
    pos_prod = pos_prod * x;

INTERPRETATION: If condition evaluates to true (a nonzero value), then statement; is executed; otherwise, statement; is skipped.

# if Statement (Two Alternatives)

FORM: if (condition)
    statement;
else
    statement;

EXAMPLE:
if (x >= 0.0)
    printf("positive\n");
else
    printf("negative\n");

INTERPRETATION: If condition evaluates to true ( a nonzero value), then statement; is executed and statement; is skipped; otherwise, statement; is skipped and statement; is executed.

# Program Style Format of the if Statement

All if statement examples in this text indent statement_T and statement_F. The word else is typed without indentation on a separate line. The format of the if statement makes its meaning apparent and is used solely to improve program readability; the format makes no difference to the compiler.