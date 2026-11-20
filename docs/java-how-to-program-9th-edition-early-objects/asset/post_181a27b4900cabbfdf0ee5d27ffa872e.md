
### 18.17 (Print an Array Backward)
Write a recursive method `stringReverse` that takes a character array containing a string as an argument and prints the string backward. [Hint: Use String method `toCharArray`, which takes no arguments, to get a `char` array containing the characters in the `String`.]

### 18.18 (Find the Minimum Value in an Array)
Write a recursive method `recursiveMinimum` that determines the smallest element in an array of integers. The method should return when it receives an array of one element.

### 18.19 (Fractals)
Repeat the fractal pattern in Section 18.8 to form a star. Begin with five lines (see Fig. 18.21) instead of one, where each line is a different arm of the star. Apply the “Koch fractal” pattern to each arm of the star.

![](img/7bdfb16b216e105fe58410de9f72b932_833_0.png)

**Fig. 18.21 |** Sample outputs for Exercise 18.19.

### 18.20 (Maze Traversal Using Recursive Backtracking)
The grid of #s and dots (.) in Fig. 18.22 is a two-dimensional array representation of a maze. The # represents the walls of the maze, and the dots represent locations in the possible paths through the maze. A move can be made only to a location in the array that contains a dot.

![](img/7bdfb16b216e105fe58410de9f72b932_833_1.png)

**Fig. 18.22 |** Two-dimensional array representation of a maze.

Write a recursive method (`mazeTraversal`) to walk through mazes like the one in Fig. 18.22. The method should receive as arguments a 12-by-12 character array representing the maze and the current location in the maze (the first time this method is called, the current location should be the entry point of the maze). As `mazeTraversal` attempts to locate the exit, it should place the character `x` in each square in the path. There’s a simple algorithm for walking through a maze that guarantees finding the exit (assuming there’s an exit). If there’s no exit, you’ll arrive at the starting location again. The algorithm is as follows: From the current location in the maze, try to move one space in any of the possible directions (down, right, up or left). If it is possible to move in at least one direction, call `mazeTraversal` recursively, passing the new spot on the maze as the current spot. If it’s not possible to go in any direction, “back up” to a previous location in the maze and try a new direction for that location (this is an example of recursive backtracking). Program the method to display the maze after each move so the user can watch as the maze is solved. The final output of the maze should display only the path needed to solve the maze—if going in a particular direction results in a dead end, the `x`s going in that direction should not be displayed. [Hint: To display only the final path, it may be helpful to mark off spots that result in a dead end with another character (such as ’0’).]

### 18.21 (Generating Mazes Randomly)

Write a method `mazeGenerator` that takes as an argument a two-dimensional 12-by-12 character array and randomly produces a maze. The method should also provide the starting and ending locations of the maze. Test your method `mazeTraversal` from Exercise 18.20, using several randomly generated mazes.

### 18.22 (Mazes of Any Size)

Generalize methods `mazeTraversal` and `mazeGenerator` of Exercise 18.20 and Exercise 18.21 to process mazes of any width and height.

### 18.23 (Time to Calculate Fibonacci Numbers)

Enhance the Fibonacci program of Fig. 18.5 so that it calculates the approximate amount of time required to perform the calculation and the number of calls made to the recursive method. For this purpose, call static System method `currentTimeMillis`, which takes no arguments and returns the computer’s current time in milliseconds. Call this method twice—once before and once after the call to `fibonacci`. Save each value and calculate the difference in the times to determine how many milliseconds were required to perform the calculation. Then, add a variable to the `FibonacciCalculator` class, and use this variable to determine the number of calls made to method `fibonacci`. Display your results.

## Searching, Sorting and Big O

> With sobs and tears he sorted out
> Those of the largest size ...
> -- Lewis Carroll

> Attempt the end, and never
> stand to doubt;
> Nothing's so hard, but search
> will find it out.
> -- Robert Herrick

> 'Tis in my memory lock'd,
> And you yourself shall keep the
> key of it.
> -- William Shakespeare

> It is an immutable law in
> business that words are words,
> explanations are explanations,
> promises are promises ---
> but only performance is reality.
> -- Harold S. Green

### Objectives

In this chapter you'll learn:

- To search for a given value in an array using linear search and binary search.
- To sort arrays using the iterative selection and insertion sort algorithms.
- To sort arrays using the recursive merge sort algorithm.
- To determine the efficiency of searching and sorting algorithms.

