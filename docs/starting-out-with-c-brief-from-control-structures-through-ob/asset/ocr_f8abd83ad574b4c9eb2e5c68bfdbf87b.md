```
92. int array1[4], array2[4] = {3, 6, 9, 12};
array1 = array2;
```

```
93. void showValues(int nums)
{
    for (int count = 0; count < 8; count++)
        cout << nums[count];
}
```

```
94. void showValues(int nums[][4])
{
    for (rows = 0; rows < 4; rows++)
        for (cols = 0; cols < 5; cols++)
            cout << nums[rows][cols];
}
```

# Programming Challenges

+   1. Largest/Smallest Array Values
+   
+   Write a program that lets the user enter 10 values into an array. The program should then display the largest and smallest values stored in the array.

+   2. Rainfall Statistics
+   
+   Write a program that lets the user enter the total rainfall for each of 12 months into an array of doubles. The program should calculate and display the total rainfall for the year, the average monthly rainfall, and the months with the highest and lowest amounts.
+   
+   Input Validation: Do not accept negative numbers for monthly rainfall figures.

+   3. Chips and Salsa
+   
+   Write a program that lets a maker of chips and salsa keep track of sales for five different types of salsa: mild, medium, sweet, hot, and zesty. The program should use two parallel 5-element arrays: an array of strings that holds the five salsa names and an array of integers that holds the number of jars sold during the past month for each salsa type. The salsa names should be stored using an initialization list at the time the name array is created. The program should prompt the user to enter the number of jars sold for each type. Once this sales data has been entered, the program should produce a report that displays sales for each salsa type, total sales, and the names of the highest selling and lowest selling products.
+   
+   Input Validation: Do not accept negative values for number of jars sold.

+   4. Monkey Business
+   
+   A local zoo wants to keep track of how many pounds of food each of its three monkeys eats each day during a typical week. Write a program that stores this information in a two-dimensional 3 x 7 array, where each row represents a different monkey and each column represents a different day of the week. The program should first have the user input the data for each monkey. Then it should create a report that includes the following information:
+   
+   * Average amount of food eaten per day by the whole family of monkeys.
+   * The least amount of food eaten during the week by any one monkey.
+   * The greatest amount of food eaten during the week by any one monkey.
+   
+   Input Validation: Do not accept negative numbers for pounds of food eaten.