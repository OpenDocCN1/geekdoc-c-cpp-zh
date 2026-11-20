
This section discusses how to hide the implementation details of an object. For illustration purposes, we will use the `class clockType`.

To implement `clockType` in a program, the user must declare objects of type `clockType` and know which operations are allowed and what the operations do. So, the user must have access to the specification details. Because the user is not concerned with the implementation details, we must put those details in a separate file called an **implementation file**. Also, because the specification details can be too long, we must free the user from having to include them directly in the program. However, the user must be able to look at the specification details so that he or she can correctly call the functions, and so forth. We must, therefore, put the specification details in a separate file. The file that contains the specification details is called the **header file** (or **interface file**).

The implementation file contains the definitions of the functions to implement the operations of an object. This file contains, among other things (such as the preprocessor directives), the C++ statements. Because a C++ program can have only one function, `main`, the implementation file does not contain the function `main`. Only the user program contains the function `main`. Because the implementation file does not contain the function `main`, we cannot produce the executable code from this file. In fact, we produce what is called the object code from the implementation file. The user then links the object code produced by the implementation file with the object code of the program that uses the class to create the final executable code.

Finally, the header file has an extension h, whereas the implementation file has an extension cpp. Suppose that the specification details of the class `clockType` are in a file called `clockType`. The complete name of this file should then be `clockType.h`. If the implementation details of the class `clockType` are in a file—say, `clockTypeImp`—the name of this file must be `clockTypeImp.cpp`.

The file `clockTypeImp.cpp` contains only the definitions of the functions, not the definition of the class. Thus, to resolve the problem of an undeclared identifier (such as the function names and variable names), we include the header file `clockType.h` in the file `clockTypeImp.cpp` with the help of the `include` statement. The following `include` statement is required by any program that uses the class `clockType`, as well as by the implementation file that defines the operations for the class `clockType`:

```
#include "clockType.h"
```

Note that the header file `clockType.h` is enclosed in double quotation marks, not angular brackets. The header file `clockType.h` is called the user-defined header file. Typically, all user-defined header files are enclosed in double quotation marks, whereas the system-provided header files (such as `iostream`) are enclosed between angular brackets. Also, note that the preceding `include` statement assumes that the header file `clockType.h` is in the same directory as the .cpp file (user program).

The implementation contains the definitions of the functions, and these definitions are hidden from the user because the user is typically provided `only` the object code.

However, the user of the class should be aware of what a particular function does and how to use it. Therefore, in the specification file with the function prototypes, we include comments that briefly describe the function and specify any preconditions and/or postconditions.

### Precondition
A statement specifying the condition(s) that must be true before the function is called.

### Postcondition
A statement specifying what is true after the function call is completed.

Following are the specification and implementation files for the class clockType:

```
//clockType.h, the specification file for the class clockType
class clockType
{
public:
    void setTime(int hours, int minutes, int seconds);
    //Function to set the time.
    //The time is set according to the parameters.
    //Postcondition: hr = hours; min = minutes;
    //             sec = seconds;
    //             The function checks whether the
    //             values of hours, minutes, and seconds
    //             are valid. If a value is invalid, the
    //             default value 0 is assigned.

    void getTime(int& hours, int& minutes, int& seconds) const;
    //Function to return the time.
    //Postcondition: hours = hr; minutes = min;
    //             seconds = sec;

    void printTime() const;
    //Function to print the time.
    //Postcondition: The time is printed in the form
    //             hh:mm:ss.

    void incrementSeconds();
    //Function to increment the time by one second.
    //Postcondition: The time is incremented by one second.
    //             If the before-increment time is
    //             23:59:59, the time is reset to 00:00:00.

    void incrementMinutes();
    //Function to increment the time by one minute.
    //Postcondition: The time is incremented by one minute.
    //             If the before-increment time is
    //             23:59:53, the time is reset to 00:00:53.

    void incrementHours();
    //Function to increment the time by one hour.
    //Postcondition: The time is incremented by one hour.
```

```
// If the before-increment time is
// 23:45:53, the time is reset to 00:45:53.
bool equalTime(const clockType& otherClock) const;
//Function to compare the two times.
//Postcondition: Returns true if this time is equal to
//otherClock; otherwise, returns false.
```

```
clockType(int hours, int minutes, int seconds);
//Constructor with parameters.
//The time is set according to the parameters.
//Postcondition: hr = hours; min = minutes;
//sec = seconds;
//The constructor checks whether the
//values of hours, minutes, and seconds
//are valid. If a value is invalid,
//the default value 0 is assigned.
```

```
clockType();
//Default constructor
//The time is set to 00:00:00.
//Postcondition: hr = 0; min = 0; sec = 0;
```

```
private:
int hr; //variable to store the hours
int min; //variable to store the minutes
int sec; //variable to store the seconds
};
```

```
//clockTypeImp.cpp, the implementation file
```

```
#include <iostream>
#include "clockType.h"
using namespace std;
```

```
//Place the definitions of the member functions of the class
//clockType here.
```

Next, we describe the user file containing the program that uses the class clockType.

```
//The user program that uses the class clockType
#include <iostream>
#include "clockType.h"
```

```
using namespace std;
.
.
.
// Place the definitions of the function main and the other
// user-defined functions here
.
.
.
```

> **NOTE** To save space, we have not provided the complete details of the implementation file and the file that contains the user program. However, you can find these files and the specification (header) file at the Web site accompanying this book.

## Executable Code

The previous section discussed how to hide the implementation details of a class. To use an object in a program, during execution, the program must be able to access the implementation details of the object (that is, the algorithms to implement the operations on the object). This section discusses how a client's program obtains access to the implementation details of an object. For illustration purposes, we will use the class clockType.

As explained previously, to use the class clockType, the program must include the header file clockType.h via the include statement. For example, the following program segment includes the header file clockType.h:

```
//Program testClockClass.cpp
#include "clockType.h"
.
.
.
int main()
{
.
.
.
}
```

The program testClockClass.cpp must include only the header file, not the implementation file. To create the executable code to run the program testClockClass.cpp, the following steps are required:

- 1. We separately compile the file clockTypeImp.cpp and create the object code file clockTypeImp.obj. The object code file contains the machine language code, but the code is not in an executable form.
