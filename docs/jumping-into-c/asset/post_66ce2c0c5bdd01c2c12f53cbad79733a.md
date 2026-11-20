
you want, not just newline, as the marker to stop reading. (This character is called a **delimiter**, because it indicates the limit of what should be read.) The user will still need to press enter before `getline` returns, but only the text up to the delimiter will be read in.

Let's look at an example that shows you how to read in text formatted using the comma separated value (CSV) format. CSV formatted data looks like this:

```
Sam, Jones, 40 Asparagus Ave, New York, New York, USA
```

Each comma separates one section of data; it's like having a spreadsheet but instead of having columns in a spreadsheet, you have columns separated by commas. Let's write a program that can read in CSV data entered by a user that stores a roster of players in a video game with the format:

```
<player first name>,<player last name>,<player class>
```

When you read the section on file IO later in this book, you'll be able to make a few modifications to this program and read in CSV files from disk, but for now we'll just read in values from the user. This program will end when the first name is empty.

```
#include <iostream>
#include <string>
using namespace std;
int main ()
{
    while ( 1 )
    {
        string first_name;
        getline( cin, first_name, ',' );
        if ( first_name.size() == 0 )
        {
            break;
        }
        string last_name;
        getline( cin, last_name, ',' );
        string player_class;
        getline( cin, player_class, '\n' );
        cout << first_name << " is " << last_name << " is a " << player_class << endl;
    }
}
Sample Code 42: csv.cpp
```

Notice the use of the `size` method on string, allowing us to detect if we have an empty string. This is just one of the many methods available on strings.

## String length and accessing individual elements

To find the length of a string, you can use either the `length` or `size` function that you just saw. These functions are part of the string class, and each return the number of characters in a string:

```
string my_string1 = "ten chars.";
int len = my_string1.length(); // or .size();
```

There is no difference between the size and length methods—use whichever feels more natural.⁴⁶

Strings can be indexed numerically, like an array. For instance, you could iterate over all of the characters in a string, accessing each character by index, as though the string were an array. This is useful if you wanted to work with individual characters of string—for example, looking for a specific character like a comma.

Note that the use of the length or size function is important here so that you don't try to go past the end of a string—just like going past the end of an array, going past the end of a string would be dangerous.

Here's a small example that demonstrates looping over a string in order to display it:

```
for ( int i = 0; i < my_string.length(); i++ )
{
    cout << my_string[ i ];
}
```

## Searching and substrings

The string class supports simple searching and substring retrieval using the methods find, rfind, and substr. The find method takes a substring and a position in the original string and finds the first occurrence of the substring starting from the given position. The result is either the index of the first occurrence of the substring, or a special integer value, string::npos, which indicates no substring was found.

This sample code searches for every instance of the string "cat" in a given string and counts the total number of instances:

```
#include <iostream>
#include <string>
using namespace std;
int main ()
{
    string input;
    int i = 0;
    int cat_appearances = 0;
    cout << "Please enter a line of text: ";
    getline( cin, input, '\n' );
    for ( i = input.find( "cat", 0 ); i != string::npos; i = input.find( "cat", i ) )
    {
        cat_appearances++;
        i++; // Move past the last discovered instance to avoid
// finding same string again
    }
cout << "The word cat appears " << cat_appearances << " in the string " << "\n" << input << "\n";
```

Sample Code 43: search.cpp

If you want to find a substring starting from the end of the string, you can use the rfind function in almost the exact same way, except that the search goes backward from the starting point, rather than forward. (String matches are still left-to-right—that is, calling rfind to search for "cat" would not match on the string "tac".)

The substr function creates a new string containing a slice of the string of a given length, beginning at a given position:

```
// sample prototype
string substr (int position, int length);
```

For instance, to extract the first ten characters of a string, you might write

```
#include <iostream>
#include <string>

using namespace std;

int main ()
{
    string my_string = "abcdefghijklmnop";
    string first_ten_of_alphabet = my_string.substr( 0, 10 );
    cout << "The first ten letters of the alphabet are "
    << first_ten_of_alphabet;
}
```

## Passing by reference

Strings can be quite large, holding a lot of data. Of course, not every string is going to be large, but in general it is a good practice to take a string parameters by reference:

```
void printString (string& str);
```

As a refresher: a reference parameter is a bit like a pointer—rather than copying the string variable, a reference is passed to the original string variable:

```
string str_to_show = "there is one x in this string";
printString( str_to_show );
```

Here, rather than copy the variable str_to_show, the printString takes the address of the variable and the str parameter can be used just like the original string.

But there is a possible downside to passing by reference—remember that a reference takes the address of the original variable, so your function can modify the variable. While you probably won't do this by accident when you first write your function, when you go back and maintain it—adding new functionality—you might forget that the variable passed in is not supposed to change and, gasp, modify it. Someone calling the function will be shocked to discover that their data has been changed!

C++ provides a mechanism to prevent accidental modification of reference parameters. The function can specify that the reference is constant. C++ has a special keyword to designate that a reference is constant, const. A const reference cannot be modified, but it can be read.

```
void print_string (const string& str)
{
    cout << str; // legal, doesn't modify str
    str = "abc"; // not legal!
}
```

Whenever you add a reference parameter to a function, consider whether the function should modify the reference or not. If you do not want to modify the parameter, mark it as const to ensure that the function does not—and cannot—modify the parameter. Using const makes it totally clear that the parameter will not be modified.

Const isn't limited to references. You can also do the same thing with memory pointed to by a pointer. In this case, you could write something like:

```
void print_ptr (const int* p_val)
{
    if ( p_val == NULL ) // ok, memory p_val points to not modified
    {
        return;
    }
    cout << *p_val; // ok, memory access is OK
    *p_val = 20; // NOT ok, memory p_val points to is modified
    p_val = NULL; // OK, not modifying memory, just the pointer itself
}
```

Notice that your compiler is awfully clever and can tell if your code is assigning a value to the memory pointed to or not. It looks beyond just whether the pointer is being dereferenced to see what is being done with the reference. It is perfectly legitimate to modify the pointer itself because the pointer's value is copied; changing p_val has no effect on the variable passed into the function.

You can also use const more broadly, to document and enforce that any given variable will never change. If you ever do try to modify it, the compiler will tell you that you're doing something that you did not intend to do. When you declare a const variable, you must assign to it immediately (since you can never change it again).

```
const int x = 4; // ok to assign when the variable is created
x = 4; // not OK, x can't be modified
```

It is good programming style to use const whenever possible. Making a variable const makes it much easier to read the rest of the code because you know that no-one will modify it, so once you see an assignment to that variable, you can be sure it won't change later. You don't have to keep track of whether it takes on some other value. You are free to focus on what happens to the non-const variables, and whether they are modified. It also ensures that you don't later modify the variable by
