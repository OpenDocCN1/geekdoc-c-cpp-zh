
## [C] Answer the following:

- (a) Ten floats are to be stored in memory. What would you prefer, an array or a structure?

- (b) Given the statement,
maruti.engine.bolts = 25 ;
which of the following is True?
- 1. Structure bolts is nested within structure engine
- 2. Structure engine is nested within structure maruti
- 3. Structure maruti is nested within structure engine
- 4. Structure maruti is nested within structure bolts

- (c) State True or False:
- 1. All structure elements are stored in contiguous memory locations.
- 2. An array should be used to store dissimilar elements, and a structure to store similar elements.
- 3. In an array of structures, not only are all structures stored in contiguous memory locations, but the elements of individual structures are also stored in contiguous locations.

```c
struct time
{
 int hours ;
 int minutes ;
 int seconds ;
 } t ;
struct time *pt ;
pt = &t ;
```

With reference to the above declarations which of the following refers to seconds correctly:

- 1. pt.seconds
- 2. (* pt).seconds
- 3. time.seconds
- 4. pt -> seconds

- (e) Match the following with reference to the program segment given below.

```c
struct
{
 int x, y;
} s[ ] = { 10, 20, 15, 25, 8, 75, 6, 2 };
int *i;
i = s;
```

| 1. *(i + 3) | a. 85 |
| 2. s[i[7]].x | b. 2 |
| 3. s[(s + 2)->y / 3].y | c. 6 |
| 4. i[i[1] - i[2]] | d. 7 |
| 5. i[s[3]].y | e. 16 |
| 6. (s + 1)->x + 5 | f. 15 |
| 7. *(1 + i) * (i + 4) / *i | g. 25 |
| 8. s[i[0] - i[4]].y + 10 | h. 8 |
| 9. (*(s + *(i + 1) / *i)).x + 2 | i. 1 |
| 10. ++i[i[6]] | j. 100 |
| | k. 10 |
| | l. 20 |

## [D] Attempt the following:

- (a) Create a structure to specify data on students given below:
- Roll number, Name, Department, Course, Year of joining
- Assume that there are not more than 450 students in the college.

- (1) Write a function to print names of all students who joined in a particular year.

- (2) Write a function to print the data of a student whose roll number is received by the function.

- (b) Create a structure to specify data of customers in a bank. The data to be stored is: Account number, Name, Balance in account. Assume maximum of 200 customers in the bank.

- (1) Write a function to print the Account number and name of each customer with balance below Rs. 100.

- (2) If a customer requests for withdrawal or deposit, the form contains the fields:
- Acct. no, amount, code (1 for deposit, 0 for withdrawal)
- Write a program to give a message, “The balance is insufficient for the specified withdrawal”, if on withdrawal the balance falls below Rs. 100.

- (c) An automobile company has serial number for engine parts starting from AA0 to FF9. The other characteristics of parts are year of manufacture, material and quantity manufactured.

- 1. Specify a structure to store information corresponding to a part.
- 2. Write a program to retrieve information on parts with serial numbers between BB1 and CC6.

- (d) A record contains name of cricketer, his age, number of test matches that he has played and the average runs that he has scored in each test match. Create an array of structures to hold records of 20 such cricketers and then write a program to read these records and arrange them in ascending order by average runs. Use the qsort( ) standard library function.

- (e) There is a structure called employee that holds information like employee code, name and date of joining. Write a program to create an array of structures and enter some data into it. Then ask the user to enter current date. Display the names of those employees whose tenure is greater than equal to 3 years.

- (f) Create a structure called library to hold accession number, title of the book, author name, price of the book, and flag indicating whether book is issued or not. Write a menu-driven program that implements the working of a library. The menu options should be:

- 1. Add book information
- 2. Display book information
- 3. List all books of given author
- 4. List the title of specified book
- 5. List the count of books in the library
- 6. List the books in the order of accession number
- 7. Exit

