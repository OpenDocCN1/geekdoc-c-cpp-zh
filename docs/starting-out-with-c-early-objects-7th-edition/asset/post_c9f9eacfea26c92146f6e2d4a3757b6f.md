
| Method | Description |
|---|---|
| theString.data() | Returns the C string version of the string object. |
| theString.empty() | Returns a character array containing a null-terminated string, and used in this string. |
| theString.end() | Returns an iterator pointing to the last character of the string. |
| theString.erase(iterator, iterator) | Erases characters from this string, beginning at position p. |
| theString.find(char, size) | Returns the first position at or beyond position n where the string s is found in this string. The parameter size may be either a string object or a C-string. We are not required to specify position beyond the end of this string is returned. |
| theString.find("str", size) | Returns the first position at or beyond position n where any of the characters in the string s are found. The parameter size may be either a string object or a character array. |
| theString.length() | Returns the length of the string in characters. |
| theString.resize(size_t) | Resizes the length of the string in characters. |
| theString.replace(...) | Replaces the characters in this string beginning at position p with the characters in string str. |
| theString.reserve(size_t) | Changes the size of the allocation in this string to n. If n is greater than the current capacity, the string is reallocated to n characters. If n is greater, the string is expanded and n - size() is appended at the end enough times to fill the new size. |
| theString.size() | Returns a copy of a substring. The substring is n characters long and begins at position p of this string. |
| theString.swap(str) | Swaps the contents of this string with str. |

## 12.8 Creating Your Own String Class

> CONCEPT: This section demonstrates some of the programming techniques used to create the C++ string class.

The C++ string class automatically handles many of the tedious tasks involved in using strings, such as dynamic memory allocation and deallocation. It also allows you to use operators such as + and =, and offers many member functions that ease the job of working with strings. In this section, we create a string data type with much of the functionality of

### The MyString Class

The MyString class defined in this section is an abstract data type for handling strings. It is similar to the string class provided by the C++ string library provided by the Standard Template Library.

- Strings are dynamically allocated for any string stored in a MyString object. The programmer using this class doesn't need to be concerned with how large to make an array.
- Strings may be assigned to a MyString object with the = operator. The programmer doesn't have to call the strcpy function.
- One string may be concatenated to another with the += operator. This eliminates the need for the strcat function.
- Strings may be tested for equality with the == operator. The programmer using this class doesn't have to call the strcmp function.

The following program listings show the class implementation.

### Contents of myString.h

```cpp
#ifndef MYSTRING_H
#define MYSTRING_H

#include <cstring>
#include <cstring> // For string library functions
#include <cstdlib> // For exit() function

using namespace std;

class MyString {
private:
    char *str;

public:
    // Constructors
    MyString(); // (str == nullptr; len = 0; )
    MyString(const char *s);
    MyString(const MyString &source);

    // Destructor
    ~MyString(); // if (len > 0) delete [] str;

    // Various member functions and operators
    int get_length() { return len; }
    const char *get_str() { return str; }
    void display() const;
    MyString operator-() const; // lowercase
    MyString operator+(const MyString &rhs) const;

    // Various overloaded operators
    friend bool operator==(const MyString &lhs, const MyString &rhs);
    friend bool operator!=(const MyString &lhs, const MyString &rhs);
    friend bool operator<(const MyString &lhs, const MyString &rhs);
    friend bool operator>(const MyString &lhs, const MyString &rhs);
    friend bool operator<=(const MyString &lhs, const MyString &rhs);
    friend bool operator>=(const MyString &lhs, const MyString &rhs);
    friend MyString operator+(const MyString &lhs, const MyString &rhs);
    friend istream &operator>>(istream &in, MyString &rhs);
};

#endif
```

### Contents of mystring.CPP

