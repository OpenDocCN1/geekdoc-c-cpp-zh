# Windows DLLs and Function Pointers

One common use case for using function pointers is to obtain a pointer to a function in a dynamic link library. The following example obtains a pointer to a function in a Microsoft Windows Dynamic Link Library (DLL). A DLL is basically a library consisting of code and data that can be used by any program. An example of a specific Windows DLL is the User32 DLL, which provides, among a lot of other functionality, a function to show a message box on the screen. Details of Windows DLLs are outside the scope of this book on platform-independent C++, but it is so important to Windows programmers that it is worth discussing briefly, and it is a good example of function pointers in general.

One function in User32.dll to show a message box is called `MessageBoxA()`. Suppose you would like to load this library only if you need to show a message box. Loading the library at run time can be done with the Windows `LoadLibraryA()` function (requires `<Windows.h>`):

```
```cpp
HMODULE lib ( ::LoadLibraryA("User32.dll") );
```
```

The result of this call is a _library handle_ and will be `NULL` if there is an error. Before you can load the function from the library, you need to know the prototype for the function. The prototype for `MessageBoxA()` is as follows:

```
```cpp
int MessageBoxA(HWND, LPCSTR, LPCSTR, UINT);
```
```

The first parameter is the window that owns the message box (can be NULL), the second is the string to show as the message, the third is the title of the window, and the fourth is the configuration flags for the message box, such as which buttons and which icon to show.

You can now define a type alias `MessageBoxFunction` for a pointer to a function with the required prototype:

```
```cpp
using MessageBoxFunction = int (*)(HWND, LPCSTR, LPCSTR, UINT);
```
```

Having successfully loaded the library and defined a type alias for the function pointer, you can get a pointer to the function in the library as follows:

```
```cpp
MessageBoxFunction messageBox {
    (MessageBoxFunction)::GetProcAddress(lib, "MessageBoxA") };
```
```

If this fails, `messageBox` will be `nullptr`. If it succeeds, you can call the loaded function as follows. `MB_OK` is a flag to show only a single OK button in the message box.

```
```cpp
messageBox (NULL, "Hello World!", "ProC++", MB_OK);
```
```

# POINTERS TO MEMBER FUNCTIONS (AND DATA MEMBERS)

As the previous section explains, you can create and use pointers to stand-alone functions. You also know that you can work with pointers to stand-alone variables. Now, consider pointers to class data members and member functions. It’s perfectly legitimate in C++ to take the addresses of class data members and member functions in order to obtain pointers to them. However, you can’t access a non-static data member or call a non-static member function without an object. The whole point of class data members and member functions is that they exist on a per-object basis. Thus, when you want to call member functions or access data members via a pointer, you must dereference the pointer