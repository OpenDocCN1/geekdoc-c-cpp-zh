
## Program 4-19 (continued)

### Program Output with Different Example Input Shown in Bold
Enter a digit or a letter: 5[Enter]
You entered a digit.

### Program Output with Different Example Input Shown in Bold
Enter a digit or a letter: 6[Enter]
That is not a digit or a letter.

## Comparing string Objects

string objects can also be compared with relational operators. As with individual characters, when two string objects are compared, it is actually the ASCII value of the characters making up the strings that are being compared. For example, assume the following definitions exist in a program:

```
string str1 = "ABC";
string str2 = "XYZ";
```

The string object str1 is considered less than the string object str2 because the characters “ABC” alphabetically precede (have lower ASCII values than) the characters “XYZ.” So the following if statement will cause the message “str1 is less than str2.” to be displayed on the screen.

```
if (str1 < str2)
    cout << "str1 is less than str2.";
```

One by one, each character in the first operand is compared with the character in the corresponding position in the second operand. If all the characters in both string objects match, the two strings are equal. Other relationships can be determined if two characters in corresponding positions do not match. The first operand is less than the second operand if the first mismatched character in the first operand is less than its counterpart in the second operand. Likewise, the first operand is greater than the second operand if the first mismatched character in the first operand is greater than its counterpart in the second operand.

For example, assume a program has the following definitions:

```
string name1 = "Mary";
string name2 = "Mark";
```

The value in name1, “Mary,” is greater than the value in name2, “Mark”. This is because the first three characters in name1 have the same ASCII values as the first three characters in name2, but the ‘y’ in the fourth position of “Mary” has a greater ASCII value than the ‘k’ in the corresponding position of “Mark”.

Any of the relational operators can be used to compare two string objects. Here are some of the valid comparisons of name1 and name2.

```
name1 > name2      // true
name1 <= name2     // false
name1 != name2     // true
```

string objects can also, of course, be compared to string literals:

name1 < "Mary Jane" // true

## Program 4-20

```
// This program uses relational operators to compare a string
// entered by the user with valid stereo part numbers.

#include <iostream>
#include <iomanip>
#include <string>
using namespace std;

int main()
{
    const double PRICE_A = 249.0,
               PRICE_B = 299.0;

    string partNum;       // Holds a stereo part number

    // Display available parts and get the user's selection
    cout << "The stereo part numbers are:\n";
    cout << "Boom Box     : part number S-29A \n";
    cout << "Shelf Model  : part number S-29B \n";
    cout << "Enter the part number of the stereo you\n";
    cout << "wish to purchase: ";
    cin >> partNum;

    // Set the numeric output formatting
    cout << fixed << showpoint << setprecision(2);

    // Determine and display the correct price
    if (partNum == "S-29A")
        cout << "The price is $" << PRICE_A << endl;
    else if (partNum == "S-29B")
        cout << "The price is $" << PRICE_B << endl;
    else
        cout << partNum << " is not a valid part number.\n";

    return 0;
}
```

### Program Output with Example Input Shown in Bold

The stereo part numbers are:
Boom Box     : part number S-29A
Shelf Model  : part number S-29B
Enter the part number of the stereo you
wish to purchase: S-29A[Enter]
The price is $249.00

## Testing Characters

Program 4-19 compared a user-entered character to certain character literals to test whether the entered character was a digit, an uppercase letter, or a lowercase letter. We can also test for these things, and more, by using character testing functions provided by the C++ library. These Boolean functions test the ASCII code of a character and return either true or false. For example, the following program segment uses the isupper function to determine if the character passed to it as an argument is an uppercase letter. If it is, the function returns true. Otherwise, it returns false

```
char letter = 'a';
if (isupper(letter))
    cout << "Letter is uppercase.\n";
else
    cout << "Letter is not uppercase.\n";
```

Because the variable letter, in this example, contains a lowercase character, isupper returns false. The if statement will cause the message “Letter is not uppercase” to be displayed.

## Table 4-12 Character Testing Functions

