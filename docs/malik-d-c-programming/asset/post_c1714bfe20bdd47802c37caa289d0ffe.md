
function length. This is because the function length returns a value of the type string::size_type. Without the cast operator, some compilers might give the following warning message:

```
conversion from 'size_t' to 'unsigned int', possible loss of data
```

## EXAMPLE 7-15 (find FUNCTION)

Suppose str1 and str2 are of type string. The following are valid calls to the function find:

```
str1.find(str2)
str1.find("the")
str1.find("a")
str1.find(str2 + "xyz")
str1.find(str2 + "b")
```

Consider the following statements:

```
string sentence = "Outside it is cloudy and warm.";
string str = "cloudy";
string::size_type position;
```

Next, we show the effect of the find function.

| Statement | Effect |
| :--- | :--- |
| cout << sentence.find("is") << endl; | Outputs 11 |
| cout << sentence.find('s') << endl; | Outputs 3 |
| cout << sentence.find(str) << endl; | Outputs 14 |
| cout << sentence.find("the") << endl; | Outputs the value of string::npos |
| cout << sentence.find('i', 6) << endl; | Outputs 8 |
| position = sentence.find("warm"); | Assigns 25 to position |

Note that the search is case sensitive. Therefore, the position of o (lowercase o) in the string sentence is 16.

The following program evaluates the previous statements.

```cpp
//Example: find function
#include <iostream>
#include <string>
using namespace std;

int main()
{
    string sentence = "Outside it is cloudy and warm."; //Line 1
    string str = "cloudy"; //Line 2
    string::size_type position; //Line 3
    cout << "Line 4: sentence = \"" << sentence
         << "\"\n" << endl; //Line 4
    cout << "Line 5: The position of \"is\" in sentence = "
         << static_cast<unsigned int> (sentence.find("is"))
         << endl; //Line 5
    cout << "Line 6: The position of 's' in sentence = "
         << static_cast<unsigned int> (sentence.find('s'))
         << endl; //Line 6
    cout << "Line 7: The position of \"" << str
         << "\" in sentence = "
         << static_cast<unsigned int> (sentence.find(str))
         << endl; //Line 7
    cout << "Line 8: The position of \"the\" in sentence = "
         << static_cast<unsigned int> (sentence.find("the"))
         << endl; //Line 8
    cout << "Line 9: The first occurrence of \"i\" in "
         << "sentence \n after position 6 = "
         << static_cast<unsigned int> (sentence.find('i', 6))
         << endl; //Line 9
    position = sentence.find("warm"); //Line 10
    cout << "Line 11: \"Position = "
         << position << endl; //Line 11
    return 0; //Line 12
}
```

## Sample Run

- Line 4: sentence = "Outside it is cloudy and warm."
- Line 5: The position of "is" in sentence = 11
- Line 6: The position of 's' in sentence = 3
- Line 7: The position of "cloudy" in sentence = 14
- Line 8: The position of "the" in sentence = 4294967295
- Line 9: The first occurrence of "i" in sentence after position 6 = 8
- Line 11: Position = 25

The output of this program is self-explanatory. The details are left as an exercise for you. Notice that this program uses the static cast operator to output the value returned by the function find. This is because the function find returns a value of the type string::size_type. Without the cast operator, some compilers might give the following warning message:

```
conversion from 'size_t' to 'unsigned int', possible loss of data
```

## EXAMPLE 7-16 (insert AND replace FUNCTIONS)

Suppose that you have the following statements:

```
string firstString = "Cloudy and warm.";
string secondString = "Hello there";
string thirdString = "Henry is taking programming I.";
string str1 = " very ";
string str2 = "Lisa";
```

Next, we show the effect of insert and replace functions.

| Statement | Effect |
| :--- | :--- |
| `firstString.insert(10, str1);` | `firstString = "Cloudy and very warm."` |
| `secondString.insert(11, 5, '!');` | `secondString = "Hello there!!!!!"` |
| `thirdString.replace(0, 5, str2);` | `thirdString = "Lisa is taking programming I."` |

The following program evaluates the previous statements.

