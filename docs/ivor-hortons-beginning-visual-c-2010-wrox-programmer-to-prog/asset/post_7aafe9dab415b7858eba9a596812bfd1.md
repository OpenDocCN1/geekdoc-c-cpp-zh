
- 2. .cpp files containing the executable code for the program, plus #include commands for all the definitions required by the executable code.

- 3. Another .cpp file containing the function main().

The code in our main() function really doesn't need a lot of explanation — it's almost a direct expression of the definition of the problem in words, because the operators in the class interface perform problem-oriented actions on CBox objects.

The solution to the question of the use of standard boxes is in the declaration statements, which also compute the answers we require as initializing values. You then output these values with some explanatory comments.

The second part of the problem is solved using the three nested for loops iterating over the possible ranges of m_Length, m_Width, and m_Height so that you evaluate all possible combinations. You could output them all as well, but because this would involve 200 combinations, of which you might only be interested in a few, you have an if statement which identifies the options that you're actually interested in. The if expression is only true if there's no space wasted in the carton and the current trial candy box has no wasted space and contains at least 30 candies.

## How It Works

Here's the output from this program:

```
There are 42 candies per candy box
For the standard boxes there are 144 candy boxes per carton
with 648 cubic inches wasted.

CUSTOM CANDY BOX ANALYSIS (No Waste)

Trial Box L = 5 W = 4.5 H = 2
Trial Box contains 30 candies and a carton contains 216 candy boxes.

Trial Box L = 5 W = 4.5 H = 2
Trial Box contains 30 candies and a carton contains 216 candy boxes.

Trial Box L = 6 W = 4.5 H = 2
Trial Box contains 36 candies and a carton contains 180 candy boxes.

Trial Box L = 6 W = 5 H = 2
Trial Box contains 40 candies and a carton contains 162 candy boxes.

Trial Box L = 7.5 W = 3 H = 2
Trial Box contains 30 candies and a carton contains 216 candy boxes.
```

You have a duplicate solution due to the fact that, in the nested loop, you evaluate boxes that have a length of 5 and a width of 4.5, as well as boxes that have a length of 4.5 and a width of 5. Because the CBox class constructor ensures that the length is not less than the width, these two are identical. You could include some additional logic to avoid presenting duplicates, but it hardly seems worth the effort. You could treat it as a small exercise if you like.

## ORGANIZING YOUR PROGRAM CODE

In example Ex8_11, you distributed the code among several files for the first time. Not only is this common practice with C++ applications generally, but with Windows programming, it is essential. The sheer volume of code involved in even the simplest program necessitates dividing it into workable chunks.

As I discussed in the previous section, there are basically two kinds of source code files in a C++ program, .h files and .cpp files. This is illustrated in Figure 8-14.

![](img/cd2ccde59e96c04ece6f9813fb59cffa_549_0.png)

FIGURE 8-14

First, there's the executable code that corresponds to the definitions of the functions that make up the program. Second, there are definitions of various kinds that are necessary for the executable code to compile correctly. These are global constants and variables; data types that include classes, structures, and unions; and function prototypes. The executable source code is stored in files with the extension .cpp, and the definitions are stored in files with the extension .h.

From time to time, you might want to use code from existing files in a new project. In this case, you only have to add the .cpp files to the project, which you can do by using the Project ➤ Add Existing Item... menu option, or by right-clicking either Source Files or Header Files in the Solution Explorer tab and selecting Add cpp Existing Item... from the context menu to add the file to your project. You don't need to add .h files to your project, although you can if you want them to be shown in the Solution Explorer pane immediately. The code from .h files will be added at the beginning of the .cpp files that require them as a result of the #include directives that you specify. You need #include directives for header files containing standard library functions and other standard definitions, as well as for your own header files. Visual C++ 2010 automatically keeps track of all these files, and enables you to view them in the Solution Explorer tab. As you saw in the last example, you can also view the class definitions and global constants and variables in the Class View tab.

In a Windows program, there are other kinds of definitions for the specification of such things as menus and toolbar buttons. These are stored in files with extensions like .rc and .ico. Just like .h files, these do not need to be explicitly added to a project, as they are created and tracked automatically by Visual C++ 2010 when you need them.

## Naming Program Files

As I have already said, for classes of any complexity, it's usual to store the class definition in a .h file with a file name based on the class name, and to store the implementation of the function members of the class that are defined outside the class definition in a .cpp file with the same name. On this basis, the definition of our CBox class appeared in a file with the name Box.h. Similarly, the class implementation was stored in the file Box.cpp. We didn't follow this convention in the earlier examples in the chapter because the examples were very short, and it was easier to reference the examples with names derived from the chapter number and the sequence number of the example within the chapter. With programs of any size, though, it becomes essential to structure the code in this way, so it would be a good idea to get into the habit of coding .h and .cpp files to hold your program code from now on.

Segmenting a C++ program into .h and .cpp files is a very convenient approach, as it makes it easy for you to find the definition or implementation of any class, particularly if you're working in a development environment that doesn't have all the tools that Visual C++ provides. As long as you know the class name, you can go directly to the file you want. This isn't a rigid rule, however. It's sometimes useful to group the definitions of a set of closely related classes together in a single file and assemble their implementations similarly. However you choose to structure your files, the Class View still displays all the individual classes, as well as all the members of each class, as you can see in Figure 8-15.

I adjusted the size of the Class View pane so all the elements in the project are visible. Here, you can see the details of the classes and globals for the last example. As I've mentioned, double-clicking any of the entries in the tree will take you directly to the relevant source code.

![](img/cd2ccde59e96c04ece6f9813fb59cffa_550_0.png)

FIGURE 8-15

## NATIVE C++ LIBRARY CLASSES FOR STRINGS

As I mentioned in Chapter 4, the `string` standard header defines the `string` and `wstring` classes that represent character strings. Both are defined in the `string` header as template classes that are instances of the `basic_string<T>` class template. The `string` class is defined as `basic_string<char>`, and `wstring` is defined as `basic_string<wchar_t>`, so the `string` class represents strings of characters of type `char`, and `wstring` represents strings of characters of type `wchar_t`.

These string types are much easier to use than null-terminated strings and bring with them a whole range of powerful functions. Because `string` and `wstring` are both instances of the same template, `basic_string<T>`, they provide the same functionality, so I’ll only discuss the features and use in the context of the string type. The `wstring` type will work just the same, except that the strings contain Unicode character codes and you must use the `L` prefix for string literals in your code.

### Creating String Objects

Creating string objects is very easy but you have a lot of choices as to how you do it. First, you can create and initialize a string object like this:

```cpp
string sentence = "This sentence is false.";
```

The `sentence` object will be initialized with the string literal that appears to the right of the assignment operator. A string object has no terminating null character, so the string length is the number of characters in the string, 23 in this instance. You can discover the length of the string encapsulated by a string object at any time by calling its `length()` member function. For example:

```cpp
cout << "The string is of length " << sentence.length() << endl;
```

Executing the statement produces the output:

The string is of length 23

Incidentally, you can output a string object to `stdout` in the same way as any other variable:

```cpp
cout << sentence << endl;
```

This displays the sentence string on a line by itself. You can also read a character string into a string object like this:

```cpp
cin >> sentence;
```

However, reading from `stdin` in this way ignores leading whitespace until a non-whitespace character is found, and also terminates input when you enter a space following one or more non-whitespace characters. You will often want to read text into a string object that includes spaces and may span several lines. In this case, the `getline()` function template that is defined in the `string` header is much more convenient. For example:

```cpp
getline(cin, sentence, '*');
```
