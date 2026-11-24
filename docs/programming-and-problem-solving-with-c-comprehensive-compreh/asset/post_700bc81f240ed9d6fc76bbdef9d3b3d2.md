
contents of **occupants[349]** to the sum and increments **counter** to have the value 350. At this point, the loop condition is false, and control exits the loop.

Note how we used the named constant **BUILDING_SIZE** in both the array declaration and the For loop. When constants are used in this manner, changes are easy to make. If the number of apartments changes from 350 to 400, we need to change only one line: the **const** declaration of **BUILDING_SIZE**. If we had used the literal value 350 in place of **BUILDING_SIZE**, we would need to update several of the statements in our previous code, and probably many more throughout the rest of the program.

The following is a complete program that uses the **occupants** array. The program fills the array with occupant data read from an input file and then lets the user interactively look up the number of occupants in a specific apartment.

![](img/bd41361c8cd4e736eeb035c1237fbe0f_712_0.png)

```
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
<< " , or 0 to quit): ";
cin >> apt;
if (apt > 0)
cout << "Apt. " << apt << " has " << occupants[apt-1]
<< " occupants" << endl;
} while (apt > 0);
return 0;
}
```

Look closely at the last output statement in this program. The user enters an apartment number (apt) in the range 1 through BUILDING_SIZE, but the array has indexes 0 through BUILDING_SIZE – 1. Therefore, we must subtract 1 from apt to ensure that the index refers to the proper place in the array.

The constant BUILDING_SIZE was changed to 10 for the following test run.

Input on apt.dat: 3 4 0 3 4 1 1 2 3 2

Output:

![](img/bd41361c8cd4e736eeb035c1237fbe0f_714_0.png)

Because an array index is an integer value, we access the components based on their position in the array—that is, the first, the second, the third, and so on. Using an int index is the most common way of thinking about an array. C++, however, provides more flexibility by allowing an index to be of any integral type or enumeration type. (The index expression still must evaluate to an integer in the range from 0 through one less than the array size.) The next example shows an array in which the indexes are values of an enumeration type:

```
enum Drink {ORANGE, COLA, ROOT_BEER, GINGER_ALE, CHERRY, LEMON};
float salesAmt[6]; // Array of 6 floats, to be indexed by Drink type
Drink flavor; // Variable of the index type
```

Here Drink is an enumeration type in which the enumerators ORANGE, COLA, ..., LEMON have internal representations 0 through 5, respectively. salesAmt is a group of six float components representing sales figures (in dollars) for each kind of drink (see FIGURE 11.5). The following code prints the values in the array:

```
for (flavor = ORANGE; flavor <= LEMON; flavor = Drink(flavor + 1))
    cout << salesAmt[flavor] << endl;
```

Here is another example:

```
const int NUM_STUDENTS = 10;
char grade[NUM_STUDENTS]; // Array of 10 student letter grades
int idNumber; // Student ID number (0 through 9)
```

The **grade** array is pictured in **FIGURE 11.6**. Values are shown in the components, which implies that some processing of the array has already occurred. Following are some simple examples showing how the array might be used:

`cin >> grade[2];` Reads the next nonwhitespace character from the input stream and stores it into the component in **grade** indexed by 2.

`grade[3] = 'A';` Assigns the character 'A' to the component in **grade** indexed by 3.

`idNumber = 5;` Assigns 5 to the index variable `idNumber`.

### FIGURE 11.5 salesAmt Array

| Component | Index |
| :--- | :--- |
| salesAmt[ORANGE] | salesAmt[0] |
| salesAmt[COLA] | salesAmt[1] |
| salesAmt[ROOT_BEER] | salesAmt[2] |
| salesAmt[GINGER_ALE] | salesAmt[3] |
| salesAmt[CHERRY] | salesAmt[4] |
| salesAmt[LEMON] | salesAmt[5] |

### FIGURE 11.6 grade Array Filled with Values

