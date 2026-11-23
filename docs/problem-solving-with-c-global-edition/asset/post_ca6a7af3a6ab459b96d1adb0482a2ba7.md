
open. (It is possible to open a file for both input and output, but this is done in a slightly different way and we will not be discussing this alternative.)

## Introduction to Classes and Objects

The streams in_stream and out_stream discussed in the last section and the predefined streams cin and cout are objects. An object is a variable that has functions as well as data associated with it. For example, the streams in_stream and out_stream both have a function named open associated with them. Two sample calls of these functions, along with the declarations of the objects in_stream and out_stream, are given below:

```
ifstream in_stream;
ofstream out_stream;
in_stream.open("infile.dat");
out_stream.open("outfile.dat");
```

There is a reason for this peculiar notation. The function named open that is associated with the object in_stream is a different function from the function named open that is associated with the object out_stream. One function opens a file for input, and the other opens a file for output. Of course, these two functions are similar. They both “open files.” When we give two functions the same name, it is because the two functions have some intuitive similarity. However, these two functions named open are different functions, even if they may be only slightly different. When the compiler sees a call to a function named open, it must decide which of these two functions named open you mean. The compiler determines this by looking at the name of the object that precedes the dot. In this case, either in_stream or out_stream. A function that is associated with an object is called a member function. So, for example, open is a member function of the object in_stream, and another function named open is a member of the object out_stream.

As we have just seen, different objects can have different member functions. These functions may have the same names, as was true of the functions named open, or they may have completely different names. The type of an object determines which member functions the object has. If two objects are of the same type, they may have different values, but they will have the same member functions. For example, suppose you declare the following stream objects:

```
ifstream in_stream, in_stream2;
ofstream out_stream, out_stream2;
```

The functions in_stream.open and in_stream2.open are the same function. Similarly, out_stream.open and out_stream2.open are the same function (but they are different from the functions in_stream.open and in_stream2.open).

A type whose variables are objects—such as ifstream and ofstream—is called a class. Since the member functions for an object are completely determined by its class (that is, by its type), these functions are called member functions of the class (as well as being called members of the object). For example, the class ifstream has a member function called open, and the class ofstream has a different member function called open. The class ofstream also has a member function named precision, but the class ifstream has no member function named precision. You have already been using the member function precision with the stream cout, but we will discuss it in more detail later.

When you call a member function in a program, you always specify an object, usually by writing the object name and a dot before the function name, as in the following example:

```
in_stream.open("infile.dat");
```

One reason for naming the object is that the function can have some effect on the object. In the preceding example, the call to the function open connects the file infile.dat to the stream in_stream, so it needs to know the name of this stream.

In a function call, such as

```
in_stream.open("infile.dat");
```

the dot is called the dot operator and the object named before the dot is referred to as the calling object. In some ways the calling object is like an additional argument to the function—the function can change the calling object as if it were an argument—but the calling object plays an even larger role in the function call. The calling object determines the meaning of the function name. The compiler uses the type of the calling object to determine the meaning of the function name. For example, in the earlier call to open, the type of the object in_stream determines the meaning of the function name open.

## Calling a Member Function

### SYNTAX

```
Calling_Object.Member_Function_Name(Argument_List);
```

### EXAMPLES

```
in_stream.open("infile.dat");
out_stream.open("outfile.dat");
out_stream.precision(2);
```

The meaning of the Member_Function_Name is determined by the class of (that is, the type of) the Calling_Object.

## Classes and Objects

An object is a variable that has functions associated with it. These functions are called member functions. A class is a type whose variables are objects. The object's class (that is, the type of the object) determines which member functions the object has.

![](img/c90b04008604404dac5baf37159858ca_345_0.png)

The function name close is analogous to open. The classes ifstream and ofstream each have a member function named close. They both “close files,” but they close them in different ways because the files were opened and were manipulated in different ways. We will be discussing more member functions for the classes ifstream and ofstream later in this chapter.

## **PROGRAMMING TIP** Check Whether a File Was Opened Successfully

A call to open can be unsuccessful for a number of reasons. For example, if you open an input file and there is no file with the external name that you specify, then the call to open will fail. When this happens, you might not receive an error message and your program might simply proceed to do something unexpected. Thus, you should always follow a call to open with a test to see whether the call to open was successful and end the program (or take some other appropriate action) if the call to open was unsuccessful.

The member function fail

You can use the member function named fail to test whether a stream operation has failed. There is a fail member function for each of the classes ifstream and ofstream. The fail function takes no arguments and returns a bool value. A call to the function fail for a stream named in_stream would be as follows:

```
in_stream.fail()
```

This is a Boolean expression that can be used to control a while loop or an if-else statement.

You should place a call to fail immediately after each call to open; if the call to open fails, the function fail will return true (that is, the Boolean expression will be satisfied). For example, if the following call to open fails, then the program will output an error message and end; if the call succeeds, the fail function returns false, so the program will continue.

```
in_stream.open("stuff.dat");
if (in_stream.fail())
{
    cout << "Input file opening failed.\n";
    exit(1); // Ends the program
}
```

fail is a member function, so it is called using the stream name and a dot. Of course, the call to in_stream.fail refers only to a call to open of the form in_stream.open, and not to any call to the function open made with any other stream as the calling object.

The exit statement shown earlier has nothing to do with classes and has nothing directly to do with streams, but it is often used in this context. The exit statement causes your program to end immediately. The exit function returns its argument to the operating system. To use the exit statement, your program must contain the following include directive:

```
#include <cstdlib>
```

When using exit, your program must also contain the following, normally either at the start of the file or at the start of the function body that uses exit:

```
using namespace std;
```

The function exit is a predefined function that takes a single integer argument. By convention, 1 is used as the argument if the call to exit was due to an error, and 0 is used otherwise. For our purposes, it makes no difference what integer you use, but it pays to follow this convention since it is important in more advanced programming.

## **The exit Statement**

The exit statement is written

```
exit(Integer_Value);
```

When the exit statement is executed, the program ends immediately. Any Integer_Value may be used, but by convention, 1 is used for a call to exit that is caused by an error, and 0 is used in other cases. The exit statement is a call to the function exit, which is in the library with header file named cstdlib. Therefore, any program that uses the exit statement must contain the following directives:

```
#include <cstdlib>
using namespace std;
```

(These directives need not be given one immediately after the other. They are placed in the same locations as similar directives we have seen.)
