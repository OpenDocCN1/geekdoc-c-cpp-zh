
Nor is there aggregate arithmetic on arrays:

```
one = one + two; // Not valid
```

Comparison of arrays is possible, but it doesn't do what you expect:

```
if (one == two) // Not what you expect
```

Rather than comparing the values stored in the two arrays, this statement checks whether the arrays are stored at the same address in memory. Similarly, attempting to return an array as the value of a value-returning function passes back the memory address of the first element of the array:

```
return one; // Returns address of the first element of one
```

The only thing you can do to an array as a whole is to pass it as an argument to a function:

```
DoSomething(one);
```

Passing an array as an argument gives the function access to the entire array. The following table compares arrays and structs with respect to aggregate operations.

| Aggregate Operation | Arrays | Structs |
|---|---|---|
| I/O | No (except C strings) | No |
| Assignment | No | Yes |
| Arithmetic | No | No |
| Comparison | No | No |
| Argument passage | By reference | By value or by reference |
| Return as a function's return value | No | Yes |

Later in this chapter, we look in detail at the process of passing arrays as arguments.

## Examples of Declaring and Accessing Arrays

Let's look at some specific examples of declaring and accessing arrays. Here are some declarations that a program might use to analyze occupancy rates in an apartment building:

```
const int BUILDING_SIZE = 350; // Number of apartments
int occupants[BUILDING_SIZE]; // occupants[i] is the number of
int totalOccupants; // Total number of occupants
int counter; // Loop control and index variable
```

Here occupants is a 350-element array of integers (see FIGURE 11.4). occupants[0] = 3 if the first apartment has three occupants; occupants[1] = 5 if the second apartment has five occupants; and so on. If values have been stored into the array, then the following code totals the number of occupants in the building:

```
totalOccupants = 0;
for (counter = 0; counter < BUILDING_SIZE; counter++)
totalOccupants = totalOccupants + occupants[counter];
```

![](img/072322c3be4443731901ac3fb2a79d1a_552_0.png)

The first time through the loop, counter is 0. We add the contents of totalOccupants (that is, 0) to the contents of occupants[0], storing the result into totalOccupants. Next, the value of counter becomes 1 and the loop test occurs. The second loop iteration adds the contents of totalOccupants to the contents of occupants[1], storing the result into totalOccupants. Now the value of counter becomes 2 and the loop test is made. Eventually, the loop adds the contents of occupants[349] to the sum and increments counter to have the value 350. At this point, the loop condition is false, and control exits the loop.

Note how we used the named constant BUILDING_SIZE in both the array declaration and the For loop. When constants are used in this manner, changes are easy to make. If the number of apartments changes from 350 to 400, we need to change only one line: the const declaration of BUILDING_SIZE. If we had used the literal value 350 in place of BUILDING_SIZE, we would need to update several of the statements in our previous code, and probably many more throughout the rest of the program.

The following is a complete program that uses the occupants array. The program fills the array with occupant data read from an input file and then lets the user interactively look up the number of occupants in a specific apartment.

```
//********************************************************************
// This program allows a building owner to look up how many
// occupants are in a given apartment
//********************************************************************
#include <iostream>
#include <fstream> // For file I/O
using namespace std;

const int BUILDING_SIZE = 10; // Number of apartments

int main()
{
   int occupants[BUILDING_SIZE]; // occupants[i] is the number of
                                 // occupants in apartment i
   int totalOccupants; // Total number of occupants
   int counter; // Loop control and index variable
   int apt; // An apartment number
   ifstream inFile; // File of occupant data (one
   // integer per apartment)
   inFile.open("apt.dat");
   totalOccupants = 0;
   for (counter = 0; counter < BUILDING_SIZE; counter++)
   {
       inFile >> occupants[counter];
       totalOccupants = totalOccupants + occupants[counter];
   }
   cout << "No. of apts. is " << BUILDING_SIZE << endl
        << "Total no. of occupants is " << totalOccupants << endl;
   cout << "Begin apt. lookup..." << endl;
   do
   {
       cout << "Apt. number (1 through " << BUILDING_SIZE
            << ", or 0 to quit): ";
       cin >> apt;
       if (apt > 0)
       cout << "Apt. " << apt << " has " << occupants[apt-1]
            << " occupants" << endl;
   } while (apt > 0);
   return 0;
}
```

