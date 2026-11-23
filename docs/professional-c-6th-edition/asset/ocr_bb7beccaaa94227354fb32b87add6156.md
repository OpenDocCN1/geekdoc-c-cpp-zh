Uniform initialization can be used to perform zero-initialization of variables; you just specify an empty set of curly braces, as shown here:

```
int e {}; // Uniform initialization, e will be 0
```

This syntax can also be used with structures. If you create an instance of the Employee struct as follows, then its data members are default initialized, which, for primitive types such as char and int, means they’ll contain whatever random data is left in memory:

Employee anEmployee;

However, if you create the instance as follows, then all data members are zero initialized:

```
Employee anEmployee {};
```

A benefit of using uniform initialization is that it prevents narrowing. When using the old-style assignment syntax to initialize variables, C++ implicitly performs narrowing, as shown here:

```
int main()
{
    int x = 3.14;
}
```

For the statement in main(), C++ automatically truncates 3.14 to 3 before assigning it to x. Some compilers might issue a warning about this narrowing, while others won’t. In any case, narrowing conversions should not go unnoticed, as they might cause subtle or not so subtle bugs. With uniform initialization, the assignment to x must generate a compilation error if your compiler fully conforms to the C++11 standard:

```
int x { 3.14 }; // Error because narrowing
```

If a narrowing cast is what you need, I recommend using the gsl::narrow_cast() function available in the Guidelines Support Library (GSL).

Uniform initialization can also be used in the constructor initializer to initialize arrays that are members of a class.

```
class MyClass
{
    public:
        MyClass()
        : m_array { 0, 1, 2, 3 }
        {
        }
    private:
        int m_array[4];
};
```

Uniform initialization can be used with the Standard Library containers as well—such as std::vector, already demonstrated earlier in this chapter.

> NOTE Considering all these benefits, it is recommended to use uniform initialization over using the assignment syntax to initialize variables. Hence, this book uses uniform initialization wherever possible.