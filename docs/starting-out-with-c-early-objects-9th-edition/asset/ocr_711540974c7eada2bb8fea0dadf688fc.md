# Selected Member Functions of the unique_ptr class

The unique_ptr class has a number of instance member functions that are often useful. They are shown in Table 10-2.

# Table 10-2 unique_ptr Member Functions

| Member Function | Description |
| :--- | :--- |
| reset() | Destroys the object managed by this smart pointer, if any. The smart pointer becomes empty. |
| reset(T* ptr) | Destroys the object currently managed by this smart pointer, if any. The smart point assumes control of the object pointed to by the raw pointer ptr. |
| get() | Returns the raw pointer to the object managed by this smart pointer. This is useful if such a pointer needs to be passed to a function that does not know how to handle smart pointers. |

Program 10-19 illustrates the use of unique pointers. A class Thing is associated with a global variable that is used to assign a sort of serial number to each Thing object as it is created, and each object of the class is assigned a unique number at the time of creation. The Thing class has a constructor and a destructor that are used to trace the creation and destruction of class instances.

The Thing class includes a to_string() function that returns a string that contains the instance's "serial number." This method calls a library function, also called to_string(), which is defined in the standard namespace std, to convert the integer instanceNumber to its string form. The scope resolution operator std:: is used to resolve the ambiguity.

Notice that there are no calls to delete in this program. By examining the code and its output, you can see how smart pointers work to delete memory that is no longer needed.

# Program 10-19

```
// This program illustrates the use of unique_ptr to manage memory
#include <iostream>
#include <memory>
#include <string>
using namespace std;

int serialNo = 1;
class Thing
{
    int instanceNumber;
public:
    Thing()
    {
        instanceNumber = serialNo++;
        cout << "Thing " << instanceNumber << " created.\n";
    }
    ~Thing()
    {
        cout << "Thing " << instanceNumber << " destroyed.\n";
    }
```

(program continues)