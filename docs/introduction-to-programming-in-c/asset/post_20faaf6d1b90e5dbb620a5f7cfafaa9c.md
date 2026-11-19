
{ strcpy ( temp, X ); // copy string to newly allocated heap

delete[] aPtr; // dismiss old Heap memory – was char array
aPtr = temp; // associate pointer to new Heap memory with
// object
status = true;
}

return status;
}

Finally, the purpose of the getPointerToString method is simply to return a pointer to a null-terminated character string that is associated with an object of the Astring class, as shown in the full method definition below. The invoking method may then access the assigned Heap memory directly after testing for a return value that is a non-NULL pointer-to-char.

```cpp
char* getPointerToString ()
{
return aPtr;
}
```

## 17.3 A Destructor for Objects of a class Using null-terminated strings

A class like the Astring class requires a type of method called a destructor. The purpose of a destructor is to clean up during the deletion of an object of the class. A destructor will be executed either at the end of a scope (for objects which are declared in a scope of a program) or upon execution of the delete operator (when an object that was declared dynamically to reside in the Heap at run time is dismissed). The main purpose of a destructor is to dismiss an object on one of two occasions: (1) When the object goes out of scope because it is a named object in a compiled run unit, or (2) When the object is being deleted from dynamically allocated Heap memory, i.e., when a dynamically allocated element of a linked list is deleted from the list. In these two cases, the procedure commonly seen in the code of a full method definition of a destructor is to deallocate Heap memory for a string, returning it to the system's memory manager.

The purpose of the destructor for the Astring class is to deallocate the Heap memory that a method of that class has claimed for an object of the class. The pointer to this Heap memory is expected to reside in the data member aPtr of the object that is being destructed. The full function definition of this destructor is shown below. We observe that the usage of the delete operator below has a pair of square brackets suffixed to it. This is because the preceding new operator, which allocated the space, used a pair of square brackets to enclose the expression that specified the amount of Heap memory to be allocated. Also, as discussed previously in Chapter 6, the value of the pointer to the previously allocated Heap memory remains in the pointer data member after the deletion of its Heap memory has been completed. When the object has been destructed, the value in this pointer data member is “stale,” and this pointer value is called a “stale” pointer, i.e., it provides a reference to memory that is no longer allocated to the running program. In addition, you will see that the destructor method also tests the pointer-to-char data member against NULL to make sure that the destructor does not attempt to use a NULL pointer value for the deletion, which would cause a program failure.

```cpp
Astring::~Astring ()
{
   if (aPtr != NULL)
   {
      delete [] aPtr;
      aPtr = NULL;
   }
}
```

The destructor is not the only method which can leave a pointer data member in the stale state. For example, this could happen in a method similar to the updateString method if after deleting a string in Heap memory, there were no new string to provide in its stead. In such a case, a stale pointer value should be replaced prior to returning to the calling or invoking program. At a minimum, the method or function should use the new operator to provide one byte of Heap memory and load it with a null-terminator character, i.e., '\0'.

The following class definition is a copy of the class definition of the Astring class above, and it now includes a prototype definition of the destructor method for the Astring class. We see that the method name of the destructor is the same as that of the class, except that it is prefixed with the tilde/squiggle (~) punctuation mark.

```cpp
class Astring {
private:
    char* aPtr;
public:
    Astring ();
    Astring (char*);
    Astring (Astring&);
    ~Astring (); // destructor prototype declaration
    void updateString (char*);
    char* getPointerToString ();
};
```

The pieces of program code that appear in the illustrations above can be assembled into a program that contains a class definition of the Astring class, as well as a series of statements in a main function that use the methods of the Astring class. Astring objects are instantiated using the default, overload, and copy constructors of the class. The method getPointerToString, which returns a pointer-to-char is used in two ways. First, it is called to determine if a string was allocated for an object. If its return value is NULL, no Heap space was allocated for a string for the object. Second, if there was a string allocated, the return value can be used in a cout statement to point to a string that the << operator will display. Finally, the updateString method is called to substitute a new string for a string which is already referenced by the pointer-to-char data member of the Astring object E. Also, as stated above, the updateString method returns a Boolean value, which may be tested to determine whether or not the update of the string was successful.

