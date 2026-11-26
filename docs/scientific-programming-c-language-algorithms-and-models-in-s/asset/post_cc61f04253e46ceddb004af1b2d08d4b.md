
in this context the meaning of the variables is different from the one in Listing 3.7. For coherence, it is appropriate to give names which reflect the correct meaning.

## 4.2.2 The selection operator

When the selection control is used to determine the value of an expression which depends on whether a condition occurs or not, it is sometimes preferable to use a single, ternary C operator: the operator ?. For example, a structure determining the maximum between two values a and b, could be the following:

```
(a > b) ? (max = a) : (max = b);
```

First, the expression to the left of the question mark (a > b) is evaluated. If this expression is true, the expression to the left of the colon is evaluated. Otherwise, the one to the right. Note that we are not dealing with statements, but rather with expressions. Therefore, the semicolon and the parentheses are compulsory. Indeed, a completely analogue statement is

```
max = (a > b) ? a : b;
```

where the parentheses are not required as each expression simply consists of the variable value. This statement can be read like this: «Is a larger than b? If yes, evaluate the value of a, otherwise that of b». The expression to the right of the ? operator assumes the value of either a or b and the result is assigned to max.

## 4.3 Iterations

The third structure foreseen by the Böhm-Jacopini theorem is the iteration allowing the cyclic repetition of a block of statements. It can appear under various forms, which are all equivalent to each other. Indeed, it is possible to pass from one form to another by appropriately modifying the conditions. A first case is shown in Figure 4.4 (a). In this so-called while-do form, once the statement block I1 has been executed, the condition C is checked. If the condition C is true, the block Ia is executed, at the end of which the program checks the validity of the condition C again. If it is still true, the statements Ia are executed again. At a certain point, they may alter the value of the condition C. In this case the iterative cycle terminates and the program jumps to execute the statements I2. The flow chart of Figure 4.4 (a) can be read as following: «As long as C is true, Ia will be executed».

![](img/570d1241c963f2cc16893c13be889b10_129_0.png)

Fig. 4.4 Two forms of the iteration structure: while-do (a) and do-while (b).

In this form, the condition C is evaluated at least once. In case it is false at the beginning of the cycle, the statements Ia are never executed. Alternatively, the iterative structure could have the do-while form, as the one represented in Figure 4.4 (b). Here, the statements Ia are executed at least once in any case. Only when these are completed, the value of the logical expression C is determined. If it results to be true, the statements Ia continue to be executed. On the contrary, if it is false, the iterative cycle is exited and the I2 statements are executed. The two forms, while-do and do-while, are completely equivalent. Reformulating the condition C allows one to move the statement block Ia and change the form of the structure.

In C the iteration control structure can be achieved in both forms provided by the Böhm-Jacopini theorem. To build the first iteration form, C provides the while statement. Its syntax is

```
while (expression) statement
```

In this form the do term is not explicitly required. First, the logical value corresponding to the expression is determined. Only if it results to be true, the statement is executed. This sequence is repeated indefinitely as long as the expression results to be true. Again, the statement can be compound and it is recommended to use the curly brackets even when it is not strictly necessary as in the following example:

```
int i = 0, S = 0;
while (i < 10) {
    S += i++;
}
```

where the variable S will contain the sum of the numbers from 0 to 9 at the end of the cycle.

If the value of the expression remains permanently true, the cycle continues indefinitely. In this case the program execution can only be stopped by sending it a so-called kill signal (on many systems this is achieved pressing the key combination Ctrl+C). This behavior could be desirable, as in

```
while (1) {
    ...
}
```

Using the constant 1 as an expression (or whatever other constant apart from zero) guarantees the condition is always true. Sometimes it happens that this behavior is due to an erroneous formulation of the expression. In the latter case, the program seems to be stuck. To understand what is going on, we can insert some appropriate print statements6. The program of Listing 4.3 contains an obvious cycle management error. Indeed, the initial value of i must be different from zero in order to stop the cycle.

```
#include <stdio.h>

main() {
    int i = 0;
    printf("i: %d\n", i);
    while (i < 1000) {
        i *= 2;
    }
    printf("%d\n", i);
}
```

### Listing 4.3 A program with an infinite cycle.

In any case, we expect to see at least a part of the messages to be printed on screen (i: 0). On some systems, this may not occur, causing the programmer to erroneously search for the problem in the statements preceding line 5. This happens because I/O operations are generally slower than memory operations. This is why the operating system does not immediately execute the printing operations. The characters to be printed are instead sent to a memory buffer, i.e., a reserved area of the operating system where these characters are temporarily stored. The buffer is emptied when full or when certain characters are to be printed. Emptying the buffer coincides with the effective printing of the messages. The fflush(0) statement enforces the buffer to be emptied. We do not discuss this function in detail as it requires some of the notions described in Section 6.7. For now, we are only interested in knowing that if we insert the statement

```
fflush(0);
```

after line 5, the printf function is executed completely (i.e., the characters are actually printed on screen).

If the block of statements needs to be executed at least once, the do-while construct might be more appropriate. This control structure has the following form:

```
do statement while (expression) ;
```

In this way, the statement is executed at least a first time in any case, before the truth value of the condition represented by the expression is evaluated. If it results to be true, the statement is repeated, and otherwise the successive statements are executed next. Note that, as usual, the statement must end with a semicolon. If curly brackets are used, the statement is, apart from safer, also more comprehensible:

```
do {
    statement
} while (expression) ;
```

The do-while construct may serve to check whether the input supplied by a user during operation is valid. Let us consider once more the program of Listing 4.2. If the user inserts an undefined option (e.g. 3) the program interprets it as a request to proceed with the conversion from degrees Celsius to degrees Fahrenheit. To avoid this and, in case this error does occur, to offer the user at the same time the possibility to insert his choice again, we could use the code shown in Listing 4.4.

```
int option;
offset = 32. ;
do
{
    printf("Press\n1) to convert from F into C\n"
    "2) to convert from C into F\n\aChoice:");
    scanf("%d", &option);
    if ((option == 1) && (option == 2)) {
        printf("Wrong input. Repeat selection...\n");
    }
} while ((option != 1) && (option != 2));
```

### Listing 4.4 Use of the do-while construct.

In this example, the initial value of option is completely irrelevant. Indeed, once the program has reached line 7, it executes the lines between curly brackets anyway, thus acquiring the value of option from the keyboard. The condition on line 11 is true on the whole if and only if option assumes a value different from the expected ones. In this case, a message inviting the user to repeat the input is printed on the screen. The same condition is included in the do-while construct, and if the user made a mistake, the lines between curly brackets are executed again. This continues until the user correctly selects either 1 or 2. In cases like these, the break statement may be included to make the code more compact and clear (Listing 4.5).

```
do {
    printf("Press\n1) to convert from F into C\n"
    "2) to convert from C into F\n\aChoice:");
    scanf("%d", &option);
    if ((option == 1) || (option == 2)) {
        break;
    }
    printf("Wrong input. Repeat selection...\n");
} while (1);
```

### Listing 4.5 Use of break.

As soon as the condition on line 5 occurs (i.e., when the user selects a correct option) the cycle is interrupted at the break statement. The latter generates a jump to the statement following the while, which therefore no longer needs to contain a condition depending on what takes place inside the cycle. As mentioned before, some consider the use of the break statement unfortunate and it can actually easily be replaced by an alternative and, to some degree, more elegant technique as the one of Listing 4.6.
