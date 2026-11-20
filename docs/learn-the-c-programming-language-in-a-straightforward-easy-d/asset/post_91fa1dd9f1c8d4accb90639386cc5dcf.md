
int x;
double d;
};

Now our class has three member fields, and each member field has its name.

### 23.2 Member Functions

Similarly, a class can store functions. These are called _member functions_. They are mostly used to perform some operations on data fields. To declare a member function of type void called dosomething(), we write:

```
class MyClass
{
    void dosomething();
};
```

There are two ways to define this member function. The first is to define it inside the class:

```
class MyClass
{
    void dosomething()
    {
        std::cout << "Hello World from a class.";
    }
};
```

The second one is to define it outside the class. In that case, we write the function type first, followed by a class name, followed by a scope resolution :: operator followed by a function name, list of parameters if any and a function body:

```
class MyClass
{
    void dosomething();
};
void MyClass::dosomething()
{
    std::cout << "Hello World from a class.";
}
```

Here we declared a member function inside the class and defined it outside the class. We can have multiple members functions in a class. To define them inside a class, we would write:

```
class MyClass
{
    void dosomething()
    {
        std::cout << "Hello World from a class.";
    }
    void dosomethingelse()
    {
        std::cout << "Hello Universe from a class.";
    }
};
```

## CHAPTER 23 CLASSES - INTRODUCTION

To declare members functions inside a class and define them outside the class, we would write:

```
class MyClass
{
    void dosomething();
    void dosomethingelse();
};
```

```
void MyClass::dosomething()
{
    std::cout << "Hello World from a class.";
}
```

```
void MyClass::dosomethingelse()
{
  std::cout << "Hello Universe from a class.";
}
```

Now we can create a simple class that has both a data member field and a member function:

```
class MyClass
{
  int x;
  void printx()
  {
    std::cout << "The value of x is:" << x;
  }
};
```

This class has one data field of type int called x, and it has a member function called printx(). This member function reads the value of x and prints it out. This example is an introduction to member access specifiers or class member visibility.

### 23.3 Access Specifiers

Wouldn't it be convenient if there was a way we could disable access to member fields but allow access to member functions for our object and other entities accessing our class members? And that is what access specifiers are for. They specify access for class members. There are three access specifiers/labels: public, protected, and private:

```
class MyClass
{
  public:
  // everything in here
  // has public access level
  protected:
  // everything in here
  // has protected access level
  private:
  // everything in here
  // has private access level
};
```

Default visibility/access specifier for a class is private if none of the access specifiers is present:

```
class MyClass
{
// everything in here
// has private access by default
};
```

Another way to write a class is to write a struct. A struct is also a class in which members have public access by default. So, a struct is the same thing as a class but with a public access specifier by default:

```
struct MyStruct
{
// everything in here
// is public by default
};
```

## CHAPTER 23 CLASSES - INTRODUCTION

For now, we will focus only on public and private access specifiers. Public access members are accessible anywhere. For example, they are accessible to other class members and to objects of our class. To access a class member from an object, we use the dot . operator.

Let's define a class where all the members have public access. To define a class with public access specifier, we can write:

```
class MyClass
{
public:
int x;
void printx()
{
std::cout << "The value of x is:" << x;
}
};
```

Let us instantiate this class and use it in our main program:

```
#include <iostream>
class MyClass
{
public:
    int x;
    void printx()
    {
        std::cout << "The value of data member x is: " << x;
    }
};
int main()
{
    MyClass o;
    o.x = 123; // x is accessible to object o
    o.printx(); // printx() is accessible to object o
}
```

Our object o now has direct access to all member fields as they are all marked public. Member fields always have access to each other regardless of the access specifier. That is why the member function printx() can access the member field x and print or change its value.

Private access members are accessible only to other class members, not objects. Example with full commentary:

```
#include <iostream>
class MyClass
{
private:
    int x; // x now has private access
public:
    void printx()
    {
        std::cout << "The value of x is:" << x; // x is accessible to
        // printx()
    }
};

int main()
{
    MyClass o; // Create an object
    o.x = 123; // Error, x has private access and is not accessible to
    // object o
    o.printx(); // printx() is accessible from object o
}
```

Our object o now only has access to a member function printx() in the public section of the class. It cannot access members in the private section of the class.

If we want the class members to be accessible to our object, then we will put them inside the public: area. If we want the class members not to be accessible to our object, then we will put them into the private: area.

We want the data members to have private access and function members to have public access. This way, our object can access the member functions directly but not the member fields. There is another access specifier called protected: which we will talk about later in the book when we learn about inheritance.

## CHAPTER 23 CLASSES - INTRODUCTION

### 23.4 Constructors

A constructor is a member function that has the same name as the class. To initialize an object of a class, we use constructors. Constructor's purpose is to initialize an object of a class. It constructs an object and can set values to data members. If a class has a constructor, all objects of that class will be initialized by a constructor call.

### 23.4.1 Default Constructor

A constructor without parameters or with default parameters set is called a default constructor. It is a constructor which can be called without arguments:

```
#include <iostream>
class MyClass
{
public:
    MyClass()
    {
        std::cout << "Default constructor invoked." << '\n';
    }
};

int main()
{
    MyClass o; // invoke a default constructor
}
```

Another example of a default constructor, the one with the default arguments:

```
#include <iostream>
class MyClass
{
public:
    MyClass(int x = 123, int y = 456)
    {
        std::cout << "Default constructor invoked." << '\n';
    }
};
```

If a default constructor is not explicitly defined in the code, the compiler will generate a default constructor. But when we define a constructor of our own, the one that needs parameters, the default constructor gets removed and is not generated by a compiler. Constructors are invoked when object initialization takes place. They can't be invoked directly. Constructors can have arbitrary parameters; in which case we can call them user-provided constructors:

```
#include <iostream>
class MyClass
{
public:
	int x, y;
	MyClass(int xx, int yy)
	{
		x = xx;
		y = yy;
	}
};
int main()
{
	MyClass o{ 1, 2 }; // invoke a user-provided constructor
	std::cout << "User-provided constructor invoked." << '\n';
	std::cout << o.x << ' ' << o.y;
}
```

In this example, our class has two data fields of type int and a constructor: The constructor accepts two parameters and assigns them to data members. We invoke the constructor with by providing arguments in the initializer list with MyClass o{ 1, 2 };

Constructors do not have a return type, and their purposes are to initialize the object of its class.

### 23.4.2 Member Initialization

In our previous example, we used a constructor body and assignments to assign value to each class member. A better, more efficient way to initialize an object of a class is to use the constructor's member initializer list in the definition of the constructor:

```
#include <iostream>
class MyClass
{
