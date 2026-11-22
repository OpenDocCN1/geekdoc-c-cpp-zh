
## Trace of Fig. 6.19 FSM on data “ 95 K9 .”

| State | Next Character | Transition |
|---|---|---|
| start | ' ' | 3 |
| start | '9' | 1 |
| build_num | '5' | 9 |
| build_num | '.' | 10 |
| number | | Output number message |
| start | '.' | 3 |
| start | 'K' | 4 |
| build_id | '9' | 6 |
| build_id | '.' | 8 |
| identifier | | Output identifier message |
| start | '.' | 2 |
| stop | | |

Write a program that uses an enumerated type to represent the names of the states. Your program should process a correctly formatted line of data, identifying each data item. Here is a sample of correct input and output.

### Input

```
rate R2D2 48 2 time 555666
```

### Output

```
rate — Identifier
R2D2 — Identifier
48 — Number
2 — Number
time — Identifier
555666 — Number
```

Use the following code fragment in main, and design function transition to return the next state for all the numbered transitions of the finite state machine. If you include the header file ctype.h, you can use the library function isdigit, which returns 1 if checked with a digit character, 0 otherwise. Similarly, the function isalpha checks whether a character is a letter. When your program correctly models the behavior of the FSM shown, extend the FSM and your program to allow optional signs and optional fractional parts (i.e., a decimal point followed by zero or more digits) in numbers.

```
current_state = start;
do {
    if (current_state == identifier) {
        printf("%s = Identifier\n");
        current_state = start;
    } else if (current_state == number) {
        printf("%s = Number\n");
        current_state = start;
    }
    scanf("%c", &transition_char);
    if (transition_char != ' ')
        printf("%c", transition_char);
    current_state = transition(current_state, transition_char);
} while (current_state != stop);
```

- 14. Harlan A. Brothers and John A. Knox discovered that as the value of x gets larger, the value of the expression ((2x + 1) / (2x - 1))^x gets closer and closer to e. Write a program that evaluates this expression for x = 1, 2, 3, and so on until the absolute difference between the expression's value and the value of e calculated by the library function exp is less than 0.000001. Display the value of x that causes your loop to exit along with both the final approximation of e and the value of e calculated by the exp function. Show seven decimal places.

## Array Pointers

### CHAPTER OBJECTIVES

- To learn how to declare and use arrays for storing collections of values of the same type
- To understand that C implements arrays as pointers
- To understand how to use a subscript to reference the individual values in an array
- To learn how to process the elements of an array in sequential order using loops
- To understand how to pass individual array elements and entire arrays through function arguments
- To learn a method for searching an array
- To learn a method for sorting an array
- To learn how to use multidimensional arrays for storing tables of data
- To understand the concept of parallel arrays
- To learn how to declare and use your own data types

- data structure a composite of related data items stored under the same name
- array a collection of data items of the same type

Simple data types use a single memory cell to store a variable. To solve many programming problems, it is more efficient to group data items together in main memory than to allocate an individual memory cell for each variable. A program that processes exam scores for a class, for example, would be easier to write if all the scores were stored in one area of memory and were able to be accessed as a group. C allows a programmer to group such related data items together into a single composite data structure. In this chapter, we look at one such data structure: the array.

### 7.1 Declaring and Referencing Arrays

array element a data item that is part of an array

An array is a collection of two or more adjacent memory cells, called array elements, that are associated with a particular symbolic name. To set up an array in memory, we must declare both the name of the array and the number of cells associated with it. The declaration

```
double x[8];
```

instructs the compiler to associate eight memory cells with the name x; these memory cells will be adjacent to each other in memory. Each element of array x may contain a single type double value, so a total of eight such numbers may be stored and referenced using the array name x. C implements arrays using pointers. The value of x declared above is the address of the initial array element, and x’s type is pointer to double.

subscripted variable a variable followed by a subscript in brackets, designating an array element
array subscript a value or expression enclosed in brackets after the array name, specifying which array element to access

To process the data stored in an array, we reference each individual element by specifying the array name and identifying the element desired (for example, element 3 of array x). The subscripted variable x[0] (read as x sub zero) may be used to reference the initial or 0th element of the array, x. x[1] the next element, and x[7] the last element. The integer enclosed in brackets is the array subscript, and its value must be in the range from 0 to one less than the number of memory cells in the array.

EXAMPLE 7.1 Let x be the array shown in Fig. 7.1. Notice that x[1] is the second array element and x[7], not x[8], is the last array element. A sequence of statements that manipulate this array is shown in Table 7.1. The contents of array x after execution of these statements are shown after Table 7.1. Only x[2] and x[3] are changed.

### FIGURE 7.1 The Eight Elements of Array x

```
double x[8];
```

### Array x

![](img/944e01ebbdc28f505e9d5f582696b394_399_0.png)

### TABLE 7.1 Statements That Manipulate Array x

| Statement | Explanation |
|---|---|
| `printf("% .1f", x[0]);` | Displays the value of `x[0]`, which is 16.0. |
| `x[3] = 25.0;` | Stores the value 25.0 in `x[3]`. |
| `sum = x[0] + x[1];` | Stores the sum of `x[0]` and `x[1]`, which is 28.0 in the variable `sum`. |
| `sum += x[2];` | Adds `x[2]` to `sum`. The new `sum` is 34.0. |
| `x[3] += 1.0;` | Adds 1.0 to `x[3]`. The new `x[3]` is 26.0. |
| `x[2] = x[0] + x[1];` | Stores the sum of `x[0]` and `x[1]` in `x[2]`. The new `x[2]` is 28.0. |

### Array x

![](img/944e01ebbdc28f505e9d5f582696b394_399_1.png)

### EXAMPLE 7.2

You can declare more than one array in a single type declaration. The statements

```
double cactus[5], needle, pins[6];
int factor[12], n, index;
```

declare cactus and pins to be arrays with five and six type double elements, respectively. The variable factor is an array with 12 type int elements. In addition, individual memory cells will be allocated for storage of the simple variables needle, n, and index.

### Array Initialization

We can initialize a simple variable when we declare it:

```
int sum = 0;
```

We can also initialize an array in its declaration. We can omit the size of an array that is being fully initialized since the size can be deduced from the initialization list. For example, in the following statement, we initialize a 25-element array with the prime numbers less than 100. Array element prime_lt_100[24] is 97.

```
int prime_lt_100[] = {2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37,
                          41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83,
                          89, 97};
```

### Array Declaration

```
SYNTAX: element-type aname[size];          /* uninitialized */
        element-type aname[size] = {initialization list}; /* initialized */
```

```
EXAMPLE: #define A_SIZE 5
         . . .
         double a[A_SIZE];
         char vowels[] = {'A', 'E', 'I', 'O', 'U'};
```

INTERPRETATION: The general uninitialized array declaration allocates storage space for array aname consisting of size memory cells. Each memory cell can store one data item whose data type is specified by element-type (i.e., double, int, or char). The individual array elements are referenced by the subscripted variables aname[0], aname[1], ..., aname[size - 1]. A constant expression of type int is used to specify an array's size.

In the initialized array declaration shown, the size shown in brackets is optional since the array's size can also be indicated by the length of the initialization list. The initialization list consists of constant expressions of the appropriate element-type separated by commas. Element 0 of the array being initialized is set to the first entry in the initialization list, element 1 to the second, and so forth.

### Storing a String in an Array of Characters

The previous syntax display shows that you can store individual characters in an array by writing each character in the initialization list. If the list is long, you can do this more easily by using a string instead of an initialization list.

```
char vowels[] = "This is a long string";
```
