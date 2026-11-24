# 3.5.1 Declaring C++ Functions in a DLL

One challenge to writing your own native DLLs is that you can use two languages: C and C++. Each language has its issues, but to simplify things we are going to assume that we are using C++. The compiler uses the file extension to determine what language you are using: an extension of .c means C language, and an extension of .cpp means C++. When porting older, C-language source code, change the filename extension and rebuild to make your code conform to the declarations we describe here.

We should also mention that our focus here is on declaring public, exported DLL functions. By default, functions in a DLL are private. UNIX programmers may notice that this differs from how functions are handled in UNIX shared libraries, where all functions are public. In all versions of Windows, a function in a DLL is private unless it is exported. Only exported functions are visible to the outside world, which in the present context means the managed code of .NET Compact Framework applications and .NET Compact Framework DLLs.

The best way to understand the details of function declarations is to study an example. The following function, ShowInt32ByVal, was taken from the ShowParam example. It shows all of the elements needed to declare an exported C++ function in a DLL.

```
extern "C" __declspec(dllexport)
void WINAPI ShowInt32ByVal(LONG val)
{
    WCHAR wch[18];
    wsprintf(wch, L"ShowInt32ByVal = %d", val);
    MessageBox((HWND, wch, plibName, 0);
}
```

The extern "C" portion of the first line tells the C++ compiler to turn off name mangling (sometimes known as name decorating), which enables the overloading of function names in your C++ programs. While name mangling is helpful when writing C++ code called by other C++ code, it gets in the way of writing C++ code that can be called from managed code. The ShowInt32ByVal function, for example, is renamed to ?ShowInt32ByVal@@YAXH@Z by the extern declaration (underscoring why this is called name mangling).

The __declspec(dllexport) portion of the first line tells the C++ compiler to export the function. This is needed because by default all functions are private and hidden. Exporting a function makes it visible—and therefore callable—from outside the DLL.