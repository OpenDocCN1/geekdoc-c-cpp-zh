40. Here is a set of declarations that define how the data for a set of poker hands is organized. Create a neat diagram that illustrates this organization. The diagram in Section 7.12 of Chapter 7 on nested structures might give you an idea of how to begin.

```
struct CardStruct
{
 int face;
 char suit; // 's', 'h', 'd', or 'c'
};
```

```
struct PlayerStruct
{
 int playerNum;
 CardStruct card[5];
}
```

```
PlayerStruct player[4];
```

# Programming Challenges

Programming Challenges 1–7 allow you to practice working with arrays without using classes or structures. Most of the problems beginning with Programming Challenge 8 use arrays with classes or structures.

# 1. Perfect Scores

Write a modular program that accepts up to 20 integer test scores in the range of 0 to 100 from the user and stores them in an array. Then main should report how many perfect scores were entered (i.e., scores of 100), using a value-returning countPerfect function to help it.

# 2. Roman Numeral Converter

Write a program that displays the roman numeral equivalent of any decimal number between 1 and 20 that the user enters. The roman numerals should be stored in an array of strings and the decimal number that the user enters should be used to locate the array element holding the roman numeral equivalent. The program should have a loop that allows the user to continue entering numbers until an end sentinel of 0 is entered.

# 3. Chips and Salsa

Write a program that lets a maker of chips and salsa keep track of their sales for five different types of salsa they produce: mild, medium, sweet, hot, and zesty. It should use two parallel five-element arrays: an array of strings that holds the five salsa names and an array of integers that holds the number of jars sold during the past month for each salsa type. The salsa names should be stored using an initialization list at the time the name array is created. The program should prompt the user to enter the number of jars sold for each type. Once this sales data has been entered, the program should produce a report that displays sales for each salsa type, total sales, and the names of the highest selling and lowest selling products.

![](bbox=[0.07, 0.76, 0.17, 0.85])