
The netwrlib.h interface is fairly simple and straightforward. However, it is not object-oriented, and a C++ programmer who uses such a library is bound to feel icky, to use a technical term. This library isn't organized into a cohesive class and it isn't even const-correct. Of course, a talented C programmer could have written a better interface, but as the user of a library, you have to accept what you are given. Writing a wrapper is your opportunity to customize the interface.

Before we build an object-oriented wrapper for this library, take a look at how it might be used as is to gain an understanding of actual usage. In the following program, the netwrlib library is used to retrieve the web page at www.wrox.com/index.html:

```
#include <iostream>
#include "netwrlib.h"
using namespace std;
int main()
{
    HostRecord* myHostRecord = lookupHostByName("www.wrox.com");
    Connection* myConnection = connectToHost(myHostRecord);
    char* result = retrieveWebPage(myConnection, "/index.html");
    cout << "The result is " << result << endl;
    return 0;
}
```

A possible way to make the library more object-oriented is to provide a single abstraction that recognizes the links between looking up a host, connecting to the host, and retrieving a web page. A good object-oriented wrapper could hide the unnecessary complexity of the HostRecord and Connection types.

This example follows the design principles described in Chapters 3 and 4: The new class should capture the common use case for the library. The previous example shows the most frequently used pattern — first a host is looked up, then a connection is established, then a page is retrieved. It is also likely that subsequent pages will be retrieved from the same host so a good design will accommodate that mode of use as well.

Following is the public portion of the definition for the WebHost class. This class makes the common case easy for the client programmer:

```
// WebHost.h
class WebHost
{
public:
    // Constructs a WebHost object for the given host
    WebHost(const string& inHost);
    // Obtains the given page from this host
    string getPage(const string& inPage);
};
```

Consider the way a client programmer would use this class:

```
#include <iostream>
#include "WebHost.h"
int main()
{
    WebHost myHost("www.wrox.com");
    string result = myHost.getPage("/index.html");
    cout << "The result is " << result << endl;
    return 0;
}
```

The WebHost class effectively encapsulates the behavior of a host and provides useful functionality without unnecessary calls and data structures. The class even provides a useful new piece of functionality — once a WebHost is created, it can be used to obtain multiple web pages, saving code and possibly making the program run faster.

The implementation of the WebHost class makes extensive use of the netwrlib library without exposing any of its workings to the user. To enable this abstraction, the class needs a data member:

```
// WebHost.h
#include "netwrlib.h"
class WebHost
{
    // Omitted for brevity
protected:
    Connection* mConnection;
};
```

The corresponding source file puts a new face on the functionality contained in the netwrlib library. First, the constructor builds a HostRecord for the specified host. Because the WebHost class deals with C++ strings instead of C-style strings, it uses the c_str() method on inHost to obtain a const char*, then performs a const cast to make up for netwrlib's const-incorrectness. The resulting HostRecord is used to create a Connection, which is stored in the mConnection data member for later use:

```
WebHost::WebHost(const string& inHost)
{
    const char* host = inHost.c_str();
    HostRecord* theHost = lookupHostByName(const_cast<char*>(host));
    mConnection = connectToHost(theHost);
}
```

Subsequent calls to getPage() pass the stored connection to the netwrlib's retrieveWebPage() function and return the value as a C++ string:

```
string WebHost::getPage(const string& inPage)
{
    const char* page = inPage.c_str();
    string result = retrieveWebPage(mConnection, const_cast<char*>(page));
    return result;
}
```

> Networking-savvy readers may note that keeping a connection open to a host indefinitely is considered bad practice and doesn't adhere to the HTTP specification. We've chosen elegance over etiquette in this example.

As you can see, the WebHost class provides an object-oriented wrapper around the C library. By providing an abstraction, you can change the underlying implementation without affecting client code, and you can provide additional features. These features can include connection reference counting, parsing of pages, or automatically closing connections after a specific time to adhere to the HTTP specification and automatically reopening the connection on the next getPage() call.

## Linking with C Code

In the previous example, we assumed that you had the raw C code to work with. The example took advantage of the fact that most C code will successfully compile with a C++ compiler. If you have only compiled C code, perhaps in the form of a library, you can still use it in your C++ program, but you need to take a few extra steps.

In order to implement function overloading, the complex C++ namespace is "flattened." For example, if you have a C++ program, it is legitimate to write:

```
void MyFunc(double) ;
void MyFunc(int) ;
void MyFunc(int , int) ;
```

However, this would mean that the linker would see several different names, all called MyFunc, and would not know which one you want to call. Therefore, all C++ compilers perform an operation which is referred to as name mangling and is the logical equivalent of generating names as follows:

```
MyFunc_double
MyFunc_int
MyFunc_int_int
```

To avoid conflicts with other names you might have defined, the generated names usually have some characters which are legal to the linker but not legal in C++ source code. For example, Microsoft VC++ generates names as follows:

```
?MyFunc@@@YAXX@Z
?MyFunc@@@YAXH@Z
?MyFunc@@@YAXHH@Z
```

This encoding is complex and often vendor-specific. The C++ standard does not specify how function overloading should be implemented on a given platform, so there is no standard for name mangling algorithms.

In C, function overloading is not supported (the compiler will complain about duplicate definitions). So, names generated by the C compiler are quite simple; for example _MyFunc.

Now, if you compile a simple program with the C++ compiler, even if it has only one instance of the MyFunc name, it will still generate a request to link to a mangled name. But, when you link with the C library, it cannot find the desired mangled name, and the linker will complain. Therefore, it is necessary to tell the C++ compiler to not mangle that name. This is done by using extern "language" qualification in both the header file (to instruct the client code to create a name compatible with the specified language) and, if your library source is in C++, at the definition site (to instruct the library code to generate a name compatible with the specified language).

The syntax of extern "language" is as follows:

```
extern "language" declaration1();
extern "language" declaration2();
```

Or:

```
extern "language" {
    declaration1();
    declaration2();
}
```

The C++ standard says that any language specification can be used, so in principle the following could be supported by a compiler:

```
extern "C" MyFunc(int i);
extern "FORTRAN" MatrixInvert(Matrix* M);
extern "Pascal" SomeLegacySubroutine(int n);
extern "Ada" AimMissileDefense(double angle);
```

In practice, many compilers only support "C". Each compiler vendor will inform you which language designators they support.

For example, in the following code, the function prototype for docFunction() is specified as an external C function:

```
extern "C" {
    void docFunction(int i);
}
int main()
{
    docFunction(8); // Call the C function.
    return 0;
}
```

The actual definition for docFunction() is provided in a compiled binary file attached in the link phase. The extern keyword informs the compiler that the linked-in code was compiled in C.

A more common pattern for using extern is at the header level. For example, if you are using a graphics library written in C, it probably came with a .h file for you to use. You can write another header file that wraps the original one in an extern block to specify that the entire header defines functions written in C. The wrapper .h file is often named with .hpp to distinguish it from the C version of the header:

```
// graphicslib.hpp
extern "C" {
    #include "graphicslib.h"
}
```
