
The result of this call is what is called a “library handle” and will be NULL if there is an error.

Before you can load the function from the library, you need to know the prototype for the function.

Suppose the following is the prototype for Connect(), which returns an integer and accepts three parameters: a Boolean, an integer, and a C-style string.

```
int __stdcall Connect(bool b, int n, const char* p);
```

The __stdcall is a Microsoft-specific directive to specify how parameters are passed to the function and how they are cleaned up.

You can now use a type alias to define a name (ConnectFunction) for a pointer to a function with the preceding prototype:

```
using ConnectFunction = int(__stdcall*)(bool, int, const char*);
```

Having successfully loaded the library and defined a name for the function pointer, you can get a pointer to the function in the library as follows:

```
ConnectFunction connect = (ConnectFunction)::GetProcAddress(lib, "Connect");
```

If this fails, connect will be nullptr. If it succeeds, you can call the loaded function:

```
connect(true, 3, "Hello world");
```

A C programmer might think that you need to dereference the function pointer before calling it as follows:

```
(*connect)(true, 3, "Hello world");
```

This was true decades ago, but now, every C and C++ compiler is smart enough to know how to automatically dereference a function pointer before calling it.

## Type Aliases for Pointers to Methods and Data Members

You can create and use pointers to both variables and functions. Now, consider pointers to class data members and methods. It’s perfectly legitimate in C++ to take the addresses of class data members and methods in order to obtain pointers to them. However, you can’t access a non-static data member or call a non-static method without an object. The whole point of class data members and methods is that they exist on a per-object basis. Thus, when you want to call the method or access the data member via the pointer, you must dereference the pointer in the context of an object. Here is an example using the Employee class introduced in Chapter 1:

```
Employee employee;
int (Employee::*methodPtr)() const = &Employee::getSalary;
cout << (employee.*methodPtr)() << endl;
```

Don’t panic at the syntax. The second line declares a variable called methodPtr of type pointer to a non-static const method of employee that takes no arguments and returns an int. At the same time, it initializes this variable to point to the getSalary() method of the Employee class. This syntax is quite similar to declaring a simple function pointer, except for the addition of Employee:: before the *methodPtr. Note also that the & is required in this case.

The third line calls the getSalary() method (via the methodPtr pointer) on the employee object. Note the use of parentheses surrounding employee.*methodPtr. They are needed because () has higher precedence than *.

The second line can be made easier to read with a type alias:

```
Employee employee;
using PtrToGet = int (Employee::* ) () const;
PtrToGet methodPtr = &Employee::getSalary;
cout << (employee.*methodPtr) () << endl;
```

Using auto, it can be simplified even further:

```
Employee employee;
auto methodPtr = &Employee::getSalary;
cout << (employee.*methodPtr) () << endl;
```

NOTE You can get rid of the (. *) syntax by using std::mem_fn(). This is explained in the context of function objects in Chapter 18.

Pointers to methods and data members usually won't come up in your programs. However, it's important to keep in mind that you can't dereference a pointer to a non-static method or data member without an object. Every so often, you may want to try something like passing a pointer to a non-static method to a function such as qsort() that requires a function pointer, which simply won't work.

NOTE C++ does permit you to dereference a pointer to a static data member or static method without an object.

## typedefs

Type aliases were introduced in C++11. Before C++11, you had to use typedefs to accomplish something similar but in a more convoluted way.

Just as a type alias, a typedef provides a new name for an existing type declaration. For example, take the following type alias:

```
using IntPtr = int*;
```

Without type aliases, you had to use a typedef which looked as follows:

```
typedef int* IntPtr;
```

As you can see, it's much less readable! The order is reversed, which causes a lot of confusion, even for professional C++ developers. Other than being more convoluted, a typedef behaves almost the same as a type alias. For example, the typedef can be used as follows:

```
IntPtr p;
```

Before type aliases were introduced, you also had to use `typedef`s for function pointers, which is even more convoluted. For example, take the following type alias:

```
using FunctionType = int (*)(char, double);
```

Defining the same `FunctionType` with a `typedef` looks as follows:

```
typedef int (*FunctionType)(char, double);
```

This is more convoluted because the name `FunctionType` is somewhere in the middle of it.

Type aliases and `typedef`s are not entirely equivalent. Compared to `typedef`s, type aliases are more powerful when used with templates, but that is covered in Chapter 12 because it requires more details about templates.

> WARNING Always prefer type aliases over `typedef`s.

## Casts

C++ provides four specific casts: `const_cast()`, `static_cast()`, `reinterpret_cast()`, and `dynamic_cast()`.

The old C-style casts with `()` still work in C++, and are still used extensively in existing code bases. C-style casts cover all four C++ casts, so they are more error-prone because it’s not always obvious what you are trying to achieve, and you might end up with unexpected results. I strongly recommend you only use the C++ style casts in new code because they are safer and stand out better syntactically in your code.

This section describes the purposes of each C++ cast and specifies when you would use each of them.

### const_cast()

const_cast() is the most straightforward of the different casts available. You can use it to add const-ness to a variable, or cast away const-ness of a variable. It is the only cast of the four that is allowed to cast away const-ness. Theoretically, of course, there should be no need for a const cast.

If a variable is const, it should stay const. In practice, however, you sometimes find yourself in a situation where a function is specified to take a const variable, which it must then pass to a function that takes a non-const variable. The “correct” solution would be to make cast consistent in the program, but that is not always an option, especially if you are using third-party libraries. Thus, you sometimes need to cast away the const-ness of a variable, but you should only do this when you are sure the function you are calling will not modify the object; otherwise, there is no other option than to restructure your program. Here is an example:

```
extern void ThirdPartyLibraryMethod(char* str);
void f(const char* str)
{
    ThirdPartyLibraryMethod(const_cast<char*>(str));
}
```

Starting with C++17, there is a helper method called `std::as_const()`, defined in `<utility>`, that returns a `const` reference version of its reference parameter. Basically, `as_const(obj)` is equivalent to `const_cast<const T&>(obj)`, where `T` is the type of `obj`. As you can see, using `as_const()` is shorter than using `const_cast()`. Here is an example:

```
std::string str = "*C++";
const std::string& constStr = std::as_const(str);
```

Watch out when using `as_const()` in combination with `auto`. Remember from Chapter 1 that `auto` strips away reference and `const` qualifiers! So, the following `result` variable has type `std::string`, not `const std::string&`:

```
auto result = std::as_const(str);
```

### static_cast()

You can use `static_cast()` to perform explicit conversions that are supported directly by the language. For example, if you write an arithmetic expression in which you need to convert an `int` to a `double` in order to avoid integer division, use a `static_cast()`. In this example, it’s enough to only use `static_cast()` with `i`, because that makes one of the two operands a `double`, making sure C++ performs floating point division.

```
int i = 3;
int j = 4;
double result = static_cast<double>(i) / j;
```

You can also use `static_cast()` to perform explicit conversions that are allowed because of user-defined constructors or conversion routines. For example, if class `A` has a constructor that takes an object of class `B`, you can convert a `B` object to an `A` object with `static_cast<A>()`. In most situations where you want this behavior, however, the compiler performs the conversion automatically.

Another use for `static_cast()` is to perform downcasts in an inheritance hierarchy, as in this example:

```
class Base
{
public:
    virtual ~Base() = default;
};

class Derived : public Base
{
public:
    virtual ~Derived() = default;
};

int main()
{
    Base* b;
    Derived* d = new Derived();
    b = d; // Don't need a cast to go up the inheritance hierarchy
    d = static_cast<Derived*>(b); // Need a cast to go down the hierarchy
    Base base;
}
```
