
## DYNAMIC STRINGS

Strings in languages that have supported them as first-class objects tend to have a number of attractive features, such as being able to expand to any size, or have sub-strings extracted or replaced. In other languages, such as C, strings were almost an afterthought; there was no really good “string” data type, just fixed arrays of bytes. The “string library” was nothing more than a collection of rather primitive functions without even bounds checking. C++ provides a string type as a first-class data type, and the strings are implemented using templates and operator overloading.

## C-Style Strings

In the C language, strings are represented as an array of characters. The last character of a string is a null character ('\0') so that code operating on the string can determine where it ends. This null character is officially known as NUL, spelled with one L, not two. NULL is not the same as the NULL pointer. Even though C++ provides a better string abstraction, it is important to understand the C technique for strings because they still arise in C++ programming. One of the most common situations is where a C++ program has to call a C-based interface in some third-party library or as part of interfacing to the operating system.

![](img/54b594caaf7430c479dc1b5dd490a4e6_541_0.png)

FIGURE 14-1

By far, the most common mistake that programmers make with C strings is that they forget to allocate space for the '\0' character. For example, the string "hello" appears to be five characters long, but six characters worth of space are needed in memory to store the value, as shown in Figure 14-1.

C++ contains several functions from the C language that operate on strings. As a general rule of thumb, these functions do not handle memory allocation. For example, the strcpy() function takes two strings as parameters. It copies the second string onto the first, whether it fits or not. The following code attempts to build a wrapper around strcpy() that allocates the correct amount of memory and returns the result, instead of taking in an already allocated string. It uses the strlen() function to obtain the length of the string.

![](img/54b594caaf7430c479dc1b5dd490a4e6_541_1.png)

```cpp
char* copyString(const char* inString)
{
    char* result = new char[strlen(inString)]; // BUG: Off by one!
    strcpy(result, inString);
    return result;
}
```

The copyString() function as written is incorrect. The strlen() function returns the length of the string, not the amount of memory needed to hold it. For the string "hello", strlen() will return 5, not 6. The proper way to allocate memory for a string is to add one to the amount of space needed for the actual characters. It seems a little weird at first to have +1 all over the place, but it quickly becomes natural, and you (hopefully) miss it when it isn't there.

![](img/54b594caaf7430c479dc1b5dd490a4e6_542_0.png)

```cpp
char * copyString(const char * inString)
{
    char * result = new char[strlen(inString) + 1];
    strcpy(result, inString);
    return result;
}
```

Code snippet from CStrings/strcpy.cpp

One way to remember that strlen() returns only the number of actual characters in the string is to consider what would happen if you were allocating space for a string made up of several others. For example, if your function took in three strings and returned a string that was the concatenation of all three, how big would it be? To hold exactly enough space, it would be the length of all three strings, added together, plus one for the trailing '\0' character. If strlen() included the '\0' in the length of the string, the allocated memory would be too big. The following code uses the strcpy() and strcat() functions to perform this operation.

![](img/54b594caaf7430c479dc1b5dd490a4e6_542_1.png)

```cpp
char * appendStrings(const char * inStr1, const char * inStr2, const char * inStr3)
{
    char * result = new char[strlen(inStr1) + strlen(inStr2) + strlen(inStr3) + 1];
    strcpy(result, inStr1);
    strcat(result, inStr2);
    strcat(result, inStr3);
    return result;
}
```

Code snippet from CStrings/strcpy.cpp

Note that sizeof() is not the same as strlen(). You should never use sizeof() to try to get the size of a string. For example:

![](img/54b594caaf7430c479dc1b5dd490a4e6_542_2.png)

```cpp
char text1[] = "abcdef";
size_t s1 = sizeof(text1); // is 7
size_t s2 = strlen(text1); // is 6
char * text2 = "abcdef";
size_t s3 = sizeof(text2); // is 4
size_t s4 = strlen(text2); // is 6
```

Code snippet from CStrings/strlen.cpp

