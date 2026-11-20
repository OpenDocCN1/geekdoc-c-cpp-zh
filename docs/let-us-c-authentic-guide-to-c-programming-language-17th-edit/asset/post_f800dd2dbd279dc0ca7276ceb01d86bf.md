
## Periodic Test II
(Based on Chapters 8 to 12)

Time: 90 Minutes
Maximum Marks: 40

### [A] Fill in the blanks: [5 Marks, 1 Mark each]

- (1) _______ function is used to clear the screen.
- (2) _______ are variables, which hold addresses of other variables.
- (3) _______ is called an 'address of' operator.
- (4) The preprocessor directive that is used to give convenient names to difficult formulae is called _______.
- (5) For a call by reference we should pass _______ of variables to the called function.

### [B] State True or False: [5 Marks, 1 Mark each]

- (1) A function can return more than one value at a time.
- (2) A fresh set of variables are created every time a function gets called.
- (3) All types of pointers are 4 bytes long.
- (4) Any function can be made a recursive function.
- (5) The correct build order is Preprocessing – Compilation – Assembling – Linking.

### [C] Answer the following: [10 Marks, 2 Marks each]

- (1) Why are addresses of functions stored on the stack?
- (2) How do we decide whether a variable should be passed by value or by reference?
- (3) Size of a pointer is not dependent on whose address is stored in it. Justify.
- (4) At times there may be holes in a structure. Why do they exist? How can they be avoided?
- (5) A recursive call should always be subjected to an if. Why? Explain with an example.

### [D] Attempt the following: [20 Marks, 5 Marks each]

- (1) Define a function that receives 4 integers and returns sum, product and average of these integers.
- (2) Write a recursive function which prints the prime factors of the number that it receives when called from main( ).
- (3) Write macros for calculating area of circle, circumference of circle, volume of a cone and volume of sphere.
- (4) Write a program that prints sizes of all types of chars, ints and reals.

## Periodic Test III
(Based on Chapters 13 to 17)

Time: 90 Minutes
Maximum Marks: 40

### [A] Fill in the blanks: [5 Marks, 1 Mark each]

- (1) Mentioning name of the array yields _______ of the array.
- (2) C permits us to exceed _______ and _______ bounds of an array.
- (3) Size of an array is _______ of sizes of individual elements of an array.
- (4) Array elements are always counted from _______ onwards.
- (5) A structure is usually a collection of _______ elements.

### [B] State True or False: [5 Marks, 1 Mark each]

- (1) If the array is big its elements may get stored in non-adjacent locations.
- (2) All strings end with a '\0'.
- (3) Using #pragma pack you can control the layout of structure elements in memory.
- (4) Elements of 2D array are stored in the form of rows and columns in memory.
- (5) 3D array is a collection of several 1D arrays.

### [C] Answer the following: [10 Marks, 2 Marks each]

- (1) What is likely to happen if the bounds of an array are exceeded?
- (2) When you prefer a structure over an array to store similar elements? Explain with an example.
- (3) What is the limitation of an array of pointers to strings? How can it be overcome?
- (4) In a two-dimensional array a[ 4 ][ 4 ], why do expressions a and *a give base address?
- (5) How can we receive multi-word strings as input using scanf( ) and using gets( )?

### [D] Attempt the following: [20 Marks, 5 Marks each]

- (1) Write a function that receives as parameters, a 1D array, its size and an integer and returns number of times the integer occurs in the array.
- (2) Create an array of pointers containing names of 10 cities. Write a program that sorts the cities in reverse alphabetical order and prints this reversed list.
- (3) Declare a structure called student containing his name, age and address. Create and initialize three structure variables. Define a function to which these variables are passed. The function should convert the names into uppercase. Print the resultant structure variables.
- (4) Write a program that checks and reports whether sum of elements in the i^th row of a 5 x 5 array is equal to sum of elements in i^th column.

## Periodic Test IV
(Based on Chapters 18 to 22)

Time: 90 Minutes
Maximum Marks: 40

### [A] Fill in the blanks: [5 Marks, 1 Mark each]

