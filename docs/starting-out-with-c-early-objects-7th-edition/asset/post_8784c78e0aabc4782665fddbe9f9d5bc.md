
following section.

### Using cin.ignore

To solve this problem, the cin.ignore function can be used. This function tells the cin object to skip characters in the keyboard buffer. Here is its general form:

```
cin.ignore(n, 'c');
```

The arguments shown in the parentheses are optional. If they are used, n is an integer and c is a character. They tell cin to skip n number of characters, or until the character c is encountered. For example, the following statement causes cin to skip the next 20 characters or until a newline is encountered, whichever comes first:

```
cin.ignore(20, '\n');
```

If no arguments are used, cin will only skip the very next character. Here's an example:

```
cin.ignore();
```

The statements that mix cin >> and cin.get can be repaired by inserting a cin.ignore statement after the cin >> statement:

```
cout << "Enter a number: ";
cin >> number;    // Skip the newline
cin.ignore();
cout << "Enter a character: ";
cin >> ch;
cout << "Thank you!" << endl;
```

### Useful String Functions and Operators

The C++ string class provides a number of functions, called member functions, for working with strings. One that is particularly useful is the length function, which tells you how many characters there are in a string. Here is an example of how to use it.

```
string state = "New York";
int size = state.length();
```

The size variable now holds the value 10. Notice that a blank space is a character and is counted just like any other character. On the other hand, notice that the '\0' null character you learned about in Chapter 2 that marks the end of a string constant, is not counted.

The string class also has special operators for working with strings. One of them is the + operator.

You have already encountered the + operator to add two numeric quantities. Because strings cannot be added, when this operator is used with string operands it concatenates them, or joins them together. Assume we have the following definitions and initializations in a program.

```
string greeting1 = "Hello ";
string greeting2;
string name = "People";
```

The following statements illustrate how string concatenation works.

```
greeting1 = greeting1 + name; // greeting1 now holds
"Hello World"
greeting2 = greeting1 + name; // greeting2 now holds
"Hello People"
```

Notice that the string stored in greeting1 has a blank as its last character. If the blank were not there, greeting2 would have been assigned the string "HelloWorld".

The last statement could also have been written using the += combined assignment operator.

```
greeting1 += name;
```

## 3.10 Using C-Strings

CONCEPT: C-strings provide another way to store and work with strings.

In C, and in C++ prior to the introduction of the string class, strings were stored as a set of individual characters. A group of contiguous 1-byte memory cells was set up to hold them, with each cell holding just one character of the string. A group of memory cells like this is called an array. You will learn more about arrays in Chapter 7, but for now you just need to know how to set up and use them to hold words with the characters that make up a string.

Because this was the way to create a string variable in C, a string defined in this manner is called a C-string. Here is a statement that defines word to be an array of characters that will hold a C-string and initializes it to “Hello”:

```
char word[6] = "Hello";
```

Notice that the way we define word is similar to the way we define any other variable. The data type is specified first and then the variable name is given. The only difference is the [10] that follows the name of the variable. This is called a size declarator. It tells how many memory cells to set up to hold the characters in the C-string.

As with string constants, the null character is automatically appended to the end of a C-string to mark its end. Figure 3-4 shows what the contents of the word variable would look like in memory.

### Figure 3-4

![](img/c9f24889fd2f47832bbfd58a740f2229_242_0.png)

Because one space must be reserved for the null terminator, `word` can only hold a string of up to nine characters.

Like string objects, C-strings can have their contents input using `cin`, and they can have their contents displayed using `cout`. This is illustrated in Program 3-22. Because `name` is defined in line 8 to have 12 memory cells, it can store a name of up to 11 characters. No special header file is needed to use C-strings.

### Program 3-25

```
// This program uses cin to read a word into a C-string.
#include <iostream>
using namespace std;

int main()
{
   char name[12];

   cout << "Enter your first name: ";
   cin >> name;
   cout << "Your name is " << name << endl;
   return 0;
}
```

Program Output with Example Input Shown in Bold
Enter your first name: Jason [Enter]
Hello, Jason

Except for inputting and displaying them with `cin` and `cout`, almost everything else about using string objects and C-strings is different. This is because the `string` class includes functions and operators that save the programmer having to worry about many of the details of working with strings. When using C-strings, however, it is the responsibility of the programmer to handle these things.

Because C-strings are harder to work with than string objects, you might be wondering why you are learning about them. There are two reasons. First, you are apt to encounter older programs that use them, so you need to understand them. Second, even though strings can now be declared as string objects in most cases, there are still times when only C-strings will work. You will be introduced to some of these cases later in the book.

### Assigning a Value to a C-String

The first way in which using a C-string differs from using a string object is that, except for initializing it at the time of its definition, it cannot be assigned a value using the assignment operator. In Program 3-25 we could not, for example, replace the cin statement with the following line of code.

```
name = "Jonathan"; // Wrong
```

Instead, to assign a value to a C-string, we must use a function called strcpy (pronounced string copy) to copy the contents of one string into another. In the following line of code strcpy is the name of the variable receiving the value, and value is either a string constant or the name of another C-string variable.

```
strcpy(name, value);
```

Program 3-26 shows how the strcpy function works.

### Program 3-26

```
/* This program uses the strcpy function to copy one C-string to another.
#include <iostream>
#include <cstring> // Required for strcpy
using namespace std;

int main()
{
   char name1[SIZE];
   char name2[SIZE];

   cout << "Enter a name (up to 11 characters): ";
   cin.getline(name1, SIZE);
   strcpy(name2, name1);
   cout << "name1 now holds the string \"" << name1 << "\"\n";
   cout << "name2 now also holds the string \"" << name2 << "\"\n";
   return 0;
}
*/
```

**Program Output**
name1 now holds the string Sebastian
name2 now also holds the string Sebastian

### Keeping Track of How Much a C-String Can Hold

Another crucial way in which using a C-string differs from using a string object involves the memory allocated for it. With a string object, you do not have to worry about there being too little memory to hold a string you wish to place in it. If the storage space allocated to the string object is too small, the string class functions will make it larger, if necessary. That is not true of C strings. This is not the case. The number of memory cells set aside to hold a C-string remains whatever size you originally set it to in the definition statement. It is the job of the programmer to ensure that the number of characters placed in it does not exceed the amount of space allocated for it. If you attempt to store a value into a C-string and the user types in more characters than it can hold, cin can store all the
