
(continued)

```
(13) ...
(14) }

(15) main(){
(16) char x;
(17) ...
(18) }
```

## Figure 7.6 C program demonstrating symbol table structure

The names in this program are x, y, p, q, and main, but x and y are each associated with three different declarations with different scopes. Right after the processing of the variable declaration at the beginning of the body of p (line 5 of figure 7.6), the symbol table can be represented as in Figure 7.7. (Since all function definitions are global in C, we do not indicate this explicitly in the attributes of Figure 7.7 and subsequent figures.)

![](img/85124354cf8e5cf8b578cdba2a298d9b_276_0.png)

## Figure 7.7 Symbol table structure at line 5 of Figure 7.6

After the processing of the declaration of the nested block in p, with the local declaration of y (i.e., at line 7 of Figure 7.6), the symbol table is as shown in Figure 7.8.

![](img/85124354cf8e5cf8b578cdba2a298d9b_276_1.png)

## Figure 7.8 Symbol table structure at line 7 of Figure 7.6

Then, when the processing of p has finished (line 10 of Figure 7.6), the symbol table becomes as shown in Figure 7.9 (with the local declaration of y popped from the stack of y declarations at line 8 and then the local declaration of x popped from the x stack at line 10).

![](img/85124354cf8e5cf8b578cdba2a298d9b_277_0.png)

## Figure 7.9 Symbol table structure at line 10 of Figure 7.6

After q is entered (line 13), the symbol table becomes like the one shown in Figure 7.10.

![](img/85124354cf8e5cf8b578cdba2a298d9b_277_1.png)

## Figure 7.10 Symbol table structure at line 13 of Figure 7.6

When q exits (line 14), the symbol table is as shown in Figure 7.11.

| name | bindings |
|---|---|
| x | int global |
| y | char global |
| p | void function |
| q | void function |

## Figure 7.11 Symbol table structure at line 14 of Figure 7.6

Finally, after main is entered (line 17), the symbol table is as shown in Figure 7.12.

| name | bindings |
|---|---|
| x | char local to main -> int global |
| y | char global |
| p | void function |
| q | void function |
| main | int function |

## Figure 7.12 Symbol table structure at line 17 of Figure 7.6

Note that this process maintains the appropriate scope information, including the scope holes for the global declaration of x inside p and the global declaration of y inside q.

This representation of the symbol table assumes that the symbol table processes the declarations statically—that is, prior to execution. This is the case if the symbol table is managed by a compiler, and the bindings of the declarations are all static. However, if the symbol table is managed dynamically, that is, during execution, then declarations are processed as they are encountered along an execution path through the program. This results in a different scope rule, which is usually called dynamic scoping, and our previous lexical scoping rule is sometimes called static scoping.

To show the difference between static and dynamic scoping, let us add some code to the example of Figure 7.6, so that an execution path is established, and also give some values to the variables, so that some output can be generated to emphasize this distinction. The revised example is given in Figure 7.13.

```
(1) #include <stdio.h>
(2) int x = 1;
(3) char y = 'a';
(4) void p()
(5) { double x = 2.5;
(6) printf("%c\n",y);
(7) { int y[10];
(8) }
(9) }
(10) void q(){
(11) int y = 42;
(12) printf("%d\n",x);
(13) p();
(14) }
(15) main(){
(16) char x = 'b';
(17) q();
(18) return 0;
(19) }
```

## Figure 7.13 C program of Figure 7.6 with added code

Now consider what would happen if the symbol table for the code of Figure 7.13 were constructed dynamically as execution proceeds. First, execution begins with main, and all the global declarations must be processed before main begins execution, since main must know about all the declarations that occur before it. Thus, the symbol table at the beginning of the execution (line 17) is as shown in Figure 7.14.

![](img/85124354cf8e5cf8b578cdba2a298d9b_280_0.png)

## Figure 7.14 Symbol table structure at line 17 of Figure 7.13 using dynamic scope

Note that this is the same symbol table used when main is processed statically (Figure 7.12), except that we have now added value attributes to the picture. Note we have yet to process the bodies of any of the other functions.

Now main proceeds to call q, and we begin processing the body of q. The symbol table on entry into q (line 12) is then shown in Figure 7.15.

![](img/85124354cf8e5cf8b578cdba2a298d9b_281_0.png)

## Figure 7.15 Symbol table structure at line 12 of Figure 7.13 using dynamic scope

