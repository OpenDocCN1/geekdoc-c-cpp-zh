
| Character | Decimal | Hexadecimal | Description |
|---|---|---|---|
| f | 102 | 66 | Lowercase f |
| g | 103 | 67 | Lowercase g |
| h | 104 | 68 | Lowercase h |
| i | 105 | 69 | Lowercase i |
| j | 106 | 6A | Lowercase j |
| k | 107 | 6B | Lowercase k |
| l | 108 | 6C | Lowercase l |
| m | 109 | 6D | Lowercase m |
| n | 110 | 6E | Lowercase n |
| o | 111 | 6F | Lowercase o |
| p | 112 | 70 | Lowercase p |
| q | 113 | 71 | Lowercase q |
| r | 114 | 72 | Lowercase r |
| s | 115 | 73 | Lowercase s |
| t | 116 | 74 | Lowercase t |
| u | 117 | 75 | Lowercase u |
| v | 118 | 76 | Lowercase v |
| w | 119 | 77 | Lowercase w |
| x | 120 | 78 | Lowercase x |
| y | 121 | 79 | Lowercase y |
| z | 122 | 7A | Lowercase z |
| { | 123 | 7B | Opening brace |
| &#124; | 124 | 7C | Vertical bar (or pipe) |
| } | 125 | 7D | Closing brace |
| ~ | 126 | 7E | Equivalency sign (or tilde) |
| | 127 | 7F | Delete |

## Appendix E. Answers

### Answers for Lesson 1

### Quiz

- 1. A compiled language like C++ helps create executables—that is, instructions that run natively on a processor. An interpreted language like JavaScript needs an interpreter at runtime. An interpreter is a tool that reads the content of the script file and performs the desired actions.

- 2. A compiler takes C++ code files as input and generates the corresponding object files in machine language. In doing so, dependencies on functions and libraries used by other code files remain unresolved. The linker then takes over and generates an executable that is the final output of the build process, wherein all dependencies are resolved and linked.

- 3. Code. Compile to create object file. Link to create an executable. Execute to test. Debug. Fix errors in code. Deploy, especially in a cloud environment. Repeat. In many cases, compilation and linking are completed as one step.

### Exercises

- 1. Display the result of subtracting y from x, multiplying the two, and adding the two.

- 2. Output should be

```
2 48 14
```

- 3. A preprocessor command to include `iostream`, as seen in Line 1, should start with `#`, as in this example:

```
#include <iostream>
```

- 4. It displays the following:

```
Hello Buggy World
```

### Answers for Lesson 2

### Quiz

- 1. Code in C++ is case-sensitive. Int is not acceptable to the compiler as an integer type `int`.

- 2. Yes.

```
/* if you comment using this C-style syntax
then you can span your comment over multiple lines */
```

### Exercises

