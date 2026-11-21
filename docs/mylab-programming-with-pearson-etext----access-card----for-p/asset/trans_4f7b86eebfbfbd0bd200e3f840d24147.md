

## DISPLAY 8.2 C 字符串转整数（第 1 部分，共 2 部分）

```
1 //Demonstrates the function read_and_clean.
2 #include <iostream>
3 #include <cstddef>
4 #include <cctype>
5 
6 void read_and_clean(int& n);
//Reads a line of input. Discards all symbols except the digits. Converts
//the C string to an integer and sets n equal to the value of this integer.

void new_line();
//Discards all the input remaining on the current input line.
//Also discards the '\n' at the end of the line.

int main()
{
    using namespace std;
    int n;
    char ans;
    do
    {
        cout << "Enter an integer and press Return: ";
        read_and_clean(n);
        cout << "That string converts to the integer " << n << endl;
        cout << "Again? (yes/no): ";
        cin >> ans;
        new_line();
    } while ((ans != 'n') && (ans != 'N'));
    return 0;
}
//Uses iostream, cstddef, and cctype:
void read_and_clean(int& n)
{
    using namespace std;
    const int ARRAY_SIZE = 6;
    char digit_string[ARRAY_SIZE];

    char next;
    cin.get(next);
    int index = 0;
    while (next != '\n')
    {
        if ((isdigit(next)) && (index < ARRAY_SIZE - 1))
        {
            digit_string[index] = next;
            index++;
        }
```

## DISPLAY 8.2 C 字符串转整数（第 2 部分，共 2 部分）

```
cin.get(next);
}
digit_string[index] = '\0';
n = atoi(digit_string);
}
//Uses iostream:
void new_line( )
{
using namespace std;
<The rest of the definition of new_line is given in Display 6.7>
```

### Sample Dialogue

> Enter an integer and press Return: $ 100
> That string converts to the integer 100
> Again? (yes/no): yes
> Enter an integer and press Return: 100
> That string converts to the integer 100
> Again? (yes/no): yes
> Enter an integer and press Return: 99%
> That string converts to the integer 99
> Again? (yes/no): yes
> Enter an integer and press Return: 23% &&$ *12
> That string converts to the integer 23512
> Again? (yes/no): no

## DISPLAY 8.3 健壮输入函数（第 1 部分，共 2 部分）

```
//Demonstration program for improved version of get_int.
#include <iostream>
#include <cstdlib>
#include <cctype>
void read_and_clean(int& n);
//Reads a line of input. Discards all symbols except the digits. Converts
//the C string to an integer and sets n equal to the value of this integer.
void new_line( );
//Discards all the input remaining on the current input line.
//Also discards the '\n' at the end of the line.
void get_int(int& input_number);
//Gives input_number a value that the user approves of.
```

## DISPLAY 8.3 健壮输入函数（第 2 部分，共 2 部分）

```
int main( )
{
    using namespace std;
    int input_number;
    get_int(input_number);
    cout << "Final value read in = " <<input_number<<endl;
    return 0;
}
```

```
//Uses iostream and read_and_clean:
void get_int(int& input_number)
{
    using namespace std;
    char ans;
    do
    {
        cout << "Enter input number: ";
        read_and_clean(input_number);
        cout << "You entered " <<input_number
             << " Is that correct? (yes/no): ";
        cin >> ans;
        new_line();
    } while ((ans != 'y') && (ans != 'Y'));
}
```

```
//Uses iostream, cstdlib, and cctype:
void read_and_clean(int& n)
<The rest of the definition of read_and_clean is given in Display 8.2>
//Uses iostream:
void new_line( )
<The rest of the definition of new_line is given in Display 8.2>
```

### Sample Dialogue

```
Enter input number: 557
You entered 57 Is that correct? (yes/no): no
Enter input number: $77*5xa
You entered 775 Is that correct? (yes/no): no
Enter input number: 77
You entered 77 Is that correct? (yes/no): no
Enter input number: $75
You entered 75 Is that correct? (yes/no): yes
Final value read in = 75
```

## 8.2 标准 string 类

