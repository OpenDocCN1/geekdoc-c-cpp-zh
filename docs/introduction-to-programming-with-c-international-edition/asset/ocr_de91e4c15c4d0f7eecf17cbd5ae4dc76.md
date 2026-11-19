+   - The constant accessor functions and mutator functions for all data fields.
+   - The constant function getPerimeter() that returns the perimeter of the polygon.
+   - The constant function getArea() that returns the area of the polygon. The formula for computing the area of a regular polygon is

Area = \frac{n \times s^2}{4 \times \tan(\frac{\pi}{n})}

Draw the UML diagram for the class. Implement the class. Write a test program that creates three RegularPolygon objects, using the no-arg constructor, using RegularPolygon(6, 4), and using RegularPolygon(10, 4, 5.6, 7.8). For each object, display its perimeter and area.

**\*10.14** (Display the non-prime numbers) Write a program that displays all the non-prime numbers less than 100 in decreasing order. Use the StackIntegers class to store the non-prime numbers (e.g., 4, 6, 8...) and retrieve and display them in reverse order.

**\*\*\*10.15** (Game: hangman) Write a hangman game that randomly generates a word and prompts the user to guess one letter at a time, as shown in the sample run. Each letter in the word is displayed in an asterisk. When the user makes a correct guess, the actual letter is then displayed. When the user finishes a word, display the number of misses and ask the user whether to continue for another word. Declare an array to store words, as follows:

```
// Use any words you wish
String words[] = {"write", "that", ...};
```

![](bbox=[0.102, 0.544, 0.732, 0.742])

Do you want to guess for another word? Enter y or n>

**\*10.16** (Display the multiples) Write a program that receives an integer and displays its first ten multiples in decreasing order. For example, if the integer is 5, he first ten multiples are displayed as 50, 45, 40, 35, 30, 25, 20, 15, 10, 5. Use the StackIntegers class to store the multiples (e.g., 5, 10, ..., 50) and retrieve and display the multiples in reverse order.

**\*\*10.17** (The Location class) Design a class named Location for locating a maximal value and its location in a two-dimensional array. The class contains public data fields row, column, and maxValue that store the maximal value and its indices in a two-dimensional array with row and column as int type and maxValue as double type.