
An array works like a variable that can store a group of values, all of the same type. The values are stored together in consecutive memory locations. Here is a definition of an array of integers:

```
int hours[6];
```

The name of this array is hours. The number inside the brackets is the array's size declarator. It indicates the number of elements, or values, the array can hold. The hours array can store six elements, each one an integer. This is depicted in Figure 8-2.

Figure 8-2

![](img/34e6087a6b084e502c9233c5b61bc3ee_530_0.png)

An array's size declarator must be a constant integer expression with a value greater than zero. It can be either a literal, as in the previous example, or a named constant, as shown here:

```
const int SIZE = 6;
int hours[SIZE];
```

Arrays of any data type can be defined. The following are all valid array definitions:

```
float temperature[100]; // Array of 100 floats
char letter[26]; // Array of 26 characters
double size[1200]; // Array of 1200 doubles
string name[10]; // Array of 10 string objects
```

### Memory Requirements of Arrays

The amount of memory used by an array depends on the array's data type and the number of elements. The age array, defined here, is an array that holds six short int values.

```
short age[6];
```

On a typical PC, a short int uses 2 bytes of memory, so the age array would occupy 12 bytes. This is shown in Figure 8-3.

Figure 8-3

![](img/34e6087a6b084e502c9233c5b61bc3ee_530_1.png)

The size of an array can be calculated by multiplying the number of bytes needed to store an individual element by the number of elements in the array. Table 8-1 shows the sizes of various arrays on a typical system.

Table 8-1 Example Array Size Declarators

| Array declaration | Number of elements | Size of each element | Size of the array |
| :--- | :--- | :--- | :--- |
| `char letter[26];` | 26 | 1 byte | 26 bytes |
| `short ring[100];` | 100 | 2 bytes | 200 bytes |
| `int mile[84];` | 84 | 4 bytes | 336 bytes |
| `float temp[12];` | 12 | 4 bytes | 48 bytes |
| `double distance[1000];` | 1000 | 8 bytes | 8,000 bytes |

### 8.2 Accessing Array Elements

**CONCEPT:** The individual elements of an array are assigned unique subscripts. These subscripts are used to access the elements.

Even though an entire array has only one name, the elements may be accessed and used as individual variables. This is possible because each element is assigned a number known as a *subscript*. A subscript is used as an index to pinpoint a specific element within an array. The first element is assigned the subscript 0, the second element is assigned 1, and so forth. The six elements in the hours array we defined in the previous section would have the subscripts 0 through 5. This is shown in Figure 8-4.

![](img/34e6087a6b084e502c9233c5b61bc3ee_531_0.png)

> **NOTE:** Subscript numbering in C++ always starts at zero. The subscript of the last element in an array is one less than the total number of elements in the array. This means that in the array shown in Figure 8-4, the element `hours[6]` does not exist. The last element in the array is `hours[5]`.

Each element in the hours array, when accessed by its subscript, can be used as an `int` variable. Here is an example of a statement that stores the number 20 in the first element of the array:

```
hours[0] = 20;
```

> **NOTE:** The expression `hours[0]` is pronounced “hours sub zero.” You would read this assignment statement as “hours sub zero is assigned twenty.”

Figure 8-5 shows the contents of the hours array after the statement assigns 20 to hours[0].

Figure 8-5

![](img/34e6087a6b084e502c9233c5b61bc3ee_532_0.png)

> NOTE: Because values have not been assigned to the other elements of the array, question marks are used to indicate that the contents of those elements are unknown. If an array holding numeric values is defined globally, all of its elements are initialized to zero by default. Local arrays, however, have no default initialization value.

The following statement stores the integer 30 in hours[3]. Note that this is the fourth array element.

```
hours[3] = 30;
```

Figure 8-6 shows the contents of the array after this statement executes.

Figure 8-6

![](img/34e6087a6b084e502c9233c5b61bc3ee_532_1.png)

