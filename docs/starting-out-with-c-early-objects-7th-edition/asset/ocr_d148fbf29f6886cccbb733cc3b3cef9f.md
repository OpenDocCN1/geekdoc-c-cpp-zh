# Program 11-14

```
// This program demonstrates the bounds-checking
// capabilities of the IntArray class.
import java.io.*;
import java.io.IOException;
import IntArray.*;

public class BoundsDemo
{
   public static void main(String args[])
   {
      IntArray table = new IntArray(10);
      int count;

      // Store values in the array.
      for (count = 0; count < table.size(); count++)
         table[count] = count;

      // Display the values in the array.
      for (count = 0; count < table.size(); count++)
         System.out.print(table[count] + " ");

      System.out.println();

      // Attempting to store outside the array bounds!
      count = table.size();
      table[count] = 99;

      System.out.println();
   }
}
```

```
1 2 3 4 5 6 7 8 9
Attempting to store outside the array bounds!
Exception: Subscript out of range.
```

# Checkpoint

11.14 Assume there is a class named Pet. Write the prototype for a member function of Pet that overloads the - operator.

11.15 Assume that dog and cat are instances of the Pet class, which has overloaded the - operator. Rewrite the following statement so it appears in function call notation instead of operator notation:
dog - cat;

11.16 What is the disadvantage of an