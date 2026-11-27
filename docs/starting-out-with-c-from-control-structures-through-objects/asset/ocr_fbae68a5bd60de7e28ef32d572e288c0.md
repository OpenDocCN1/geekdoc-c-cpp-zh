# Algorithm Workbench

+   35. Write a while loop that lets the user enter a number. The number should be multiplied by 10, and the result stored in the variable product. The loop should iterate as long as product contains a value less than 100.

+   36. Write a do-while loop that asks the user to enter two numbers. The numbers should be added and the sum displayed. The user should be asked if he or she wishes to perform the operation again. If so, the loop should repeat; otherwise it should terminate.

+   37. Write a for loop that displays the following set of numbers:
+   0, 10, 20, 30, 40, 50 . . . 1000

+   38. Write a loop that asks the user to enter a number. The loop should iterate 10 times and keep a running total of the numbers entered.

+   39. Write a nested loop that displays 10 rows of # characters. There should be 15 # characters in each row.

+   40. Convert the following while loop to a do-while loop:
+   ```
+   int x = 1;
+   while (x > 0)
+   {
+       cout << "enter a number: ";
+       cin >> x;
+   }
+   ```

+   41. Convert the following do-while loop to a while loop:
+   ```
+   char sure;
+   do
+   {
+       cout << "Are you sure you want to quit? ";
+       cin >> sure;
+   } while (sure != 'Y' && sure != 'N');
+   ```

+   42. Convert the following while loop to a for loop:
+   ```
+   int count = 0;
+   while (count < 50)
+   {
+       cout << "count is " << count << endl;
+       count++;
+   }
+   ```

+   43. Convert the following for loop to a while loop:
+   ```
+   for (int x = 50; x > 0; x--)
+       cout << x << " seconds to go.\n";
+   }
+   ```

+   44. Write code that does the following: Opens an output file with the filename Numbers.txt, uses a loop to write the numbers 1 through 100 to the file, and then closes the file.