
This implementation file demonstrates several important points.

- 1. The file begins with the preprocessor directive

```
#include "TimeOfDay.h"
```

Both the implementation file and the client code must #include the specification file. FIGURE 12.6 illustrates this shared access to the specification file, which guarantees that all declarations related to an abstraction are consistent. That is, both client.cpp and TimeOfDay.cpp must reference the same declaration of the TimeOfDay class located in TimeOfDay.h.

- 2. In the heading of each function definition, the name of the member function is prefixed by the class name (TimeOfDay) and the C++ scope resolution operator (::). As described earlier, several different classes might potentially have member functions with the same name—say, Write. In addition, there may be a global Write function that is not a member of any class. The scope resolution operator eliminates any uncertainty about which particular function is being defined.

- 3. Although clients of a class must use the dot operator to refer to class members (for example, startTime.Write()), members of a class refer to one another directly without using dot notation. Looking at the body of the Increment function, you can see that the statements refer directly to the member variables hours, minutes, and seconds without using the dot operator.

An exception to this rule occurs when a member function manipulates two or more class objects. Consider the Equal function. Suppose that the client code has two class objects, startTime and endTime, and uses the statement

```
if (startTime.Equal(endTime))
```

```
...
```

At execution time, the startTime object is the object to which the Equal function is applied. In the body of the Equal function, the relational expression

```
hours == otherTime.hours
```

refers to members of two different objects. The unadorned identifier hours refers to the hours member of the object (instance) for which the function is invoked (that is,

![](img/2f70687b46b1c97cd2f65c31b526af4b_666_0.png)

startTime). The expression otherTime.hours refers to the hours member of the object that is passed to the parameter, otherTime, as a function argument: endTime.

- 4. Increment, Write, Equal, and LessThan are observer functions; they do not modify the private data. Because we have declared them to be const member functions, the compiler prevents these functions from assigning new values to the private data. The use of const is both an aid to the user of the class (a visual signal that this function does not modify any private data) and an aid to the class implementor (a way of preventing accidental modification of the data). Note that the word const must appear in both the function prototype (in the class declaration) and the heading of the function definition.

## Compiling and Linking a Multifile Program

Now that we have created a specification file and an implementation file for our TimeOfDay class, how do we (or any other programmer) make use of these files in our programs? Let's begin our exploration of this issue by looking at the notion of separate compilation of source code files.

In earlier chapters, we have referred to the concept of a multifile program—a program divided up into several files containing source code. In C++, each of these files may be compiled separately and at different times. In this process, the compiler translates each source code file into an object code file. FIGURE 12.7 shows a multifile program consisting of the source code files myprog.cpp, file2.cpp, and file3.cpp. We can compile each of these files independently, yielding the object code files myprog.obj, file2.obj, and file3.obj. Although each .obj file contains machine language code, it is not yet in executable form. The system's linker program brings the object code together to form an executable program file. (In Figure 12.7, we use the file name suffixes .cpp, .obj, and .exe. Your C++ system may use different file name conventions.)

Files such as file2.cpp and file3.cpp typically contain function definitions for functions that are called by the code in myprog.cpp. An important benefit of separate compilation is that modifying the code in just one file requires recompiling only that file. The new .obj file is then relinked with the other existing .obj files. Of course, if a modification to one file affects the code in another file—for example, if it changes a function's interface by altering the data types of the function parameters—then the affected files must also be modified and recompiled.

![](img/2f70687b46b1c97cd2f65c31b526af4b_667_0.png)

Returning to our TimeOfDay class, let's assume we have created the TimeOfDay.h and TimeOfDay.cpp files. Now we can compile TimeOfDay.cpp into object code. You are probably using a C++ system that provides an integrated environment—a program that bundles the editor, the compiler, and the linker into one package. Integrated environments put you back into the editor when a compile-time or link-time error occurs, pinpointing the location of the error. Some integrated environments also manage project files. Project files contain information about all the constituent files of a multifile program. With project files, the system automatically recompiles or relinks any files that have become outdated because of changes to other files of the program.

If you are using a command line system, you will write one-line commands to the operating system telling it to compile or link certain files. Whichever environment you use—integrated environment or the command line—the overall effect is the same: The source code files are compiled into object code files, which are linked into an executable program, which is then executed.

Before leaving the topic of multifile programs, we must stress an important point. In the example in Figure 12.7, the files TimeOfDay.h and TimeOfDay.obj must be available to users of the TimeOfDay class. The user needs to examine TimeOfDay.h to see what TimeOfDay objects do and how to use them. The user must also be able to link his or her program with TimeOfDay.obj to produce an executable program. However, the user does not need to see TimeOfDay.cpp. To use the terminology introduced earlier, the implementation of TimeOfDay should be treated as a black box.

The main purpose of abstraction is to simplify the programmer's job by reducing complexity. Users of an abstraction should not have to look at its implementation to learn how to use it, nor should they have to write programs that depend on implementation details. In the latter case, any changes in the implementation could “break” the user’s programs. In Chapter 8, the Software Engineering Tip box entitled “Conceptual Versus Physical Hiding of a Function Implementation” discussed the hazards of writing code that relies on implementation details.

- 12.3.1 What is information hiding? (p. 634)
- 12.3.2 Write the declaration of a class object, called today, of class Date. (p. 631)
- 12.3.3 How would you call member function GetDay (which takes no parameters) of an object called today of class Date? (p. 641)
- 12.3.4 Where does the :: scope resolution operator appear in a member function definition within an implementation file? (p. 640)
- 12.3.5 What type of file is created as part of the compilation of a multifile program before an executable is produced? (p. 642)
- 12.3.6 How does the use of a specification file help to provide encapsulation and information hiding for a class? (pp. 636–637)
- 12.3.7 Which file, specification or implementation, omits member function bodies? (pp. 636–637)

## 12.4 What Is an Object?

We started this chapter by talking about abstraction and abstract data types. We then examined the class construct, which is the C++ mechanism for implementing an ADT. We have discussed how information hiding can be accomplished through the design of the public
