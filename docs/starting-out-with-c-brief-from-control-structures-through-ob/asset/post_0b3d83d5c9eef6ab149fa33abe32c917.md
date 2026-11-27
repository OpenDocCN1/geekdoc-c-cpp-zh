
```cpp
total += numberArray2[count];
cout << "The total for numberArray2 is " << total << endl;
```

- 49. Write the statement that defines a two-dimensional array to hold three strings. Initialize the array with your first, middle, and last names.

- 50. Look at the following array definition.
```cpp
int numberArray[9][11];
```
Write a statement that assigns 145 to the first column of the first row of this array.
Write a statement that assigns 18 to the last column of the last row of this array.

- 51. values is a two-dimensional array of floats with 10 rows and 20 columns. Write code that sums all the elements in the array and stores the sum in the variable total1.

- 52. An application uses a two-dimensional array defined as follows.
```cpp
int days[29][5];
```
Write code that sums each row in the array and displays the results.
Write code that sums each column in the array and displays the results.

## True or False

- 53. T F An array's size declarator can be either a literal, a named constant, or a variable.
- 54. T F To calculate the amount of memory used by an array, multiply the number of elements by the number of bytes each element uses.
- 55. T F The individual elements of an array are accessed and indexed by unique numbers.
- 56. T F The first element in an array is accessed by the subscript 1.
- 57. T F The subscript of the last element in a single-dimensional array is one less than the total number of elements in the array.
- 58. T F The contents of an array element cannot be displayed with cout.
- 59. T F Subscript numbers may be stored in variables.
- 60. T F You can write programs that use invalid subscripts for an array.

- 61. T F Arrays cannot be initialized when they are defined. A loop or other means must be used.
- 62. T F The values in an initialization list are stored in the array in the order they appear in the list.
- 63. T F C++ allows you to partially initialize an array.
- 64. T F If an array is partially initialized, the uninitialized elements will contain "garbage."
- 65. T F If you leave an element uninitialized, you do not have to leave all the ones that follow it uninitialized.
- 66. T F If you leave out the size declarator of an array definition, you do not have to include an initialization list.
- 67. T F In initializing an array with a string, the null terminator is automatically included.

- 68. T F In initializing an array with individual characters, the null terminator is automatically included.
- 69. T F You cannot use the assignment operator to copy one array's contents to another in a single statement.
- 70. T F When an array name is used without brackets and a subscript, it is seen as the value of the first element in the array.
- 71. T F To pass an array to a function, pass the name of the array.
- 72. T F When defining a parameter variable to hold a single-dimensional array argument, you do not have to include the size declarator.
- 73. T F When an array is passed to a function, the function has access to the original array.
- 74. T F A two-dimensional array is like several identical arrays put together.
- 75. T F It's best to think of two-dimensional arrays as having rows and columns.
- 76. T F The first size declarator (in the declaration of a two-dimensional array) represents the number of columns. The second size declarator represents the number of rows.
- 77. T F Two-dimensional arrays may be passed to functions, but the row size must be specified in the definition of the parameter variable.
- 78. T F C++ allows you to create arrays with three or more dimensions.
- 79. T F A vector is an associative container.
- 80. T F To use a vector, you must include the vector header file.
- 81. T F vectors can report the number of elements they contain.
- 82. T F You can use the [ ] operator to insert a value into a vector that has no elements.
- 83. T F If you add a value to a vector that is already full, the vector will automatically increase its size to accommodate the new value.

## Find the Error

Each of the following definitions and program segments has errors. Locate as many as you can.

```cpp
84. int size;
   double values[size];
```

```cpp
85. int collection[-20];
```

```cpp
86. int table[10];
   for (int x = 0; x < 20; x++)
   {
       cout << "Enter the next value: ";
       cin >> table[x];
   }
```

```cpp
87. int hours[3] = 8, 12, 16;
```

```cpp
88. char name[17] = "George Washington";
```

```cpp
89. int numbers[8] = { 1, 2, , 4, , 5};
```

```cpp
90. float ratings[];
```

```cpp
91. char greeting[] = { 'H', 'e', 'l', 'l', 'o'};
   cout << greeting;
```

```cpp
92. int array1[4], array2[4] = {3, 6, 9, 12};
array1 = array2;
```

