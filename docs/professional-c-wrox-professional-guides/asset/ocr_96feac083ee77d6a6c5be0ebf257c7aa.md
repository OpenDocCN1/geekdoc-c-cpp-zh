excellent interview questions! In Chapter 9, you will learn all of the ways that `const` can be used. The following sections outline the most frequent uses.

# const Constants

If you assumed that the keyword `const` has something to do with constants, you have correctly uncovered one of its uses. In the C language, programmers often use the preprocessor `#define` mechanism to declare symbolic names for values that won't change during the execution of the program, such as the version number. In C++, programmers are encouraged to avoid `#define` in favor of using `const` to define constants. Defining a constant with `const` is just like defining a variable, except that the compiler guarantees that code cannot change the value.

```
const float kVersionNumber = 2.0f
const string kProductName = "Super Hyper Net Modulator";
```

# const to Protect Parameters

In C++, you can cast a non-const variable to a `const` variable. Why would you want to do this? It offers some degree of protection from other code changing the variable. If you are calling a function that a coworker of yours is writing, and you want to ensure that the function doesn't change the value of a parameter you pass in, you can tell your coworker to have the function take a `const` parameter. If the function attempts to change the value of the parameter, it will not compile.

In the following code, a `char*` is automatically cast to a `const char*` in the call to `mysteryFunction()`. If the author of `mysteryFunction()` attempts to change the values within the character array, the code will not compile. There are ways around this restriction, but using them requires conscious effort. C++ only protects against accidentally changing `const` variables.

![](bbox=[0.05, 0.58, 0.1, 0.63])

```
void mysteryFunction(const char* myString);
int main()
{
    char* myString = new char[2];
    myString[0] = 'a';
    myString[1] = '\0';
    mysteryFunction(myString);
    return 0;
}
void mysteryFunction(const char* myString)
{
    myString[0] = 'b'; // Will not compile.
}
```

Code snippet from ConstArgvConstArgv.cpp

# const References

You will often find code that uses `const` reference parameters. At first, this seems like a contradiction. Reference parameters allow you to change the value of a variable from within another context. `const` seems to prevent such changes.