```
public:
    MyClass(int) {}
    MyClass(int, int) {}
};
```

This class has two constructors, and since C++11, both are converting constructors. The following example shows how the compiler automatically converts arguments such as 1, (1), and {1, 2}, to instances of MyClass using these converting constructors:

```
void process(const MyClass& c) {}

int main()
{
    process(1);
    process((1, 1));
    process({1, 2, });
}
```

To prevent these implicit conversions, both converting constructors can be marked as explicit:

```
class MyClass
{
    public:
        explicit MyClass(int) {}
        explicit MyClass(int, int) {}
};
```

With this change, you have to perform these conversions explicitly; here’s an example:

```
process(MyClass{1});
process(MyClass{1, 2});
```

It is possible to pass a Boolean argument to explicit to turn it into a conditional explicit. The syntax is as follows:

```
explicit(true) MyClass(int);
```

Of course, just writing explicit(true) is equivalent to explicit, but it becomes more useful in the context of generic template code using type traits. With explicit, it can query certain properties of given types, such as whether a certain type is convertible to another type. The result of such a type trait can be used as argument to explicit(). Type traits allow for writing advanced generic code and are discussed in Chapter 26, “Advanced Templates.”

> NOTE It is recommended to mark at least any constructor that can be called with a single argument as explicit to avoid accidental implicit conversions. If there is a real use case for implicit conversions, you can mark the constructor with explicit(false). Doing so explains to users of your class that the implicit conversion is consciously allowed.

# Summary of Compiler-Generated Constructors

The compiler can automatically generate a default constructor and a copy constructor for every class. However, the constructors that the compiler automatically generates depend on the constructors that you define yourself according to the rules in the following table: