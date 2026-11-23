Select from the following choices:

+   1. Add new book
+   2. Print listing sorted by author
+   3. Quit

The books entered so far, sorted alphabetically by artist are:

+   Kauffman, At Home in the Universe, 1996
+   Savitch, Walter. Problem Solving with C++. 2006.
+   Sturgeon, Theodore. More Than Human. 1953.

8. Redo or do for the first time Programming Project 11 from Chapter 14, except use the STL set class for all set operations and the STL linked list class to store and manipulate each individual permutation. When creating a set containing lists, make sure to place a space between the last two >'s or the compiler may get confused. For example, set<list<int> > defines a set where elements are linked lists containing elements of type int. The code set<list<int>> without a space will likely produce a compiler error.

9. You have collected a file of movie ratings where each movie is rated from 1 (bad) to 5 (excellent). The first line of the file is a number that identifies how many ratings are in the file. Each rating then consists of two lines: the name of the movie followed by the numeric rating from 1 to 5. Here is a sample rating file with four unique movies and seven ratings:

```
7
Harry Potter and the Order of the Phoenix
4
Harry Potter and the Order of the Phoenix
5
The Bourne Ultimatum
3
Harry Potter and the Order of the Phoenix
4
The Bourne Ultimatum
4
Wall-E
4
Glitter
1
```

Write a program that reads a file in this format, calculates the average rating for each movie, and outputs the average along with the number of reviews. Here is the desired output for the sample data:

```
Glitter: 1 review, average of 1 / 5
Harry Potter and the Order of the Phoenix: 3 reviews, average of 4.3 / 5
The Bourne Ultimatum: 2 reviews, average of 3.5 / 5
Wall-E: 1 review, average of 4 / 5
```