```cpp
//Example: insert and replace functions
#include <iostream>
#include <string>

using namespace std;

int main()
{
    string firstString = "Cloudy and warm.";   //Line 1
    string secondString = "Hello there";      //Line 2
    string thirdString = "Henry is taking programming I."; //Line 3
    string str1 = " very ";
    string str2 = "Lisa";
    cout << "Line 6: firstString = " << firstString
    << endl;
    firstString.insert(10, str1);
    cout << "Line 8: After insert; firstString = "
    << firstString << endl;
    cout << "Line 9: secondString = " << secondString
    << endl;
    secondString.insert(11, 5, '!');
    cout << "Line 11: After insert; secondString = "
    << secondString << endl;
    cout << "Line 12: thirdString = " << thirdString
    << endl;
    thirdString.replace(0, 5, str2);
    cout << "Line 14: After replace, thirdString = "
    << thirdString << endl;
    return 0;
}
```

## Sample Run

- Line 6: firstString = Cloudy and warm.
- Line 8: After insert; firstString = Cloudy and very warm.
- Line 9: secondString = Hello there
- Line 11: After insert; secondString = Hello there!!!!!
- Line 12: thirdString = Henry is taking programming I.
- Line 14: After replace, thirdString = Lisa is taking programming I.

The output of this program is self-explanatory. The details are left as an exercise for you.

## EXAMPLE 7-17 (substr FUNCTION)

Consider the following statements:

```
string sentence;
string str;
sentence = "It is cloudy and warm.";
```

Next, we show the effect of the substr function.

| Statement | Effect |
| :--- | :--- |
| `cout << sentence.substr(0, 5) << endl;` | Outputs: It is |
| `cout << sentence.substr(6, 6) << endl;` | Outputs: cloudy |
| `cout << sentence.substr(6, 16) << endl;` | Outputs: cloudy and warm. |
| `cout << sentence.substr(17, 10) << endl;` | Outputs: warm. |
| `cout << sentence.substr(3, 6) << endl;` | Outputs: is clo |
| `str = sentence.substr(0, 8);` | str = "It is cl" |
| `str = sentence.substr(2, 10);` | str = " is cloudy" |

The following program illustrates how to use the string function substr.

```cpp
//Example: substr function
#include <iostream>
#include <string>
using namespace std;

int main()
{
   string sentence;
   string str;               //Line 1
                              //Line 2
   sentence = "It is cloudy and warm."; //Line 3

   cout << "Line 4: substr(0, 5) in \""
        << sentence << "\" = \""
        << sentence.substr(0, 5) << "\"" << endl; //Line 4

   cout << "Line 5: substr(6, 6) in \""
        << sentence << "\" = \""
        << sentence.substr(6, 6) << "\"" << endl; //Line 5

   cout << "Line 6: substr(6, 16) in \""
        << sentence << "\" = \"" << endl
        << sentence.substr(6, 16)
        << "\"" << endl;      //Line 6

   cout << "Line 7: substr(17, 10) in \""
        << sentence << "\" = \""
        << sentence.substr(17, 10) << "\"" << endl; //Line 7

   cout << "Line 8: substr(3, 6) in \""
        << sentence << "\" = \""
        << sentence.substr(3, 6) << "\"" << endl; //Line 8

   str = sentence.substr(0, 8);
   cout << "Line 10: str = \"" << str
        << "\"" << endl;
   //Line 10
   str = sentence.substr(2, 10);
   cout << "Line 12: str = \"" << str
        << "\"" << endl;
   //Line 12
   return 0;
}
```

## Sample Run

- Line 4: substr(0, 5) in "It is cloudy and warm." = "It is"
- Line 5: substr(6, 6) in "It is cloudy and warm." = "cloudy"
- Line 6: substr(6, 16) in "It is cloudy and warm." = "cloudy and warm."
- Line 7: substr(17, 10) in "It is cloudy and warm." = "warm."
- Line 8: substr(3, 6) in "It is cloudy and warm." = "is clo"
- Line 10: str = "It is cl"
- Line 12: str = " is cloudy"

The output of this program is self-explanatory. The details are left as an exercise for you.

## EXAMPLE 7-18 (swap FUNCTION)

The swap function is used to swap—that is, interchange—the contents of two string variables.

Suppose you have the following statements:

```
string str1 = "Warm";
string str2 = "Cold";
```

After the following statement executes, the value of str1 is "Cold" and the value of str2 is "Warm".

```
str1.swap(str2);
```

Additional string functions are described in Appendix F (Header File string).
