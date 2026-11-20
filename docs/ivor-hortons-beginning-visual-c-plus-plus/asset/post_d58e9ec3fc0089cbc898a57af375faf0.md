
and ends with:

```
...
(137) normal block at 0x000335F0, 8 bytes long.
 Data: <Dickens> 44 69 63 6B 65 6E 73 00
(136) normal block at 0x000335B8, 8 bytes long.
 Data: <Charles> 43 68 61 72 6C 65 73 00
(115) normal block at 0x000334C8, 12 bytes long.
 Data: <Invariants> 49 6E 76 61 72 69 61 6E 74 73 72 6E
(133) normal block at 0x0029FEC8, 7 bytes long.
 Data: <Horton> 48 68 74 72 6F 6E E0 00
(132) normal block at 0x000314B8, 5 bytes long.
 Data: <Ivtor > 49 76 74 6F 72 20
Object dump complete.
```

The objects reported as being left in the free store are presented with the most recently allocated first, and the earliest last. It is obvious from the output that the Name class is allocating memory for its data members, and never releasing it. The last three objects dumped correspond to the pName array allocated in main(), and the data members of the object myName. The blocks for the complete names are allocated in main(), and they too are left lying about. The problem our class has is that we forgot the fundamental rules relating to classes that allocate memory dynamically; they should always define a destructor, a copy constructor, and the assignment operator. The class should be declared as:

```
class Name
{
public:
    Name(); // Default constructor
    Name(const char* pFirst, const char* pSecond); // Constructor
    Name(const Name& rName); // Copy constructor

    ~Name(); // Destructor

    char* getName(char* pName) const; // Get the complete name
    size_t getNameLength() const; // Get the complete name length

    // Comparison operators for names
    bool operator<(const Name& name) const;
    bool operator==(const Name& name) const;
    bool operator>(const Name& name) const;

    Name& operator=(const Name& rName); // Assignment operator

private:
    char* pFirstname;
    char* pSurname;
};
```

You can define the copy constructor as:

```
Name::Name(const Name& rName)
{
    pFirstname = new char[strlen(rName.pFirstname)+1];// Allocate space for 1st name
    strcpy(pFirstname, rName.pFirstname);       // and copy it.
    pSurname = new char[strlen(rName.pSurname)+1]; // Same for the surname...
    strcpy(pSurname, rName.pSurname);
}
```

The destructor just needs to release the memory for the two data members:

```
Name::~Name()
{
    delete[] pFirstname;
    delete[] pSurname;
}
```

In the assignment operator, you must make the usual provision for the left and right sides being identical:

```
Name& Name::operator=(const Name& rName)
{
    if (this == &rName)       // If lhs equals rhs
        return *this;         // just return the object

    delete[] pFirstname;
    pFirstname = new char[strlen(rName.pFirstname)+1]; // Allocate space for 1st name
    strcpy(pFirstname, rName.pFirstname);              // and copy it.
    delete[] pSurname;
    pSurname = new char[strlen(rName.pSurname)+1];     // Same for the surname...
    strcpy(pSurname, rName.pSurname);
    return *this;
}
```

You also should make the default constructor work properly. If the default constructor doesn't allocate memory in the free store, you have the possibility that the destructor will erroneously attempt to delete memory that was not allocated in the free store. You need to modify it to:

```
Name::Name()
{
#ifdef CONSTRUCTOR_TRACE
    // Trace constructor calls
    cout << "\nDefault Name constructor called.";
#endif

    // Allocate array of 1 for empty strings
    pFirstname = new char[1];
    pSurname = new char[1];

    pFirstname[0] = pSurname[0] = '\0';      // Store null character
}
```

If you add statements to main() to delete the memory that is allocated dynamically there, the program should run without any messages relating to memory leaks. In main() you need to add the following statement to the end of the inner loop that is controlled by j:

```
delete[] jName;
```

You also need to add the following statement to the end of the outer loop that is controlled by i:

```
delete[] iName;
```

Finally, you still have to release the memory for pName after the loops in main():

```
delete[] pName;
```

## DEBUGGING C++/CLI PROGRAMS

