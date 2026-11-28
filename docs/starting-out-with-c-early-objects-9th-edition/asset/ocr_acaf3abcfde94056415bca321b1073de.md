# Soft Skills

Diagrams are an important means of clarifying many programming concepts. You have seen them used throughout this book to illustrate such things as how the flow of control works for various programming constructs, how a program is broken into modules and those modules related, how data is stored in memory, and how data is organized. Once you have covered Chapter 7, your teacher may wish to assign Question 40, which uses nested structures to organize a program's data.

40. Here is a set of declarations that define how the data for a set of poker hands is organized. Create a neat diagram that illustrates this organization. Figure 7-8 in Chapter 7 might give you an idea of how to begin.

```
struct CardStrcut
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

Programming Challenges 1–10 allow you to practice working with arrays without using classes or structures. Most of the problems beginning with Programming Challenge 11 use arrays with classes or structures.

# 1. Perfect Scores

Write a modular program that accepts up to 20 integer test scores in the range of 0 to 100 from the user and stores them in an array. Then main should report how many perfect scores were entered (i.e., scores of 100), using a value-returning countPerfect function to help it.

# 2. Larger Than n

Create a program with a function that accepts three arguments: an integer array, an integer size that indicates how many elements are in the array, and an integer n. The function should display all of the numbers in the array that are greater than the number n.

# 3. Roman Numeral Converter

Write a program that displays the Roman numeral equivalent of any decimal number between 1 and 20 that the user enters. The Roman numerals should be stored in an array of strings, and the decimal number that the user enters should be used to locate the array element holding the Roman numeral equivalent. The program should have a loop that allows the user to continue entering numbers until an end sentinel of 0 is entered.

# 4. Chips and Salsa

Write a program that lets a maker of chips and salsa keep track of their sales for five different types of salsa they produce: mild, medium, sweet, hot, and zesty. It should use two parallel five-element arrays: an array of strings that holds the five salsa names and