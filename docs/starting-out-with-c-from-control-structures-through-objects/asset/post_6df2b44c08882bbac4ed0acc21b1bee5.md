
The contents of movieTitle is displayed on the screen with the cout object, as shown in the next statement:

```cpp
cout << "My favorite movie is " << movieTitle << endl;
```

Program 10-15 is a complete program that demonstrates the statements shown above.

## Program 10-15

```cpp
// This program demonstrates the string class.
#include <iostream>
#include <string> // Required for the string class.
using namespace std;

int main()
{
   string movieTitle;

   movieTitle = "Wheels of Fury";
   cout << "My favorite movie is " << movieTitle << endl;
   return 0;
}
```

## Program Output

My favorite movie is Wheels of Fury

As you can see, working with string objects is similar to working with variables of other types. For example, Program 10-16 demonstrates how you can use cin to read a value from the keyboard into a string object.

## Program 10-16

```cpp
// This program demonstrates how cin can read a string into
// a string class object.
#include <iostream>
#include <string>
using namespace std;

int main()
{
   string name;

   cout << "What is your name? ";
   cin >> name;
   cout << "Good morning " << name << endl;
   return 0;
}
```

## Program Output with Example Input Shown in Bold

What is your name? Peggy [Enter] Good morning Peggy

## Reading a Line of Input into a string Object

If you want to read a line of input (with spaces) into a string object, use the getline() function. Here is an example:

```cpp
string name;
cout << "What is your name? ";
getline(cin, name);
```

The getline() function's first argument is the name of a stream object you wish to read the input from. The function call above passes the cin object to getline(), so the function reads a line of input from the keyboard. The second argument is the name of a string object. This is where getline() stores the input that it reads.

## Comparing and Sorting string Objects

There is no need to use a function such as strcmp to compare string objects. You may use the <, >, >=, <=, ==, and != relational operators. For example, assume the following definitions exist in a program:

```cpp
string set1 = "ABC";
string set2 = "XYZ";
```

The object set1 is considered less than the object set2 because the characters “ABC” alphabetically precede the characters “XYZ.” So, the following if statement will cause the message “set1 is less than set2” to be displayed on the screen.

```cpp
if (set1 < set2)
   cout << "set1 is less than set2.\n";
```

Relational operators perform comparisons on string objects in a fashion similar to the way the strcmp function compares C-strings. One by one, each character in the first operand is compared with the character in the corresponding position in the second operand. If all the characters in both strings match, the two strings are equal. Other relationships can be determined if two characters in corresponding positions do not match. The first operand is less than the second operand if the mismatched character in the first operand is less than its counterpart in the second operand. Likewise, the first operand is greater than the second operand if the mismatched character in the first operand is greater than its counterpart in the second operand.

For example, assume a program has the following definitions:

```cpp
string name1 = "Mary";
string name2 = "Mark";
```

The value in name1, “Mary,” is greater than the value in name2, “Mark.” This is because the “y” in “Mary” has a greater ASCII value than the “k” in “Mark.”

string objects can also be compared to C-strings with relational operators. Assuming str is a string object, all of the following are valid relational expressions:

```cpp
str > "Joseph"
"Kimberly" < str
str == "William"
```

Program 10-17 demonstrates string objects and relational operators.

## Program 10-17

```cpp
// This program uses the == operator to compare the string entered
// by the user with the valid stereo part numbers.
#include <iostream>
#include <iomanip>
#include <string>
using namespace std;

int main()
{
   const double APRICE = 249.0;   // Price for part A
   const double BPRICE = 299.0;   // Price for part B
   string partNum;                // Part number

   cout << "The stereo part numbers are:\n";
   cout << "\tBoom Box, part number S147-29A\n";
   cout << "\tShelf Model, part number S147-29B\n";
   cout << "Enter the part number of the stereo you\n";
   cout << "wish to purchase: ";
   cin >> partNum;

   cout << fixed << showpoint << setprecision(2);

   if (partNum == "S147-29A")
      cout << "The price is $" << APRICE << endl;
   else if (partNum == "S147-29B")
      cout << "The price is $" << BPRICE << endl;
   else
      cout << partNum << " is not a valid part number.\n";

   return 0;
}
```

## Program Output with Example Input Shown in Bold

The stereo part numbers are:
    Boom Box, part number S147-29A
    Shelf Model, part number S147-29B
Enter the part number of the stereo you
wish to purchase: S147-29A [Enter]
The price is $249.00

You may also use relational operators to sort string objects. Program 10-18 demonstrates this.

## Program 10-18

```cpp
// This program uses relational operators to alphabetically
// sort two strings entered by the user.
#include <iostream>
#include <string>
using namespace std;

int main()
{
   string name1, name2;

   // Get a name.
   cout << "Enter a name (last name first): ";
   getline(cin, name1);

   // Get another name.
   cout << "Enter another name: ";
   getline(cin, name2);

   // Display them in alphabetical order.
   cout << "Here are the names sorted alphabetically:\n";
   if (name1 < name2)
   {
      cout << name1 << endl << name2 << endl;
   }
   else if (name2 < name1)
   {
      cout << name2 << endl << name1 << endl;
   }
   else
      cout << "You entered the same name twice!\n";

   return 0;
}
```

## Program Output with Example Input Shown in Bold

Enter a name (last name first): Smith, Richard [Enter]
Enter another name: Jones, John [Enter]
Here are the names sorted alphabetically:
Jones, John
Smith, Richard

## Other Ways to Define string Objects

There are a variety of ways to initialize a string object when you define it. Table 10-5 shows several example definitions, and describes each. Program 10-19 demonstrates a string object initialized with the string “William Smith.”

## Program 10-19

```cpp
// This program initializes a string object.
#include <iostream>
#include <string>
using namespace std;

int main()
{
   string greeting;
   string name("William Smith");

   greeting = "Hello ";
   cout << greeting << name << endl;
   return 0;
}
```

## Program Output

Hello William Smith

## Table 10-5

| Definition | Description |
| :--- | :--- |
| `string address;` | Defines an empty string object named address. |
| `string name("William Smith");` | Defines a string object named name, initialized with "William Smith." |
| `string person1(person2);` | Defines a string object named person1, which is a copy of person2. person2 may be either a string object or character array. |
| `string set1(set2, 5);` | Defines a string object named set1, which is initialized to the first five characters in the character array set2. |
| `string lineFull('z', 10);` | Defines a string object named lineFull initialized with 10 'z' characters. |
| `string firstName(fullName, 0, 7);` | Defines a string object named firstName, initialized with a substring of the string fullName. The substring is seven characters long, beginning at position 0. |

Notice in Program 10-16 the use of the = operator to assign a value to the string object. The string class supports several operators, which are described in Table 10-6.

## Table 10-6

| Supported Operator | Description |
| :--- | :--- |
| `>>` | Extracts characters from a stream and inserts them into the string. Characters are copied until a whitespace or the end of the string is encountered. |
| `<<` | Inserts the string into a stream. |
| `=` | Assigns the string on the right to the string object on the left. |
| `+=` | Appends a copy of the string on the right to the string object on the left. |
| `+` | Returns a string that is the concatenation of the two string operands. |
| `[]` | Implements array-subscript notation, as in name[x]. A reference to the character in the x position is returned. |
| Relational Operators | Each of the relational operators is implemented: < > <= >= == != |