> I try to catch every sentence, every word you and I say, and quickly lock all these sentences and words away in my literary storehouse because they might come in handy.
> ANTON CHEKHOV, The Seagull

In Section 8.1, we introduced C strings. These C strings were simply arrays of characters terminated with the null character '\0'. In order to manipulate these C strings, you needed to worry about all the details of handling arrays. For example, when you want to add characters to a C string and there is not enough room in the array, you must create another array to hold this longer string of characters. In short, C strings require the programmer to keep track of all the low-level details of how the C strings are stored in memory. This is a lot of extra work and a source of programmer errors. The latest ANSI/ISO standard for C++ specified that C++ must now also have a class string that allows the programmer to treat strings as a basic data type without needing to worry about implementation details. In this section we introduce you to this string type.

### Introduction to the Standard Class string

The class string is defined in the library whose name is also <string>, and the definitions are placed in the std namespace. So, in order to use the class string, your code must contain the following (or something more or less equivalent):

```
#include <string>
using namespace std;
```

+ operator does concatenation

The class string allows you to treat string values and string expressions very much like values of a simple type. You can use the = operator to assign a value to a string variable, and you can use the + sign to concatenate two strings. For example, suppose s1, s2, and s3 are objects of type string and both s1 and s2 have string values. Then s3 can be set equal to the concatenation of the string value in s1 followed by the string value in s2 as follows:

```
s3 = s1 + s2;
```

There is no danger of s3 being too small for its new string value. If the sum of the lengths of s1 and s2 exceeds the capacity of s3, then more space is automatically allocated for s3.

As we noted earlier in this chapter, quoted strings are really C strings and so are not literally of type string. However, C++ provides automatic type casting of quoted strings to values of type string. So, you can use quoted strings as if they were literal values of type string, and we (and most others) will often refer to quoted strings as if they were values of type string. For example,

```
s3 = "Hello Mom!";
```

sets the value of the string variable s3 to a string object with the same characters as in the C string "Hello Mom!".

The class string has a default constructor that initializes a string object to the empty string. The class string also has a second constructor that takes one argument that is a standard C string and so can be a quoted string. This second constructor initializes the string object to a value that represents the same string as its C-string argument. For example,

```
string phrase;
string noun("ants");
```

The first line declares the string variable phrase and initializes it to the empty string. The second line declares noun to be of type string and initializes it to a string equivalent to the C string "ants". Most programmers when talking loosely would say that "noun is initialized to "ants"", but there really is a type conversion here. The quoted string "ants" is a C string, not a value of type string. The variable noun receives a string value that has the same characters as "ants" in the same order as "ants", but the string value is not terminated with the null character '\0'. In fact, in theory at least, you do not know or care whether the string value of noun is even stored in an array, as opposed to some other data structure.

There is an alternate notation for declaring a string variable and invoking a constructor. The following two lines are exactly equivalent:

```
string noun("ants");
string noun = "ants";
```

These basic details about the class string are illustrated in Display 8.4. Note that, as illustrated there, you can output string values using the operator <<.

Consider the following line from Display 8.4:

```
phrase = "I love " + adjective + " " + noun + "!";
```

C++ must do a lot of work to allow you to concatenate strings in this simple and natural fashion. The string constant "I love" is not an object of type string. A string constant like "I love" is stored as a C string (in other words, as a null-terminated array of characters). When C++ sees "I love" as an argument to +, it finds the definition (or overloading) of + that applies to a value such as "I love". There are overloadings of the operator + that have a C string on the left and a string on the right, as well as the reverse of this positioning. There is even a version that has a C string on both sides of the + and produces a string object as the value returned. Of course, there is also the overloading you expect, with the type string for both operands.

### Converting C-string constants to the type string

C++ did not really need to provide all those overloading cases for +. If these overloadings were not provided, C++ would look for a constructor that could perform a type conversion to convert the C string "I love" to a value for which + did apply. In this case, the constructor with the one C-string parameter would perform just such a conversion. However, the extra overloadings are presumably more efficient.

The class string is often thought of as a modern replacement for C strings. However, in C++ you cannot easily avoid also using C strings when you program with the class string.