Life is simpler with C++/CLI programming. None of the complications of corrupted pointers or memory leaks arise in programs written for the CLR, so this reduces the debugging problem substantially, compared to native C++, at a stroke. You set breakpoints and tracepoints in a CLR program exactly the same way that you do for a native C++ code. You have a specific option that applies to C++/CLI code for preventing the debugger from stepping through library code. If you select the Tools ➤ Options menu item a dialog is displayed, and if you select the Debugging/General set of options the dialog looks as shown in Figure 11-17.

![](img/285328c3dc38864544b261ce1963585c_834_0.png)

FIGURE 11-17

Checking the option highlighted in Figure 11-17 ensures that the debugger only steps through your source statements and executes the library code normally.

## Using the Debug and Trace Classes

The Debug and Trace classes in the System::Diagnostics namespace are for tracing execution of a program for debugging purposes. The capabilities provided by the Debug and Trace classes are identical; the difference between them is that Trace functions are compiled into release builds, whereas Debug functions are not. Thus you can use Debug class functions when you are just debugging your code, and Trace class functions when you want to obtain Trace information in release versions of your code for performance monitoring or diagnostic and maintenance purposes. You also have control over whether the compile includes trace code in your program.

Because the functions and other members in the Debug and Trace classes are identical, I’ll just describe the capability in terms of the Debug class.

## Generating Output

You can produce output using the Debug::WriteLine() and Debug::Write() functions that write messages to an output destination; the difference between these two functions is that the WriteLine() function writes a newline character after the output whereas the Write() function does not. They both come in four overloaded versions; I’ll use the Write() function as the example, but WriteLine() versions have the same parameter lists:

| FUNCTION | DESCRIPTION |
|---|---|
| Debug::Write( String^ message) | Writes message to the output destination. |
| Debug::Write( String^ message, String^ category) | Writes category followed by message to the output destination. A category name is used to organize the output. |
| Debug::Write( Object^ value) | Writes the string returned by value->ToString() to the output destination. |
| Debug::Write( Object^ value, String^ category) | Writes category followed by the string returned by value->ToString() to the output destination. |

The WriteIf() and WriteLineIf() are conditional versions of the Write() and WriteLine() functions in the Debug class:

| FUNCTION | DESCRIPTION |
|---|---|
| Debug::WriteIf( bool condition, String^ message) | Writes message to the output destination if condition is true; otherwise, no output is produced. |
| Debug::WriteIf( bool condition, String^ message, String^ category) | Writes category followed by message to the output destination if condition is true; otherwise, no output is produced. |
| Debug::WriteIf( bool condition, Object^ value) | Writes the string returned by value->ToString() to the output destination if condition is true; otherwise, no output is produced. |
| Debug::WriteLineIf( bool condition, Object^ value, String^ category) | Writes category followed by the string returned by value->ToString() to the output destination if condition is true; otherwise, no output is produced. |

As you see, the WriteIf() and WriteLineIf() functions have an extra parameter of type bool at the beginning of the parameter list for the corresponding Write() or WriteLine() function, and the argument for this determines whether or not output occurs.

You can also write output using the Debug::Print() function that comes in two overloaded versions:

| FUNCTION | DESCRIPTION |
|---|---|
| Print( String^ message) | This writes message to the output destination followed by a newline character. |
| Print( String^ format, ...array<Object^>^ args) | This works in the same way as formatted output with the Console::WriteLine() function. The format string determines how the arguments that follow it are presented in the output. |

## Setting the Output Destination

By default the output messages are sent to the Output window in the IDE, but you can change this by using a listener. A listener is an object that directs debug and trace output to one or more destinations. Here's how you can create a listener and direct debug output to the standard output stream:

```
TextWriterTraceListener^ listener = gcnew TextWriterTraceListener( Console::Out);
Debug::Listeners->Add(listener);
```

The first statement creates a TextWriterTraceListener object that directs the output to the standard output stream, which is returned by the static property Out in the Console class. (The In and Error properties in the Console class return the standard input stream and standard error stream respectively.) The Listeners property in the Debug class returns a collection of listeners for debug output, so the statement adds the listener object to the collection.