- (1) 0xAABB | 0xBBAA evaluates to _______.
- (2) The values of an enum are stored as _______.
- (3) An existing data type can be given a new name using the _______ keyword.
- (4) The _______ operator can be used to eliminate 3 least significant bits from a character.
- (5) The _______ operator is used to invert the bits in a byte.

### [B] State True or False: [5 Marks, 1 Mark each]

- (1) To check whether a particular bit in a byte is on or off, the bitwise | operator is useful.
- (2) It is possible to create a union of structures.
- (3) The callback mechanism can be implemented using function pointers.
- (4) On evaluating the expression a ^= 5 the value of a would change.
- (5) Bitwise operators can work on floats and doubles.

### [C] Answer the following: [10 Marks, 2 Marks each]

- (1) What is the utility of <<, >>, & and | bitwise operators?
- (2) Define the BV macro. How would the following expressions involving the BV macro be expanded by the preprocessor?
  int a = BV(5);
  int b = ~BV(5);
- (3) What does the following expression signify?
  long (*p[3])(int, float);
- (4) Suggest a suitable printf() that can be used to print the grocery items and their prices in the following format:
  - Tomato Sauce : Rs. 225.50
  - Liril Soap : Rs. 55.45
  - Pen Refill : Rs. 8.95
- (5) When it is useful to make use of a union? What is the size of a union variable? How can the elements of a union variable be accessed?

### [D] Attempt the following: [20 Marks, 5 Marks each]

- (1) Write a program to multiply two integers using bitwise operators.
- (2) Write a program to count number of words in a given text file.
- (3) Write a program that receives a set of numbers as command-line arguments and prints their average.
- (4) Write a program to check whether contents of the two files are same by comparing them on a byte-by-byte basis.

## Course Test I
(Based on all Chapters)

Time: 150 Minutes
Maximum Marks: 70

### [A] Fill in the blanks: [5 Marks, 1 Mark each]

- (1) A function that calls itself is known as a ______ function.
- (2) Preprocessor directives always begin with ______.
- (3) The expression a[i][j] in pointer notation is ______.
- (4) A string always ends with the character ______.
- (5) The keywords used to implement a case control instructions are ______, ______ and ______.

### [B] Match the following: [5 Marks, 1/2 Mark each]

| Description | Option |
|-------------|--------|
| Shifts bits to left | << |
| Convert a bit to 0 | & |
| Compound assignment operator | *= |
| Put on a bit | \| |
| Type cast operator | a = ( int ) b |
| Toggle bits | ^ |
| Pre-increment operator | ++j |
| Comparison operator | == |
| Modulus operator | % |
| Conditional operator | ?: |

### [C] Answer the following: [30 Marks, 3 Mark each]

- (1) Allocate space for a 3D array of dimensions 3 x 5 x 4. Set up each elements of this array with a value 10. Report an error, if enough memory space is not available.
- (2) Create an array of pointers to strings for storing names of 5 persons. What is the limitation of this array?
- (3) Create a data structure for storing following data:
  Name of the fruit
  Color of the fruit
  Diameter of the fruit
  Price of the fruit
  Weight of the fruit
- (4) If a function is to be called, is it necessary to mention its prototype declaration? If yes, why?
- (5) For a file being pointed to by FILE *fp, write function calls for carrying out the following operations:
  - Set pointer at 5th positions from beginning of file.
  - Set pointer at 20th positions from current position.
  - Set pointer at 15th position before end of file.
- (6) Suppose there is a user-defined file called 'myfunctions.h'.
  - Write a statement to include this file in your program?
  - What provision will you make in 'myfunctions.h' to prevent it from getting included twice?
- (7) What do argc and argv represent with regards to command-line arguments?
- (8) How will you redefine the types unsigned long int to ULI and int ** to DOUBLEPTR? What is the scope of a typedef statement?
- (9) Point out errors, in any, in the following code snippet:

```
int a ;
float b ;
char ch ;
scanf ( "%d %f %c", a, b, ch ) ;
printf ( "%d %f %c", a,&b, &ch ) ;
```

- (10) What will be the output of the following code snippet?

```
int a = 10, b = 20, c = 0 ;
if ( a && b || c )
printf ( "Hello" ) ;
else
printf( "Hi" ) ;
if ( !a && !b )
printf ( "Good Morning!!!" ) ;
else
```
