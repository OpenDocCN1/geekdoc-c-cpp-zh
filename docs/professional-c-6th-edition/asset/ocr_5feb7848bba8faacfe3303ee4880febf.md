```
class Foo
{
    public:
    Foo(double value);
    private:
    double m_value ( 0 );
};
Foo::Foo(double value) : m_value ( value )
{
    printIn("Foo::m_value = {}", m_value);
}
```

Suppose you have another class, MyClass, that contains a Foo object as one of its data members.

```
class MyClass
{
    public:
    MyClass(double value);
    private:
    double m_value ( 0 );
    Foo m_foo;
};
```

Its constructor could be implemented as follows:

```
MyClass::MyClass(double value) : m_value { value }, m_foo { m_value }
{
    printIn("MyClass::m_value = {}", m_value);
}
```

The ctor-initializer first stores the given value in m_value and then calls the Foo constructor with m_value as argument. You can create an instance of MyClass as follows:

```
MyClass instance { 1.2 };
```

Here is the output of the program:

```
Foo::m_value = 1.2
MyClass::m_value = 1.2
```

So, everything looks fine. Now make one tiny change to the myClass definition; just reverse the order of the m_value and m_foo data members. Nothing else is changed.

```
class MyClass
{
    public:
    MyClass(double value);
    private:
    Foo m_foo;
    double m_value ( 0 );
};
```

The output of the program now depends on your system. It could, for example, be as follows:

```
Foo::m_value = -9.255963134931783e+61
MyClass::m_value = 1.2
```