- (g) Write a function that compares two given dates. To store a date use a structure that contains three members namely day, month and year. If the dates are equal the function should return 0, otherwise it should return 1.

- (h) Linked list is a very common data structure that is often used to store similar data in memory. The individual elements of a linked list are stored “somewhere” in memory. The order of the elements is maintained by explicit links between them. Thus, a linked list is a collection of elements called nodes, each of which stores two item of information—an element of the list, and a link, i.e., a pointer or an address that indicates explicitly the location of the node containing the successor of this list element.

Write a program to build a linked list by adding new nodes at the beginning, at the end or in the middle of the linked list. Also write a function **display( )** which displays all the nodes present in the linked list.

- (i) A stack is a data structure in which addition of new element or deletion of existing element always takes place at the same end known as 'top' of stack. Write a program to implement a stack using a linked list.

- (j) In a data structure called queue the addition of new element takes place at the end (called 'rear' of queue) whereas deletion takes place at the other end (called 'front' of queue). Write a program to implement a queue using a linked list.

- (k) Write a program to implement an ascending order linked list. This means that any new element that is added to the linked list gets inserted at a place in the linked list such that its ascending order nature remains intact.

- (l) Write a program that receives wind speed as input and categorizes the hurricane as per the following table:

| Wind Speed in miles / hour | Hurricane Category |
|---|---|
| 74 – 95 | I |
| 96 – 110 | II |
| 111 – 130 | III |
| 131 – 155 | IV |
| 155 | V |

- (m) There are five players from which the Most Valuable Player (MVP) is to be chosen. Each player is to be judged by 3 judges, who would assign a rank to each player. The player whose sum of ranks is highest is chosen as MVP. Write a program to implement this scheme.

## 18 Console Input/Output

- Types of I/O
- Console I/O Functions
  - Formatted Console I/O Functions
  - sprintf() and sscanf() Functions
  - Unformatted Console I/O Functions
- Summary
- Exercise

## 18 Console Input/Output

- Types of I/O
- Console I/O Functions
  - Formatted Console I/O Functions
  - scanf() and sscanf() Functions
  - Unformatted Console I/O Functions
- Summary
- Exercise

As mentioned in the first chapter, Dennis Ritchie wanted C to remain compact. In keeping with this intention, he deliberately omitted everything related with Input/Output (I/O) from his definition of the language. Thus, C simply has no provision for receiving data from any of the input devices (like say keyboard, disk, etc.), or for sending data to the output devices (like say monitor, disk, etc.). Then how do we manage I/O, and how is it that we were able to use printf() and scanf() if C has nothing to offer for I/O? This is what we intend to explore in this chapter.

### Types of I/O

Though C has no provision for I/O, it, of course, has to be dealt with at some point or the other. There is not much use of writing a program that spends all its time telling itself a secret. Each Operating System (OS) has its own facility for inputting and outputting data from and to the files and devices. It's a simple matter for a system programmer to write a few small programs that would link the C Compiler for a particular operating system's I/O facilities.

The developers of C Compilers do just that. They write several standard I/O functions and put them in libraries. These libraries are available with all C Compilers. Whichever C Compiler you are using, it's almost certain that you have access to a library of I/O functions.

Do understand that the I/O facilities with different operating systems would be different. Thus, the way one OS displays output on screen may be different than the way another OS does it. For example, the standard library function printf() for DOS-based C compiler has been written keeping in mind the way DOS outputs characters to screen. Similarly, the printf() function for a UNIX-based compiler has been written keeping in mind the way UNIX outputs characters to screen. We, as programmers, do not have to bother about which printf() has been written in what manner. We should just use printf() and it would take care of the rest of the details that are OS dependent. Same is true about all other standard library functions available for I/O.

There are numerous library functions available for I/O. These can be classified into two broad categories:

- (a) Console I/O functions - Functions to receive input from keyboard and write output to VDU.
- (b) File I/O functions - Functions to perform I/O operations on a floppy disk or a hard disk.
