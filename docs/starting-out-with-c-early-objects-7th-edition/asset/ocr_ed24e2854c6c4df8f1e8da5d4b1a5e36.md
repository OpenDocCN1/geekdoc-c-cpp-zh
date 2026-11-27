# 4.32 Rewrite the following conditional expressions as if/else statements.

+   a) j > k ? 90 : 97 : 12;
+   b) boolean x = k >= 10 ? y != 22 : y != 35;
+   c) total += count == 1 ? 7 : sales : count * sales;
+   d) System.out.println((count % 2) == 0 ? "Even" : "Odd");

# 4.33 What will the following program display?

```
public class Mystery2
{
   public static void main(String args[])
   {
      int count; // initialize count
      count = 1;
      while (count <= 10)
      {
         System.out.println(count % 2 == 1 ? "****" : "++++++++");
         ++count;
      } // end while
      System.out.println();
   } // end main
} // end class Mystery2
```

# 4.12 The switch Statement

CONCEPT: The switch statement lets the value of a variable or expression determine where the program will branch to.

A branch occurs when one part of a program causes another part to execute. The if/else if statement allows your program to branch into one of several possible paths. It performs a series of tests (usually on the same variable) and then branches to the test that is true. The switch statement is a similar mechanism. It, however, tests the value of an integer expression and then uses that value to determine which set of statements to branch to. Here is the format of the switch statement: