
## Using string Class Member Functions

The string class also has member functions. For example, the length member function returns the length of the string stored in the object. The value is returned as an unsigned integer.

Assume the following string object definition exists in a program:

```
string town = "Charleston";
```

The following statement in the same program would assign the value 10 to the variable x.

```
x = town.length();
```

Program 21 further demonstrates the length member function.

## Program 21

```
// This program demonstrates a string
// object's length member function.
#include <iostream>
#include <string>
using namespace std;

int main ()
{
   string town;

   cout << "Where do you live? ";
   cin >> town;
   cout << "Your town's name has " << town.length() ;
   cout << " characters\n";
   return 0;
}
```

### Program Output with Example Input Shown in Bold

Where do you live? Jacksonville [Enter]
Your town's name has 12 characters

The size function also returns the length of the string. It is demonstrated in the for loop in Program 22.

## Program 22

```
// This program demonstrates the C++ string class.
#include <iostream>
#include <string>
using namespace std;

int main()
{
   // Define three string objects.
   string str1, str2, str3;

   // Assign values to all three.
   str1 = "ABC";
   str2 = "DEF";
   str3 = str1 + str2;
   // Use subscripts to display str3 one character
   // at a time.
   for (int x = 0; x < str3.size(); x++)
      cout << str3[x];
   cout << endl;
   // Compare str1 with str2.
   if (str1 < str2)
      cout << "str1 is less than str2\n";
   else
      cout << "str1 is not less than str2\n";
   return 0;
}
```

### Program Output

ABCDEF
str1 is less than str2

Table 8 lists many of the string class member functions and their overloaded variations. In the examples, assume mystring is the name of a string object.

| Member Function Example | Description |
| :--- | :--- |
| mystring.append(n, 'z'); | Appends n copies of 'z' to mystring. |
| mystring.append(str); | Appends str to mystring. str can be a string object or character array. |
| mystring.append(str, n); | The first n characters of the character array str are appended to mystring. |
| mystring.append(str, x, n); | n number of characters from str, starting at position x, are appended to mystring. If mystring is too small, the function will copy as many characters as possible. |
| mystring.assign(n, 'z'); | Assigns n copies of 'z' to mystring. |
| mystring.assign(str); | Assigns str to mystring. str can be a string object or character array. |
| mystring.assign(str, n); | The first n characters of the character array str are assigned to mystring. |
| mystring.assign(str, x, n); | n number of characters from str, starting at position x, are assigned to mystring. If mystring is too small, the function will copy as many characters as possible. |
| mystring.at(x); | Returns the character at position x in the string. |
| mystring.back(); | Returns the last character in the string. (This member function was introduced in C++ 11.) |

### Table 8 (Continued)

| Member Function Example | Description |
| :--- | :--- |
| `mystring.begin();` | Returns an iterator pointing to the first character in the string. |
| `mystring.c_str();` | Converts the contents of `mystring` to a C-string, and returns a pointer to the C-string. |
| `mystring.capacity();` | Returns the size of the storage allocated for the string. |
| `mystring.clear();` | Clears the string by deleting all the characters stored in it. |
| `mystring.compare(str);` | Performs a comparison like the `strcmp` function, with the same return values. `str` can be a string object or a character array. |
| `mystring.compare(x, n, str);` | Compares `mystring` and `str`, starting at position `x`, and continuing for `n` characters. The return value is like `strcmp`. `str` can be a string object or character array. |
| `mystring.copy(str, x, n);` | Copies the character array `str` to `mystring`, beginning at position `x`, for `n` characters. If `mystring` is too small, the function will copy as many characters as possible. |
| `mystring.empty();` | Returns true if `mystring` is empty. |
| `mystring.end();` | Returns an iterator pointing to the last character of the string in `mystring`. |
| `mystring.erase(x, n);` | Erases `n` characters from `mystring`, beginning at position `x`. |
| `mystring.find(str, x);` | Finds the first position at or beyond position `x` where the string `str` is found in `mystring`. `str` may be either a string object or a character array. |
| `mystring.find('z', x);` | Returns the first position at or beyond position `x` where 'z' is found in `mystring`. |
| `mystring.front();` | Returns the first character in the string. (This member function was introduced in C++ 11.) |
| `mystring.insert(x, n, 'z');` | Inserts 'z' `n` times into `mystring` at position `x`. |
| `mystring.insert(x, str);` | Inserts a copy of `str` into `mystring`, beginning at position `x`. `str` may be either a string object or a character array. |
| `mystring.length();` | Returns the length of the string in `mystring`. |
| `mystring.replace(x, n, str);` | Replaces the `n` characters in `mystring` beginning at position `x` with the characters in string object `str`. |
| `mystring.resize(n, 'z');` | Changes the size of the allocation in `mystring` to `n`. If `n` is less than the current size of the string, the string is truncated to `n` characters. If `n` is greater, the string is expanded and 'z' is appended at the end enough times to fill the new spaces. |
| `mystring.size();` | Returns the length of the string in `mystring`. |
| `mystring.substr(x, n);` | Returns a copy of a substring. The substring is `n` characters long and begins at position `x` of `mystring`. |
| `mystring.swap(str);` | Swaps the contents of `mystring` with `str`. |

## Focus on Problem Solving and Program Design: A Case Study

As a programmer for the Home Software Company, you are asked to develop a function named dollarFormat that inserts commas and a $ sign at the appropriate locations in a string object containing an unformatted dollar amount. As an argument, the function should accept a reference to a string object. You may assume the string object contains a value such as 1084567.89. The function should modify the string object so it contains a formatted dollar amount, such as $1,084,567.89.

The code for the dollarFormat function follows.

```
void dollarFormat(string currency)
{
   int dp;
   dp = currency.find('.'); // Find decimal point
   if (dp > 3) // Insert commas
   {
      for (int x = dp - 3; x > 0; x -= 3)
         currency.insert(x, ",");
   }
   currency.insert(0, "$"); // Insert dollar sign
}
```

The function defines an int variable named dp. This variable is used to hold the position of the unformatted number's decimal point. This is accomplished with the statement:

```
dp = currency.find('.');
```

The string class's find member function returns the position number in the string where the '.' character is found. An if statement determines if the number has more than three numbers preceding the decimal point:

```
if (dp > 3)
```

If the decimal point is at a position greater than 3, then the function inserts commas in the string with the following loop:

```
for (int x = dp - 3; x > 0; x -= 3)
   currency.insert(x, ",");
```

Finally, a $ symbol is inserted at position 0 (the first character in the string).

Program 23 demonstrates the function.

## Program 23

```
// This program lets the user enter a number. The
// dollarFormat function formats the number as
// a dollar amount.
#include <iostream>
#include <string>
using namespace std;

// Function prototype
void dollarFormat(string &);

int main ()
{
    string input;

    // Get the dollar amount from the user.
    cout << "Enter a dollar amount in the form nnnnn.nn : ";
    cin >> input;
    dollarFormat(input);
    cout << "Here is the amount formatted:\n";
    cout << input << endl;
    return 0;
}
```

```
//**********************************************************************
// Definition of the dollarFormat function. This function *
// accepts a string reference object, which is assumed *
// to hold a number with a decimal point. The function *
// formats the number as a dollar amount with commas and *
// a $ symbol. *
//**********************************************************************

void dollarFormat(string &currency)
{
    int dp;

    dp = currency.find('.'); // Find decimal point
    if (dp > 3) // Insert commas
    {
        for (int x = dp - 3; x > 0; x -= 3)
            currency.insert(x, ",");
    }

    currency.insert(0, "$"); // Insert dollar sign
}
```

### Program Output with Example Input Shown in Bold

Enter a dollar amount in the form nnnnn.nn: 1084567.89 [Enter]
Here is the amount formatted:
$1,084,567.89

## Review Questions and Exercises

### Short Answer

- 1. What header file must you include in a program using character testing functions such as isalpha and isdigit?
- 2. What header file must you include in a program using the character conversion functions toupper and tolower?
