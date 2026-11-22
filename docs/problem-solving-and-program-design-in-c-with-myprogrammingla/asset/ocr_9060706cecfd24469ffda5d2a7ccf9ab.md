# FIGURE 12.13 Program Using a Macro with Formal Parameters

```
/* Shows the definition and use of a macro */
#include <stdio.h>
#define LABEL_PRINT_INT(label, num) printf("%s = %d", (label), (num))
int
main(void)
{
    int r = 5, t = 12;
    LABEL_PRINT_INT("rabbit", r);
    printf(" ");
    LABEL_PRINT_INT("tiger", t + 2);
    printf("\n");
    return(0);
}
rabbit = 5  tiger = 14
```

macro expansion process of replacing a macro call by its meaning

by a copy of the macro body with appropriate parameter substitution, printf("%s = %d", ("rabbit"), (r)) is called **macro expansion**. When doing this replacement, the C preprocessor matches each macro parameter name with the corresponding actual argument. Then, in a copy of the macro body, every occurrence of a formal parameter name is replaced by the actual argument. This modified macro body takes the place of the macro call in the text of the program. Figure 12.14 illustrates the process of macro expansion of the last macro call in our sample program. Notice that only the macro name and its argument list are involved in the macro expansion process. The semicolon at the end of the macro call line is unaffected. It would be a mistake to include a semicolon at the end of the printf call in the macro body. If a semicolon were placed there, the statements resulting from macro expansion of our two macro calls would both end in **two** semicolons.

# Use of Parentheses in Macro Body

You will notice that in the body of LABEL_PRINT_INT, each occurrence of a formal parameter of the macro is enclosed in parentheses. The use of adequate parentheses