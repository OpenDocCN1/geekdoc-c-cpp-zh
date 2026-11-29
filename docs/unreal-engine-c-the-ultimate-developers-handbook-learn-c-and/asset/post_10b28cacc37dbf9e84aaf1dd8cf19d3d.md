
## Chapter 4 – C++ Programming Basics

In order to program games in Unreal Engine using C++, you must first learn the C++ programming language. While the C++ language is deep and rich with features, libraries and toolkits, the basics of the language are relatively simple. You must get the basics down before you can hope to understand the world of Unreal Engine C++, because the engine takes advantage of the features that make C++ known for its reliability and performance. A tradition for learning your first programming language involves creating your first program in which you learn how to do the most basic thing possible: print text to the screen. It has been the tradition that the first message a new programmer print to the screen is “Hello World!” We will follow this tradition.

In this chapter we will cover the following topics:

- Creating Your First Visual Studio Project
- Using Variables and Data Types
- Coding with Functions
- Using Macros and Symbols
- Working with Classes
- Inheritance
- Pointers
- Structs and Enums
- Flow Control
- Using Casting When Working With Objects
- Working with Templates
- Header Files

## Technical Requirements

For this chapter, you will need a computer capable of running Microsoft Visual Studio (or Xcode, if you're using a Mac). At the time of writing this book, the hardware requirements for Visual Studio 2019 are:

- 1.8 GHz or faster processor. Quad-core or better recommended.
- 2 GB of RAM; 8 GB of RAM recommended.
- Hard disk space: Minimum of 800MB up to 210 GB of available space, depending on features installed; typical installations require 20-50 GB of free space.
- Hard disk speed: to improve performance, install Windows and Visual Studio on a solid state drive (SSD).
- Video card that supports a minimum display resolution of 720p (1280 by 720); Visual Studio will work best at a resolution of WXGA (1366 by 768) or higher.

You will need to download Microsoft Visual Studio (or Xcode, if you're using a Mac) to write, compile, run, and test your code.

## Creating Your First Visual Studio Project

We will start by creating a project in Visual Studio. Make sure you have downloaded Visual Studio (or if you are using a Mac, Xcode). Open Visual Studio. You will be able to create a new project by going to File -> New -> Project. Call this project HelloWorld. To the right-hand side of the screen, you will see the Solution Explorer:

![](img/a1b5599f48baeb859393ce93e4e978a5_110_0.png)

### Figure 4.1: The Solution Explorer

Here, you will see the source files as you add them to the project. A source file is a file in which you will write code for your program. We will add our first source file in this project.

- 1. Right-click on HelloWorld in the Solution Explorer.
- 2. Select Add -> New Item.
- 3. Select C++ File (.cpp) and name the file HelloWorldSource.cpp.
- 4. Click Add.

The HelloWorldSource.cpp file will open and there will be a blue tab at the top left of the screen. You will also see your new source file in the Solution Explorer in the subfolder Source Files.

![](img/a1b5599f48baeb859393ce93e4e978a5_110_1.png)

### Figure 4.2: HelloWorldSource.cpp Added to Source Files

Notice that HelloWorldSource.cpp is empty. We're going to fix that by filling it with our first program!

### Writing Your First Program

Your first program will be simple–it will print “Hello World!” to the screen. In order to do this, we will need to make use of some code that already exists. C++ comes with some code libraries built into the language. The aggregate of these built-in libraries is collectively called the C++ Standard Library. We will make use of some features of the C++ Standard Library to print text to the screen. In HelloWorldSource.cpp, add the following code.

```
#include <iostream>
using namespace std;

int main()
{
     cout << "Hello World!\n";
     system("pause");
}
```

There are several things going on with this code. We will visit each item, one at a time.

The first line #include <iostream> is known as a preprocessor directive. The preprocessor is a program that scans over the code before compilation. When it encounters preprocessor directives, it performs certain actions depending on the type of directive. The #include directive tells the preprocessor to include another file called a header into this file. Header files contain code that is meant to be contained in other files. The header file we are including is called iostream. The iostream file is part of the C++ Standard Library and includes code that allows users to input and output streams of data. Since we wish to print text to the screen, we need to make use of iostream in order to output a stream of data in the form of text to the screen.

The next line using namespace std; makes use of the using keyword. This particular use of the using keyword allows us to use something called a namespace. A namespace can be thought of as a domain where certain names, or identifiers, are defined in code. In our case, we are interested in the identifier cout. The cout identifier exists in the iostream header file, inside the std namespace. Here, std is an abbreviation for “standard,” as in Standard Library. Because cout exists within the std namespace, it will not be recognized by the compiler unless we specify that we are using that namespace.

After the second line, we have a line of white space. White space is ignored by the compiler and we can have as much of it in our code as we like.

Next, we have the main function. All C++ programs must have a main function. Without one, there would not be a designated starting point for when the program is run. When the program is run, lines of code are executed, one by one, starting with the first line inside of the main function’s function body, designated by the opening and closing curly braces {}. Once the end of the main function is reached, the program terminates. We will learn more about functions shortly, but for now, our description of them will be brief. All functions must return a value. The main function is no exception. Since all values in C++ have a data type, we must designate the type for the return value of each function we create. We have no intention of using the value returned by the main function, since the program will terminate when the end of the function is reached, and its return value is returned. Thus the arbitrary type int (the integer variable type) is designated to be main's return type.

All that's left to explain in the above code snippet are the two lines inside the body of the main function. The first of these,

```
cout << "Hello World!\n";
```

does the actual work of printing text to the screen. The cout identifier takes a string of characters and feeds them to an output data stream by making use of the << operator. In our case, the string of characters is "Hello World!\n". These characters will be printed to the screen once the program is run, except for \n. This strange addition to the end of the string is called an escape sequence. When sending a string of characters to the output stream, escape sequences are recognized and trigger certain modifications to the string. The \n escape sequence is known as the newline character. Even though it looks like two characters, \n is considered a single character. It results in the text after it being printed on the next line, similarly to hitting the RETURN key on the keyboard when writing text in a word processor.

The last line inside the main function body is system("pause");. This command results in the program actually stopping at this line. Without it, the main function would reach its end after the cout << "Hello World!\n"; line. Once the end of the main function is reached, the program terminates. This would not give us much time to see the fruits of our labor! Pausing the program allows us to see the text we printed to the screen. If you are using a Mac, system("pause") will not work. Instead, you can use cin.get().

The last detail you probably noticed in this program is the usage of the semicolon. In the C++ language, the semicolon behaves like a
