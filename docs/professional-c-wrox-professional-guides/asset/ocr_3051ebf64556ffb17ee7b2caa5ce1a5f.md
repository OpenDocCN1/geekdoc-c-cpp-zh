This piece of code is doing exactly the same as the one using the typedef, but the using line is easier to read.

By reading through this section, you might think that the new template alias feature is nothing more than an easier-to-read typedef, but there is more. The problem with the old typedefs becomes apparent when you want to use it with templates, but that is covered in Chapter 19 because it requires more details about the template feature first.

# ## Casts

The old-style C casts with () still work in C++. However, C++ also provides four new casts: static_cast, dynamic_cast, const_cast, and reinterpret_cast. You should use the C++ style casts instead of the old C-style casts because they perform more type checking and stand out better syntactically in your code.

This section describes the purposes for each cast and specifies when you would use each of them.

# ### const_cast

The const_cast is the most straightforward. You can use it to cast away const-ness of a variable. It is the only cast of the four that is allowed to cast away const-ness. Theoretically, of course, there should be no need for a const cast. If a variable is const, it should stay const. In practice, however, you sometimes find yourself in a situation where a function is specified to take a const variable, which must then pass to a function that takes a non-const variable. The “correct” solution would be to make cast consistent in the program, but that is not always an option, especially if you are using third-party libraries. Thus, you sometimes need to cast away the const-ness of a variable.

Here is an example:

![](bbox=[0.055, 0.572, 0.095, 0.618])

```
```cpp
extern void ThirdPartyLibraryMethod(char* str);
void f(const char* str)
{
    ThirdPartyLibraryMethod(const_cast<char*>(str));
}
```
```

Code snippet from Casts\ConstCast.cpp

# ### static_cast

You can use the static_cast to perform explicitly conversions that are supported directly by the language. For example, if you write an arithmetic expression in which you need to convert an int to a double in order to avoid integer division, use a static_cast:

![](bbox=[0.055, 0.822, 0.095, 0.858])

```
```cpp
int i = 3;
double result = static_cast<double>(i) / 10;
```
```

Code snippet from Casts\StaticCast.cpp