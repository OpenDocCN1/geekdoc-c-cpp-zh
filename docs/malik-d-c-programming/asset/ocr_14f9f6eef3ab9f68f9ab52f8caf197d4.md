+   43. What is the output of the following program segment? (5)
+   ```cpp
+   int count = 1;
+   do
+     cout << count * (count - 2) << " ";
+   while (count++ <= 5);
+   cout << endl;
+   ```

+   44. What is the output of the following code? (6)
+   ```cpp
+   int num = 12;
+   while (num > 0)
+   {
+     if (num % 5 == 0)
+       break;
+     cout << num << " ";
+     num = num - 2;
+   }
+   cout << endl;
+   ```

+   45. What is the output of the following code? (6)
+   ```cpp
+   int num = 12;
+   while (num > 0)
+   {
+     if (num % 5 == 0)
+     {
+       num++;
+       continue;
+     }
+     cout << num << " ";
+     num = num - 2;
+   }
+   cout << endl;
+   ```

+   46. What does a break statement do in a loop? (6)

# PROGRAMMING EXERCISES

+   1. Write a program that prompts the user to input an integer and then outputs both the individual digits of the number and the sum of the digits. For example, it should output individual digits of 3456 as 3 4 5 6, output the individual digits of 8030 as 8 0 3 0, output the individual digits of 2345526 as 2 3 4 5 5 2 6, output the individual digits of 4000 as 4 0 0 0, and output the individual digits of -2345 as 2 3 4 5.