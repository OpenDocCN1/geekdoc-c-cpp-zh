**Good Programming Practice 4.4** Unlike binary operators, the unary increment and decrement operators should be placed next to their operands, with no intervening spaces.

# # Difference Between Prefix Increment and Postfix Increment Operators

Figure 4.15 demonstrates the difference between the prefix increment and postfix increment versions of the `++` increment operator. The decrement operator (`--`) works similarly.

```
// Fig. 4.15: Increment.java
// Prefix increment and postfix increment operators.

public class Increment {
   public static void main(String[] args) {
      // demonstrate postfix increment operator
      int c = 5;
      System.out.printf("%c before postincrement: %d\n", c); // prints 5
      System.out.printf(" postincrementing c: %d\n", c++); // prints 5
      System.out.printf("%c after postincrement: %d\n\n", c); // prints 6

      System.out.println(); // skip a line

      // demonstrate prefix increment operator
      c = 5;
      System.out.printf("%c before preincrement: %d\n", c); // prints 5
      System.out.printf(" preincrementing c: %d\n", ++c); // prints 6
      System.out.printf("%c after preincrement: %d\n", c); // prints 6
   } 
}
```

```
c before postincrement: 5
postincrementing c: 5
c after postincrement: 6

c before preincrement: 5
preincrementing c: 6
c after preincrement: 6
```

**Fig. 4.15** | Prefix increment and postfix increment operators.

Line 7 initializes the variable c to 5, and line 8 outputs c’s initial value. Line 9 outputs the value of the expression c++. This expression postincrements the variable c, so c’s original value (5) is output, then c’s value is incremented (to 6). Thus, line 9 outputs c’s initial value (5) again. Line 10 outputs c’s new value (6) to prove that the variable’s value was indeed incremented in line 9.

Line 15 resets c’s value to 5, and line 16 outputs c’s value. Line 17 outputs the value of the expression ++c. This expression preincrements c, so its value is incremented; then the new value (6) is output. Line 18 outputs c’s value again to show that the value of c is still 6 after line 17 executes.