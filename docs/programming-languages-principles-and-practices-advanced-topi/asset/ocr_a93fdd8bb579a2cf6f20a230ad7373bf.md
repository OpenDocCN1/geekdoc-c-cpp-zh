a new grammar rule is added to the grammar of Figure 6.18 (and the start symbol is changed to command):

```
command → expr ’\n’
```

In effect, this grammar rule makes the newline character (“\n”) into the marker for the end of the input (just like the $ token discussed earlier in this chapter).

Finally, we note that the timing of the computation of the results in each procedure ensures that the operators + and * are left-associative.

```
(1) #include <ctype.h>
(2) #include <stdlib.h>
(3) #include <stdio.h>
(4) int token; /* holds the current input character for the parse */
(5) /* declarations to allow arbitrary recursion */
(6) void command();
(7) int expr();
(8) int term();
(9) int factor();
(10) int number();
(11) int digit();
(12) void error(char* message){
(13) printf("parse error: %s\n", message);
(14) exit(1);
(15) }
(16) void getToken(){
(17) /* tokens are characters */
(18) token = getchar();
(19) }
(20) void match(char c, char* message){
(21) if (token == c) getToken();
(22) else error(message);
(23) }
(24) void command(){
(25) /* command -> expr '\n' */
(26) int result = expr();
(27) if (token == '\n') /* end the parse and print the result */
(28) printf("The result is: %d\n", result);
(29) else error("tokens after end of expression");
(30) }
```

Figure 6.24 A calculator for simple integer arithmetic expressions using recursive-descent parsing (continues)