

| _CRT_WARN | Warning messages of various kinds. The output when a memory leak is detected is a warning. |
| :--- | :--- |
| _CRT_ERROR | Catastrophic errors that report unrecoverable problems. |
| _CRT_ASSERT | Output from assertions (not output from the assert() function that I discussed earlier). |

The crtdbg.h header defines two macros, _ASSERT and _ASSERTE, that work in much the same way as the assert() function in the standard library. The difference between these two macros is that _ASSERTE reports the assertion expression when a failure occurs, whereas the _ASSERT macro does not.

You specify the report mode by a combination of the following identifiers:

| _CRTDBG_MODE_DEBUG | This is the default mode, which sends output to a debug string that you see in the Debug window when running under control of the debugger. |
| :--- | :--- |
| _CRTDBG_MODE_FILE | Output is to be directed to an output stream. |
| _CRTDBG_MODE_WNDW | Output is presented in a message box. |
| _CRTDBG_REPORT_MODE | If you specify this, the _CrtSetReportMode() function just returns the current report mode. |

To specify more than one destination, you simply call OR the identifiers using the `|` operator. You set the destination for each output type with a separate call of the _CrtSetReportMode() function. To direct the output when a leak is detected to a file stream, you can set the report mode with the following statement:

```cpp
_CrtSetReportMode( _CRT_WARN, _CRTDBG_MODE_FILE );
```

This just sets the destination generically as a file stream. You still need to call the _CrtSetReportFile() function to specify the destination.

The _CrtSetReportFile() function is declared as:

```cpp
_HFILE _CrtSetReportFile(int reportType, _HFILE reportFile);
```

The second argument here can either be a pointer to a file stream (of type _HFILE), which I will not go into further, or it can be one of the following identifiers:

| _CRTDBG_FILE_STDERR | Output is directed to the standard error stream, stderr. |
| :--- | :--- |
| _CRTDBG_FILE_STDOUT | Output is directed to the standard output stream, stdout. |
| _CRTDBG_REPORT_FILE | If you specify this argument, the _CrtSetReportFile() function will just return the current destination. |

To set the leak detection output to the standard output stream, you can write:

```cpp
_CrtSetReportFile(_CRT_WARN, _CRTDBG_FILE_STDOUT);
```

The debugging output can be quite voluminous, so you might want to redirect the output stream to a file. You can redirect a standard stream to a file using the `freopen_s()` function that is defined in the `cstdio` header. It has the following prototype:

```cpp
errno_t freopen_s(FILE** pFile, const char* filepath, const char* mode, FILE* stream);
```

pFile is a pointer to a file pointer in which the function will store the address of the file. filepath is the path to the file to which the stream is to be redirected. mode is the access mode permitted for the file and can be any of the following:

| MODE | EFFECT |
| :--- | :--- |
| "r" | Opens the existing file specified by filepath for reading. If the file does not exist, the function will fail and return a non-zero error code. |
| "w" | Opens the file specified by filepath for writing. If the file does not exist it will be created. |
| "a" | Opens the file specified by filepath for appending data after the EOF marker. If the file does not exist, it will be created. |
| "r+" | Opens the existing file specified by filepath for reading and writing. |
| "w+" | Opens an empty file specified by filepath for reading and writing. If the file exists, any contents will be overwritten. |
| "a+" | Opens the file specified by filepath for reading and appending data, overwriting the existing EOF marker. If the file does not exist, it will be created. |

stream is the stream to be redirected to the file identified by filepath.

Here's how you could redirect stdout to a file with the name debug_out.txt:

```cpp
FILE *pOut = nullptr;
errno_t err = freopen_s(&pOut, "debug_out.txt", "w", stdout);
if (err)
    cout << "error on freopen" << endl;
else
    cout << "successfully reassigned" << endl;
```

Supplying just the file name as the second argument uses the current default file path, so the file will be created in the same folder as the source file.

You now have enough knowledge of the free store debug routines to try out leak detection in your example.

## TRY IT OUT Memory Leak Detection

You can create a new project Ex11_02A that will be an extension of Ex11_02. You can copy the source files to the new project folder and then update them. Even though the example directs the standard output stream to a file, it's a good idea to reduce the volume of output, so reduce the size of the names array to five elements. Here's the new version of main() for Ex11_02A to use the free store debug facilities in general and leak detection in particular:

```cpp
int main(int argc, char* argv[])
{
    FILE *pout = nullptr;
    errno_t err = freopen_s(&pout, "debug_out.txt", "w", stdout);
    if (err)
    {
        cout << "error on fopen" << endl;
    }

    // Turn on free store debugging and leak-checking bits
    _CrtSetDbgFlag( _CRTDBG_LEAK_CHECK_DF | _CRTDBG_ALLOC_MEM_DF );

    // Direct warnings to stdout
    _CrtSetReportMode( _CRT_WARN, _CRTDBG_MODE_FILE );
    _CrtSetReportFile( _CRT_WARN, _CRTDBG_FILE_STDOUT );

    Name myName( "Ivor", "Horton" );       // Try a single object

    // Retrieve and store the name in a local char array
    char theName[12];
    cout << "\nThe name is " << myName.getName(theName);
    cout << "\nThe name in an array in the free store";
    char* pName = new char[myName.getNameLength()+1];
    cout << "\nThe name is " << myName.getName(pName);

    const int arraysize = 5;
    Name names[arraysize];                  // Try an array

    // Initialize names
    init( names, arraysize );

    // Try out comparisons
    char* phrase = nullptr;                 // Stores a comparison phrase
    char* iName = nullptr;                  // Stores a complete name
    char* jName = nullptr;                  // Stores a complete name

    for(int i = 0; i < arraysize ; i++)
    {
        iName = new char[names[i].getNameLength()+1]; // Array to hold first name
        for(int j = i+1 ; j<arraysize ; j++)
        {
            if(names[i] < names[j])
            {
                phrase = " less than ";
            }
            else if(names[i] > names[j])
            {
                phrase = " greater than ";
            }
            else if(names[i] == names[j]) // Superfluous - but it calls operator==()
            {
                phrase = " equal to ";
                jName = new char[names[j].getNameLength()+1]; // Array to hold second name
                cout << endl << names[i].getName(iName) << " is " << phrase
                     << names[j].getName(jName);
            }
        }
        cout << endl;
    }
    return 0;
}
```

code snippet Ex11_02A.cpp

To enable the heap debugging functions, you must add the following directives, in the order shown:

```cpp
#include <stdio.h>
#include <crtdbg.h>
```

You must also add an #include directive for cstdio because you use the freopen_s() function to redirect the standard output stream to a file.

To reduce output further, you could switch off the trace output by commenting out the control symbols in the DebugStuff.h header:

```cpp
// DebugStuff.h - Debugging control
#pragma once

#ifdef _DEBUG

//#define CONSTRUCTOR_TRACE    // Output constructor call trace
//#define FUNCTION_TRACE       // Trace function calls

#endif
```

code snippet DebugStuff.h

You can recompile the example and run it again.

### How It Works

It works just as expected. You get a report that your program does indeed have memory leaks, and you get a list of the objects in the free store at the end of the program. The output generated by the free store debug facility starts with:

```
Detected memory leaks!
Dumping objects ->
(160) normal block at 0x00039C8B, 16 bytes long.
 Data: <          > CD CD CD CD CD CD CD CD CD CD CD CD CD CD CD CD
(159) normal block at 0x00039C78, 16 bytes long.
 Data: <Emily Steinbeck > 45 60 69 6c 79 20 53 74 65 69 6e 62 65 63 6b 00
(158) normal block at 0x00039C38, 13 bytes long.
...
```