| Index | Value |
| :--- | :--- |
| grade[0] | 'F' |
| grade[1] | 'B' |
| grade[2] | 'C' |
| grade[3] | 'A' |
| grade[4] | 'F' |
| grade[5] | 'C' |
| grade[6] | 'A' |
| grade[7] | 'A' |
| grade[8] | 'C' |
| grade[9] | 'B' |

```
grade[idNumber] = 'C';
```
Assigns the character 'C' to the component of grade indexed by idNumber (that is, by 5).

```
for (idNumber = 0; idNumber < NUM_STUDENTS; idNumber++)
    cout << grade[idNumber];
```
Loops through the grade array, printing each component. For this loop, the output would be FBCAFCAACB.

```
for (idNumber = 0; idNumber < NUM_STUDENTS; idNumber++)
    cout << "Student " << idNumber
<< " Grade " << grade[idNumber] << endl;
```
Loops through grade, printing each component in a more readable form.

In the last example, idNumber is used as the index, but it also has semantic content—it is the student's identification number. Here is the output of executing the code:
Student 0 Grade F
Student 1 Grade B
...
Student 9 Grade B

Here is one last example. Suppose we want to count the occurrences of characters within a text. We can set up an array of 26 positions in which each position serves as a counter for one letter in the alphabet (uppercase or lowercase). Because array indexes must be integral values, we can't use a letter as an index, so how will we recognize a letter? Use an If statement with 25 tests? No, fortunately, there is a better way.

Recall that in ASCII (or Unicode) the uppercase letters are in order and the lowercase letters are in order. If we subtract 'A' from any uppercase letter, we get the letter's position in the collating sequence. Likewise, if we subtract 'a' from any lowercase letter, we get its position in the collating sequence. That is,

![](img/bd41361c8cd4e736eeb035c1237fbe0f_716_0.png)

### FIGURE 11.7 counters Array

```
'A' - 'A' = 0
'B' - 'B' = 1
. . .
'a' - 'a' = 0
'b' - 'b' = 1
. . .
```

We can read a character and, if it is a letter, convert it to uppercase and use the result of subtracting 'A' from it as an index into the array of counters. See FIGURE 11.7.

Here is the program that uses the array to count the letters in text. The output is based on the same data that were used to test the Rich Uncle program in Chapter 7.

```
//********************************************************
//* This program counts and prints the frequency of *
//* occurrence of alphabetic characters in a file *
//********************************************************
#include <iostream>
#include <fstream>
#include <string>
#include <cctype>
using namespace std;
int main ()
{
   // Declarations
   int counters[26];
   fstream inFile;
   inFile.open("text.dat");
   string line;
   int limit;        // Number of characters in a line
   int index;
   // Zero out the array of counters
   for (int counter = 0; counter < 26; counter++)
       counters[counter] = 0;
   getline(inFile, line);        // Read a line
   while (inFile)
   {
       limit = line.length();
       for (int counter = 0; counter < limit; counter++)
       // Access each character in the line
       if (isalpha(line.at(counter)))
       {
           // Increment the character's counter
           index = toupper(line.at(counter)) - 'A';
           counters[index]++;
       }
       getline(inFile, line);        // Read a line
   }
   for (int counter = 0; counter < 26; counter++)
       cout << static_cast<char> (counter + 'A') << ": "
       << counters[counter] << endl;
   return 0;
}
```

Output (in four columns to save space):

| A: 305 | H: 192 | O: 204 | V: 32 |
| B: 54 | I: 254 | P: 60 | W: 48 |
| C: 142 | J: 6 | Q: 6 | X: 5 |
| D: 150 | K: 9 | R: 195 | Y: 41 |
| E: 421 | L: 114 | S: 184 | Z: 5 |
| F: 59 | M: 109 | T: 327 | |
| G: 49 | N: 258 | U: 96 | |

Notice that the index has to be converted back to a character before it is output. This conversion is the reverse of the original operation: The letter 'A' is added to the index and the result cast back to a character.

## Passing Arrays as Arguments
