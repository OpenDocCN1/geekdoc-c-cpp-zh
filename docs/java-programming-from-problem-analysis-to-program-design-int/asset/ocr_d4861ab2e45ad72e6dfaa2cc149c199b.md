concept or technique completely, don't use it until your understanding is complete. The problem of using partially understood concepts and techniques can be illustrated by the following program.

Suppose that we want to write a program that analyzes a student's GPA. If the GPA is greater than or equal to 3.9, the student makes the dean's honor list. If the GPA is less than 2.00, the student is sent a warning letter indicating that the GPA is below the graduation requirement. So consider the following program:

# //GPA program with bugs.

```
import java.util.*;
public class GPABugProg
{
   static Scanner console = new Scanner(System.in);
   public static void main(String[] args)
   {
      double gpa;
      System.out.print("Enter the GPA: ");
      gpa = console.nextDouble();
      System.out.println();
      if (gpa > 2.0)
         if (gpa >= 3.9)
            System.out.println("Dean's Honor List.");
      else
         System.out.println("The GPA is below the "
            + "graduation requirement. \nSee your "
            + "academic advisor.");
   }
}
```

# Sample Runs: (In these sample runs, the user input is shaded.)

# Sample Run 1:

Enter the GPA: 3.91

Dean's Honor List.

# Sample Run 2:

Enter the GPA: 3.8

The GPA is below the graduation requirement. See your academic advisor.

# Sample Run 3:

Enter the GPA: 1.95