s3 will be 4 when compiled in 32-bit mode and will be 8 when compiled in 64-bit mode because it is returning the size of a char* which is a pointer.

A complete list of C functions to operate on strings can be found in the <cstring> header file.

When you use the C-style string functions with Microsoft Visual Studio, the compiler is likely to give security-related warnings about these functions being deprecated. You can eliminate these warnings by using the new C standard library functions, such as strcpy_s() or strcat_s(), which are part of the new "secure C library" standard (ISO/IEC TR 24731). However, the best solution is to switch to the C++ string class, which is discussed later in this chapter.

### String Literals

You've probably seen strings written in a C++ program with quotes around them. For example, the following code outputs the string hello by including the string itself, not a variable that contains it:

```cpp
cout << "hello" << endl;
```

In the preceding line, "hello" is a string literal because it is written as a value, not a variable. String literals can be assigned to variables, but doing so can be risky. The actual memory associated with a string literal is in a read-only part of memory. This allows the compiler to optimize memory usage by reusing references to equivalent string literals. That is, even if your program uses the string literal "hello" 500 times, the compiler can create just one instance of hello in memory. This is called literal pooling.

The C++ standard officially says that string literals are of type "array of n const char," however, for backward compatibility with older non-const aware code, most compilers do not enforce your program to assign a string literal only to a variable of type const char* or const char []. They let you assign a string to a char* without const, and the program will work fine unless you attempt to change the string. Generally, attempting to change the string will immediately crash your program, as demonstrated in the following code:

```cpp
char* ptr = "hello"; // Assign the string literal to a variable.
ptr[1] = 'a'; // CRASH! Attempts to write to read-only memory
```

A much safer way to code is to use a pointer to const characters when referring to string literals. The following code contains the same bug, but because it assigned the literal to a const character array, the compiler will catch the attempt to write to read-only memory.

```cpp
const char* ptr = "hello"; // Assign the string literal to a variable.
ptr[1] = 'a'; // BUG! Attempts to write to read-only memory
```

You can also use a string literal as an initial value for a character array (char[]). In this case, the compiler creates an array that is big enough to hold the string and copies the string to this array. So, the compiler will not put the literal in read-only memory and will not do any literal pooling.

```cpp
char arr[] = "hello"; // Compiler takes care of creating appropriate sized
arr[1] = 'a'; // character array arr.
// The contents can be modified.
```

## The C++ string Class

As mentioned earlier, C++ provides a much-improved implementation of the concept of a string as part of the Standard Library. In C++, string is a class (actually an instantiation of the basic_string template class) that supports many of the same functionalities as the <cstring> functions but takes care of memory allocation for you if you use it properly. The string class has already been used on a number of occasions earlier in this book. Now it's time to take a deeper look at it.

### What Was Wrong with C-Style Strings?

To understand the necessity of the C++ string class, consider the advantages and disadvantages of C-style strings.

### Advantages:

- They are simple, making use of the underlying basic character type and array structure.
- They are lightweight, taking up only the memory that they need if used properly.
- They are low level, so you can easily manipulate and copy them as raw memory.
- They are well understood by C programmers — why learn something new?

### Disadvantages:

- They require incredible efforts to simulate a first-class string data type.
- They are unforgiving and susceptible to difficult to find memory bugs.
- They don't leverage the object-oriented nature of C++.
- They require knowledge of their underlying representation on the part of the programmer.

The preceding lists were carefully constructed to make you think that perhaps there is a better way. As you'll learn, C++ strings solve all the problems of C strings and render most of the arguments about the advantages of C strings over a first-class data type irrelevant.

### Using the string Class

Even though string is a class, you can almost always treat it as if it were a built-in type. In fact, the more you think of it as a simple type, the better off you are. Programmers generally encounter the least trouble with string when they forget that strings are objects.

Through the magic of operator overloading, C++ strings are much easier to use than C strings. For example, two strings can be concatenated by using the + operator:

```cpp
string A("abc");
string B("def");
string C;
C = A + B; // C will become "abcdef"
```
