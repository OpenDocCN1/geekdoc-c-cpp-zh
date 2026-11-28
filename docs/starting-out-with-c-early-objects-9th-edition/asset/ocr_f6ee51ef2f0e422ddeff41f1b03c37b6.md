+   33. In a program you need to store the names and populations of 12 countries. Create an appropriate array to store this information and then write the code needed to read the information into the array from a file named pop.dat.

+   34. A weather analysis program uses the following array to store the temperature for each hour of the day on each day of a week.
+   
+   ```
+   int temp[7][24];
+   ```
+   
+   Each row represents a day (0 = Sunday, 1 = Monday, etc.) and each column represents a time (0 = midnight, 1 = a.m., ..., 12 = noon, 13 = 1 p.m., etc.).
+   
+   A) Write code to find Tuesday's average temperature.
+   B) Write code to find the average weekly noon temperature.

+   35. In a program you need to store the identification numbers of 10 employees (as ints) and their weekly gross pay (as doubles).
+   
+   A) Define two arrays that may be used in parallel to store the 10 employee identification numbers and 10 weekly gross pay amounts.
+   B) Write a loop that uses these arrays to print each employee's identification number and weekly gross pay.

+   36. If you have covered Chapter 7, revise your answer to question 35 as follows:
+   
+   A) Define and use an array of Payroll structures instead of two parallel arrays. A Payroll structure should hold an employee ID and a weekly gross pay amount.
+   B) Define and use an array of Payroll class objects instead of two parallel arrays or an array of Payroll structures.

# Find the Errors

+   37. Each of the following definitions has errors. Locate as many as you can.
+   
+   A) int size;
+   double values[size];
+   
+   B) int collection[-20];
+   
+   C) int hours[3] = 8, 12, 16;

+   38. Each of the following definitions has errors. Locate as many as you can.
+   
+   A) int numbers[8] = {1, 2, , 4, , 5};
+   
+   B) double ratings[];
+   
+   C) values[3] = {6, 8.2, 'A'};

+   39. Each of the following functions contains errors. Locate as many as you can.
+   
+   A) void showValues(int nums)
+   {
+       for (int count = 0; count < 8; count++)
+           cout << nums[count];
+   }
+   
+   B) void showValues(int nums[4][ ])
+   {
+       for (rows = 0; rows < 4; rows++)
+           for (cols = 0; cols < 5; cols++)
+               cout << nums[rows][cols];
+   }