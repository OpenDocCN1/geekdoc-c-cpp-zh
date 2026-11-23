
You should get into the habit of declaring `const` all methods that don't modify the object so that you can use references to `const` objects in your program.

Note that `const` objects can still be destroyed, and their destructor can be called. You shouldn't try to mark the destructor `const`.

## mutable Data Members

Sometimes you write a method that is “logically” `const` but happens to change a data member of the object. This modification has no effect on any user-visible data, but is technically a change, so the compiler won’t let you declare the method `const`. For example, suppose that you want to profile your spreadsheet application to obtain info about how often data is being read. A crude way to do this would be to add a counter to the `SpreadsheetCell` class that counts each call to `getValue()` or `getString()`. Unfortunately, that makes those methods non-`const` in the compiler’s eyes, which is not what you intended. The solution is to make your new counter variable `mutable`, which tells the compiler that it’s okay to change it in a `const` method. Here is the new `SpreadsheetCell` class definition:

```
class SpreadsheetCell
{
    // Omitted for brevity
    protected:
        double mValue;
        string mString;
        mutable int mNumAccesses = 0;
};
```

Code snippet from SpreadsheetCellMethods/SpreadsheetCell.b

Here are the definitions for `getValue()` and `getString()` :

```
double SpreadsheetCell::getValue() const
{
    mNumAccesses++;
    return mValue;
}

string SpreadsheetCell::getString() const
{
    mNumAccesses++;
    return mString;
}
```

Code snippet from SpreadsheetCellMethods/SpreadsheetCell.b

## Method Overloading

You’ve already noticed that you can write multiple constructors in a class, all of which have the same name. These constructors differ only in the number or types of their parameters. You can do the same thing for any method or function in C++. Specifically, you can overload the function or method name by using it for multiple functions, as long as the number or types of the parameters differ. For example, in the `SpreadsheetCell` class you could rename both `setString()` and `setValue()` to `set()`. The class definition now looks like this:

![](img/54b594caaf7430c479dc1b5dd490a4e6_220_0.png)

```
class SpreadsheetCell
{
    public:
        // Omitted for brevity
        // void set(double inValue);
        void set(const string& inString);
    }; // Omitted for brevity
```

Code snippet from SpreadsheetCellMethods\SpreadsheetCell.b

The implementations of the set() methods stay the same. Note that the double constructor that previously called setValue() must now call set(). When you write code to call set(), the compiler determines which instance to call based on the parameter you pass: If you pass a string the compiler calls the string instance; if you pass a double the compiler calls the double instance. This is called overload resolution.

You might be tempted to do the same thing for getValue() and getString(): Rename each of them to get(). However, that does not compile. C++ does not allow you to overload a method name based only on the return type of the method because in many cases it would be impossible for the compiler to determine which instance of the method to call. For example, if the return value of the method is not captured anywhere, the compiler has no way to tell which instance of the method you wanted.

Note also that you can overload a method based on const. That is, you can write two methods with the same name and same parameters, one of which is declared const and one of which is not. The compiler will call the const method if you have a const object and the non-const method if you have a non-const object.

![](img/54b594caaf7430c479dc1b5dd490a4e6_220_1.png)

Overloaded methods can be explicitly deleted, which can be used to disallow calling a member function with particular parameters. For example, suppose you have the following class:

```
class MyClass
{
    public:
        void foo(int i);
};
```

The foo() method can be called as follows:

```
MyClass c;
c.foo(123);
c.foo(1.23);
```

For the second line, the compiler will convert the double value (1.23) to an integer value (1) and then call foo(int i). The compiler might give you a warning, but it will perform this implicit conversion. You can prevent the compiler from performing this conversion by explicitly deleting a double instance of foo():

```
class MyClass
{
    public:
        void foo(int i);
        void foo(double d) = delete;
};
```

With this change, an attempt to call foo() with a double will be flagged as an error by the compiler, instead of performing a conversion to an integer.

## Default Parameters

A feature similar to method overloading in C++ is default parameters. You can specify defaults for function and method parameters in the prototype. If the user specifies those arguments, the defaults are ignored. If the user omits those arguments, the default values are used. There is a limitation, though: You can only provide defaults for a continuous list of parameters starting from the rightmost parameter. Otherwise, the compiler would not be able to match missing arguments to default parameters. Default parameters are most useful in constructors. For example, you can assign default values to the width and height in your Spreadsheet constructor:

```
class Spreadsheet
{
    public:
        Spreadsheet(const SpreadsheetApplication& theApp,
                    int inWidth = kMaxWidth, int inHeight = kMaxHeight);
    }; // Omitted for brevity
```

Code snippet from SpreadsheetDefaultParams/Spreadsheet.h

The implementation of the Spreadsheet constructor stays the same. Note that you specify the default parameters only in the method declaration, but not in the definition.

Now you can call the Spreadsheet constructor with one, two, or three arguments even though there is only one non-copy constructor:

```
SpreadsheetApplication theApp;
Spreadsheet s1(theApp);
Spreadsheet s2(theApp, 5);
Spreadsheet s3(theApp, 5, 6);
```

Code snippet from SpreadsheetDefaultParams/SpreadsheetTest.cpp

A constructor with defaults for all its parameters can function as a default constructor. That is, you can construct an object of that class without specifying any arguments. If you try to declare both a default constructor and a multi-argument constructor with defaults for all its parameters, the compiler will complain because it won't know which constructor to call if you don't specify any arguments.

Note that anything you can do with default parameters you can do with method overloading. You could write three different constructors, each of which takes a different number of parameters. However, default parameters allow you to write only one constructor to take three different numbers of arguments. You should use the mechanism with which you are most comfortable.

## Inline Methods

C++ gives you the ability to recommend that a call to a method or function should not actually be implemented in the generated code as a call to a separate block of code. Instead, the compiler should insert the method or function body directly into the code where the method or function call is made. This process is called _inlining_, and methods or functions that want this behavior called _inline_ methods or functions. Inlining is safer than using `#define` macros.

You can specify an inline method or function by placing the `inline` keyword in front of its name in the function or method definition. For example, you might want to make the accessor methods of the `SpreadsheetCell` class `inline`, in which case you would define them like this:

```
inline double SpreadsheetCell::getValue() const
{
    mNumAccesses++;
    return mValue;
}
```

```
inline string SpreadsheetCell::getString() const
{
    mNumAccesses++;
    return mString;
}
```

Code snippet from SpreadsheetCellMethods/SpreadsheetCell.h

Now, the compiler has the option to replace calls to `getValue()` and `getString()` with the actual method body instead of generating code to make a function call.

There is one caveat: Definitions of `inline` methods and functions must be available in every source file in which they are called. That makes sense if you think about it: How can the compiler substitute the function body if it can’t see the function definition? Thus, if you write `inline` functions or methods you should place the definitions in a header file along with their prototypes. For methods, this means placing the definitions in the `.h` file that includes the class definition. This placement is perfectly safe: The linker doesn’t complain about multiple definitions of the same method.

> Advanced C++ compilers do not require you to put definitions of `inline` methods in a header file. For example, Microsoft Visual C++ supports Link-Time Code Generation (LTCG) which will automatically inline small function bodies, even if they are not declared as `inline` and even if they are not defined in a header file. When you use such a compiler, make use of it, and don’t put the definitions in the header file. This way, your interface files stay clean without any implementation details visible in it.
