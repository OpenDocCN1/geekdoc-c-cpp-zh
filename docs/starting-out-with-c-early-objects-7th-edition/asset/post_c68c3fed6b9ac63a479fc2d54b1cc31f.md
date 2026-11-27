
Write a program that computes a patient's bill for a hospital stay. The different parts of the program are:

- The PatientAccount class will keep a total of the patient's charges. It will also keep track of the number of days spent in the hospital. The group must decide on the hospital's daily rate.
- The Surgery class will have stored within it the charges for at least five types of surgery. It can update the charges variable of the PatientAccount class.
- The Pharmacy class will have stored within it the price of at least five types of medication. It can update the charges variable of the PatientAccount class.

The main program will allow the user to enter what type of surgery, enter one or more types of medication, and check the patient out of the hospital. When the patient checks out, the total charges should be displayed.

## CHAPTER 8 Arrays

## TOPICS

- 8.1 Arrays Hold Multiple Values
- 8.2 Accessing Array Elements
- 8.3 Inputting and Displaying Array Contents
- 8.4 Array Initialization
- 8.5 Processing Array Contents
- 8.6 Using Parallel Arrays
- 8.7 The switch Statement
- 8.8 Arrays as Function Arguments
- 8.9 Two-Dimensional Arrays
- 8.10 Arrays with Three or More Dimensions
- 8.11 Vectors
- 8.12 Arrays of Class Objects
- 8.13 National Commerce Bank Case Study
- 8.14 Tying It All Together: Rock, Paper, Scissors

## 8.1 Arrays Hold Multiple Values

CONCEPT: An array allows you to store and work with multiple values of the same data type.

The variables you have worked with so far are designed to hold only one value at a time. Each of the variable definitions in Figure 8-1 can reserve only enough memory to hold one value of the specified data type.

### Figure 8-1

| Variable | Address | Description |
| :--- | :--- | :--- |
| `int scores;` | `0012FF` | Enough memory for 1 int. |
| `double prices;` | `56-493` | Enough memory for 1 double. |
| `char letter;` | `A` | Enough memory for 1 char. |

An array works like a variable that can store a group of values, all of the same type. The values are stored together in consecutive memory locations. Here is a definition of an array of integers:

```
int scores[4];
```

The name of this array is scores. The number inside the brackets is the array's size declarator. It indicates the number of elements, or values, the array can hold. The scores array can store six integers, each one an integer. This is depicted in Figure 8-2.

### Figure 8-2

![](img/c9f24889fd2f47832bbfd58a740f2229_798_0.png)

An array's size declarator must be a constant integer expression with a value greater than zero. It can be either a literal, as in the previous example, or a named constant, as shown here:

```
const int SIZE = 6;
int scores[SIZE];
```

Arrays of any data type can be defined. The following are all valid array definitions:

```
char test[100];          // Array of 100 chars
int scores[NUMSTUDS];    // Array of NUMSTUDS
long int x[20];          // Array of 20 long
double y[100];           // Array of 100 doubles
double wages[1000];      // Array of 1000 doubles
char name[30];           // Array of 10 strings
```

### Memory Requirements of Arrays

The amount of memory used by an array depends on the array's data type and the number of elements. The age array, defined here, is an array that holds six short int values.

```
short age[6];
```

On a typical PC, a short int uses 2 bytes of memory, so the age array would occupy 12 bytes. This is shown in Figure 8-3.

### Figure 8-3

![](img/c9f24889fd2f47832bbfd58a740f2229_799_0.png)

The size of an array can be calculated by multiplying the number of bytes needed to store an individual element by the number of elements in the array. Table 8-1 shows the sizes of various arrays on a typical system.

### Table 8-1 Example Array Size Declarators

| Array declaration | Number of elements | Size of each element | Size of the array |
|---|---|---|---|
| short letter[26]; | 26 | 2 bytes | 52 bytes |
| long count[1000]; | 1000 | 4 bytes | 4000 bytes |
| float x[100]; | 100 | 4 bytes | 400 bytes |
| int x[100]; | 100 | 4 bytes | 400 bytes |
| double temp[121]; | 12 | 8 bytes | 48 bytes |
| double distance[1000]; | 1000 | 8 bytes | 8,000 bytes |

## 8.2 Accessing Array Elements

CONCEPT: The individual elements of an array are assigned unique subscripts. These subscripts are used to access the elements.

![](img/c9f24889fd2f47832bbfd58a740f2229_800_0.png)

### Accessing Array Elements

Even though an entire array has only one name, the elements may be accessed and used as individual variables. This is possible because each element is assigned a number known as a subscript. A subscript is used as an index to pinpoint a specific element within an array. The first element is assigned subscript 0, the second element is assigned 1, and so forth. The six elements in the horse array we defined in the previous section would have the subscripts 0 through 5. This is shown in Figure 8-4.

### Figure 8-4

![](img/c9f24889fd2f47832bbfd58a740f2229_800_1.png)

NOTE: Subscript numbering in C++ always starts at zero. The subscript of the last element in an array is one less than the total number of elements in the array. This means that in an array with ten elements, the element hours[9] does NOT exist. The last element in the array is hours[5].

Each element in the hours array, when accessed by its subscript, can be used as an int variable. Here is an example of a statement that stores the number 20 in the first element of the array:

```
hours[0] = 20;
```

NOTE: The expression hours[0] is pronounced “hours sub zero.” You would read this assignment statement as “hours sub zero is assigned twenty.”

### Figure 8-5

| hours[0] | hours[1] | hours[2] | hours[3] | hours[4] | hours[5] |
|---|---|---|---|---|---|
| 20 | | | | | |

NOTE: Because values have not been assigned to the other elements of the array, question marks are used to indicate that the contents of those elements are unknown. If an array holding numeric values is defined globally, all of its elements are initialized to zero by default. Local arrays, however, have no default initialization value.

The following statement stores the integer 30 in hours[3]. Note that this is the fourth array element.

```
hours[3] = 30;
```

### Figure 8-6

![](img/c9f24889fd2f47832bbfd58a740f2229_802_0.png)

> NOTE: It is important to understand the difference between the array size declarator and a subscript. The number inside the brackets in an array size declarator specifies the number of elements in the array. It specifies how many elements the array holds. The number inside the brackets in an assignment statement or any statement that works with the contents of an array is a subscript. It specifies which element is being accessed.

Array elements may receive values with assignment statements just like other variables. However, entire arrays may not receive values for all their elements at once. Assume the following two arrays have been defined.

```
int doctors[5];
// Hold the number of patients
// on each of 5 days.
```

The following are all legal assignment statements.

```
doctors[0] = 21; // doctors[0] now holds
21
doctors[1] = 40; // doctors[1] now holds
40
doctors[2] = doctors[0]; // doctors[2] now also
holds 21
doctors[3] = doctors[2]; // doctors[3] now also
holds 21
```

However, the following statements are not legal.

```
doctors = 100; // illegal! An array as a whole
cannot be assigned
doctors[0] = doctors; // illegal! An array as a whole
cannot be assigned to a single
element.
```

## 8.3 Inputting and Displaying Array Contents

Array elements may also have information read into them using the cin object and have their values displayed with the cout object, just like regular variables, as long as it is done one element at a time. Program 8-1 shows the hours array, discussed in the last section, being used to store and display values entered by the user.

### Program 8-1
