
class to be an aggregate or trivial type (or, through transitivity, a POD type).

- It’s also possible to use “= default” with copy constructors and destructors. For example, an empty copy function will not perform the same as a defaulting copy function (which will perform a memberwise copy of its members). It is simpler to comprehend code if the “= default” syntax is used consistently for these special member functions.

## DELETED FUNCTION

Before C++ 11, the delete operator had just one purpose: to deallocate dynamically allocated memory.

Another usage of this operator was introduced in the C++ 11 standard: to stop a member function from being used. The = delete specifier is appended to the end of the function definition to accomplish this.

An expressly deleted function is a member function whose usage has been disallowed by using the “= delete” specifier.

This is generally done to implicit functions, though it is not restricted to them. The following are some instances of tasks where this functionality is proper:

- Disabling copy constructors

### Example:

```cpp
#include <iostream>
using namespace std;
class B {
public:
    B(int y): m(y)
    {
    }
    // Delete the copy constructor
    B(const B&) = delete;
    // Delete the copy assignment operator
    B& operator=(const B&) = delete;
    int n;
};

int main()
{
    B a1(1), b2(2), b3(3);
    // Error, the usage of the copy
    // assignment operator is disabled
    a1 = b2;
    // Error, the usage of the
    // copy constructor is disabled
    b3 = B(b2);
    return 0;
}
```

- Disabling undesirable argument conversion

### Example:

```cpp
// delete operator using type conversion
#include <iostream>
using namespace std;

class B {
public:
    B(int) {}
    // deleted function.
    // B(double) isn't defined,
    // the B(int) accepts any double
    // value and converts it to an int
    B(double) = delete;
};

int main()
{
    B B1(1);

    // Error, conversion from
    // double to class B is disabled.
    B B2(100.1);
    return 0;
}
```

It's crucial to remember that a removed function is still inline. A function's erased definition must be the function's initial declaration. To put it another way, designating a function as removed should be done as follows:

```cpp
class D
{
public:
    D(D& d) = delete;
};
```

Attempting to define a function removed in the following manner will result in an error:

### Example:

```cpp
// function as deleted
class D
{
public:
    D();
});

// Error, the deleted definition
// of function D must be the first
// declaration of the function.
D::D() = delete;
```

## WHAT ARE THE BENEFITS OF REMOVING FUNCTIONS EXPLICITLY?

Delete special member functions to make it easier to prevent the compiler from creating special member functions we don't want. (As seen in the example "Disabling copy constructors").

Problematic type promotions are prevented from calling an undesired function by deleting regular member or non-member functions (as illustrated in the "Disabling undesirable conversion" example).

## WHAT ARE LAMBDAS?

It's a simple method to create a functor or anonymous function object. It's useful since we can define it locally and call it or provide it as a parameter to a function.

Lambda is also simple to read because everything is in one location.

### Expressions Using a Lambda

In C++, a lambda is defined as follows:

### Example:

```cpp
auto plus_one = [](const int value)
{
    return value + 1;
};

assert(plus_one(2) == 3);
```

Under the hood, plus one is a functor in this code.

### Functor or Function Object

A functor, often known as a function object, is a construct that allows an object to be called as if it were a regular function. “Ordinary function” is the crucial phrase here. To implement a function in C++, we can overload the operator (). Here’s a functor that works similarly to our lambda:

### Example:

```cpp
struct Oneplus
{
    int operator()(const int value) const
    {
        return value + 1;
    }
};

int main()
{
    Oneplus oneplus;
    assert(oneplus(2) == 3);
    return 0;
}
```

One of the benefits of utilizing a functor over a regular function is to access the object's internal member variables and functions.

It will be obvious when we wish to write functions like “plus one”, “plus two”, and so on. We don’t have to specify numerous functions with different names when we use a functor.

### Example:

```cpp
class P
{
public:
    P(const int data) :
        data(data) {}
    int operator()(const int value) const
    {
        return value + data;
    }
private:
    const int data;
};

int main()
{
    P onePlus(1);
    assert(onePlus(2) == 3);
    P twoPlus(2);
    assert(twoPlus(2) == 4);
    return 0;
}
```

As you can see, it seems to be a call to a standard function from the caller's perspective.

What does it seem like from the machine's perspective?

Because a functor is an object, it contains variables and functions for its members. The basic operation is as follows:

```cpp
int one_plus(const int val)
{
    return val + 1;
}
```

### Lambdas vs. Functors

Why do we need lambdas if we already have a functor that is sometimes better than a regular function?

Lambda makes it easier to write a functor. It's syntactic sugar for a functor with no name. It lowers the amount of boilerplate code that must be written in a functor.

### Example:

```cpp
auto p = [data=1](const int val)
{
    return val + data;
};

assert(p(2) == 3);
```

From our functor above, we can eliminate a lot of boilerplate code. Our functor has the following appearance:

```cpp
int OnePlus::operator()(const OnePlus* this,
                        const int val)
{
    return val + this->data;
}
```

So, how’s it doing with our lambda? This is what it looks like if we define our lambda within our primary function:

```cpp
int mainfun::lambda::operator()(const lambda* hidden,
                                const int val)
{
    return val + hidden->data;
}
```

Except for the name, it’s quite identical to our functor. However, now we understand that our lambda is nothing more than a reduced version of a functor with no name.

Another thing to note is that the concealed pointer’s name isn’t this since this keyword is reserved for the object in the outer scope.

## THE FUNCTION OF A CALLBACK

Callback functions are frequently written using both functors and lambdas. They come in handy when working with Standard Template Library (STL) algorithms, when we wish to convert data contained in a std::vector, for example.

### Example:

```cpp
class Plus
{
public:
    Plus(const int data) :
        data(data) {}
    int operator()(const int val) const
    {
        return val + data;
    }
private:
    const int data;
};

int main()
{
    Plus one_plus(1);
    std::vector<int> test_data = { 4, 2,
                                   3, 1 };
    std::transform(test_data.begin(),
                   test_data.end(), test_data.begin(),
                   one_plus);
    return 0;
}
```

To create/initialize member variables, capture variables:

We should consider a lambda as an object and utilize the capture "[]" approach to construct and initialize member variables. We may just write a variable in "[]" to create and initialize it:

### Example:

```cpp
auto return_one = [value=1]() { return value; };
```

## PASSING LAMBDAS AS ARGUMENTS

We've already seen how to pass a lambda as an argument by converting it to a raw function pointer. However, this only works for lambdas that aren't captured.

Lambdas can be sent as parameters to functions in two ways:

- The STL method, using a template
- Use the std::function

### The STL Method, Using a Template

### Example:

```cpp
template<typename D>
int Plus(const int b, D fp)
{
    return fp(b);
}

int main()
{
    auto one_plus = [value=1](const int y) -> int
    {
        return y + value;
    };

    int res = Plus(3, one_plus);
    assert(res == 5);
    return 0;
}
```

### Use the std::function

### Example:

```cpp
int Plusone(const int a,
            std::function<int(const int)> fp)
{
    return fp(a);
}

int main()
{
    auto one_plus = [value=1](const int y) -> int
    {
        return y + value;
    };

    int res = Plusone(4, one_plus);
    assert(res == 5);
    return 0;
}
```

## STANDARD TEMPLATE LIBRARY ALGORITHM

Only knowing about STL containers is of little help to individuals who desire to excel in competitive programming unless they know all STL has to offer.
