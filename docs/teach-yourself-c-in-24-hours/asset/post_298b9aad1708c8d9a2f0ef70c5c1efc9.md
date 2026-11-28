
```
13: std::cout << box[i][j] << "\n";
14: }
15: }
16: }
```

The program's output displays the contents of each array element, which can be compared with the assignment statement in lines 5-6:

```
box[0][0] = 8
box[0][1] = 6
box[0][2] = 7
box[1][0] = 5
box[1][1] = 3
box[1][2] = 0
box[2][0] = 9
box[2][1] = 2
box[2][2] = 1
box[3][0] = 7
box[3][1] = 8
box[3][2] = 9
box[4][0] = 0
box[4][1] = 5
box[4][2] = 2
```

The box variable holds a two-dimensional array that has five integers in the first dimension and three integers in the second. This creates a 5-by-3 grid of elements.

Two for loops are used to cycle through the array, displaying each array element and its value.

For the sake of clarity, you could group the initializations with braces, organizing each row on its own line:

```
int box[5][3] = {
 { 6, 6, 7 },
 { 5, 3, 0 },
 { 9, 2, 1 },
 { 7, 8, 9 },
 { 0, 5, 2 } };
```

The compiler ignores the inner braces. This makes it easier to see how the numbers are distributed.

Each value must be separated by a comma without regard to the braces. The entire initialization set must be within braces, and it must end with a semicolon.

## A Word About Memory

When you declare an array, you tell the compiler exactly how many elements you expect to store in it. The compiler sets aside the proper amount of memory for an array given the size of the data type and the number of elements it contains. Arrays are suitable for data that consists of a known number of elements, such as squares on a chessboard (64) or years in a century (100).

When you have no idea how many elements are needed, you must use more advanced data structures.

Future hours of this book cover arrays of pointers, arrays built on the heap, and other structures. In Hour 19, “Storing Information in Linked Lists,” we look at an advanced data structure known as a linked list.

## Character Arrays

Familiarity with arrays makes it possible to work with longer text than the single characters represented by the char data type. A string is a series of characters. The only strings you’ve worked with up to this point have been string literals used in std::cout statements:

```
std::cout << "Solidum petit in profundis\n";
```

In C++, a string is an array of characters ending with a null character, a special character coded as ’\0’. You can declare and initialize a string like any other array:

```
char yum[] = { 'Z', 'o', 'm', 'b', 'i', 'e',
     ' ', 'E', 'a', 't', ' ', 'B', 'r', 'a', 'i', 'n',
     's', '\0' };
```

The last character, ’\0’, is the null character that terminates the string.

Because this character-by-character approach is difficult to type and admits too many opportunities for error, C++ enables a shorthand form of string initialization using a literal:

```
char yum[] = "Zombie Eat Brains";
```

This form of initialization doesn’t require the null character; the compiler adds it automatically.

The string “Zombie Eat Brains” is 18 bytes, including null.

You also can create uninitialized character arrays, which are called buffers. As with all arrays, it is important to ensure that you don’t put more into the buffer than there is room for.

Buffers can be used to store input typed by a user. Several programs created in past hours used the std::cin object to collect user input and store it in a variable:

```
std::cin >> yum;
```

Although this approach works, two major problems arise. First, if the user enters more characters than the size of the buffer, `cin` writes past the end of the buffer, making the program run improperly and causing security concerns. Second, if the user enters a space, `cin` treats it as the end of the string and stops writing to the buffer.

To solve these problems, you must call a method of the `cin` object called `getline()` with two arguments:

- The buffer to fill
- The maximum number of characters to get

The following statement stores user input of up to 18 characters (including null) and stores it in the `yum` character array:

```
std::cin.getline(yum, 18);
```

The method also can be called with a third argument, the delimiter that terminates input:

```
std::cin.getline(yum, 18, ' ');
```

This statement terminates input at the first space. When the third argument is omitted, the newline character (`'\n'`) is the delimiter.

The BridgeKeeper program in Listing 7.3 asks three famous questions from film, storing them in buffers.

### LISTING 7.3 The Full Text of BridgeKeeper.cpp

```
1: #include <iostream>
2:
3: int main()
4: {
5:   char name[50];
6:   char quest[80];
7:   char velocity[80];
8:
9:   std::cout << "\nWhat is your name? ";
10: std::cin.getline(name, 49);
11:
12: std::cout << "\nWhat is your quest? ";
13: std::cin.getline(quest, 79);
14:
15: std::cout << "\nWhat is the velocity of an unladen swallow? ";
16: std::cin.getline(velocity, 79);
17:
18: std::cout << "\nName: " << name << "\n";
19: std::cout << "Quest: " << quest << "\n";
20: std::cout << "Velocity: " << velocity << "\n";
21:
22: return 0;
}
```

This program produces output like the following:

```
What is your name? Rogers Cadenhead
What is your quest? Time-based C++ tutelage
What is the airspeed velocity of an unladen
swallow? I don't know-- aagh!
Name: Rogers Cadenhead
Quest: Time-based C++ tutelage
Velocity: I don't know-- aagh!
```

Line 10 calls the method getline() of cin. The buffer declared in line 9 is passed in as the first argument. The second argument is the maximum number of characters to allow as input. Because the name buffer can hold 50 characters, the argument must be 49 to allow for the terminating null. There is no need to provide a terminating character as a third argument because the default value of newline is sufficient.

The film in question, if you haven't recognized it already (or even if you did), is Monty Python and the Holy Grail. The Bridge of Death is guarded by a bridgekeeper who demands that three questions be answered correctly on penalty of being thrown off to your doom.

The correct answers, in case you run into this problem:

- It is Arthur, King of the Britons
- To seek the Holy Grail
- What do you mean? An African or European swallow?

## Copying Strings

C++ inherits from C a library of functions for dealing with strings. This library can be incorporated in a program by including the header file string.h:

```
#include <string.h>
```

Among the many functions provided are two for copying one string into another: strcpy() and strncpy().

The strcpy() function copies the entire contents of one string into a designated buffer, as demonstrated by the StringCopier program in Listing 7.4.

### LISTING 7.4 The Full Text of StringCopier.cpp

```
1: #include <iostream>
2: #include <string.h>
3:
4: int main()
5: {
6:   char string1[] = "Free the bound periodicals!";
7:   char string2[80];
8:
9:  std::cout << "String1: " << string1 << std::endl;
10:  std::cout << "String2: " << string2 << std::endl;
11:
12:  return 0;
}
```

Run this program to eyeball the following output:

```
String1: Free the bound periodicals!
String2: Free the bound periodicals!
```

A character array is created on Line 6 and initialized with the value of a string literal. The strcpy() function on Line 9 takes two character arrays: a destination that will receive the copy and a source that will copy it. If the source array is larger than the destination, strcpy() writes data past the end of the buffer.

To protect against this, the standard library also includes the function strncpy(). This version takes a third argument that specifies the maximum number of characters to copy:

```
strncpy(string1, string2, 80);
```

## Summary

One thing that makes software so useful is the ability to process large amounts of similar data. Arrays are collections of data that share the same data type. This hour demonstrated them with only the simple data types, but you learn in upcoming hours that arrays can be put to use on more complex forms of data.

Although strings are just character arrays in C++, they're commonly referred to as strings because they serve so many useful purposes. Strings can collect user input, present text, and store textual data from files, web documents, and other sources.

There are many other ways to represent data in C++ more sophisticated than simple data types and arrays.
