+   *13.11 (Data sorted?) Write a program that reads the strings from file **SortedStrings.txt** and report whether the strings in the files are stored in ascending order. If the strings are not sorted in the file, display the first two strings that are out of order.

+   *13.12 (Ranking summary) Write a program that uses the files described in Programming Exercise 13.5 and displays a ranking summary table for the first five girl's and boy's names as follows:

| Year | Rank 1 | Rank 2 | Rank 3 | Rank 4 | Rank 5 | Rank 1 | Rank 2 | Rank 3 | Rank 4 | Rank 5 |
|---|---|---|---|---|---|---|---|---|---|---|
| 2010 | Isabella | Sophia | Emma | Olivia | Ava | Jacob | Ethan | Michael | Jayden | William |
| 2009 | Isabella | Emma | Olivia | Sophia | Ava | Jacob | Ethan | Michael | Alexander | William |
| ... | | | | | | | | | | |
| 2001 | Emily | Madison | Hannah | Ashley | Alexis | Jacob | Michael | Matthew | Joshua | Christopher |

# Section 13.7

+   *13.13 (Write/Read: binary data file) Write a program that creates a binary file **Exercise13_13.dat** and prompts the user to write data to it. The program then reads the written data from the file and displays it back.

+   *13.14 (Store Loan objects) Write a program that creates five Loan objects and stores them in a file named **Exercise13_14.dat**. The Loan class was introduced in Listing 9.13.

+   *13.15 (Restore objects from a file) Suppose a file named **Exercise13_15.dat** has been created from the preceding exercise. Write a program that reads the Loan objects from the file and computes the total of the loan amount. Suppose you don't know how many Loan objects are in the file. Use the EOF to detect the end of the file.

+   *13.16 (Copy files) Listing 13.7, CopyFile.cpp, copies files using text I/O. Revise the program that copies files using binary I/O. Here is a sample run of the program:

```
Enter a source file name: c:\exercise.zip <Enter>
Enter a target file name: c:\exercise.bak <Enter>
Copy Done
```

VideoNote Split a large file

+   *13.17 (Split files) Suppose you wish to back up a huge file (e.g., a 10-GB AVI file) to a CD-R. You can do this by splitting the file into smaller pieces and backing up these pieces separately. Write a utility program that splits a large file into smaller ones. Your program should prompt the user to enter a source file and the number of bytes in each smaller file. Here is a sample run of the program:

```
Enter a source file name: c:\exercise.zip <Enter>
Enter the number of bytes in each smaller file: 9343400 <Enter>
File c:\exercise.zip.0 produced
File c:\exercise.zip.1 produced
File c:\exercise.zip.2 produced
File c:\exercise.zip.3 produced
Split Done
```

+   *13.18 (Combine files) Write a utility program that combines the files into a new file. Your program should prompt the user to enter the number of source files, each source-file name, and the target file name. Here is a sample run of the program: