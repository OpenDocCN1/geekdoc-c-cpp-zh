constructor ensures that the subclass may use the fields in the superclass, knowing that they have been initialized already.

This all happens automatically for you by the compiler—you don't have to do anything for the superclass constructor to get called. Similarly, after the destructor for the subclass runs, the destructor for the superclass will again be automatically called. Here's an example of that in code:

```
#include <iostream>

using namespace std;

class Foo // Foo is a common placeholder name in computer programming
{
public:
    Foo () { cout << "Foo's constructor" << endl; }
    ~Foo () { cout << "Foo's destructor" << endl; }
};

class Bar : public Foo
{
public:
    Bar () { cout << "Bar's constructor" << endl; }
    ~Bar () { cout << "Bar's destructor" << endl; }
};

int main ()
{
    // a lovely elephant ;)
    Bar bar;
}
```

Sample Code 60: destructor.cpp

Here, the output is

```
Foo's constructor
Bar's constructor
Bar's destructor
Foo's destructor
```

Notice that the constructor and the destructor are called in opposite order; this ensures that Bar's destructor can safely use methods inherited from Foo because the data those methods operate on is still be in a valid, usable state. This is very similar to the reasoning behind the superclass constructor running before the subclass constructor.

In some cases, you may wish to call a non-default constructor in the superclass. Initialization lists allow you to do this by providing the name of the superclass in the initialization list.

```
class FooSuperclass
{
public:
    FooSuperclass (const string& val);
};
```