> NOTE: It is important to understand the difference between the array size declarator and a subscript. The number inside the brackets in an array definition is the size declarator. It specifies how many elements the array holds. The number inside the brackets in an assignment statement or any statement that works with the contents of an array is a subscript. It specifies which element is being accessed.

Array elements may receive values with assignment statements just like other variables. However, entire arrays may not receive values for all their elements at once. Assume the following two arrays have been defined.

```
int doctorA[5];    // Holds the number of patients seen by Dr. A
                       // on each of 5 days.
int doctorB[5];    // Holds the number of patients seen by Dr. B
                       // on each of 5 days.
```

The following are all legal assignment statements.

```
doctorA[0] = 31;    // doctorA[0] now holds 31.
doctorA[1] = 40;    // doctorA[1] now holds 40.
doctorA[2] = doctorA[0]; // doctorA[2] now also holds 31.
doctorB[0] = doctorA[1]; // doctorB[0] now holds 40.
```

However, the following statements are not legal.

```
doctorA = 152;        // Illegal! An array as a whole may not
doctorB = doctorA;    // be assigned a value. This must be done
                      // one element at a time, using a subscript.
```

### 8.3 Inputting and Displaying Array Contents

Array elements may also have information read into them using the cin object and have their values displayed with the cout object, just like regular variables, as long as it is done one element at a time. Program 8-1 shows the hours array, discussed in the last section, being used to store and display values entered by the user.

Program 8-1

```
// This program stores employee work hours in an int array.
#include <iostream>
using namespace std;

int main()
{
    const int NUM_EMPLOYEES = 6;
    int hours[NUM_EMPLOYEES];   // Holds hours worked for 6 employees

    // Input the hours worked by each employee
    cout << "Enter the hours worked by " << NUM_EMPLOYEES
         << " employees: ";
    cin >> hours[0];
    cin >> hours[1];
    cin >> hours[2];
    cin >> hours[3];
    cin >> hours[4];
    cin >> hours[5];

    // Display the contents of the array
    cout << "The hours you entered are:";
    cout << " " << hours[0];
    cout << " " << hours[1];
    cout << " " << hours[2];
    cout << " " << hours[3];
    cout << " " << hours[4];
    cout << " " << hours[5] << endl;
    return 0;
}
```

Program Output with Example Input Shown in Bold

Enter the hours worked by 6 employees: **20 12 40 30 30 15**[Enter]
The hours you entered are: 20 12 40 30 30 15

Figure 8-7 shows the contents of the hours array with the example values entered by the user for Program 8-1.

Figure 8-7

| hours[0] | hours[1] | hours[2] | hours[3] | hours[4] | hours[5] |
|---|---|---|---|---|---|
| 20 | 12 | 40 | 30 | 30 | 15 |

Even though most C++ compilers require the size declarator of an array definition to be a constant or a literal, subscript numbers can be stored in variables. This makes it possible to use a loop to “cycle through” an entire array, performing the same operation on each element. For example, Program 8-1 could be simplified by using two loops: one to input the values into the array and another to display the contents of the array. This is shown in Program 8-2.

Program 8-2

```
// This program stores employee work hours in an int array. It uses
// one loop to input the hours and another loop to display them.
#include <iostream>
using namespace std;

int main()
{
   const int NUM_EMPLOYEES = 6;
   int hours[NUM_EMPLOYEES];   // Holds hours worked for 6 employees
   int count;                  // Loop counter

   // Input the hours worked by each employee
   cout << "Enter the hours worked by " << NUM_EMPLOYEES
        << " employees: ";
   for (count = 0; count < NUM_EMPLOYEES; count++)
      cin >> hours[count];

   // Display the contents of the array
   cout << "The hours you entered are:";
   for (count = 0; count < NUM_EMPLOYEES; count++)
      cout << " " << hours[count];

   cout << endl;
   return 0;
}
```

Program Output with Example Input Shown in Bold

Enter the hours worked by 6 employees: 20 12 40 30 30 15[Enter]
The hours you entered are: 20 12 40 30 30 15
