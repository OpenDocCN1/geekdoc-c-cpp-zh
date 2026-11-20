```
// Fig. 5.2: ForCounter.java
// Counter-controlled iteration with the for iteration statement.

public class ForCounter {
   public static void main( String[] args ) {
      // statement header includes initialization,
      // loop-continuation condition and increment
      for ( int counter = 1; counter <= 10; counter++ ) {
         System.out.printf( "%d ", counter );
      }

      System.out.println();
   }
}
```

```
1 2 3 4 5 6 7 8 9 10
```

# Fig. 5.2 | Counter-controlled iteration with the for iteration statement.

required semicolons. Because the initial value of counter is 1, the condition initially is true. Therefore, the body statement (line 9) displays control variable counter's value, namely 1. After executing the loop's body, the program increments counter in the expression counter++, which appears to the right of the second semicolon. Then the loop-continuation test is performed again to determine whether the program should continue with the next iteration of the loop. At this point, the control variable's value is 2, so the condition is still true (the final value is not exceeded)—thus, the program performs the body statement again (i.e., the next iteration of the loop). This process continues until the numbers 1 through 10 have been displayed and the counter's value becomes 11, causing the loop-continuation test to fail and iteration to terminate (after 10 iterations of the loop body). Then the program performs the first statement after the for—in this case, line 12.

Figure 5.2 uses (in line 8) the loop-continuation condition counter <= 10. If you incorrectly specified counter < 10 as the condition, the loop would iterate only nine times. This is a common logic error called an off-by-one error.

**Common Programming Error 5.2**
Using an incorrect relational operator or an incorrect final value of a loop counter in the loop-continuation condition of an iteration statement can cause an off-by-one error.

**Error-Prevention Tip 5.2**
Using the final value and operator <= in a loop's condition helps avoid off-by-one errors. For a loop that outputs 1 to 10, the loop-continuation condition should be counter <= 10 rather than counter < 10 (which causes an off-by-one error) or counter < 11 (which is correct). Many programmers prefer so-called zero-based counting, in which to count 10 times, counter would be initialized to zero and the loop-continuation test would be counter < 10.

**Error-Prevention Tip 5.3**
As Chapter 4 mentioned, integers can overflow, causing logic errors. A loop's control variable also could overflow. Write your loop conditions carefully to prevent this.