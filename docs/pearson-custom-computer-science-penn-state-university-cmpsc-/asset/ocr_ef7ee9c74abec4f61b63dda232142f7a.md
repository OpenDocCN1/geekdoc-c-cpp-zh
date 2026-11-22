```
if (array[middle]==value)
    return middle;
if (array[middle]<value)
    return binarySearch(array, middle+1,last,value);
else
    return binarySearch(array, first,middle-1,value);
}
```

**Program Output with Example Input Shown In Bold**
Enter the Employee ID you wish to search for: **S21** [Enter]
That ID is found at element 17 in the array

# # 7 The Towers of Hanoi

**CONCEPT:** The repetitive steps involved in solving the Towers of Hanoi game can be easily implemented in a recursive algorithm.

The Towers of Hanoi is a mathematical game that is often used in computer science textbooks to illustrate the power of recursion. The game uses three pegs and a set of discs with holes through their centers. The discs are stacked on one of the pegs as shown in Figure 4.

Figure 4 The pegs and discs in the Towers of Hanoi game

![](bbox=[0.3, 0.49, 0.7, 0.59])

Notice that the discs are stacked on the leftmost peg, in order of size with the largest disc at the bottom. The game is based on a legend in which a group of monks in a temple in Hanoi have a similar set of pegs with 64 discs. The job of the monks is to move the discs from the first peg to the third peg. The middle peg can be used as a temporary holder. Furthermore, the monks must follow these rules while moving the discs:

+   - Only one disc may be moved at a time.
+   - A disc cannot be placed on top of a smaller disc.
+   - All discs must be stored on a peg except while being moved.

According to the legend, when the monks have moved all of the discs from the first peg to the last peg, the world will come to an end.

To play the game, you must move all of the discs from the first peg to the third peg, following the same rules as the monks. Let's look at some example solutions to this game, for different numbers of discs. If you only have one disc, the solution to the game is simple: move the disc from peg 1 to peg 3. If you have two discs, the solution requires three moves:

+   - Move disc 1 to peg 2.
+   - Move disc 2 to peg 3.
+   - Move disc 1 to peg 3.