```
c1=0
c2=0
c1=1
c2=2
```

As you can see, the constructor is executed twice—once for c1 and once for c2—when the statement

```
Counter c1, c2;

is executed in main()
```

# Destructors

We have seen that a special member function—the constructor—is called automatically when an object is first created. You might guess that another function is called automatically when an object is destroyed. This is indeed the case. Such a function is called a destructor.

A destructor has the same name as the constructor (which is the same as the class name) but is preceded by a tilde:

```
class Foo
{
private:
int data;
public:
Foo() : data(0) //constructor (same name as class)
{ }
~Foo() //destructor (same name with tilde)
{ }
};
```

The most common use of destructors is to deallocate memory that was allocated for the object by the constructor.

![](bbox=[0.93, 0.24, 0.96, 0.4])