| Character Function | Description |
| :--- | :--- |
| isalpha | Returns true if the argument is a letter of the alphabet. Otherwise, it returns false. |
| isalnum | Returns true if the argument is a letter of the alphabet or a digit. Otherwise, it returns false. |
| isdigit | Returns true if the argument is a digit from 0 to 9. Otherwise, it returns false. |
| islower | Returns true if the argument is a lowercase letter. Otherwise, it returns false. |
| isprint | Returns true if the argument is a printable character (including a space). Otherwise, it returns false. |
| ispunct | Returns true if the argument is a printable character other than a digit, letter, or space. Otherwise, it returns false. |
| isupper | Returns true if the argument is an uppercase letter. Otherwise, it returns false. |
| isspace | Returns true if the argument is a whitespace character. Otherwise it returns false. Whitespace characters are any of the following: space ' ' vertical tab '\v' newline '\n' tab '\t' |

* These functions actually return an int value. A nonzero value indicates true and a zero indicates false.

## Program 4-21

```
// This program demonstrates some of the available
// C++ character testing functions.
#include <iostream>
#include <cctype> // Needed to use character testing functions
using namespace std;

int main()
{
   char input;

   cout << "Enter any character: ";
   cin.get(input);

   cout << "The character you entered is: " << input << endl;
   cout << "Its ASCII code is: " << static_cast<int>(input) << endl;

   if (isalpha(input))
      cout << "That's an alphabetic character.\n";

   if (isdigit(input))
      cout << "That's a numeric digit.\n";

   if (islower(input))
      cout << "The letter you entered is lowercase.\n";

   if (isupper(input))
      cout << "The letter you entered is uppercase.\n";

   if (isspace(input))
      cout << "That's a whitespace character.\n";

   return 0;
}
```

### Program Output with Example Input Shown in Bold

Enter any character: A[Enter]
The character you entered is: A
Its ASCII code is: 65
That's an alphabetic character.
The letter you entered is uppercase.

### Program Output with Other Example Input Shown in Bold

Enter any character: 7[Enter]
The character you entered is: 7
Its ASCII code is: 55
That's a numeric digit.

## Checkpoint

4.30 Indicate whether each of the following relational expressions is true or false. Refer to the ASCII table in Appendix A if necessary.

- A) `'a' < 'z'`
- B) `'a' == 'A'`
- C) `'5' < '7'`
- D) `'a' < 'A'`
- E) `'1' == 1`
- F) `'1' == 49`

4.31 Indicate whether each of the following relational expressions is true or false. Refer to the ASCII table in Appendix A if necessary.

- A) `"Bill" == "BILL"`
- B) `"Bill" < "BILL"`
- C) `"Bill" < "Bob"`
- D) `"189" > "23"`
- E) `"189" > "Bill"`
- F) `"Mary" == " Mary"`
- G) `"Mary" < "MaryEllen"`
- H) `"MaryEllen" < "Mary Ellen"`

4.32 Assume `str1` and `str2` are string objects that have been initialized with values. Write an `if/else if` statement that compares the two objects. If their values are the same, it should print a message saying so and display their value. Otherwise, it should display the values in alphabetical order.

4.33 Indicate whether each of these character testing functions will return true or false.

- A) `isalpha('B')`
- B) `isalnum('B')`
- C) `isdigit('B')`
- D) `islower('B')`
- E) `isprint('B')`
- F) `ispunct('B')`
- G) `isupper('B')`
- H) `isspace('B')`

## 4.11 The Conditional Operator

**CONCEPT:** You can use the conditional operator to create short expressions that work like `if/else` statements.

The conditional operator is powerful and unique. It provides a shorthand method of expressing a simple `if/else` statement. The operator consists of the question mark (`?`) and the colon (`:`). Its format is

```
expression ? expression : expression;
```

Here is an example of a statement using the conditional operator:

```
x < 0 ? y = 10 : z = 20;
```

This statement is called a _conditional expression_ and consists of three subexpressions separated by the `?` and `:` symbols. The expressions are `x < 0`, `y = 10`, and `z = 20`.

```
x < 0   ?   y = 10   :   z = 20;
```