![](img/7bdfb16b216e105fe58410de9f72b932_835_0.png)

- 19.1 Introduction
- 19.2 Searching Algorithms
- 19.2.1 Linear Search
- 19.2.2 Binary Search
- 19.3 Sorting Algorithms
- 19.3.1 Selection Sort
- 19.3.2 Insertion Sort
- 19.3.3 Merge Sort
- 19.4 Wrap-Up
- Summary | Self-Review Exercises | Answers to Self-Review Exercises | Exercises

### 19.1 Introduction

Searching data involves determining whether a value (referred to as the search key) is present in the data and, if so, finding its location. Two popular search algorithms are the simple linear search and the faster but more complex binary search. Sorting places data in ascending or descending order, based on one or more sort keys. A list of names could be sorted alphabetically, bank accounts could be sorted by account number, employee payroll records could be sorted by social security number, and so on. This chapter introduces two simple sorting algorithms, the selection sort and the insertion sort, along with the more efficient but more complex merge sort. The Java Collections API (Chapter 20) provides various built-in searching and sorting capabilities. Figure 19.1 summarizes the searching and sorting algorithms discussed in the examples and exercises of this book.

| Chapter | Algorithm | Location |
|---|---|---|
| Searching Algorithms: | | |
| 19 | Linear search | Section 19.2.1 |
| | Binary search | Section 19.2.2 |
| | Recursive linear search | Exercise 19.8 |
| | Recursive binary search | Exercise 19.9 |
| 20 | binarySearch method of class Collections | Fig. 20.12 |
| 22 | Linear search of a List | Exercise 22.21 |
| | Binary tree search | Exercise 22.23 |
| Sorting Algorithms: | | |
| 19 | Selection sort | Section 19.3.1 |
| | Insertion sort | Section 19.3.2 |
| | Recursive merge sort | Section 19.3.3 |
| | Bubble sort | Exercises 19.5 and 19.6 |
| | Bucket sort | Exercise 19.7 |
| | Recursive quicksort | Exercise 19.10 |
| 20 | sort method of class Collections | Figs. 20.6–20.9 |
| | SortedSet collection | Fig. 20.17 |
| 22 | Binary tree sort | Section 22.7 |

Fig. 19.1 | Searching and sorting algorithms covered in this text.

### 19.2 Searching Algorithms

Looking up a phone number, finding a website via a search engine and checking the definition of a word in a dictionary all involve searching large amounts of data. The next two sections discuss two common search algorithms—one that is easy to program yet relatively inefficient and one that is relatively efficient but more complex and difficult to program.

### 19.2.1 Linear Search

The linear search algorithm searches each element in an array sequentially. If the search key does not match an element in the array, the algorithm tests each element, and when the end of the array is reached, informs the user that the search key is not present. If the search key is in the array, the algorithm tests each element until it finds one that matches the search key and returns the index of that element.

As an example, consider an array containing the following values

| 34 | 56 | 2 | 10 | 77 | 51 | 93 | 30 | 5 | 52 |

and a program that is searching for 51. Using the linear search algorithm, the program first checks whether 34 matches the search key. It does not, so the algorithm checks whether 56 matches the search key. The program continues moving through the array sequentially, testing 2, then 10, then 77. When the program tests 51, which matches the search key, the program returns the index 5, which is the location of 51 in the array. If, after checking every array element, the program determines that the search key does not match any element in the array, it returns a sentinel value (e.g., –1).

Figure 19.2 declares the LinearArray class. This class has two private instance variables—an array of ints named data, and a static Random object to fill the array with randomly generated ints. When an object of class LinearArray is instantiated, the constructor (lines 13–20) creates and initializes the array data with random ints in the range 10–99. If there are duplicate values in the array, linear search returns the index of the first element in the array that matches the search key.

```
// Fig. 19.2: LinearArray.java
// Class that contains an array of random integers and a method
// that will search that array sequentially.
import java.util.Random;
import java.util.Arrays;
public class LinearArray
{
   private int[] data; // array of values
   private static final Random generator = new Random();
// create array of given size and fill with random numbers
public LinearArray( int size )
{
   data = new int[ size ]; // create space for array
```

Fig. 19.2 Class that contains an array of random integers and a method that will search that array sequentially. (Part 1 of 2).