```cpp
93. void showValues(int nums)
{
    for (int count = 0; count < 8; count++)
        cout << nums[count];
}
```

```cpp
94. void showValues(int nums[][4])
{
    for (rows = 0; rows < 4; rows++)
        for (cols = 0; cols < 5; cols++)
            cout << nums[rows][cols];
}
```

## Programming Challenges

- 1. Largest/Smallest Array Values

  Write a program that lets the user enter 10 values into an array. The program should then display the largest and smallest values stored in the array.

- 2. Rainfall Statistics

  Write a program that lets the user enter the total rainfall for each of 12 months into an array of doubles. The program should calculate and display the total rainfall for the year, the average monthly rainfall, and the months with the highest and lowest amounts.

  Input Validation: Do not accept negative numbers for monthly rainfall figures.

- 3. Chips and Salsa

  Write a program that lets a maker of chips and salsa keep track of sales for five different types of salsa: mild, medium, sweet, hot, and zesty. The program should use two parallel 5-element arrays: an array of strings that holds the five salsa names and an array of integers that holds the number of jars sold during the past month for each salsa type. The salsa names should be stored using an initialization list at the time the name array is created. The program should prompt the user to enter the number of jars sold for each type. Once this sales data has been entered, the program should produce a report that displays sales for each salsa type, total sales, and the names of the highest selling and lowest selling products.

  Input Validation: Do not accept negative values for number of jars sold.

- 4. Monkey Business

  A local zoo wants to keep track of how many pounds of food each of its three monkeys eats each day during a typical week. Write a program that stores this information in a two-dimensional 3 x 7 array, where each row represents a different monkey and each column represents a different day of the week. The program should first have the user input the data for each monkey. Then it should create a report that includes the following information:

  - Average amount of food eaten per day by the whole family of monkeys.
  - The least amount of food eaten during the week by any one monkey.
  - The greatest amount of food eaten during the week by any one monkey.

  Input Validation: Do not accept negative numbers for pounds of food eaten.

- 5. Rain or Shine

  An amateur meteorologist wants to keep track of weather conditions during the past year's three-month summer season and has designated each day as either rainy ('R'), cloudy ('C'), or sunny ('S'). Write a program that stores this information in a 3 x 30 array of characters, where the row indicates the month (0 = June, 1 = July, 2 = August) and the column indicates the day of the month. Note that data are not being collected for the 31st of any month. The program should begin by reading the weather data in from a file. Then it should create a report that displays, for each month and for the whole three-month period, how many days were rainy, how many were cloudy, and how many were sunny. It should also report which of the three months had the largest number of rainy days. Data for the program can be found in the RainOrShine.dat file.

- 6. Number Analysis Program

  Write a program that asks the user for a file name. Assume the file contains a series of numbers, each written on a separate line. The program should read the contents of the file into an array and then display the following data:

  - The lowest number in the array
  - The highest number in the array
  - The total of the numbers in the array
  - The average of the numbers in the array

  The Student CD contains a text file named numbers.txt that you can use to test the program.

- 7. Lowercase to Uppercase Converter

  Write a program that lets the user enter a string into a character array. The program should then convert all the lowercase letters to uppercase. (If a character is already uppercase, or is not a letter, it should be left alone.) Hint: Consult the ASCII chart in Appendix A. Notice that the lowercase letters are represented by the ASCII codes 97 through 122. If you subtract 32 from any lowercase character's ASCII code, it will yield the ASCII code of the uppercase equivalent.

- 8. Proper Words

  Write a function that uses an array parameter to accept a string as its argument. It should convert the first letter of each word in the string to uppercase. If any of the letters are already uppercase, they should be left alone. (See the hint in Problem 7 for help on converting lowercase characters to uppercase.) Demonstrate the function in a simple program that asks the user to input a string, passes it to the function, and then displays the string after it has been modified.

- 9. Quarterly Sales Statistics

  Write a program that lets the user enter four quarterly sales figures for six divisions of a company. The figures should be stored in a two-dimensional array. Once the figures are entered, the program should display the following data for each quarter:

  - A list of the sales figures by division
  - Each division's increase or decrease from the previous quarter (This will not be displayed for the first quarter.)
  - The total sales for the quarter
