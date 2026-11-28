
Inside the loop, the following if statement compares the character that strPtr points to with the character in ch:

```
if (*strPtr == ch)
```

If the two are equal, the variable count is incremented. (count keeps a running total of the number of times the character appears.) The last statement in the loop is

```
strPtr++;
```

This statement increments the address in strPtr. This causes strPtr to point to the next character in the string. Then the loop starts over. When strPtr finally reaches the null terminator, the loop terminates and the function returns the value in count.

![](img/34e6087a6b084e502c9233c5b61bc3ee_842_0.png)

## Checkpoint

### 12.13 What is the output of the following program?

```
#include <iostream>
using namespace std;

// Function prototype
void mess(char []);

int main()
{
   char stuff[] = "Tom Talbot Tried Trains";

   cout << stuff << endl;
   mess(stuff);
   cout << stuff << endl;
   return 0;
}

// Definition of function mess
void mess(char str[])
{
   int step = 0;

   while (str[step] != '\0')
   {
      if (str[step] == 'T')
         str[step] = 'D';
      step++;
   }
}
```

![](img/34e6087a6b084e502c9233c5b61bc3ee_842_1.png)

## 12.5 More About the C++ string Class

From an ease-of-programming point of view, the standard library string class offers several advantages over C-strings. As you have seen throughout this text, the string class has several member functions and overloaded operators. These simplify tasks, such as locating a character or string within a string, that are difficult and tedious to perform with C-strings. In this section we review some basic operations with strings, then discuss more of the string class's member functions.

Any program using the string class must #include the string header file. String objects may then be created using any of several constructors. Program 12-14 demonstrates two string class constructors: the default constructor, and the convert constructor that converts a C-string into a string object.

### Program 12-14

```
// This program demonstrates some C++ string class constructors.
#include <iostream>
#include <string>
using namespace std;
int main()
{
   string greeting;       // Default constructor
   string name("William Smith"); // Convert constructor
   greeting = "Hello ";
   cout << greeting << name << endl;
   return 0;
}
```

**Program Output**
Hello William Smith

Other examples of the use of string constructors are given in Table 12-4.

### Table 12-4 String Constructors

| Definition | Description |
|---|---|
| `string()` | Default constructor: Creates an empty string. Example: string str(); |
| `string(const char *s)` | Convert constructor: creates a string object from a C-string s. Example: string name("William Smith"); |
| `string(const string &s)` | Copy constructor: creates a new string from an existing string s. Example: string name1(name); |
| `string(const char *s, int n)` | Creates a string initialized to the first n characters of the C-string s. |
| `string(int n, char ch)` | Creates a string object by concatenating n copies of the character ch. |
| `string(const string &s, int p, int n)` | Creates a string by taking the substring of s that starts at position p and is n characters long. |

Notice in Program 12-14 the use of the = operator to assign a value to the string object. The string class overloads several operators, which are described in Table 12-5.

### Table 12-5 String Class Operators

| Overloaded Operator | Description |
|---|---|
| >> | Extracts characters from a stream and inserts them into the string. Characters are copied until a whitespace or the end of the input is encountered. |
| << | Inserts the string into a stream. |
| = | Assigns the string on the right to the string object on the left. |
| += | Appends a copy of the string on the right to the string object on the left. |
| + | Returns a string that is the concatenation of the two string operands. |
| [] | Implements array-subscript notation, as in name[x]. A reference to the character in the x position is returned. |
| Relational Operators | Each of the relational operators are implemented: < > <= >= == != |

The string class also has several member functions. For example, the size function returns the length of the string. Table 12-6 lists many of the string class member functions and their overloaded variations. In some cases, the arguments passed to a member function may be such that the operation being requested is impossible. In those cases, the member function will signal the occurrence of an error by throwing an exception. Exceptions are discussed in Chapter 16.

### Table 12-6 string Class Member Functions