Look closely at the last output statement in this program. The user enters an apartment number (apt) in the range 1 through BUILDING_SIZE, but the array has indexes 0 through BUILDING_SIZE - 1. Therefore, we must subtract 1 from apt to ensure that the index refers to the proper place in the array.

The constant BUILDING_SIZE was changed to 10 for the following test run.

Input on apt.dat: 3 4 0 3 4 1 1 2 3 2

Output:

![](img/072322c3be4443731901ac3fb2a79d1a_553_0.png)

Because an array index is an integer value, we access the components based on their position in the array—that is, the first, the second, the third, and so on. Using an `int` index is the most common way of thinking about an array. C++, however, provides more flexibility by allowing an index to be of any integral type or enumeration type. (The index expression still must evaluate to an integer in the range from 0 through one less than the array size.)

The next example shows an array in which the indices are values of an enumeration type:

```
enum Drink { ORANGE, COLA, ROOT_BEER, GINGER_ALE, CHERRY, LEMON };
```

```
float salesAmt[6]; // Array of 6 floats, to be indexed by Drink type
Drink flavor; // Variable of the index type
```

Here Drink is an enumeration type in which the enumerators ORANGE, COLA, ..., LEMON have internal representations 0 through 5, respectively. `salesAmt` is a group of six float components representing sales figures (in dollars) for each kind of drink (see FIGURE 11.5). The following code prints the values in the array:

```
for (flavor = ORANGE; flavor <= LEMON; flavor = Drink(flavor + 1))
    cout << salesAmt[flavor] << endl;
```

Here is another example:

```
const int NUM_STUDENTS = 10;
```

```
char grade[NUM_STUDENTS]; // Array of 10 student letter grades
int idNumber; // Student ID number (0 through 9)
```

The grade array is pictured in FIGURE 11.6. Values are shown in the components, which implies that some processing of the array has already occurred. Following are some simple examples showing how the array might be used:

cin >> grade[2]; Reads the next nonwhitespace character from the input stream and stores it into the component in grade indexed by 2.

grade[3] = 'A'; Assigns the character 'A' to the component in grade indexed by 3.

idNumber = 5; Assigns 5 to the index variable idNumber.

![](img/072322c3be4443731901ac3fb2a79d1a_554_0.png)

FIGURE 11.5 salesAmt Array

![](img/072322c3be4443731901ac3fb2a79d1a_555_0.png)

FIGURE 11.6 grade Array Filled with Values

```
grade[idNumber] = 'C';
```

Assigns the character 'C' to the component of grade indexed by idNumber (that is, by 5). Loops through the grade array, picking each component. For this loop, the output would be FBCAFCAACB.

```
for (idNumber = 0; idNumber < NUM_STUDENTS; idNumber++)
cout << grade[idNumber];
```

```
for (idNumber = 0; idNumber < NUM_STUDENTS; idNumber++)
cout << "Student " << idNumber
<< " Grade " << grade[idNumber] << endl;
```

Loops through grade, printing each component in a more readable form.

In the last example, idNumber is used as the index, but it also has semantic content—it is the student's identification number. Here is the output of executing the code:

```
Student 0 Grade F
Student 1 Grade B
:
Student 9 Grade B
```

Here is one last example. Suppose we want to count the occurrences of characters within a text. We can set up an array of 26 positions in which each position serves as a counter for one letter in the alphabet (uppercase or lowercase). Because array indexes must be integral values, we can't use a letter as an index, so how will we recognize a letter? Use an If statement with 25 tests? No, fortunately, there is a better way. Recall that in ASCII (or Unicode) the uppercase letters are in order and the lowercase letters are in order. If we subtract 'A' from any uppercase letter, we get the letter's position