This is now quite different from the symbol table on entry into q using static processing (Figure 7.10). Note also that each call to q may have a different symbol table on entry, depending on the execution path to that call, whereas when using lexical scoping, each procedure has only one symbol table associated with its entry. (Since there is only one call to q in this example, this doesn't happen in this case.) To continue with the example, q now calls p, and the symbol table becomes like the one shown in Figure 7.16.

![](img/85124354cf8e5cf8b578cdba2a298d9b_282_0.png)

## Figure 7.16 Symbol table structure at line 6 of Figure 7.13 using dynamic scope

Now consider how dynamic scoping will affect the semantics of this program and produce different output. First, note that the actual output of this program (using lexical scoping, which is the standard for most languages, including C) is:

```
1
a
```

since in the first printf statement (line 6), the reference is to the global y, regardless of the execution path, and in the second printf statement (line 12) the reference is to the global x, again regardless of the execution path, and the values of these variables are "a" and 1 throughout the program.

However, using dynamic scoping, the nonlocal references to y and x inside p and q, respectively, can change, depending on the execution path. In this program, the printf statement at line 12 of Figure 7.13 is reached with the symbol table as in Figure 7.15 (with a new declaration of x as the character "b" inside main). Thus, the printf statement will print this character interpreted as an integer (because of the format string "%d\n") as the ASCII value 98. Second, the printf reference to y inside p (line 6 of Figure 7.13) is now the integer y with value 42 defined inside q, as shown in Figure 7.16. This value will now be interpreted as a character (ASCII 42 = "*"), and the program will print the following:

```
98
*
```

> Of course, since C uses lexical scope, we cannot actually execute this program this way. We are using C syntax only as a convenience.

This example brings up many of the issues that make dynamic scoping problematic, and why few languages use it. The first, and perhaps foremost problem, is that under dynamic scoping, when a nonlocal name is used in an expression or statement, the declaration that applies to that name cannot be determined by simply reading the program. Instead, the program must be executed, or its execution traced by hand, to find the applicable declaration (and different executions may lead to different results). Therefore, the semantics of a function can change radically as execution proceeds. You saw this in the example above, where the reference to y in the `printf` statement on line 6 of Figure 7.13 cannot be known until execution time (if we wanted, we could have rewritten this example to make the y reference actually depend on user input). Thus, the semantics of p change during execution.

The example demonstrates another serious problem: Since nonlocal variable references cannot be predicted prior to execution, neither can the data types of these variables. In the example, the reference to y in the `printf` statement on line 6 of Figure 7.13 is assumed to be a character (from the data type of the global y), and we therefore write a character format directive "%c" in the format string of the `printf` function. However, with dynamic scoping, the variable y could have any type when p is executed. That means this formatting directive is likely to be wrong. In the example, we were lucky that C has very liberal conversion rules between two basic data types such as `char` and `int`. However, imagine what would happen if the global y or the local y to q were a `double` or even a user-defined structure—we still are likely not to get a runtime error in C, but predicting the output can be difficult (and machine dependent!). In other, stricter languages like Ada or Pascal, this would definitely lead to a runtime error—not at all what we would like. Thus, static binding of data types (static typing) and dynamic scoping are inherently incompatible. (See Chapter 8 for more on this issue.)

Nevertheless, dynamic scoping remains a possible option for highly dynamic, interpreted languages when we do not expect programs to be extremely large. The reason is that the runtime environment is made considerably simpler by using dynamic scoping in an interpreter. Indeed, at the end of Section 7.1, we noted that the environment in an interpreter includes the symbol table, so it may seem that it is impossible to maintain lexical scope in an interpreter, since, by definition, the symbol table is maintained dynamically. This is not the case. However, maintaining lexical scope dynamically does require some extra structure and bookkeeping (see Chapter 10). Thus, languages like APL, Snobol, and Perl (all interpreted languages with relatively small expected programs) have traditionally opted for dynamic scoping.*

Early dialects of Lisp, too, were dynamically scoped. The inventor of Lisp, John McCarthy, has stated that he felt this was a bug in the initial implementation of Lisp in 1958 (McCarthy [1981], page 180). However, as mentioned in Chapter 3, the popular Scheme dialect of Lisp has used lexical scoping from its inception (Steele and Gabriel [1996], page 249), and Common Lisp (Steele [1982] [1984]) offers lexical scoping as its default option.

Aside from the question of lexical versus dynamic scope, there is significant additional complexity surrounding the structure and behavior of the symbol table that we have not yet discussed. Indeed, the symbol table as we have discussed it so far—a single table for an entire program, with insertions on entry

* Recent versions of Perl now offer lexical scoping.
