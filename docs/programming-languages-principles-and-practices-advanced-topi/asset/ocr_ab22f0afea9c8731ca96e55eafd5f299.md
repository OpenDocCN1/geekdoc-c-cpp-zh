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

# Figure 7.13 C program of Figure 7.6 with added code