| Member Function Example | Description |
|---|---|
| `theString.append(str);` | Appends str to theString. The argument str can be a string object or character array. |
| `theString.append(str, p, n);` | n number of characters from str, starting at position p, are appended to theString. An exception is thrown if the substring of str that begins at p has fewer than n characters. |
| `theString.append(str, n);` | The first n characters of the C-string str are appended to theString. |
| `theString.append(n, ch);` | Appends n copies of character ch to theString. |
| `theString.assign(str);` | Assigns str to theString. The parameter str can be a string object or a C-string. |
| `theString.assign(str, p, n);` | n number of characters from str, starting at position p, are assigned to theString. An exception is thrown if the substring of str that begins at p has fewer than n characters. |
| `theString.assign(str, n);` | The first n characters of the C-string str are assigned to theString. |
| `theString.assign(n, ch);` | Assigns n copies of the character ch to theString. |
| `theString.at(p);` | Returns the character at position p in the string. |
| `theString.begin();` | Returns an iterator pointing to the first character in the string. (For more information on iterators, see Chapter 16.) |
| `theString.capacity();` | Returns the size of the storage allocated for the string. |
| `theString.clear();` | Clears the string by deleting all the characters stored in it. |
| `theString.compare(str);` | Compare theString to str in the manner of the strcmp. The str argument may be another string object, or may be a C-string. |
| `theString.copy(str, p, n);` | Copies the substring of length n that begins at position p of theString into the character array str. An exception is thrown if theString has fewer than n characters after the given position p. |
| `theString.c_str();` | Returns the C-string value of the string object. |
| `theString.data();` | Returns a character array containing a null terminated string, as stored in theString. |
| `theString.empty();` | Returns true if theString is empty. |
| `theString.end();` | Returns an iterator pointing to the last character of the string in theString. (For more information on iterators, see Chapter 16.) |
| `theString.erase(p, n);` | Erases n characters from theString, beginning at position p. |
| `theString.find(str, p);` | Returns the first position at or beyond position p where the string str is found in theString. The parameter str may be a string object or a C-string. If str is not found, the static member string::npos of the string class is returned. |
| `theString.find(ch, p);` | Returns the first position at or beyond position p where the character ch is found in theString. Returns string::npos if the character is not found. |
| `theString.insert(p, str);` | Inserts a copy of str into theString, beginning at position p. The argument str may be a string object or a character array. |
| `theString.insert(p, n, ch);` | Inserts the character ch, n times into theString at position p. |
| `theString.length();` | Returns the length of the string in theString. |
| `theString.replace(p, n, str);` | Replaces the n characters in theString beginning at position p with the characters in string object str. |
| `theString.resize(n, ch);` | Changes the size of the allocation in theString to n. If n is less than the current size of the string, the string is truncated to n characters. If n is greater, the string is expanded and the character ch is appended at the end enough times to fill the new spaces. |
| `theString.size();` | Returns the length of the string in theString. |
| `theString.substr(p, n);` | Returns a copy of a substring. The substring is n characters long and begins at position p of theString. |
| `theString.swap(str);` | Swaps the contents of theString with str. |

## 12.6 Creating Your Own String Class

**CONCEPT:** This section demonstrates some of the programming techniques used to create the C++ string class.

The C++ string class automatically handles many of the tedious tasks involved in using strings, such as dynamic memory allocation and bounds checking. It also overloads operators such as + and = and offers many member functions that ease the job of working with strings. In this section, we create a string data type with much of the functionality of the C++ class. In the process, we see examples of copy constructors and overloaded operators in full action, as well as examples of programming techniques that are useful in the solution of many problems.

### The MyString Class

The MyString class defined in this section is an abstract data type for handling strings. It has many of the advantages possessed by the C++ string class provided by the Standard Template Library:

- Memory is dynamically allocated for any string stored in a `MyString` object. The programmer using this class doesn't need to be concerned with how large to make an array.
- Strings may be assigned to a `MyString` object with the `=` operator. The programmer using this class does not have to call the `strcpy` function.
- One string may be concatenated to another with the `+=` operator. This eliminates the need for the `strcat` function.
- Strings may be tested for equality with the `==` operator. The programmer using this class doesn't have to call the `strcmp` function.