- 1. It fails because case-sensitive C++ compilers don't know what std::Cout is or why the string following it doesn't start with an opening quote ("). In addition, the declaration of main should always return an int.

- 2. Here is the corrected version:

```
#include <iostream>
int main()
{
    std::cout << "Is there a bug here?"; // no bug anymore
    return 0;
}
```

- 3. This program, derived from Listing 2.4, demonstrates subtraction and multiplication:

```
#include <iostream>
using namespace std;

// Function declaration
int DemoConsoleOutput();

int main()
{
    // Call i.e. invoke the function
    DemoConsoleOutput();

    return 0;
}

// Function definition
int DemoConsoleOutput()
{
    cout << "10 - 5 = " << 10 - 5 << endl;
    cout << "10 * 5 = " << 10 * 5 << endl;

    return 0;
}
```

### Output

10 - 5 = 5
10 * 5 = 50

### Answers for Lesson 3

### Quiz

- 1. In a signed integer, the most-significant-bit (MSB) functions as the sign bit and indicates whether the value of the integer is positive or negative. An unsigned integer, in comparison, is used to contain only positive integer values.
- 2. #define is a preprocessor directive that does the compiler to do a text replacement wherever the defined value is seen. However, it is not type safe, and using #define is a primitive way of defining constants. Therefore, it is to be avoided.
- 3. To ensure that it contains a definite, non-random value.
- 4. 2.
- 5. There is nothing wrong syntactically, but the name is nondescriptive and not reader friendly. Although this statement would compile, code like this becomes difficult to maintain and should be avoided. An integer is better declared using a name that reveals its purpose. For example:

```
int age = 0;
```

### Exercises

- 1. There are many ways of achieving this, including the following:

```
enum YourCards (Ace = 43, Jack, Queen, King);
// Ace is 43, Jack is 44, Queen is 45, King is 46
// Alternatively...
enum YourCards (Ace, Jack, Queen = 45, King);
// Ace is 0, Jack is 1, Queen is 45 and King is 46
```

- 2. See Listing 3.4 and adapt it (reduce it) to get the answer to this question.

- 3. Here is a program that asks you to enter the radius of a circle and then calculates the area and circumference for you:

```
#include <iostream>
using namespace std;

int main()
{
    const double Pi = 3.1416;

    cout << "Enter circle's radius: ";
    double radius = 0;
    cin >> radius;

    cout << "Area = " << Pi * radius * radius << endl;
    cout << "Circumference = " << 2 * Pi * radius << endl;

    return 0;
}
```

### Output

```
Enter circle's radius: 4
Area = 50.2656
Circumference = 25.1328
```

- 4. You get a compilation warning (not an error) if you store the result of calculating area and circumference in an integer. The output looks like this:

```
Enter circle's radius: 4
Area = 50
Circumference = 25
```

- 5. `auto` is a construct with which the compiler automatically deduces the type of variable by using the value it is being initialized to. The code in question does not contain an initialization and hence fails compilation. Here is an improvement:

```
auto age = 21; // initialized to 21
```

### Answers for Lesson 4

### Quiz

- 1. 0 and 4 are the zero-based indexes of the first and last elements of an array with five elements.
- 2. No. They are unsafe, especially in handling user input, giving the user an opportunity to enter a string longer than the length of the array.
- 3. One null-terminating character.
- 4. It depends on how you use it. If you use it in a `cout` statement, for instance, the display logic reads successive characters, seeking a terminating null, and crosses the bounds of the array, possibly causing your application to crash.
- 5. That would simply replace the `int` in the vector's declaration by `char`:

```
vector<char> dynArrChars(3);
```

### Exercises

- 1. This example initializes for rooks, but it's enough for you to get an idea:

```
int main()
{
enum Square
(
    Empty = 0,
    Pawn,
    Rook,
    Knight,
    Bishop,
    King,
    Queen
);

Square chessBoard[8][8]; // 8 rows x 8 columns

// // Initialize the squares containing rooks
chessBoard[0][0] = chessBoard[0][7] = Rook;
chessBoard[7][0] = chessBoard[7][7] = Rook;

return 0;
}
```

- 2. To set the fifth element of an array, you need to access the element at index 4 (that is, myNums[4]) because arrays use a zero-based index.

### Answers for Lesson 5

### Quiz

- 1. Integer types cannot contain decimal values that are possibly relevant for the user who wants to divide two numbers. So, you would use float.
- 2. As the compiler interprets them to be an integer, it is 4.
- 3. As the numerator is 32.0 and not 32, the compiler interprets this to be a floating-point operation and creates a result in a float that is akin to 4.571.
- 4. No. sizeof is an operator.
- 5. It does not work as intended because the addition operator has priority over shift, resulting in a shift of 1 + 5 = 6 bits instead of just 1 bit.
- 6. The result of XOR is false, as also indicated in Table 5.5.

### Exercises

- 1. Here is a correct solution:

```
int result = ((number << 1) + 5) << 1;
```

- 2. The result contains the number shifted 7 bits left, as the operator `+=` takes priority over the operator `<=`.

- 3. Here is a program that stores two Boolean values entered by the user and demonstrates the result of using bitwise operators on them:

```
#include <iostream>
using namespace std;

int main()
{
    cout << "Enter a boolean value true(1) or false(0): ";
    bool value1 = false;
    cin >> value1;

    cout << "Enter another boolean value true(1) or false(0): ";
    bool value2 = false;
    cin >> value2;

    cout << "Result of bitwise operators on these operands: " << endl;
    cout << "Bitwise AND: " << (value1 & value2) << endl;
    cout << "Bitwise OR: " << (value1 | value2) << endl;
    cout << "Bitwise XOR: " << (value1 ^ value2) << endl;

    return 0;
}
```

### Output

Enter a boolean value true(1) or false(0): 1
Enter another boolean value true(1) or false(0): 0
Result of bitwise operators on these operands:
Bitwise AND: 0
Bitwise OR: 1
Bitwise XOR: 1

### Answers for Lesson 6

### Quiz

- 1. You indent not for sake of the compiler but for the sake of other programmers (humans) who might need to read or understand your code.
- 2. You avoid it to keep your code from getting unintuitive and expensive to maintain.
- 3. See the code in the solution to Exercise 1 that uses the decrement operator.
- 4. Because the condition in the `for` statement is not satisfied, the loop won't execute even