```cpp
#include "mystring.h"

//////////////////////////////////////////////////////////////
// Constructor to initialise the str member
//////////////////////////////////////////////////////////////
MyString::MyString(char *str)
{
    len = strlen(str);
    str = new char[len + 1];
    strcpy(str, str);
}

//////////////////////////////////////////////////////////////
// Copy constructor
//////////////////////////////////////////////////////////////
MyString::MyString(const MyString& right)
{
    str = new char[strlen(right.str) + 1];
    strcpy(str, right.str);
    len = right.len;
}

//////////////////////////////////////////////////////////////
// Overloaded = operator
//////////////////////////////////////////////////////////////
MyString& MyString::operator=(const MyString& right)
{
    if (len != 0) delete [] str;
    str = new char[strlen(right.str) + 1];
    strcpy(str, right.str);
    len = right.len;
    return *this;
}

//////////////////////////////////////////////////////////////
// Overloaded == operator
//////////////////////////////////////////////////////////////
bool MyString::operator==(const MyString& right)
{
    return strcmp(str, right.str) == 0;
}

char *temp = str;
str = new char[strlen + len + 1];

strcpy(str, temp);

if (len != 0) delete [] temp;

len = right.len;

return *this;
}

// Overloaded == operator.
******************************************************************
bool operator==(const MyString& left, const MyString& right)
{
    return strcmp(left.str, right.str) == 0;
}

// Overloaded >= operator.
******************************************************************
bool operator>=(const MyString& left, const MyString& right)
{
    return strcmp(left.str, right.str) >= 0;
}

// Overloaded > operator.
******************************************************************
bool operator>(const MyString& left, const MyString& right)
{
    return strcmp(left.str, right.str) > 0;
}

// Overloaded < operator.
******************************************************************
bool operator<(const MyString& left, const MyString& right)
{
    return strcmp(left.str, right.str) < 0;
}

// Overloaded <= operator.
******************************************************************
bool operator<=(const MyString& left, const MyString& right)
{
    return strcmp(left.str, right.str) <= 0;
}

// Overloaded stream insertion operator (<<).
ostream& operator<<(ostream& os, const MyString& obj)
{
    return os << obj.str;
}

// Overloaded stream extraction operator (>>).
istream& operator>>(istream& is, MyString& obj)
{
    // Read the string
    char buffer[256];
    is.getline(buffer, 256);
    // Use assignment constructor and overloaded assignment
    obj = MyString(buffer);
    return is;
}
```

### Constructors and Destructors

Because the `MyString` class has a pointer that is used to dynamically allocate memory, it requires a programmer-defined copy constructor, assignment operator, and destructor. In order to copy `MyString` objects, a default constructor that initializes a `MyString` object to an empty string, and a copy constructor that allows C-strings to be passed to assignment statements. The convert constructor also allows C-strings to be passed to functions and operators that would otherwise require MyString objects as parameters. An example of this is line 119 in the MyString.cpp file, where in the statement

```
obj = buffer;
```

obj is a MyString object being assigned the value of the C-string variable buffer.

### The Overloaded = Operator

The overloaded assignment operator is invoked whenever one MyString object is being assigned to another, as in

```
MyString x("Hello");
MyString y;
y = x;
```

y = x; also called whenever a C-string is assigned to a MyString object, as in

```
MyString x;
x = "Hello";
```

In this second example, the convert constructor will automatically be called to convert the C-string "Hello" to a MyString object, which is then assigned to the object x.

### The Overloaded == Operator

This operator concatenates the MyString object on its right to the object on its left. The result may be assigned to a MyString object, or it may be a C-string.

```
MyString x("Hello ");
x += "World";
```

### The Overloaded Relational Operators ==, !=, <, <=, >, >=

These operators are overloaded as nonmember functions to preserve the symmetry between the left and right operands and to allow a C-string to appear as either the left operand or the right operand. For example, the left operand (parameter) x. These functions return a Boolean value indicating whether the condition that is obtained when exactly one of the C-strings are passed to strcmp and the result is compared to
