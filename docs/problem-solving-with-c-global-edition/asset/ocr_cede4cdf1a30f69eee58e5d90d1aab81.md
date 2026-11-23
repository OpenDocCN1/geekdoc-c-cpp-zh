Version 2 (combines interactive and file output). For a more elaborate version, also allow the user to request that the table and graph be output to a file. The file name is entered by the user. This program does everything that the Version 1 program does but has this added feature. To read a file name, you must use material presented in the optional section of Chapter 5 entitled “File Names as Input.”

Version 3 (all I/O with files). This version is like Version 1 except that input is taken from a file and the output is sent to a file. Since there is no user to interact with, there is no loop to allow repeating the display; both the table and the graph are output to the same file. If this is a class assignment, ask your instructor for instructions on what file names to use.

+   2. Converting numerals to English words is not an uncommon practice in day to day computer operations. Use an array to write a program that converts a two-digit number entered by the user to words. The program will take a maximum of only two-digit numbers. For instance, if the user enters 2 it should write “two”, and if 34 is entered, it should write “thirty-four”. The minimum number that can be entered is 1 and the maximum number is 99. Use an array for storing the fundamental number in words and process it to do the required conversion. The program should not just use multiples if checking for each entered number and write its corresponding word form. It should also make use of the arrays that store the fundamental numbers in words, together with the modulus and integer division to do the conversion.

+   3. Write a function called delete_repeats that has a partially filled array of characters as a formal parameter and that deletes all repeated letters from the array. Since a partially filled array requires two arguments, the function will actually have two formal parameters: an array parameter and a formal parameter of type int that gives the number of array positions used. When a letter is deleted, the remaining letters are moved forward to fill in the gap. This will create empty positions at the end of the array so that less of the array is used. Since the formal parameter is a partially filled array, a second formal parameter of type int will tell how many array positions are filled. This second formal parameter will be a call-by-reference parameter and will be changed to show how much of the array is used after the repeated letters are deleted.

For example, consider the following code:

```
char a[10];
a[0] = 'a';
a[1] = 'b';
a[2] = 'a';
a[3] = 'c';
int size = 4;
delete_repeats(a, size);
```

After this code is executed, the value of a[0] is ‘a’, the value of a[1] is ‘b’, the value of a[2] is ‘c’, and the value of size is 3. (The value of a[3]