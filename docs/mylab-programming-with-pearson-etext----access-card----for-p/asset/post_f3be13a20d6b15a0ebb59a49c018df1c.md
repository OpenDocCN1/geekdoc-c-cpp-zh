
always leaves something on the line for a following getline to read (even if it is just the '\n'). In this case, the getline sees the '\n' and stops reading, so getline reads an empty string. If you find your program appearing to mysteriously ignore input data, see if you have mixed these two kinds of input. You may need to use either the new_line function from Display 8.5 or the function ignore from the library iostream. For example,

```
cin.ignore(1000, '\n');
```

With these arguments, a call to the ignore member function will read and discard the entire rest of the line up to and including the '\n' (or until it discards 1000 characters if it does not find the end of the line after 1000 characters).

There can be other baffling problems with programs that use cin with both >> and getline. Moreover, these problems can come and go as you move from one C++ compiler to another. When all else fails, or if you want to be certain of portability, you can resort to character-by-character input using cin.get().

These problems can occur with any of the versions of getline that we discuss in this chapter.

## String Processing with the Class string

The class string allows you to perform the same operations that you can perform with the C strings we discussed in Section 8.1 and more. You can access the characters in a string object in the same way that you access array elements, so string objects have all the advantages of arrays of characters plus a number of advantages that arrays do not have, such as automatically increasing their capacity. If last_name is the name of a string object, then last_name[i] gives access to the ith character in the string represented by last_name. This use of array square brackets is illustrated in Display 8.6.

Display 8.6 also illustrates the member function length. Every string object has a member function named length that takes no arguments and returns the length of the string represented by the string object. Thus, not only can a string object be used like an array but the length member function makes it behave like a partially filled array that automatically keeps track of how many positions are occupied.

When used with an object of the class string, the array square brackets do not check for illegal indexes. If you use an illegal index (that is, an index that is greater than or equal to the length of the string in the object), then the results are unpredictable but are bound to be bad. You may just get strange behavior without any error message that tells you the problem is an illegal index value.

There is a member function named at that does check for illegal index values. This member function behaves basically the same as the square brackets, except for two points: You use function notation with at, so instead

### DISPLAY 8.6 A string Object Can Behave Like an Array

```
//Demonstrates using a string object as if it were an array.
#include <iostream>
#include <string>
using namespace std;

int main()
{
   string first_name, last_name;

   cout << "Enter your first and last name:\n";
   cin >> first_name >> last_name;

   cout << "Your last name is spelled:\n";
   int i;
   for (i = 0; i < last_name.length(); i++)
   {
      cout << last_name[i] << " ";
      last_name[i] = '-';
   }
   cout << endl;
   for (i = 0; i < last_name.length(); i++)
      cout << last_name[i] << " "; //Places a "-" under each letter.

   cout << endl;
   cout << "Good day " << first_name << endl;

   return 0;
}
```

### Sample Dialogue

```
Enter your first and last name:
John Crichton
Your last name is spelled:
C r i c h t o n
- - - - - - -
Good day John
```

of a[i], you use a.at(i); and the at member function checks to see if i evaluates to an illegal index. If the value of i in a.at(i) is an illegal index, then you should get a run-time error message telling you what is wrong. In the following two example code fragments, the attempted access is out of range, yet the first of these probably will not produce an error message, although it will be accessing a nonexistent indexed variable:

```
string str("Mary");
cout << str[6] << endl;
```

The second example, however, will cause the program to terminate abnormally, so you at least know that something is wrong:

```
string str("Mary");
cout << str.at(6) << endl;
```

But be warned that some systems give very poor error messages when str.at(i) has an illegal index i.

You can change a single character in the string by assigning a char value to the indexed variable, such as str[i]. This may also be done with the member function at. For example, to change the third character in the string object str to 'X', you can use either of the following code fragments:

```
str.at(2) = 'X';
```

or

```
str[2] = 'X';
```

As in an ordinary array of characters, character positions for objects of type string are indexed starting with 0, so the third character in a string is in index position 2.

### DISPLAY 8.7 Member Functions of the Standard Class string

| Example | Remarks |
|---|---|
| **Constructors** | |
| `string str;` | Default constructor creates empty string object str. |
| `string str("sample");` | Creates a string object with data "sample". |
| `string str(a_string);` | Creates a string object str that is a copy of a_string; a_string is an object of the class string. |
| **Accessors** | |
| `str[i]` | Returns read/write reference to character in `str` at index `i`. Does not check for illegal index. |
| `str.at(i)` | Returns read/write reference to character in `str` at index `i`. Same as `str[i]`, but this version checks for illegal index. |
| `str.substr(position, length)` | Returns the substring of the calling object starting at `position` and having `length` characters. |
| `str.length()` | Returns the length of `str`. |
| **Assignment/Modifiers** | |
| `str1 = str2;` | Initializes `str1` to `str2`'s data. |
| `str1 += str2;` | Character data of `str2` is concatenated to the end of `str1`. |
| `str.empty()` | Returns true if `str` is an empty string; false otherwise. |
| `str1 + str2` | Returns a string that has `str2`'s data concatenated to the end of `str1`'s data. |
| `str.insert(pos, str2);` | Inserts `str2` into `str` beginning at position `pos`. |
| `str.erase(pos, length);` | Removes substring of size `length`, starting at position `pos`. |
| **Comparison** | |
| `str1 == str2   str1 != str2` | Compare for equality or inequality; returns a Boolean value. |
| `str1 < str2   str1 > str2   str1 <= str2   str1 >= str2` | Four comparisons. All are lexicographical comparisons. |
| **Finds** | |
| `str.find(str1)` | Returns index of the first occurrence of `str1` in `str`. If `str1` is not found, then the special value `string::npos` is returned. |
| `str.find(str1, pos)` | Returns index of the first occurrence of string `str1` in `str`; the search starts at position `pos`. |
| `str.find_first_of(str1, pos)` | Returns the index of the first instance in `str` of any character in `str1`, starting the search at position `pos`. |
| `str.find_first_not_of(str1, pos)` | Returns the index of the first instance in `str` of any character not in `str1`, starting the search at position `pos`. |
