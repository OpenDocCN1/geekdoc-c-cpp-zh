
```cpp
Astring::Astring ()             // full declaration of default constructor
{ if (aPtr = new char [1])
    *aPtr = '\0';
}

Astring::Astring( char* strg)   // full declaration of overload constructor
{ if (aPtr = new char [strlen(strg) + 1])
    strcpy ( aPtr, strg );
}

Astring::Astring ( Astring& A)  // full declaration of "deep" copy constructor
{ if (aPtr = new char [strlen(A.aPtr) + 1])
    strcpy ( aPtr, A.aPtr );
}

Astring::~Astring ()            // full declaration of destructor
{ if (aPtr != NULL)
    delete[] aPtr; }

Astring& Astring::operator= (Astring& A) // full declaration of operator=
{ if ( !(&A == this ) )
    { char* temp;
      if ( temp = new char [ strlen ( A.aPtr) + 1 ] )
        { strcpy ( temp, A.aPtr );
          delete [] aPtr;
          aPtr = temp;
        }
    }
    return *this;
}

Astring& Astring::operator+= (Astring& A) // full declaration of operator+=
{ char* temp;
  if ( temp = new char [ strlen (aPtr) + strlen (A.aPtr) + 1 ] )
    { strcpy ( temp, aPtr );
      strcat (temp, A.aPtr );
      delete [] aPtr;
      aPtr = temp;
    }
    return *this;
}

Astring& Astring::operator+ (Astring& A) // full declaration of operator+
{ Astring* temp;
  if (temp = new Astring())
    if ( temp->aPtr = new char [ strlen (aPtr) + strlen (A.aPtr) + 1 ] )
        { strcpy ( temp->aPtr,  aPtr );
          strcat (temp->aPtr, A.aPtr );
        }
    }
return *temp;
}

bool Astring::operator== ( Astring& A ) // full declaration of operator==
{ return ( strcmp ( A.aPtr, this->aPtr ) ? false : true ); }
bool Astring::updateString ( char* X ) // full declaration of "put" method
{ bool status = false;
char* temp;
if ( temp = new char [strlen (X) + 1] )
{ strcpy ( temp, X);
delete[] aPtr;
aPtr = temp;
status = true;
}
return status;
}
char* Astring::getPointerToString ( ) // full declaration of "get" method
{ return aPtr; }
int main ( ) {
char* insuffMem = "Insufficient Heap memory for allocation";
Astring A;
// instantiation using default constructor
if ( A.getPointerToString() == NULL) // test default string allocated
{ cout << insuffMem << endl;
exit (1);
}
cout << "String of object A contains" << endl << ":"
<< A.getPointerToString() << endl;
Astring B ("Mary had a little lamb "); // instantiation using overload
if ( B.getPointerToString() == NULL) // test Heap allocated for new string
{ cout << insuffMem << endl;
exit (2);
}
cout << "String of object B contains" << endl << ":"
<< B.getPointerToString() << endl;
char* x = "and its fleece was white as snow.";
Astring C ( x ); // instantiation using overloaded constructor
if ( C.getPointerToString() == NULL) // test Heap allocated for new string
{ cout << insuffMem << endl;
exit (3);
}
cout << "String of object C contains" << endl << ":"
<< C.getPointerToString() << endl;
Astring D (B); // instantiation using copy constructor
if ( D.getPointerToString() == NULL) // Heap allocated for copy of string?
{ cout << insuffMem << endl;
exit (4);
}
cout << "String of object D contains" << endl << ":"
<< D.getPointerToString() << endl;
Astring E = C; // instantiation using copy constructor
if (E.getPointerToString() == NULL) // Heap allocated for copy of string?
{
    cout << insuffMem << endl;
    exit (5);
}
cout << "String of object E contains" << endl << ": "
    << E.getPointerToString() << endl;
// update using "put" method and
// test method return for string replacement

if ( !E.updateString("The Great White Whale") )
{
    cout << insuffMem << endl;
    exit (6);
}

cout << "String of object E now contains" << endl << ": "
    << E.getPointerToString() << endl;
// get and save initial pointer to string associated with object A
char* f = A.getPointerToString(); // declare pointer to char and initialize it
A = B; // use operator= overload to assign the string of object B to object A
if (A.getPointerToString() == f) // test if pointer to new Heap or to old
{
    cout << insuffMem << endl;
    exit (7);
}

cout << "String of object A contains" << endl << ": "
    << A.getPointerToString() << endl;
cout << "String of object B contains" << endl << ": "
    << B.getPointerToString() << endl;
if (A == B) // using operator== overload test if two strings are equal
    cout << "The two strings are equal." << endl;
else
    cout << "The two strings are not equal" << endl;
f = B.getPointerToString(); // save aside pointer to string of object B
B += C; // using operator+= overload method
if (B.getPointerToString() == f) // Heap allocated for concatenated string?
{
    cout << insuffMem << endl;
    exit (8);
}

cout << "String of object B contains" << endl << ": "
    << B.getPointerToString() << endl;
Astring G; // instantiation using default constructor
if (G.getPointerToString() == NULL) // Heap allocated for default string?
{
    cout << insuffMem << endl;
    exit (9);
}

cout << "String of object G contains" << endl << ": "
<< G.getPointerToString() << endl;
f = G.getPointerToString();
G = A + C; // using operator+ and operator= overload methods
if (G.getPointerToString() == f) // test if Heap alloc for new string
{
    cout << insuffMem << endl;
    exit (10);
}
cout << "Concatenation of the two strings of objects A and C is "
     << endl << ": " << A.getPointerToString()
     << C.getPointerToString() << endl;
cout << "String of object G contains" << endl << ": "
     << G.getPointerToString() << endl;
}
return 0;
} // All Astring objects declared within this scope are destructed here
```

