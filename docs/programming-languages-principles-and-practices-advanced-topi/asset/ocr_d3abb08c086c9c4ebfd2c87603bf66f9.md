of the caller, while the procedure will be executed in its defining environment. To see how this works, consider the example in Figure 10.4.

```
(1) #include <stdio.h>
(2) int i;
(3) int p(int y)
(4) { int j = y;
(5) i++;
(6) return j+y;
(7) }
(8) void q(void)
(9) { int j = 2;
(10) i = 0;
(11) printf("%d\n", p(i + j));
(12) }
(13) main()
(14) { q();
(15) return 0;
(16) }
```

# Figure 10.4 Pass by name example (in C syntax)

The argument i + j to the call to p from q is evaluated every time the parameter y is encountered inside p. The expression i + j is, however, evaluated as though it were still inside q, so on line 4 in p it produces the value 2. Then, on line 6, since i is now 1, it produces the value 3 (the j in the expression i + j is the j of q, so it hasn’t changed, even though the i inside p has). Thus, if pass by name is used for the parameter y of p in the program, the program will print 5.

Historically, the interpretation of pass by name arguments as functions to be evaluated during the execution of the called procedure was expressed by referring to the arguments as thunks? For example, the above C code could actually imitate pass by name using a function, except for the fact that it uses the local definition of j inside q. If we make j global, then the following C code will actually print 5, just as if pass by name were used in the previous code:

```
#include <stdio.h>
int i,j;
int i_plus_j(void)
{ return i+j; }
```

> 'Presumably, the image was of little machines that “hunked” into place each time they were needed.'