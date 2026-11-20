| expression | !expression |
|---|---|
| false | true |
| true | false |

Fig. 5.17 | ! (logical negation, or logical NOT) operator truth table.

# Logical Operators Example

Figure 5.18 uses logical operators to produce the truth tables discussed in this section. The output shows the boolean expression that was evaluated and its result. We used the %b format specifier to display the word “true” or the word “false” based on a boolean expression’s value. Lines 9–13 produce the truth table for &&. Lines 16–20 produce the truth table for ||. Lines 23–27 produce the truth table for &. Lines 30–35 produce the truth table for |. Lines 38–43 produce the truth table for ^. Lines 46–47 produce the truth table for !.

```
// Fig. 5.18: LogicalOperators.java
// Logical operators.

public class LogicalOperators
{
   public static void main( String[] args )
   {
      // create truth table for && (conditional AND) operator
      System.out.printf( "%s\n%s: %b\n%s: %b\n%b\n%s: %b\n%s: %b\n",
         "Conditional AND (&&)", "false && false", ( false && false ),
         "false && true", ( false && true ),
         "true && false", ( true && false ),
         "true && true", ( true && true ) );

      // create truth table for || (conditional OR) operator
      System.out.printf( "%s\n%s: %b\n%s: %b\n%b\n%s: %b\n%s: %b\n",
         "Conditional OR (||", "false || false", ( false || false ),
         "false || true", ( false || true ),
         "true || false", ( true || false ),
         "true || true", ( true || true ) );

      // create truth table for & (boolean logical AND) operator
      System.out.printf( "%s\n%s: %b\n%s: %b\n%b\n%s: %b\n%s: %b\n",
         "Boolean logical AND (&)", "false & false", ( false & false ),
         "false & true", ( false & true ),
         "true & false", ( true & false ),
         "true & true", ( true & true ) );

      // create truth table for | (boolean logical inclusive OR) operator
      System.out.printf( "%s\n%s: %b\n%s: %b\n%b\n%s: %b\n%s: %b\n",
         "Boolean logical inclusive OR (|",
```

Fig. 5.18 | Logical operators. (Part 1 of 2.)