Finally, we pay attention to the execution of the destructor of the Astring class. Different from the syntax that invokes or accesses objects to update or retrieve them, the destructor is not activated by any explicit syntax that names the object. When an object is explicitly declared by name within a scope, the object is destructed automatically when the scope is terminated. Thus, in the scope of the main function, at the point of the terminating right curly bracket at the end of that scope, is the place where the destruction of the objects E, D, C, B, and A is accomplished in that order.

On the other hand, if an object is instantiated by using the new operator, it is destructed explicitly by using the delete operator. For example, if an Astring object is instantiated in the Heap and the address value returned by the new operator is provided to the pointer variable temp, the delete operator is used to destruct it, which is shown below.

```cpp
Astring* temp = new Astring;
if (temp != NULL)
{
    ...
    delete temp;
}
```

When the program above executes normally, the following output is produced to the user's monitor.

```
String of object A contains
:
String of object B contains
: Mary had a little lamb
String of object C contains
: and its fleece was white as snow.
String of object D contains
: Mary had a little lamb
String of object E contains
: and its fleece was white as snow.
String of object E now contains
: The Great White Whale
String of object A contains
: Mary had a little lamb
String of object B contains
: Mary had a little lamb
The two strings are equal.
String of object B contains
: Mary had a little lamb and its fleece was white as snow.
String of object G contains
:
Concatenation of the two strings of objects A and C is
: Mary had a little lamb and its fleece was white as snow.
String of object G contains
: Mary had a little lamb and its fleece was white as snow.
```

## 17.6 Using the Standard string Library

The previous sections in this chapter have described in detail the programming that is involved in the C++ programming for classes whose objects involve null-terminated strings. As you may assume, the use of null-terminated strings with objects of classes is heavily utilized in C++ programs. Accordingly, a separate library, the <string> library, has been established within the C++ ANSI Standard. This library contains many methods that have already been codified for objects of type string. The text below describes the usage of some of these methods and shows their usages in test programs.