The source code for this example program is shown below.

```cpp
#include <iostream>
#include <cstring>
using namespace std;
#include <cstring>

class Astring {
private:
    char* aPtr;     // pointer data member declared
public:
    Astring ( );    // default constructor prototype
    Astring (char*); // overload constructor prototype
    Astring (Astring&); // copy constructor prototype
    ~Astring ( );   // destructor prototype declaration
    bool updateString (char*);
    // prototype - retrieve current value of pointer to Heap memory
    char* getPointerToString ( );
};
Astring::Astring ( )    // full declaration of default constructor
{   if (aPtr = new char [1])
        *aPtr = '\0';
}
Astring::Astring ( char* strg ) // full declaration of overload
    // constructor
{   if ( aPtr = new char [strlen(strg) + 1])
        strcpy ( aPtr, strg );
}
```

```cpp
Astring::Astring ( Astring& A ) //full declaration of "deep" copy
// constructor
{ if ( aPtr = new char [strlen(A.aPtr) + 1])
strcpy ( aPtr, A.aPtr );
}
```

```cpp
Astring::~Astring ( ) // full declaration of destructor
{ if (aPtr != NULL)
delete[] aPtr;
}
```

```cpp
bool Astring::updateString (char* X) // full declaration of "put"
// method
{ bool status = false;
char* temp;
if ( temp = new char [strlen ( X ) + 1] )
{ strcpy ( temp, X);
delete[] aPtr;
aPtr = temp;
status = true;
}
return status;
}
```

```cpp
char* Astring::getPointerToString ( ) // full declaration of "get"
// method
{ return aPtr; }
```

```cpp
int main ( ) {
char* insuffMem = "Insufficient Heap memory for allocation";
Astring A; // instantiation using default constructor
if (A.getPointerToString() == NULL) // test if default string
// allocated
{ cout << insuffMem << endl;
exit (1);
}
cout << "String of object A contains " << endl << ": "
<< A.getPointerToString() << endl; // Pointer now points to a
// minimal string
Astring B ("Mary had a little lamb "); // instantiation using
// overload constructor
if (B.getPointerToString() == NULL) // test if Heap allocated for
// new string
{ cout << insuffMem << endl;
exit (2);
}
cout << "String of object B contains " << endl << ": "
<< B.getPointerToString() << endl;
```

```cpp
char* x = "and its fleece was white as snow.";
Astring C (x); // instantiation using overload constructor
if (C.getPointerToString() == NULL) // test if Heap allocated for
    // new string
{
    cout << insuffMem << endl;
    exit (3);
}
cout << "String of object C contains" << endl << ": "
     << C.getPointerToString() << endl;
Astring D (B); // instantiation using copy constructor
if (D.getPointerToString() == NULL) // test if Heap allocated for
    // copy of string
{
    cout << insuffMem << endl;
    exit (4);
}
cout << "String of object D contains" << endl << ": "
     << D.getPointerToString() << endl;
Astring E = C; // instantiation using copy constructor
if (E.getPointerToString() == NULL) // test if Heap allocated for
    // copy of string
{
    cout << insuffMem << endl;
    exit (5);
}
cout << "String of object E contains" << endl << ": "
     << E.getPointerToString() << endl;
// update object using "put" method and then test the return
// value of the method for successful string replacement
if ( !E.updateString("The Great Whale") )
{
    cout << insuffMem << endl;
    exit (6);
}
cout << "String of object E now contains" << endl << ": "
     << E.getPointerToString() << endl;

return 0;
} // All Astring objects declared within this scope are destructed here
```

The results of executing this program are shown below. Note that the second line of the output is empty except for the initial colon because a minimal string consisting solely of a '\0' or a null character is displayed on that line. The subsequent lines show the results of
