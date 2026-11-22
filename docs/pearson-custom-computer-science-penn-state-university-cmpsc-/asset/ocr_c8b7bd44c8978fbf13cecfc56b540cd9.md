```
82. int table[10];
for (int x = 0; x < 20; x++)
{
    cout << "Enter the next value: ";
    cin >> table[x];
}
83. int hours[3] = 8, 12, 16;
84. int numbers[8] = {1, 2, , 4, , 5};
85. float ratings[];
86. char greeting[] = {'H', 'e', 'l', 'l', 'o'};
cout << greeting;
87. int array1[4], array2[4] = {3, 6, 9, 12};
array1 = array2;
88. void showValues(int nums)
{
    for (int count = 0; count < 8; count++)
    cout << nums[count];
}
89. void showValues(int nums[4][])
{
    for (rows = 0; rows < 4; rows++)
    for (cols = 0; cols < 5; cols++)
    cout << nums[rows][cols];
}
90. vector<int> numbers = { 1, 2, 3, 4 };
```

# Programming Challenges

Visit www.myprogramminglab.com to complete many of these Programming Challenges online and get instant feedback.

+   1. Largest/Smallest Array Values
+   Write a program that lets the user enter 10 values into an array. The program should then display the largest and smallest values stored in the array.

+   2. Rainfall Statistics
+   Write a program that lets the user enter the total rainfall for each of 12 months into an array of doubles. The program should calculate and display the total rainfall for the year, the average monthly rainfall, and the months with the highest and lowest amounts.
+   Input Validation: Do not accept negative numbers for monthly rainfall figures.

+   3. Chips and Salsa
+   Write a program that lets a maker of chips and salsa keep track of sales for five different types of salsa: mild, medium, sweet, hot, and zesty. The program should use two parallel 5-element arrays: an array of strings that holds the five salsa names and an array of integers that holds the number of jars sold during the past month for each salsa type. The salsa names should be stored using an initialization list at the time the name array is created. The program should prompt the user to enter the number of jars