In the chapter Introduction to Methods, you will learn methods, avoiding repetitive code like that shown here.

```
Console.Write("Enter an integer ");
numberString = Console.ReadLine();
num1 = Convert.ToInt32(numberString);
Console.Write("Enter an integer ");
numberString = Console.ReadLine();
num2 = Convert.ToInt32(numberString);
Console.Write("Enter an integer ");
numberString = Console.ReadLine();
num3 = Convert.ToInt32(numberString);
```

+   4. If the first number and the second number are equal, there are two possibilities: either the first is also equal to the third, in which case all three numbers are equal, or the first is not equal to the third, in which case only the first two numbers are equal. Insert the following code:
+   
+   if(num1 == num2)
+   if(num1 == num3)
+   Console.WriteLine("All three numbers are equal");
+   else
+   Console.WriteLine("First two are equal");

+   5. If the first two numbers are not equal, but the first and third are equal, display an appropriate message. For clarity, the else should vertically align under if(num1 == num2).
+   
+   else
+   if(num1 == num3)
+   Console.WriteLine("First and last are equal");

+   6. When num1 and num2 are not equal, and num1 and num3 are not equal, but num2 and num3 are equal, display an appropriate message. For clarity, the else should vertically align under if(num1 == num3).
+   
+   else
+   if(num2 == num3)
+   Console.WriteLine("Last two are equal");

+   7. Finally, if none of the pairs (num1 and num2, num1 and num3, or num2 and num3) are equal, display an appropriate message. For clarity, the else should vertically align under if(num2 == num3).
+   
+   else
+   Console.WriteLine
+   ("No two numbers are equal");

+   8. Add a closing curly brace for the Main() method and a closing curly brace for the class.

+   9. Save the file as CompareThreeNumbers.cs. Compile the program, then execute it several times, providing different combinations of equal and nonequal integers when prompted. Figure 4-25 shows several executions of the program.