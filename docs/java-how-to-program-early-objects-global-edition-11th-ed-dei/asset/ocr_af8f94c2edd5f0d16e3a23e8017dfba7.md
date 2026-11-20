```
Enter first integer: 45
Enter second integer: 72
Sum is 117
```

Fig. 2.7 | Addition program that inputs two numbers then, displays their sum. (Part 2 of 2.)

# 2.5.1 import Declarations

A great strength of Java is its rich set of predefined classes that you can reuse rather than “reinventing the wheel.” These classes are grouped into packages—named groups of related classes—and are collectively referred to as the Java class library, or the Java Application Programming Interface (Java API). Line 3

```
import java.util.Scanner; // program uses class Scanner
```

is an import declaration that helps the compiler locate a class that’s used in this program. It indicates that the program uses the predefined Scanner class (discussed shortly) from the package named java.util. The compiler then ensures that you use the class correctly.

> **Common Programming Error 2.5**
> All import declarations must appear before the first class declaration in the file. Placing an import declaration inside or after a class declaration is a syntax error.

> **Common Programming Error 2.6**
> Forgetting to include an import declaration for a class that must be imported results in a compilation error containing a message such as “cannot Find symbol.” When this occurs, check that you provided the proper import declarations and that the names in them are correct, including proper capitalization.

# 2.5.2 Declaring and Creating a Scanner to Obtain User Input from the Keyboard

A variable is a location in the computer’s memory where a value can be stored for use later in a program. All Java variables must be declared with a name and a type before they can be used. A variable name enables the program to access the variable’s value in memory. A variable name can be any valid identifier—again, a series of characters consisting of letters, digits, underscores (_) and dollar signs ($) that does not begin with a digit and does not contain spaces. A variable’s type specifies what kind of information is stored at that location in memory. Like other statements, declaration statements end with a semicolon (;).

Line 9 of main

```
Scanner input = new Scanner(System.in);
```

is a variable declaration statement that specifies the name (input) and type (Scanner) of a variable that’s used in this program. A Scanner (package java.util) enables a program to read data (e.g., numbers and strings) for use in a program. The data can come from many sources, such as the user at the keyboard or a file on disk. Before using a Scanner, you must create it and specify the source of the data.

The = in line 9 indicates that Scanner variable input should be initialized (i.e., prepared for use in the program) in its declaration with the result of the expression to the right