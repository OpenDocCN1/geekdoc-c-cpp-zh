
## Constant Values

```
const int cv{1}; int v;
const int *pc;
int * const cp{&v};
const int * const cpc{cp};
const int& rc{v}; int& r{v};
```

The values can also be constant, facilitating functional programming and code security. Please note that there can be pointers and references to constant values, constant pointers to mutable variables, and both. The way to read such declarations is from right to left.

The code examples:

```
const int cv{1}; int v;
const int *pc;
int * const cp{&v};
const int * const cpc{cp};
const int& rc{v}; int& r{v};
```

## Constant Expressions

```
#define myConst 1
const int myConst = 1;
constexpr int myConst = 1;
```

There are different ways to define constants for later symbolic use. The C and classic C++ way is to use preprocessor (legacy) and const. The modern way is to use constexpr, which is more flexible.

Code examples:

```
#define myConst 1
const int myConst = 1;
constexpr int myConst = 1;
```

## Functions

![](img/59e32c1da541051aee481c0c7a058a67_150_0.png)

This section is the largest in the course. We may split it up in the second edition once it grows more.

![](img/59e32c1da541051aee481c0c7a058a67_151_0.png)

Functions are code bytes and, therefore, occupy some memory locations with their start addresses.

The code examples corresponding to the memory diagram:

```
int foo (int i)
{
  // ...
  return 0;
}
```

It is possible to have pointers and references to functions:

```
int (*pf) (int) {foo};
pf = &foo;
int (&rf) (int) {*pf};
```

When having a pointer or reference to a function, it is possible to call the function with or without using the dereferencing syntax (*):

```
pf(10);
(*pf)(10);
rf(10)
```

![](img/59e32c1da541051aee481c0c7a058a67_153_0.png)

Function pointer type declarations can be done using the classic typedef syntax or via the more modern using type alias.

The code examples:

```
typedef int (*PF)(int);
using PF = int (*)(int);
PF func{foo}; func(10);
```

## Reading Declarations

- Right → Left, []right or ()right → Right
- Examples:

```
const int* const * *arr[10];

int (*(*difficult)(int (**)(int, int)))(int);
using DF = PF (*)(PF, int);
DF difficult2 {difficult};
```

It is worth knowing the rules of reading declarations since function pointer types can be quite complicated. The first example reads as an array of 10 elements, with each element a pointer to a pointer to constant pointers to constant integers. The next example is a pointer to a function that accepts a pointer to a function that accepts an integer and returns an integer, and accepts another integer, and returns a pointer to a function that accepts an integer and returns an integer. It can be simplified by using the common subtype PF. We can verify the compatibility of the two descriptions by initialization. GPT-4 is very good at deciphering such types.

```
const int* const * *arr[10];

int (*(*difficult)(int (**)(int, int)))(int);
using DF = PF (*)(PF, int);
DF difficult2 {difficult};
```

## Structure Function Fields

```
struct
{
    int field;
    PF pFunc;
} myStruct {0, foo};
myStruct.pFunc(0);
```

Structures may contain fields that are pointers to functions: the obvious way to implement OOP in C.

The code example:

```
struct
{
    int field;
    PF pFunc;
} myStruct {0, foo};
myStruct.pFunc(0);
```

![](img/59e32c1da541051aee481c0c7a058a67_156_0.png)

C++ introduced structure or class methods. They can be defined either inside the structure definition (next slide) or outside with the structure name qualification.

The code example:

```
struct MyStruct
{
    int field;
    PF pFunc;
    int method(int i);
} myStruct {0, foo};

int MyStruct::method(int i) { return i; }

myStruct.pFunc(0);
myStruct.method(0);
```

```
struct MyStruct
{
    int field;
    PF pFunc;
    int method (int i) { return i; }
} myStruct {0, foo};

myStruct.pFunc(0);
myStruct.method(0);
```

This is an alternative way to define short functions, although it exposes users to implementation details.

The code example:

```
struct MyStruct
{
    int field;
    PF pFunc;
    int method (int i) { return i; }
} myStruct {0, foo};

myStruct.pFunc(0);
myStruct.method(0);
```

## Structure Methods (Inheritance)

In the case of inheritance, like with fields, the derived structure methods hide methods with the same name in the base type unless explicit base type name qualification is used. However, when we have a pointer to a base type, then the base type method is called even if the actual object belongs to a derived type:

```
struct Base
{
    int method (int i) { return i; }
};

struct Derived : Base
{
    int method (int i) { return ++i; }
} myDerived;

myDerived.method(0);
myDerived.Base::method(0);

Base *pMyBase = &myDerived;
pMyBase->method(0);
```

## Structure Virtual Methods

This previous slide problem is solved by introducing type-independent call virtual methods. In this case, the method of derived type is called when we have a pointer of a base type to it. The override specifier guarantees that we override the correct base method instead of introducing the new one by mistake:

```
struct Base
{
    int method (int i) { return i; }
    virtual int vmethod (int i) { return i; }
};

struct Derived : Base
{
    int method (int i) { return ++i; }
    virtual int vmethod (int i) override { return ++i; }
} myDerived;

Base *pMyBase = &myDerived;
pMyBase->method(0);
pMyBase->vmethod(0);
Base::vmethod(0);
```

![](img/59e32c1da541051aee481c0c7a058a67_162_0.png)

If we want to make sure we never define objects of the base type and make sure we override all pure virtual methods in the derived type, we can make the virtual function pure by using = 0.

The code example:

```
struct Base
{
    int method (int i) { return i; }
    virtual int vmethod (int i) = 0;
};

struct Derived : Base
{
    int method (int i) { return ++i; }
    virtual int vmethod (int i) override { return ++i; }
} myDerived;

Base *pMyBase = &myDerived;
pMyBase->vmethod(0);
```

![](img/59e32c1da541051aee481c0c7a058a67_163_0.png)

Pure virtual functions allow specifying abstract interfaces the derived types have to implement.

The code example:

```
struct Interface
{
    virtual int vmethod1 (int i) = 0;
    virtual int vmethod2 (int i) = 0;
};

struct Implementer : Interface
{
    virtual int vmethod1 (int i) override { return ++i; }
    virtual int vmethod2 (int i) override { return ++i; }
} myObject;

Interface *pIface = &myObject;
pIface->vmethod1(0);
```

![](img/59e32c1da541051aee481c0c7a058a67_164_0.png)

Functions may also encapsulate state. The best way to do it is via structures that implement function call operators.

The code example:

```
struct MyFunction
{
    int field[1];
    int operator()() { return field; }
} myFunction;
myFunction();
```

## Structure Constructors

```
struct MyFunction
{
    MyFunction(): field(1) { }
    MyFunction(int _field): field(_field) { }
    int field;
    int operator()() { return field; }
} myFunction, myFunction2(2);

myFunction();
myFunction2();
```

Now, we come to traditional OOP topics in classic C++. Constructors are methods with or without arguments for structure initialization with custom initialization logic inside, for example, acquiring required resources.

The code example:

```
struct MyFunction
{
    MyFunction(): field(1) { }
    MyFunction(int _field): field(_field) { }
    int field;
    int operator()() { return field; }
} myFunction, myFunction2(2);

myFunction();
myFunction2();
```
