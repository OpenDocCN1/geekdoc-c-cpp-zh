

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

最后，我们关注 Astring 类析构函数的执行。不同于调用或访问对象以更新或检索它们的语法，析构函数不会由任何明确命名对象的语法激活。当对象在作用域内以名称显式声明时，该对象会在作用域终止时自动析构。因此，在 main 函数的作用域中，在该作用域末尾的终止右花括号处，是完成对象 E、D、C、B 和 A 按该顺序析构的地方。

另一方面，如果对象是通过 new 运算符实例化的，则通过使用 delete 运算符显式析构它。例如，如果一个 Astring 对象在堆上实例化，并且 new 运算符返回的地址值提供给指针变量 temp，则使用 delete 运算符来析构它，如下所示。

```cpp
Astring* temp = new Astring;
if (temp != NULL)
{
    ...
    delete temp;
}
```

当上述程序正常执行时，会在用户的显示器上产生以下输出。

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

## 17.6 使用标准 string 库

本章前面的部分已详细描述了 C++ 编程中涉及对象包含以空字符结尾的字符串的类的编程。如你所料，在 C++ 程序中，使用以空字符结尾的字符串与类的对象一起被大量使用。因此，一个独立的库，即 <string> 库，已在 C++ ANSI 标准中建立。该库包含许多已经为 string 类型对象编码的方法。下文描述了其中一些方法的用法，并展示了它们在测试程序中的用法。

